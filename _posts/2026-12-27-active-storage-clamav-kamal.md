---
layout: post
title: "Virus scanning for Active Storage: ClamAV, Kamal and a background job"
author: Yaroslav Shmarov
tags: ruby-on-rails active-storage clamav kamal docker security
---

If your users open files that other people uploaded, your app can deliver malware. Support tickets, job applications and shared documents all work this way.

In [EthicsPortal](https://ethicsportal.eu), the person who sends a file can be anonymous, and the person who opens it is a compliance officer on a work laptop. So every file attached to a report goes through [ClamAV](https://www.clamav.net/) before anyone can download it. ClamAV is a free antivirus that runs on your own server, so no file is sent to another company.

Installing ClamAV is the easy part. The harder question is what your app does with a file before the scan, during it, and when the scanner is down. I put the answers in a gem, [active_storage_clamav](https://github.com/yshmarov/active_storage_clamav). This post is the full recipe around it: Docker, Kamal, the job queue, tests, and a final check with a real test virus.

If you prefer video, Drifting Ruby has a new Pro episode on the same topic, [Clamby with Kamal](https://www.driftingruby.com/episodes/clamby-with-kamal).

**In short:**

- A file cannot be downloaded until its scan is clean.
- Scans run in a background job, one at a time, in their own container.
- An infected file is deleted. A scanner outage deletes nothing.
- ClamAV needs memory: plan **2 GB** for the job container.
- It adds about 470 MB to your Docker image.

## Give this post to your AI

Every file you need is in this post. The raw Markdown is at [the same address with `.md` at the end](https://blog.superails.com/active-storage-clamav-kamal.md), which is easier for an AI to read than the web page. A prompt to start with:

```text
Add virus scanning to this app as in this post:
https://blog.superails.com/active-storage-clamav-kamal.md

1. First look at this app: Rails version, job backend, database,
   Active Storage service, Dockerfile, how it is deployed, and how much
   memory the server has. Tell me which steps apply and what you
   would change.
2. List every has_one_attached and has_many_attached, and who can open
   those files. Ask me which ones to scan.
3. Find every place that reads or serves a file without Active Storage's
   own routes: custom controllers, exports, emails, blob.url, blob.open.
4. Check if production already has uploads. If it does, follow
   "If your app already has uploads".
5. List every job queue in use, including the ones from gems. After
   step 2, each of them must still have a worker.
6. Do one step at a time, with tests.
7. Ask me before you deploy or run anything on the production server.
8. Finish with the table in step 7, and show me the result of each row.
```

**What I tested:** all of it in a new app with Rails 8.1, Ruby 4.0, Solid Queue 1.7, SQLite and ClamAV 1.4.7, with a web container and a job container in Docker, and a real test virus. The full app ran on arm64. On amd64, I tested the ClamAV part of the image. Kamal 2.13 accepts the config, but I did not deploy this test app to a server. My production app runs the same gem with GoodJob and Kamal.

## How it works

```text
upload ──▶ web: saves the file, status "pending" ──▶ download: 403
              │
              ▼ virus_scan queue
           job: clamscan
              ├─ clean       ──▶ download allowed
              ├─ infected    ──▶ file deleted
              ├─ scan error  ──▶ 3 attempts, then "failed": file kept, 403
              └─ ClamAV down ──▶ still "pending", tried again later

every hour:    find uploads whose scan never ran
every 4 hours: download new virus signatures
```

The status is stored in the metadata that Active Storage already keeps for each file. There is no migration.

## Step 1. The gem

```sh
bundle add active_storage_clamav
```

Choose what to scan. The line must come after the attachment:

`app/models/submission.rb`:

```ruby
class Submission < ApplicationRecord
  has_many_attached :documents
  scans_for_viruses :documents
end
```

`config/initializers/active_storage_clamav.rb`:

```ruby
ActiveStorageClamav.configure do |config|
  config.database_dir = ENV.fetch("CLAMAV_DATABASE_DIR", "/var/lib/clamav")

  # Create thumbnails only for files that passed the scan.
  # Use the same size as in your views, or delete this block.
  config.after_clean = lambda do |blob|
    ActiveStorage::TransformJob.perform_later(blob, resize_to_limit: [400, 400]) if blob.variable?
  end
end

# Step 6 reads this to check that the signatures are fresh.
Rails.application.config.to_prepare do
  ActiveStorageClamav::UpdateSignaturesJob.after_perform do
    Rails.cache.write("clamav_signatures_updated_at", Time.current)
  end
end

# The file is already deleted here. This reports it to your error tracker,
# without the file name, which can contain personal data.
ActiveSupport::Notifications.subscribe("infected.active_storage_clamav") do |event|
  Rails.error.report(RuntimeError.new("Infected upload deleted"), handled: true, context: { blob_id: event.payload[:blob].id })
end
```

A pending file returns 403, so do not show a link or an image for it. In your view:

```erb
<% status = ActiveStorageClamav.scan_status(file.blob) %>
<% if status == "pending" %>
  <%= file.filename %>: checking for viruses
<% elsif status == "failed" %>
  <%= file.filename %>: could not be checked
<% else %>
  <%= link_to file.filename, rails_blob_path(file, disposition: "attachment") %>
<% end %>
```

## Step 2. The job queue

ClamAV loads its full signature database for every scan. In my test, one scan of a tiny file took 5 to 8 seconds, and the job container reached 1.3 GB of memory. Two scans at the same time need much more. So scans get their own queue with **one thread**, and slow scans do not block your emails.

### Solid Queue

`config/queue.yml`:

```yaml
default: &default
  dispatchers:
    - polling_interval: 1
      batch_size: 500
  workers:
    - queues: virus_scan
      threads: 1
      processes: 1
      polling_interval: 1
    - queues: [ default, solid_queue_recurring ]
      threads: 3
      processes: 1
      polling_interval: 1

development:
  <<: *default

test:
  <<: *default

production:
  <<: *default
```

**Do not keep `queues: "*"`.** That worker would also take virus scans, three at a time. List your queues by name instead.

**A queue that is not in the list never runs, and you get no error.** Searching your code for `queue_as` is not enough, because gems have queues too. `solid_queue_recurring` is one: Solid Queue uses it for scheduled commands, like the cleanup of old jobs that Rails sets up for you. Before you change the file, ask production which queues it used recently:

```ruby
SolidQueue::Job.distinct.pluck(:queue_name)
```

`config/recurring.yml`, under `production:`, next to what is already there:

```yaml
  sweep_upload_scans:
    class: ActiveStorageClamav::SweepJob
    schedule: every hour at minute 15
  update_virus_signatures:
    class: ActiveStorageClamav::UpdateSignaturesJob
    schedule: every 4 hours
```

### GoodJob

The same limits, as an environment variable for the worker: one thread for scans, five for everything else.

```yaml
GOOD_JOB_QUEUES: "virus_scan:1;-virus_scan:5"
```

```ruby
config.good_job.enable_cron = true
config.good_job.cron = (config.good_job.cron || {}).merge(
  sweep_upload_scans: { cron: "15 * * * *", class: "ActiveStorageClamav::SweepJob" },
  update_virus_signatures: { cron: "0 */4 * * *", class: "ActiveStorageClamav::UpdateSignaturesJob" }
)
```

For Sidekiq and others the idea is the same: a `virus_scan` queue with a concurrency of 1, and two scheduled jobs.

## Step 3. Docker

ClamAV goes into your app image. The job calls the `clamscan` command directly, so there is no extra service to run, connect to and monitor.

In the `Dockerfile` that Rails generates, find the final stage and add the two marked parts:

```dockerfile
# Final stage for app image
FROM base

# 1. Add this: ClamAV, with a fixed version and checksum
ARG CLAMAV_VERSION=1.4.7
RUN case "$(dpkg --print-architecture)" in \
      amd64) arch=x86_64;  sha=3bbb8ac72e9f9238d51ec6d52d8c34ab78967061ce6d15908fcbe4c4fb2bea3a ;; \
      arm64) arch=aarch64; sha=5b2cc6dc1b33847736fa86bb1293afc462241cdecbb6a9f64b434dd90b1ac214 ;; \
      *) echo "No ClamAV package for this architecture" && exit 1 ;; \
    esac && \
    curl -fsSL "https://github.com/Cisco-Talos/clamav/releases/download/clamav-${CLAMAV_VERSION}/clamav-${CLAMAV_VERSION}.linux.${arch}.deb" -o /tmp/clamav.deb && \
    echo "${sha}  /tmp/clamav.deb" | sha256sum -c - && \
    dpkg -i /tmp/clamav.deb && \
    rm /tmp/clamav.deb && \
    printf 'DatabaseDirectory /var/lib/clamav\nDatabaseMirror database.clamav.net\n' > /usr/local/etc/freshclam.conf && \
    clamscan --version | grep -F "ClamAV ${CLAMAV_VERSION}"

# Run and own only the runtime files as a non-root user for security
RUN groupadd --system --gid 1000 rails && \
    useradd rails --uid 1000 --gid 1000 --create-home --shell /bin/bash

# 2. Add this, before USER: the signature folder, owned by the app user
RUN install -d -o rails -g rails /var/lib/clamav

USER 1000:1000
```

- **1.4 is the long-term support version.** For a newer one, change the version and both checksums. GitHub shows them on the [release page](https://github.com/Cisco-Talos/clamav/releases).
- **The folder must exist in the image with the right owner.** Docker copies that owner to a new, empty volume. Without it, the volume belongs to root and the app user cannot save the signatures.

The signatures are not in the image. They change every day, so the worker downloads them when it starts:

`bin/docker-entrypoint`:

```bash
#!/bin/bash -e

update_virus_signatures() {
  freshclam --quiet || echo "freshclam failed, UpdateSignaturesJob will try again"
}

# If running the rails server then create or migrate existing database
if [ "${@: -2:1}" == "./bin/rails" ] && [ "${@: -1:1}" == "server" ]; then
  ./bin/rails db:prepare
elif [[ "$*" == *"bin/jobs"* || "$*" == *"good_job"* ]]; then
  # In the background, so the worker starts while the signatures download.
  update_virus_signatures &
fi

exec "${@}"
```

A failed download must not stop the worker. Your other jobs still need it.

On the very first deploy, a file can arrive before the signatures do. It stays pending, and the job tries again after about 5 minutes. Later deploys do not have this wait, because the signatures are on a volume (step 4).

## Step 4. Kamal

`config/deploy.yml`:

```yaml
servers:
  web:
    hosts:
      - 192.168.0.1
  job:
    hosts:
      - 192.168.0.1
    cmd: bin/jobs # GoodJob: bundle exec good_job start
    options:
      memory: 2g
      volume: clamav_signatures:/var/lib/clamav
```

- **Use a separate `job` role.** Rails can also run Solid Queue inside the web server. If your `deploy.yml` has `SOLID_QUEUE_IN_PUMA: true`, remove it. Otherwise scans use the memory of your web container, and a big scan can stop your website.
- **The memory limit protects the rest of the server.** If a scan uses too much, only the job container is affected. The server needs that much free memory too.
- **The volume keeps the signatures between deploys.** Without it, every deploy downloads them again, and files wait until that is done.
- **The worker must be able to read the uploads.** With S3 or R2 it can. With files on the local disk, or a SQLite database, both roles must be on the same server and share one volume. A volume at the top level of `deploy.yml` applies to both: `volumes: ["myapp_storage:/rails/storage"]`.

## Step 5. Files that skip the check

The gem protects Active Storage's own download and thumbnail routes. It cannot see your code. Check each of these:

**Your own downloads and exports.** A controller with `send_data`, a ZIP export, an email attachment and `blob.url` all skip the check. Ask first:

```ruby
next unless ActiveStorageClamav.servable?(file.blob)
```

**Image analysis.** After every upload, Rails runs `ActiveStorage::AnalyzeJob`. For an image, it opens the file with libvips to read the width and height. It does not wait for the scan. If you do not use those values, turn it off in `config/application.rb`:

```ruby
config.active_storage.analyzers = []
```

**Early thumbnails.** A variant with `preprocessed: true` is created right after the upload, also before the scan. Remove that option and use `after_clean` from step 1.

**A public bucket.** If a file has a public address, nobody asks Rails. Keep the bucket private.

## Step 6. Know when the scanner is old

If the signature updates stop, nothing looks broken. Files still pass, but against an old list.

The web container cannot look at the signature files, because they are in the volume of the job container. So the update job writes a time to the cache (step 1), and the web app checks that time. This needs a cache that both containers share, like Solid Cache or Redis. With a memory or file cache, the check returns 503 forever.

`app/controllers/antivirus_health_controller.rb`:

```ruby
class AntivirusHealthController < ActionController::Base
  def show
    updated_at = Rails.cache.read("clamav_signatures_updated_at")
    head updated_at&.after?(25.hours.ago) ? :ok : :service_unavailable
  end
end
```

`config/routes.rb`:

```ruby
get "up/antivirus" => "antivirus_health#show"
```

Add this address to your uptime monitor. **Do not use it as the Kamal health check**, because old signatures would then block your deploys. It returns 503 until the first scheduled update has run.

## Step 7. Prove that it works

### Tests

Your test machine does not need ClamAV. The gem has a fake scanner. The jobs need `config.active_job.queue_adapter = :test` in `config/environments/test.rb`.

`test/integration/virus_scan_test.rb`:

```ruby
require "test_helper"

class VirusScanTest < ActionDispatch::IntegrationTest
  teardown { ActiveStorageClamav.scanner = nil }

  test "a file is blocked until its scan is clean" do
    blob = upload
    get rails_storage_proxy_path(blob)
    assert_response :forbidden

    scan blob, :clean
    get rails_storage_proxy_path(blob)
    assert_response :success
  end

  test "an infected file is deleted" do
    blob = upload
    scan blob, :infected
    assert_not ActiveStorage::Attachment.exists?(blob_id: blob.id)
  end

  test "a scanner outage keeps the file, blocked" do
    blob = upload
    scan blob, :unavailable
    assert_equal "pending", ActiveStorageClamav.scan_status(blob.reload)
  end

  private

  def upload
    submission = Submission.create!
    submission.documents.attach(io: StringIO.new("hello"), filename: "test.txt")
    submission.documents.last.blob
  end

  def scan(blob, result)
    ActiveStorageClamav.scanner = ActiveStorageClamav::FakeScanner.new(status: result)
    ActiveStorageClamav::ScanJob.perform_now(blob)
  end
end
```

### After the deploy

First, check that ClamAV and its signatures are in the job container:

```sh
kamal app exec --roles job --reuse "clamscan --version --database=/var/lib/clamav"
```

The answer looks like `ClamAV 1.4.7/28223/Sun Dec 27 07:25:28 2026`. If the number and the date are missing, there are no signatures yet.

Then upload a test virus. [EICAR](https://www.eicar.org/download-anti-malware-testfile/) is a harmless text file that every antivirus reports as infected. It is encoded here, so that your antivirus does not block this page:

```sh
echo 'WDVPIVAlQEFQWzRcUFpYNTQoUF4pN0NDKTd9JEVJQ0FSLVNUQU5EQVJELUFOVElWSVJVUy1URVNULUZJTEUhJEgrSCo=' | base64 -d > eicar.txt
```

| Do this | Expect |
|---|---|
| Upload a normal file and open its link immediately | 403 |
| Open the same link a minute later | The file |
| Upload `eicar.txt` in your app's own form | It disappears after the scan, and your error tracker gets "Infected upload deleted" |
| Upload an image | No thumbnail until the scan is clean |
| Open `/up/antivirus` after the first scheduled update | 200 |
| Run `SolidQueue::ReadyExecution.group(:queue_name).count` an hour later | No queue that is missing from `queue.yml` |

If your form accepts only some file types, allow `.txt` on staging for this test.

## If your app already has uploads

Read this before you deploy. To the gem, a file without a scan status is a pending file. So on the day you install it, **every old file in the attachments you chose returns 403** until it is scanned. The hourly sweep puts all of them in the queue. With one scan every 5 or 6 seconds, 10,000 files take more than half a day.

Do it in two deploys:

1. Add `config.guard_downloads = false` to the initializer and deploy. Files are scanned, but nothing is blocked yet. If your view hides pending files, leave that change for the second deploy.
2. Wait for the sweep, then count what is left:

   ```ruby
   ActiveStorage::Attachment.where(record_type: "Submission", name: "documents")
     .includes(:blob).to_a.count { |file| ActiveStorageClamav.scan_status(file.blob) == "pending" }
   ```

3. At zero, remove the line and deploy again.

An old file that is infected is deleted, like a new one. If you must keep evidence, make a backup first.

## What can go wrong

The gem handles all of these. If you write your own version, or your AI does, test them:

- **The scan job is lost.** The process can stop after the file is saved and before the job is queued. The file then has no status. If "no status" means "safe", it is never scanned and everyone can download it. It must mean "pending".
- **ClamAV is down.** That says nothing about the file. If you mark it as failed, a short outage blocks good files forever.
- **ClamAV skips content and says "clean".** It skips content that is too large or too deeply nested, and by default the result is still clean. The gem turns on `--alert-exceeds-max` and treats that alert as an error.
- **ClamAV's own time limit does the same.** What it did not scan in time counts as clean. The gem uses its own limit of 120 seconds and stops the process.
- **Two scans of one file.** The second one fails and replaces the "clean" result of the first. A result, once saved, must stay.
- **The file is deleted before its scan.** That is not an error. There is nothing left to scan.

## Should you do this?

**Yes, if people open files from strangers.** The price is 2 GB of memory and a bigger image.

**Probably not, if people only open their own files.** A private photo backup does not need it.

And be honest about what it does. ClamAV finds known malware. It does not find a new virus that nobody has reported yet, and it does not make a file safe. It is one layer. Who may download a file is another one, and I have a gem for that too: [active_storage_authorization](https://github.com/yshmarov/active_storage_authorization).

If something in this recipe does not work in your app, [open an issue](https://github.com/yshmarov/active_storage_clamav/issues).
