---
layout: post
title: "Replacing AppSignal with self-hosted monitoring in Rails"
author: Yaroslav Shmarov
tags: ruby-on-rails monitoring solid-errors kamal self-hosting privacy
modified_date: 2026-12-24
---

[EthicsPortal](https://ethicsportal.eu) is whistleblowing software. People use it to report fraud, harassment and corruption at work, so it holds some of the most sensitive data a company has.

Under the GDPR, every outside service that processes personal data for my customers is a **subprocessor**. I have to list it, sign an agreement with it, keep checking it, and explain it in every security questionnaire. For a product like this, the shorter the list, the better.

AppSignal was on that list. It is a good product from a Dutch company, and I used it for eight months. Today I replaced it with my own code, nearly all of it running on my own server. Two subprocessors are left: one for hosting, one for sending email.

**Updated on 24 December 2026:** I added [Rails Pulse](https://github.com/railspulse/rails_pulse) the day after publishing, so I have request timelines and graphs again (step 6). Solid Errors 0.12 made step 2 shorter.

**In short:**

- Error tracking was the easy part. [Solid Errors](https://github.com/fractaledmind/solid_errors) stores errors in your own database.
- The hard part is everything that fails outside Rails: the server is down, the database is down, a cron job silently stops.
- You need at least one check that runs somewhere else.
- I lost uptime checks from several regions, and a team that keeps the monitoring running. I can live without them.
- **For most apps, I would still pay for AppSignal.** More on that [at the end](#should-you-do-this).

## What AppSignal did, and what does it now

| AppSignal feature | Replacement | Step |
|---|---|---|
| Exceptions | Solid Errors, in my own Postgres | 2 |
| Alerts | A chat message | 1 |
| Cron check-ins | A health check that compares each job with its schedule | 3 |
| Uptime monitoring | A small Cloudflare Worker, every minute | 4 |
| Server disk, memory, load | A bash script in cron, every 5 minutes | 5 |
| Slow endpoints | Request logs, summarised with `awk`, and Rails Pulse | 6 |
| JavaScript errors | A small script and a Rails endpoint | 7 |
| Custom metrics | One log line per event | |
| Traces of single requests | Rails Pulse | 6 |
| Checks from several regions | Nothing | |

## Give this post to your AI

This post contains every file you need. The raw Markdown is at [the same address with `.md` at the end](https://blog.superails.com/replacing-appsignal-with-self-hosted-rails-monitoring.md), which is easier for an AI to read than the web page. A prompt to start with:

```text
Set up the same monitoring in this app as in this post:
https://blog.superails.com/replacing-appsignal-with-self-hosted-rails-monitoring.md

1. First look at this app: Rails version, database, job backend,
   asset pipeline, how it is deployed, and which AppSignal features
   it uses. Tell me which steps apply and what you would change.
2. Ask me for the placeholder values. Never print a secret and never
   commit one.
3. Do one step at a time, with tests.
4. Ask me before you run anything on the production server.
5. Prove every alert with the table in step 8. Do not remove AppSignal
   until I confirm that each one arrived.
```

My production code is longer and tied to my app. The code below is a shorter version. I tested it in a new Rails app, including a fake outage, with Rails 8.1, Ruby 4.0, Postgres, Solid Errors 0.12, Rails Pulse 0.5, GoodJob 4.24, lograge 0.16, Propshaft, import maps and Wrangler 4.70. The server scripts ran on Ubuntu 24.04 with sample logs, and the Worker ran in Wrangler's local mode.

**If your app is different:**

- **Other job backend:** steps 3 and 4 read GoodJob's tables. With Solid Queue or Sidekiq, the idea is the same but the queries are yours to write.
- **No import maps, or no Propshaft:** step 7 finds your files through Propshaft. With a bundler, you need source maps.
- **No Kamal:** step 5 looks for Kamal's container labels. Change those two lines.

Replace these names with yours:

| Placeholder | Meaning |
|---|---|
| `myapp` | Your Kamal service name |
| `app.example.com` | Your app |
| `/session/new` and `<form` | A public page, and text that must be on it |
| `ALERT_WEBHOOK_URL` | An incoming webhook that accepts `{"text": "..."}`, as Slack and Mattermost do. A secret |
| `HEALTH_TOKEN` | A random token, from `openssl rand -hex 32`. A secret |

## Step 1. One place that sends alerts

`app/jobs/operator_alert_job.rb`:

```ruby
require "net/http"

# Sends one line of text to a chat webhook. Never put user data in the text.
class OperatorAlertJob < ApplicationJob
  retry_on StandardError, wait: :polynomially_longer, attempts: 5

  def perform(text)
    url = ENV["ALERT_WEBHOOK_URL"].presence or return
    response = Net::HTTP.post(URI(url), { text: }.to_json, "Content-Type" => "application/json")
    raise "Alert webhook answered #{response.code}" unless response.is_a?(Net::HTTPSuccess)
  end
end
```

Set `ALERT_WEBHOOK_URL` and `APP_HOST` in production. This is a job, so it needs a running job worker. The checks in steps 4 and 5 send their alerts without Rails.

**Keep user data out of alerts.** If your chat receives personal data, it becomes a subprocessor too, and you are back where you started. My alerts contain an error class, a page name and a link.

## Step 2. Errors: Solid Errors

```sh
bundle add solid_errors
```

The gem's installer prepares a separate database. I use my main one, so I wrote a normal migration with the same two tables:

`db/migrate/..._create_solid_errors.rb`:

```ruby
class CreateSolidErrors < ActiveRecord::Migration[8.1]
  def change
    create_table :solid_errors do |t|
      t.text :exception_class, null: false
      t.text :message, null: false
      t.text :severity, null: false
      t.text :source
      t.datetime :resolved_at, index: true
      t.string :fingerprint, limit: 64, null: false, index: { unique: true }
      t.timestamps
    end

    create_table :solid_errors_occurrences do |t|
      t.references :error, null: false, foreign_key: { to_table: :solid_errors }
      t.text :backtrace
      t.json :context
      t.timestamps
    end
  end
end
```

`config/initializers/solid_errors.rb`:

```ruby
# Without a password, the dashboard is open to everyone who finds it.
SolidErrors.username = ENV["SOLIDERRORS_USERNAME"]
SolidErrors.password = ENV["SOLIDERRORS_PASSWORD"]

# An error message can quote user data. The place in the code stands in for it.
SolidErrors.recorded_message = lambda { |error:, context:, **|
  next error.message unless context[:confidential]

  backtrace = Array(error.backtrace)
  "Message withheld, raised at #{Rails.backtrace_cleaner.clean(backtrace).first || backtrace.first}"
}

ActiveSupport::Notifications.subscribe(/\Aerror_(created|reopened)\.solid_errors\z/) do |event|
  error = event.payload[:error]
  OperatorAlertJob.perform_later("New error: #{error.exception_class} https://#{ENV["APP_HOST"]}/admin/errors/#{error.id}")
end
```

`config/routes.rb`, inside your own admin constraint if you have one:

```ruby
mount SolidErrors::Engine, at: "/admin/errors"
```

Rails calls `Rails.error.report` for failed requests and jobs, so most errors arrive without any work. What to know:

- **The dashboard has no password by default.** Set `SOLIDERRORS_USERNAME` and `SOLIDERRORS_PASSWORD`, or put it behind your admin login.
- **You get one alert per bug.** The gem groups errors by class, message, severity and source. It sends `error_created` for a new group and `error_reopened` when a resolved error comes back.
- **An error reported inside a transaction that rolls back is lost**, because it is in the same database.

### Confidential errors

An error message can quote user data. `JSON.parse` quotes its input. A database error can quote the row.

With AppSignal, I had excluded all pages used by whistleblowers. That was the safe choice, but it also meant that a broken report form raised no alert. With my own database I can record those errors, without the message. Mark the sensitive controllers:

```ruby
before_action { Rails.error.set_context(confidential: true) }
```

`recorded_message` is new in Solid Errors 0.12. I [added it to the gem](https://github.com/fractaledmind/solid_errors/pull/130), and it replaced a custom subscriber in the first version of this post.

Why does it use the location and not a fixed text like "hidden"? Because of the grouping. With a fixed text, different bugs become one row, and only the first one sends an alert.

### Delete old errors

`destroy_after` in Solid Errors removes only **resolved** errors. If your privacy notice promises 30 days, you need this:

`app/jobs/error_store_cleanup_job.rb`:

```ruby
class ErrorStoreCleanupJob < ApplicationJob
  RETENTION = 30.days

  def perform
    SolidErrors::Occurrence.where(created_at: ...RETENTION.ago).delete_all
    SolidErrors::Error.where.missing(:occurrences).delete_all
  end
end
```

## Step 3. Cron jobs that never run

A job that raises an error is easy to notice. A job that is no longer scheduled is silent. For me that matters: some of these jobs delete data that the law says I must delete.

AppSignal has check-ins for this. With GoodJob, the data is already in your database:

`app/models/overdue_cron_jobs.rb`:

```ruby
module OverdueCronJobs
  GRACE = 1.hour

  def self.keys(schedule: Rails.application.config.good_job.cron)
    last_runs = GoodJob::Job.where(cron_key: schedule.keys).where.not(finished_at: nil)
                            .group(:cron_key).maximum(:cron_at)

    schedule.filter_map do |key, entry|
      last_run = last_runs[key.to_s] or next # a new job has no run yet
      key.to_s if last_run < Fugit::Cron.parse(entry[:cron]).previous_time(GRACE.ago).to_t
    end
  end
end
```

It covers every job in the schedule, including the ones you add later. It skips jobs with no finished run on record, so keep finished jobs longer than your longest interval:

`config/initializers/good_job.rb`:

```ruby
Rails.application.configure do
  config.good_job.preserve_job_records = true
  config.good_job.cleanup_preserved_jobs_before_seconds_ago = 35.days.to_i
  config.good_job.enable_cron = ENV["GOOD_JOB_ENABLE_CRON"] == "true" # set it on the job role only
  config.good_job.cron = {
    error_store_cleanup: { cron: "30 3 * * *", class: "ErrorStoreCleanupJob" },
    uptime_watch: { cron: "*/5 * * * *", class: "UptimeWatchJob" }
  }
end
```

`enable_cron` must be on in one role only. In my `config/deploy.yml` that is the `job` role.

Now one page that answers "is everything fine?", for the uptime check in the next step:

`app/controllers/health_controller.rb`:

```ruby
class HealthController < ActionController::API
  include ActionController::HttpAuthentication::Token::ControllerMethods

  CHECKS = {
    "database" => -> { ActiveRecord::Base.connection.select_value("SELECT 1") == 1 },
    "job worker" => -> { GoodJob::Process.active.exists? },
    "failed jobs" => -> { GoodJob::Job.discarded.where(finished_at: 1.day.ago..).none? },
    "scheduled jobs" => -> { OverdueCronJobs.keys.empty? }
  }.freeze

  before_action :authenticate

  def show
    UptimeWatchJob.seen!
    failing = CHECKS.reject { |_name, check| passes?(check) }.keys

    render json: { failing: }, status: failing.empty? ? :ok : :service_unavailable
  end

  private

  def passes?(check)
    check.call
  rescue StandardError => error
    Rails.logger.warn("Health check raised #{error.class}")
    false
  end

  def authenticate
    token = ENV["HEALTH_TOKEN"].presence or return head(:not_found)
    authenticate_or_request_with_http_token { |given, _| ActiveSupport::SecurityUtils.secure_compare(given, token) }
  end
end
```

```ruby
# config/routes.rb
get "health", to: "health#show"
```

It returns the names of failing checks and nothing else. `UptimeWatchJob` comes in step 4. Keep Rails' own `/up` for Kamal: a late cron job is no reason to stop a deploy. Add checks for what your app needs, such as storage, SMTP or the age of the last backup.

## Step 4. Uptime: the one thing you cannot host on the same server

A server cannot tell you that it is down. My check is a Cloudflare Worker with a D1 database. It loads a public page and `/health` every minute, and sends an alert after two failures in a row. It handles no customer data.

This is the small version. In [a separate post](/uptime-monitor-sla-cloudflare-worker) I explain how I use the results to prove an SLA, and compare my monitor with UptimeFlare and Upptime.

Put these three files in `scripts/uptime/`:

`wrangler.jsonc`:

```json
{
  "name": "myapp-uptime",
  "main": "src/index.js",
  "compatibility_date": "2026-03-01",
  "workers_dev": false,
  "triggers": { "crons": ["* * * * *"] },
  "d1_databases": [{ "binding": "DB", "database_name": "myapp-uptime", "database_id": "PASTE_FROM_D1_CREATE" }],
  "vars": {
    "BASE_URL": "https://app.example.com",
    "PAGE_PATH": "/session/new",
    "PAGE_TEXT": "<form"
  }
}
```

`schema.sql`:

```sql
CREATE TABLE IF NOT EXISTS checks (
  minute TEXT NOT NULL,
  target TEXT NOT NULL,
  problem TEXT, -- NULL means the check passed
  PRIMARY KEY (minute, target)
) WITHOUT ROWID;

CREATE TABLE IF NOT EXISTS incidents (
  id INTEGER PRIMARY KEY,
  target TEXT NOT NULL,
  started_at TEXT NOT NULL,
  ended_at TEXT,
  alerted INTEGER NOT NULL DEFAULT 0
);

CREATE UNIQUE INDEX IF NOT EXISTS one_open_incident ON incidents (target) WHERE ended_at IS NULL;
```

`src/index.js`:

```js
export default {
  async scheduled(controller, env) {
    const minute = new Date(controller.scheduledTime).toISOString().slice(0, 16)
    await Promise.all([
      record(env, minute, 'page', await retry(() => probePage(env))),
      record(env, minute, 'health', await retry(() => probeHealth(env)))
    ])
    if (minute.endsWith('T03:30')) {
      await env.DB.prepare("DELETE FROM checks WHERE minute < strftime('%Y-%m-%dT%H:%M', 'now', '-400 days')").run()
    }
  }
}

// A 200 is not enough: the page must contain the form people came for.
async function probePage(env) {
  const response = await load(env.BASE_URL + env.PAGE_PATH)
  if (!response) return 'no response'
  if (response.status !== 200) return `HTTP ${response.status}`
  return (await response.text()).includes(env.PAGE_TEXT) ? null : 'HTTP 200 without the expected content'
}

async function probeHealth(env) {
  const response = await load(env.BASE_URL + '/health', { Authorization: `Bearer ${env.HEALTH_TOKEN}` })
  if (!response) return 'no response'
  if (response.ok) return null
  const body = await response.json().catch(() => null)
  return body?.failing?.join(', ') || `HTTP ${response.status}`
}

function load(url, headers = {}) {
  return fetch(url, { headers, redirect: 'manual', signal: AbortSignal.timeout(10_000) }).catch(() => null)
}

async function retry(probe) {
  return (await probe()) && (await probe())
}

// problem is null when the check passed.
async function record(env, minute, target, problem) {
  const db = env.DB
  await db.prepare('INSERT OR IGNORE INTO checks (minute, target, problem) VALUES (?, ?, ?)').bind(minute, target, problem).run()
  const open = await db.prepare('SELECT * FROM incidents WHERE target = ? AND ended_at IS NULL').bind(target).first()

  if (!problem) {
    if (!open) return
    await db.prepare('UPDATE incidents SET ended_at = ? WHERE id = ?').bind(minute, open.id).run()
    if (open.alerted) await alert(env, `${target} is back since ${minute} UTC.`)
    return
  }

  if (open?.alerted) return
  const { results } = await db.prepare('SELECT minute, problem FROM checks WHERE target = ? ORDER BY minute DESC LIMIT 2').bind(target).all()
  if (results.length < 2 || results.some(row => !row.problem)) return

  const since = open?.started_at ?? results[1].minute
  if (!open) await db.prepare('INSERT OR IGNORE INTO incidents (target, started_at) VALUES (?, ?)').bind(target, since).run()
  // Marked only when the alert was delivered, so a failed one is sent again next minute.
  if (await alert(env, `${target} is DOWN since ${since} UTC: ${problem}`)) {
    await db.prepare('UPDATE incidents SET alerted = 1 WHERE target = ? AND ended_at IS NULL').bind(target).run()
  }
}

async function alert(env, text) {
  const response = await fetch(env.ALERT_WEBHOOK_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ text })
  }).catch(() => null)
  return Boolean(response?.ok)
}
```

Deploy it:

```sh
npx wrangler d1 create myapp-uptime --jurisdiction eu # paste the id into wrangler.jsonc
npx wrangler d1 execute myapp-uptime --remote --file schema.sql
npx wrangler secret put HEALTH_TOKEN
npx wrangler secret put ALERT_WEBHOOK_URL
npx wrangler deploy
```

Try it on your own machine first. Put the two secrets in `.dev.vars`, point `BASE_URL` at your local app, and choose the time yourself:

```sh
npx wrangler d1 execute myapp-uptime --local --file schema.sql
npx wrangler dev --test-scheduled --port 3997
curl "localhost:3997/cdn-cgi/handler/scheduled?time=1797500000000"
curl "localhost:3997/cdn-cgi/handler/scheduled?time=1797500060000" # one minute later
```

Two lessons:

- **A 200 is not enough.** A page without the form counts as down, whatever the status code says.
- **Watch the watcher.** If the Worker stops running, you get silence, and silence looks like good news. So the app remembers when `/health` was last called, and this job sends an alert when the calls stop:

`app/jobs/uptime_watch_job.rb`:

```ruby
# The Worker watches the app, and this job watches the Worker.
class UptimeWatchJob < ApplicationJob
  SEEN = "uptime-watch:seen-at"
  ALERTED = "uptime-watch:alerted-for"
  SILENCE = 15.minutes

  def self.seen! = Rails.cache.write(SEEN, Time.current)

  def perform
    seen_at = Rails.cache.read(SEEN) or return
    return if seen_at > SILENCE.ago || Rails.cache.read(ALERTED) == seen_at

    OperatorAlertJob.perform_later("The uptime Worker has not called the app since #{seen_at.utc.to_fs(:short)} UTC.")
    Rails.cache.write(ALERTED, seen_at)
  end
end
```

It needs a cache that all your processes share, such as Solid Cache or Redis.

## Step 5. A check on the server, outside Rails

In November I had Solid Errors running and decided to **keep** AppSignal. My reason: if the database is down, an error store inside that database records nothing.

That is a real problem. I later found a 500 on my dashboard that Solid Errors had no record of. The logs did have it. So a bash script on the server reads the logs, and checks disk, memory, load and containers. It works when Rails does not.

First, get one log line per request, with [lograge](https://github.com/roidrage/lograge):

```ruby
# config/environments/production.rb, after `bundle add lograge`
config.lograge.enabled = true
```

Second, keep the logs. By default, Docker deletes them together with the container, and with Kamal that means a few deploys of history. Send them to the system journal:

```yaml
# config/deploy.yml
logging:
  driver: journald
```

```ini
# /etc/systemd/journald.conf.d/50-myapp.conf on the server
[Journal]
Storage=persistent
SystemMaxUse=4G
MaxRetentionSec=30day
```

Restart the journal with `systemctl restart systemd-journald`, then deploy.

**Request logs contain URLs and IP addresses.** If yours are sensitive, remove them in lograge's `custom_options` before you keep them for 30 days.

`bin/host-check`:

```bash
#!/usr/bin/env bash
# Runs from cron every 5 minutes on the server, outside Docker and Rails.
# Silent when healthy. Same alert at most once an hour.
# The checks end in "|| true": when Docker is down, the script must still reach the alert.
set -euo pipefail

. /etc/myapp/host-check.env # SERVICE and ALERT_WEBHOOK_URL
STATE=/var/lib/myapp/host-check.state
problems=()

disk="$(df -P / | awk 'NR == 2 { sub("%", "", $5); print $5 }')"
if [ "$disk" -gt 80 ]; then problems+=("disk is ${disk}% full"); fi

memory="$(awk '/^MemAvailable:/ { print int($2 / 1024) }' /proc/meminfo)"
if [ "$memory" -lt 500 ]; then problems+=("only ${memory} MB of memory available"); fi

# The 5-minute average: the 1-minute one jumps whenever jobs wake up together.
load="$(awk '{ print $2 }' /proc/loadavg)"
if awk -v load="$load" -v cores="$(nproc)" 'BEGIN { exit !(load > cores) }'; then problems+=("load is $load"); fi

for role in web job; do
  if [ -z "$(docker ps -q --filter "label=service=$SERVICE" --filter "label=role=$role")" ]; then
    problems+=("no $role container is running")
  fi
done

unhealthy="$(docker ps --filter health=unhealthy | awk 'NR > 1 { print $NF }' | paste -sd' ' - || true)"
if [ -n "$unhealthy" ]; then problems+=("unhealthy: $unhealthy"); fi

# Not grep -q: it stops reading early, which pipefail turns into "not found".
if journalctl -k --since "10 minutes ago" --no-pager | grep -iE 'out of memory|oom-kill' >/dev/null; then
  problems+=("the kernel killed a process to free memory")
fi

# Catches what the error store cannot record, such as a failure of its own database.
# Names the page, never the URL or the message.
failing="$(
  journalctl _SYSTEMD_UNIT=docker.service --since "10 minutes ago" -o cat --no-pager |
    sed -nE 's/.* controller=([A-Za-z0-9_:]+) action=([a-z0-9_]+) .*status=500 .*/\1#\2/p' | sort -u | paste -sd' ' - || true
)"
if [ -n "$failing" ]; then problems+=("answered 500: $failing"); fi

# History for later: journalctl -t host-usage
logger -t host-usage "disk=${disk}% memory_available=${memory}MB load_5m=$load"

if [ "${#problems[@]}" -eq 0 ]; then
  rm -f "$STATE"
  exit 0
fi

text="$(hostname): $(printf '%s; ' "${problems[@]}")"
logger -t host-check "$text"
mkdir -p "$(dirname "$STATE")"
fingerprint="$(printf '%s' "$text" | tr -d '0-9.' | sha256sum | cut -d' ' -f1)"
now="$(date +%s)"
read -r last_fingerprint last_sent 2>/dev/null <"$STATE" || { last_fingerprint=""; last_sent=0; }
if [ "$fingerprint" = "$last_fingerprint" ] && [ $((now - last_sent)) -lt 3600 ]; then exit 0; fi

# The webhook address is a secret, so it goes through stdin: arguments show up in ps.
# Remembered only once delivered, so a failed alert is sent again in 5 minutes.
jq -n --arg text "$text" '{ text: $text }' >"$STATE.json"
if printf 'url = "%s"\n' "$ALERT_WEBHOOK_URL" |
  curl --fail --silent --show-error --max-time 20 -H 'Content-Type: application/json' --data "@$STATE.json" --config - >/dev/null; then
  echo "$fingerprint $now" >"$STATE"
fi
```

Install it:

```sh
ssh root@app.example.com 'apt-get install -y jq && install -d -m 700 /etc/myapp'
scp bin/host-check bin/log-stats root@app.example.com:/usr/local/bin/
ssh root@app.example.com 'chmod 755 /usr/local/bin/host-check /usr/local/bin/log-stats'
```

```sh
# /etc/myapp/host-check.env, with chmod 600
SERVICE=myapp
ALERT_WEBHOOK_URL=...
```

```text
# /etc/cron.d/host-check
*/5 * * * * root /usr/local/bin/host-check
```

## Step 6. Slow endpoints, from the logs

I expected to miss performance monitoring the most. But the question I ask is nearly always "which pages are slow?", and the logs can answer it:

`bin/log-stats`:

```bash
#!/usr/bin/env bash
# Requests, 5xx, median and p95 in ms per endpoint. Run on the server: log-stats "7 days ago"
set -euo pipefail
export LC_ALL=C

journalctl _SYSTEMD_UNIT=docker.service --since "${1:-7 days ago}" -o cat --no-pager |
  awk '/ controller=/ && / duration=/ {
    c = a = s = d = ""
    for (i = 1; i <= NF; i++) {
      if (c == "" && $i ~ /^controller=/) c = substr($i, 12)
      else if (a == "" && $i ~ /^action=/) a = substr($i, 8)
      else if (s == "" && $i ~ /^status=/) s = substr($i, 8)
      else if (d == "" && $i ~ /^duration=/) d = substr($i, 10)
    }
    print c "#" a, d, s
  }' |
  sort -k1,1 -k2,2n |
  awk '
    function rank(share,  r) { r = int(n * share); return t[r < n * share ? r + 1 : r] }
    function flush() { if (n) print endpoint, n, errors, rank(0.5), rank(0.95) }
    $1 != endpoint { flush(); endpoint = $1; n = errors = 0 }
    { t[++n] = $2; if ($3 >= 500) errors++ }
    END { flush() }' |
  sort -k5,5nr | awk 'BEGIN { print "endpoint requests 5xx median p95" } NR <= 30' | column -t
```

Example output:

```text
endpoint                   requests  5xx  median  p95
ReportsController#index    1204      0    84      310
DashboardController#show   2310      1    46      120
```

For custom metrics, write one log line per event (`Rails.logger.info("webhook_sent status=200")`) and count the lines with `grep`.

But the logs have no graphs, and they do not tell you *why* a page is slow.

### Rails Pulse: graphs, and why a page is slow

[Rails Pulse](https://github.com/railspulse/rails_pulse) answers that question. It times every request, stores the result in your own database, and has a dashboard. For each request you see the timeline of queries, views and cache calls.

```sh
bundle add rails_pulse
bin/rails generate rails_pulse:install
bin/rails db:migrate
```

Replace the generated `config/initializers/rails_pulse.rb`:

```ruby
RailsPulse.configure do |config|
  config.enabled = !Rails.env.test?
  config.track_exceptions = false # Solid Errors has them
  config.capture_actual_sql = false # real SQL contains user data
  config.ignored_routes = ["/up", "/health", %r{\A/reports/}] # your confidential pages
end
```

```ruby
# config/routes.rb
mount RailsPulse::Engine, at: "/admin/pulse"
```

Add its two jobs to the GoodJob schedule from step 3:

```ruby
rails_pulse_summaries: { cron: "5 * * * *", class: "RailsPulse::SummaryJob" },
rails_pulse_cleanup: { cron: "15 1 * * *", class: "RailsPulse::CleanupJob" }
```

What to know:

- **Protect the dashboard.** In production it asks for `RAILS_PULSE_USERNAME` and `RAILS_PULSE_PASSWORD`. You can use your own admin check with `config.authorize`.
- **Exclude confidential pages.** I record nothing on the pages used by whistleblowers. For those I still have only the logs.
- **Check what it stores.** It saves the route pattern and SQL without values, but a URL that matches no route is saved as a path. In my app I replace those, and the labels of cache and HTTP calls, which can contain keys and URLs.
- **Request details are deleted after 30 days.** Daily summaries stay.
- **It writes a lot of rows.** Version 0.5.0 keeps the timeline of every request, up to a row limit. I run the 0.5.1 prerelease, because my app needs Ransack 6. It has a `store_full_details` setting, so I keep only slow and failed requests and 5% of the rest.

In development, I still use rack-mini-profiler.

## Step 7. JavaScript errors

This was a gap I found on the way. AppSignal has a JavaScript client, but I had never installed it. Errors in the browser left no trace anywhere. Now they land in Solid Errors with everything else.

`app/javascript/error_reporter.js`:

```js
// A classic script outside the import map: a module could not report that modules failed to start.
(() => {
  const MAX_PER_PAGE = 5
  // Lost connections and cancelled visits, as Chrome, Safari and Firefox word them.
  const ROUTINE = /^(AbortError|TypeError: (Failed to fetch|Load failed|NetworkError|network error))/i
  const reported = new Set()

  const isOurs = line => line.includes(`${location.origin}/assets/`) && /:\d+:\d+\)?$/.test(line.trim())

  const send = (name, frames) => {
    const page = document.querySelector('meta[name="page"]')?.content
    const body = JSON.stringify({ name, frames, page })
    if (reported.size >= MAX_PER_PAGE || reported.has(body)) return

    reported.add(body)
    fetch('/browser-errors', { method: 'POST', body, credentials: 'omit', keepalive: true }).catch(() => {})
  }

  // The message stays in the browser: it can quote what is on the page.
  const report = (error, place = '') => {
    const name = error?.name || 'Error'
    if (ROUTINE.test(`${name}: ${error?.message}`)) return

    const frames = String(error?.stack || '').split('\n').filter(isOurs).slice(0, 20)
    if (!frames.length && isOurs(place)) frames.push(place)
    if (frames.length) send(name, frames)
  }

  // Not addEventListener: Stimulus catches controller errors and calls only window.onerror.
  window.onerror = (_message, source, line, column, error) => report(error, `${source}:${line}:${column}`)
  window.addEventListener('unhandledrejection', event => report(event.reason))
  // The load event waits for modules, so by now Stimulus is there or never will be.
  window.addEventListener('load', () => {
    if (!window.Stimulus && HTMLScriptElement.supports?.('importmap')) send('NotStarted', [])
  })
})()
```

In the layout, **before** the import map:

```erb
<meta name="page" content="<%= controller_path %>#<%= action_name %>">
<%= javascript_include_tag "error_reporter", defer: true, nonce: true %>
<%= javascript_importmap_tags %>
```

`app/models/browser_error.rb`:

```ruby
# A JavaScript error, reduced to places in our own code. Anyone can post one,
# so nothing is stored that does not match a file or a page we serve.
class BrowserError < StandardError
  FRAME = %r{https?://[^/\s]+/assets/(?<file>[\w./@-]{1,200}\.js):(?<line>\d{1,7}):\d{1,7}\)?\s*\z}

  attr_reader :page

  def self.from(report)
    return unless report.is_a?(Hash)

    page = page_from(report["page"])
    return new("The page's JavaScript did not start", page:) if report["name"] == "NotStarted"

    frames = Array(report["frames"]).first(20).filter_map { frame(it.to_s) }
    return if frames.empty?

    name = report["name"].to_s[/\A[A-Z][A-Za-z]{1,30}Error\z/] || "Error"
    new("#{name} in #{frames.first.delete_prefix("#{Rails.root}/")}", frames, page:)
  end

  def self.frame(text)
    match = FRAME.match(text) or return
    path, digest = Propshaft::Asset.extract_path_and_digest(match[:file])
    asset = Rails.application.assets.load_path.find(path)
    # A tab opened before the last deploy runs an older file with other line numbers.
    "#{asset.path}:#{match[:line]}" if asset&.fresh?(digest)
  end
  private_class_method :frame

  def self.page_from(value)
    controller, action = value.to_s.split("#", 2)
    value if Rails.application.routes.routes.any? { it.defaults[:controller] == controller && it.defaults[:action] == action }
  end
  private_class_method :page_from

  def initialize(message, frames = [], page: nil)
    super(message)
    @page = page
    set_backtrace(frames)
  end
end
```

`app/controllers/browser_errors_controller.rb`:

```ruby
class BrowserErrorsController < ActionController::API
  include ActionController::RateLimiting

  rate_limit to: 10, within: 1.hour, name: "visitor"
  rate_limit to: 60, within: 1.hour, by: -> { "everyone" }, name: "total"

  def create
    return head :content_too_large if request.content_length.to_i > 16.kilobytes

    if (error = BrowserError.from(report))
      Rails.error.report(error, handled: false, severity: :error, source: "browser", context: { page: error.page }.compact)
    end
    head :no_content
  end

  private

  def report
    JSON.parse(request.raw_post)
  rescue JSON::ParserError
    nil
  end
end
```

```ruby
# config/routes.rb
resources :browser_errors, only: :create, path: "browser-errors"
```

What I learned:

- **Stimulus catches controller errors** and passes them to `window.onerror`. An `error` event listener never sees them.
- **Use a classic script outside the import map.** One broken import stops all modules on the page, including an error reporter that is a module. The script looks for `window.Stimulus`, which the default Rails setup defines.
- **The endpoint is public, so anyone can post to it.** It limits the rate and the size, and stores only file names that you really serve.
- **No message, URL or cookie is sent.** If your pages are not confidential, sending the message too makes debugging easier.

There is a young gem for this, [solid_errors-frontend](https://github.com/armandmgt/solid_errors-frontend). I opened a few pull requests there, and I would rather use it than my own code one day.

## Step 8. Prove that every alert works

An alert that you have never seen is only a theory. Test each one, in staging or at a quiet hour:

| Do this | You should get |
|---|---|
| Raise an error in a page, twice | One alert, one error with two occurrences |
| Raise an error in a confidential page | An error without its message |
| Stop the job container | `no job container is running`, and `health is DOWN since …: job worker` |
| Change `PAGE_TEXT` to text that is not on the page | `page is DOWN since …: HTTP 200 without the expected content` |
| Change it back | `page is back since …` |
| Remove the Worker's cron trigger for 20 minutes | `The uptime Worker has not called the app since…` |
| Throw an error in a Stimulus controller | `BrowserError`, with your file and line |

The tests I used for the Rails part:

`test/integration/monitoring_test.rb`:

```ruby
require "test_helper"

class MonitoringTest < ActionDispatch::IntegrationTest
  include ActiveJob::TestHelper

  setup { ENV["HEALTH_TOKEN"] = "secret-token" }

  test "an error is stored once and alerts once, without its message" do
    assert_enqueued_jobs 1, only: OperatorAlertJob do
      2.times { report ArgumentError.new("quotes user data") }
    end

    assert_equal 2, SolidErrors::Error.sole.occurrences.count
    assert_no_match "quotes user data", enqueued_jobs.last["arguments"].first
  end

  test "a confidential error is stored without its message" do
    report ArgumentError.new("my name is Bob"), confidential: true

    assert_match(/\AMessage withheld, raised at /, SolidErrors::Error.sole.message)
    assert_no_match "Bob", SolidErrors::Occurrence.sole.context.to_json
  end

  test "a browser error is stored at the place in our code" do
    asset = Rails.application.assets.load_path.find("error_reporter.js")
    post browser_errors_path, params: { name: "TypeError", page: "rails/health#show",
      frames: ["at run (http://www.example.com/assets/#{asset.digested_path}:3:9)"] }.to_json

    assert_response :no_content
    assert_equal "TypeError in app/javascript/error_reporter.js:3", SolidErrors::Error.sole.message
  end

  test "a made-up browser error is not stored" do
    post browser_errors_path, params: { name: "TypeError", frames: ["at https://evil.example/assets/x.js:1:1"] }.to_json

    assert_response :no_content
    assert_empty SolidErrors::Error.all
  end

  test "a job that missed its last due run is overdue" do
    schedule = { nightly: { cron: "0 3 * * *" } }
    GoodJob::Job.create!(cron_key: "nightly", cron_at: 3.days.ago, finished_at: 3.days.ago, active_job_id: SecureRandom.uuid)
    assert_equal ["nightly"], OverdueCronJobs.keys(schedule:)

    GoodJob::Job.create!(cron_key: "nightly", cron_at: 1.hour.from_now, finished_at: Time.current, active_job_id: SecureRandom.uuid)
    assert_empty OverdueCronJobs.keys(schedule:)
  end

  test "the health page needs the token and names failing checks" do
    get health_path
    assert_response :unauthorized

    get health_path, headers: { Authorization: "Bearer secret-token" }
    assert_response :service_unavailable
    assert_equal ["job worker"], response.parsed_body["failing"]
  end

  test "errors older than 30 days are deleted, resolved or not" do
    travel_to(31.days.ago) { report ArgumentError.new("old") }
    ErrorStoreCleanupJob.perform_now

    assert_empty SolidErrors::Error.all
  end

  test "a silent uptime Worker alerts once" do
    original, Rails.cache = Rails.cache, ActiveSupport::Cache::MemoryStore.new
    UptimeWatchJob.seen!
    travel 20.minutes
    assert_enqueued_jobs(1, only: OperatorAlertJob) { 2.times { UptimeWatchJob.perform_now } }
  ensure
    Rails.cache = original
  end

  private

  def report(error, **context)
    raise error
  rescue ArgumentError => raised
    Rails.error.report(raised, handled: false, context:)
  end
end
```

They need `config.active_job.queue_adapter = :test` in `config/environments/test.rb`.

## Step 9. Remove AppSignal

Let both run side by side until you trust the new one. Then search the whole project for `appsignal`. I found it in:

- the gem, `config/appsignal.rb` or `config/appsignal.yml`, and the Puma plugin
- custom metrics and check-ins: `Appsignal.increment_counter`, `Appsignal::CheckIn`
- the deploy marker, in a Kamal hook
- the key, in `config/deploy.yml`, `.kamal/secrets`, CI secrets and `.env`

The gem touched 33 files. The data processing agreement, the privacy notice and the other public pages touched 133, in 14 languages.

- **Search for more than the name.** Some documents said "a supplier in the Netherlands" or "telemetry".
- **Delete the app in the vendor's dashboard too.** Until you do, they still store your old data.
- **Think about rollback.** My app refused to boot without the AppSignal key. After the removal, so did every old release I might roll back to. Keep the key until those releases are gone from the server.

## What I lost

- Errors, logs and request details older than 30 days.
- Uptime checks from several regions.
- A team whose full-time job is to make monitoring work. Now, when my monitoring breaks, I fix it.

## Should you do this?

**Probably not.** AppSignal starts at €22 per month for 250,000 requests (December 2026), with errors, performance, uptime, host metrics and check-ins in one place. My version took several weeks of on-and-off work, and it is worse at most of those things. An AI can copy this post in much less time, but you still own the result. If you count your time, €22 is very cheap.

I was on the free plan, and it locked my account a few times. That was my own doing. The free plan has 30,000 requests a month, and [background jobs count as requests](https://docs.appsignal.com/support/billing/usage.html). My frequent cron jobs used more than half of it, and my own uptime check could have used all of it. For a normal side project, 30,000 is fine.

I did it because the calculation is different for a whistleblowing product. One supplier less means one agreement less, one risk less to explain, and one place less where data could end up. That is worth more to my customers than a nice graph.

It was also a fun experiment, and I'm happy I did it. I have more control over my data, I finally record JavaScript errors, and I understand my own server much better than I did before.

I kept my AppSignal account. For my next app with ordinary data, I will probably just install the gem.
