---
layout: post
title: "Proving a 99.5% SLA with a Cloudflare Worker (and how it compares to UptimeFlare and Upptime)"
author: Yaroslav Shmarov
tags: monitoring uptime cloudflare-workers d1 sla self-hosting
---

[EthicsPortal](https://ethicsportal.eu) promises its customers [99.5% monthly uptime](https://ethicsportal.eu/sla/). A promise like that needs evidence. If a customer asks "what was it in December?", I want to answer with a number, and be able to explain how I got it.

There are two popular open-source monitors that cost nothing to run: [UptimeFlare](https://github.com/lyc8503/UptimeFlare) and [Upptime](https://github.com/upptime/upptime). I read the code of both, and still wrote my own. This post explains why, and why you probably should not.

**In short:**

- For "tell me when my site is down", use **UptimeFlare**. It does more than my monitor and it is quick to set up.
- For a public status page that lives in a GitHub repository, use **Upptime**, but check how often GitHub really runs it.
- Both calculate uptime from **recorded outages**. Time when the monitor itself did not run counts as uptime.
- For an SLA, I wanted the opposite: **one row for every check that ran**, and uptime calculated from those rows only.

In my [post about replacing AppSignal](/replacing-appsignal-with-self-hosted-rails-monitoring) there is a small version of this monitor that you can copy. This post is about the part that came after it: the numbers.

## What the SLA says

An uptime percentage means nothing without its rules. Mine are:

1. 99.5% per calendar month. In a 30-day month that allows 3 hours and 36 minutes of downtime.
2. Two pages are measured, once a minute: the form where people report a problem, and the sign-in page.
3. Maintenance is left out, but only if I announced it at least 48 hours before.
4. Minutes in which the check did not run are left out, and the report says how many minutes were measured.
5. The results are kept for 13 months.

Each rule became a small piece of the design.

## No data is not uptime

This is the main idea of the post.

Imagine that your monitor stops for 12 hours in December. Your site may have been up. It may have been down. You do not know.

- A monitor that stores only outages has no outage on record, so it reports **100%**.
- A monitor that stores every check has 720 missing rows. It reports 100% **of 98.4% of the month**.

Only the second answer is honest, because the reader can see the gap.

So every check is a row, good or bad:

```sql
CREATE TABLE availability (
  minute TEXT NOT NULL,               -- 2026-12-24T10:15, UTC
  surface TEXT NOT NULL,              -- which page
  ok INTEGER NOT NULL,
  status INTEGER,                     -- NULL when there was no response
  duration_ms INTEGER NOT NULL,
  excluded INTEGER NOT NULL DEFAULT 0, -- announced maintenance
  PRIMARY KEY (minute, surface)
) WITHOUT ROWID;
```

The primary key also handles a cron trigger that fires twice: the second insert does nothing.

The report needs one query per month:

```sql
SELECT surface,
       count(*) AS checks,
       sum(excluded) AS maintenance,
       round(100.0 * count(*) / 44640, 3) AS coverage, -- 31 days of minutes
       round(100.0 * sum(CASE WHEN excluded = 0 THEN ok END) / sum(excluded = 0), 3) AS uptime
FROM availability
WHERE minute >= '2026-12-01T00:00' AND minute < '2027-01-01T00:00'
GROUP BY surface;
```

Two numbers come out, and I always show them together. **Uptime** is the share of measured minutes in which the page worked. **Coverage** is the share of the month that was measured.

My real numbers so far, on 24 December:

| 1 to 24 December 2026 | Checks | Coverage | Uptime |
|---|---|---|---|
| Report form | 22,681 | 66.892% | 99.987% |
| Sign-in page | 22,681 | 66.892% | 99.987% |

Coverage is only 67% because I started measuring on 8 December. That is exactly why I show it: "99.987% uptime in December" would hide that the first week was never measured.

To be fair to the other tools: in the first 16 days, Cloudflare did not miss a single minute. The gap I designed for has not happened yet. I still want to see it when it does.

### Is it a lot of data?

No. Two pages, once a minute, is 2,880 rows a day. With the daily totals and the response times it is about 9,000 writes a day, and the free plan of D1 [allows 100,000](https://developers.cloudflare.com/d1/platform/pricing/).

The status page does not read all those rows. A trigger adds each new minute to a table with one row per day:

```sql
CREATE TRIGGER availability_counts_daily AFTER INSERT ON availability WHEN NEW.excluded = 0
BEGIN
  INSERT INTO daily (day, surface, measured, up)
  VALUES (substr(NEW.minute, 1, 10), NEW.surface, 1, NEW.ok)
  ON CONFLICT (day, surface) DO UPDATE SET measured = measured + 1, up = up + excluded.up;
END;
```

Why a trigger, and not a second query in the Worker? Because the second query can fail after the first one worked. Then the status page and the SLA report slowly show different numbers.

## A 200 is not enough

A page can answer `200 OK` and be useless: an empty layout, an error message, a login page after a redirect. My check looks for the form itself:

```js
const html = await response.text()
return html.includes(`action="${path}/reports"`)
```

UptimeFlare (`responseKeyword`) and Upptime (`__dangerous__body_down_if_text_missing`) can do this too. Whatever you use, turn it on.

## Failed minutes and outages are different things

A failed check is tried again at once. If the second try fails too, the minute counts as down in the SLA number. I get an alert only after **two failed minutes in a row**.

In the first 16 days there were three single minutes in which both pages failed: two timeouts and one 502. None became an outage, and none sent an alert. All three are in the uptime number.

I like this split. The alert has to be useful for me. The number has to be honest for the customer.

## Maintenance has to be announced before, not after

It is tempting to add a maintenance window after a bad evening. So the database decides, not me:

```sql
CREATE TABLE maintenance (
  id INTEGER PRIMARY KEY,
  announced_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M', 'now')),
  starts_at TEXT NOT NULL,
  ends_at TEXT NOT NULL CHECK (ends_at > starts_at),
  summary TEXT NOT NULL
);
```

```sql
SELECT 1 FROM maintenance
WHERE starts_at <= ?1 AND ends_at > ?1
  AND announced_at <= strftime('%Y-%m-%dT%H:%M', starts_at, '-48 hours');
```

- The database sets `announced_at`. My command-line script cannot set it, and it cannot change a window. To move one, I cancel it and announce it again, with a new time.
- With less than 48 hours of notice, the window appears on the status page, but the downtime counts.
- `excluded` is saved with each minute, at the moment of the check. A later change to the maintenance table does not rewrite the past.

I own the database, so I could still cheat with a manual query. This protects me from mistakes and from temptation, not from fraud.

## Who watches the monitor?

If the Worker stops, nothing sends an alert, and silence looks like good news. So the two sides watch each other. The Worker calls a `/health` page in my Rails app every five minutes. A job in the app sends an alert when those calls stop for 15 minutes. The code for both is in [the AppSignal post](/replacing-appsignal-with-self-hosted-rails-monitoring).

I found nothing like this in UptimeFlare or Upptime. You can add it to either one with a "dead man's switch" service such as [Healthchecks.io](https://healthchecks.io).

## The comparison

I read the source code of UptimeFlare (commit `16041ac`) and Upptime (`v1.46.5`) on 24 December 2026.

| | My Worker | UptimeFlare | Upptime |
|---|---|---|---|
| Runs on | Cloudflare Workers, D1 | Cloudflare Workers, Pages, D1 | GitHub Actions, Issues, Pages |
| License | Not published | Apache 2.0 | MIT |
| Setup | Write it yourself | A config file and a deploy | A template repository and a config file |
| **Checks** | | | |
| Interval | 1 minute | 1 minute | 5 minutes at best, [often much less](#upptime-and-the-github-schedule) |
| Types | HTTP | HTTP, TCP | HTTP, TCP, WebSocket, SSL certificate |
| Text on the page | Yes | Yes, required or forbidden | Yes, text or regex |
| Checks from chosen places | No | Yes, by region or through Globalping | Yes, through Globalping |
| Second try after a failure | 1, at once | No, but alerts can wait N minutes | 2, after 2 and 10 seconds |
| "Slow" as its own status | No | No | Yes, "degraded" |
| **Numbers** | | | |
| What is stored | Every check | Outages, and 12 hours of response times | Outages as GitHub issues, daily response times in Git |
| History | 13 months | 90 days | No limit |
| Uptime is | Good checks / checks that ran | Time without an outage / all time | Time without an outage / all time |
| The monitor did not run | Left out, and visible | Counts as up | Counts as up |
| Period | Calendar month | Last 90 days | Last day, week, month, year, all time |
| Short outages | Always counted | Counted | Under 15 minutes: deleted by default |
| **Maintenance** | | | |
| No alerts | Yes | Yes | Yes, for sites you list |
| Left out of uptime | Yes, with 48 hours of notice | No | Yes, for sites you list |
| **Communication** | | | |
| Alerts | Telegram | Any webhook, or 100+ services through Apprise | Slack, Telegram, Discord, email, SMS and more |
| Status page | One fixed page | Configurable, English and Chinese, optional password | Configurable, translatable |
| Outage feed for customers | Atom | No | Through GitHub issues |

If you count features, my Worker loses. It wins in the "Numbers" part, and that is the only part I needed.

### UptimeFlare

This is the one I would choose for any project without an SLA. It checks up to 50 targets every minute, can check from different parts of the world, and keeps your data in your own Cloudflare account.

Three details matter if you want to use its numbers in a contract:

- **It stores outages, not checks.** Uptime is the time since monitoring started, minus the outages, for up to 90 days. If the Worker did not run for a day and no outage was open, that day is green. The status page does show when it was last updated.
- **Maintenance is only about messages.** During a maintenance window the alerts are skipped, but the outage is recorded and lowers the percentage.
- **There is no monthly number.** You see the last 90 days, and a bar for each day.

For a status page, all three are reasonable choices. They are just not made for an SLA report.

If you already use it, check that your copy is newer than 4 March 2026. A [security fix](https://github.com/lyc8503/UptimeFlare/security/advisories/GHSA-36q9-v7p3-vj6v) from that day closed a leak of the config file, which can contain credentials.

### Upptime

Upptime has a lovely idea: there is no server at all. A GitHub Action does the checks, an outage is an issue, and the history is in Git. Your customers can comment under an incident, and everything is public and easy to audit.

Two details matter for an SLA.

**Short outages disappear.** An issue that is closed within 15 minutes is [deleted by default](https://upptime.js.org/docs/configuration#skip-delete-issues), to avoid false alarms. Uptime is calculated from the issues, so the outage leaves the percentage too. Set `skipDeleteIssues: true` if you need the real number.

#### Upptime and the GitHub schedule

**The checks run when GitHub has time.** GitHub allows a schedule of every 5 minutes, and [warns](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) that runs can be delayed or dropped.

How often does that happen? I counted the scheduled runs of eight public Upptime repositories from 16 to 22 December 2026. One is Upptime's own demo. All eight ask for a check every 5 minutes, which is 2,016 runs in 7 days:

| Repositories | Scheduled runs in 7 days | On average |
|---|---|---|
| 3 | 1,246 to 1,327 | One every 8 minutes |
| 5, including the demo | 31 | One every 5 and a half hours |

Eight repositories are a small sample, and I do not know why GitHub treats them so differently. But look at your own before you trust it:

```sh
gh api "repos/OWNER/REPO/actions/workflows/uptime.yml/runs?event=schedule&per_page=1&created=2026-12-16..2026-12-22" -q .total_count
```

With 31 checks a week, a two-hour outage can pass without anyone noticing, and the status page will say 100%. You can fix this by starting the workflow from outside, for example from a cron job that calls the GitHub API. But then you have a server again.

## Which one should you use?

| You want | Use |
|---|---|
| An alert when your site is down | UptimeFlare |
| Checks from several countries, or of a TCP port | UptimeFlare |
| A public history in Git, and incidents as GitHub issues | Upptime |
| A monthly number for a contract | Your own table with one row per check |
| All of this without any work | A paid service |

You can also combine them. UptimeFlare has an `onStatusChange` callback and Upptime has webhooks, but neither gives you a record of the successful checks. For an SLA number you need those.

## What is missing

- **One place.** My checks run wherever Cloudflare starts the Worker. A problem between Cloudflare and my host looks like downtime, even if visitors in Warsaw see nothing.
- **Cloudflare is a single point of failure for the monitor.** If it is down, I have a gap. At least the gap is visible.
- **I measure two pages, not every feature.** A broken export does not lower the number.
- **It is my code.** When it breaks, I fix it.

## Will I publish it as a template?

Not yet. The Worker is about 800 lines of TypeScript, most of it the status page, and still full of details from my app. It is also only a few weeks old.

If you have an SLA and would use something like this, tell me in the comments. That will help me decide.
