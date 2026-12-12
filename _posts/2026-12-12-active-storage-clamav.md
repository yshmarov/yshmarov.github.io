---
layout: post
title: "Scan Active Storage uploads for viruses with ClamAV"
author: Yaroslav Shmarov
tags: rails activestorage security clamav gems
---

On a whistleblowing channel, the person who sends a file can be anonymous. The person who opens it is a compliance officer on a work laptop. That is a good target for malware.

In [EthicsPortal](https://ethicsportal.eu), every file attached to a report goes through ClamAV before anyone can download it. I extracted this into [active_storage_clamav](https://github.com/yshmarov/active_storage_clamav). It is on RubyGems, MIT licensed, for Rails 7.2 to 8.x.

**In short:**

- You choose which attachments to scan.
- A background job scans each file with ClamAV after the upload.
- Active Storage's download routes return 403 until the scan is clean.
- An infected file is deleted. A scanner outage keeps the file pending and tries again.
- An hourly sweep finds uploads whose scan never ran.

## 1. Install ClamAV

ClamAV must be on the machine that runs your background jobs, with a signature database. The gem looks for the signatures in `/var/lib/clamav`. If your installation keeps them in another folder, set `config.database_dir`.

For development, you do not need ClamAV. Use the fake scanner from step 6.

In Docker, I install the official ClamAV `.deb` from Cisco Talos, so I control the version, and I check its SHA-256. Then I create `freshclam.conf` from the sample:

```dockerfile
RUN cp /usr/local/etc/freshclam.conf.sample /usr/local/etc/freshclam.conf && \
    sed -i -e 's/^Example/#Example/' -e '$aDatabaseDirectory /var/lib/clamav' /usr/local/etc/freshclam.conf
```

The sample file has a line that says `Example`. `freshclam` refuses to run while that line is active.

## 2. Install the gem and choose the attachments

```sh
bundle add active_storage_clamav
```

```ruby
class Submission < ApplicationRecord
  has_many_attached :documents
  scans_for_viruses :documents
end
```

Run a worker that takes jobs from the `virus_scan` and `default` queues. To check that the worker can find ClamAV and its signatures:

```sh
bin/rails runner 'puts ActiveStorageClamav.scanner.available?'
```

## 3. What happens to an upload

| State | Download | Next step |
| --- | --- | --- |
| `pending` | 403 | The worker scans it. During a scanner outage, it stays pending. |
| `clean` | Allowed | Your usual access rules still apply. |
| `failed` | 403 | The scan failed 3 times. The file stays, so you can check it. |
| Infected | 403 while pending | The job deletes the file and sends `infected.active_storage_clamav`. |

The status lives in the blob's existing metadata. You need no migration.

To show the status in your UI, use `ActiveStorageClamav.scan_status(blob)`. To check it in your own code, use `ActiveStorageClamav.servable?(blob)`. A blob that no model scans, like an avatar, returns `nil` and is servable.

## 4. Schedule the sweep and the signature updates

With GoodJob:

```ruby
config.good_job.cron = (config.good_job.cron || {}).merge(
  sweep_upload_scans: { cron: "15 * * * *", class: "ActiveStorageClamav::SweepJob" },
  refresh_virus_signatures: { cron: "0 */4 * * *", class: "ActiveStorageClamav::UpdateSignaturesJob" }
)
```

With Solid Queue, in `config/recurring.yml`:

```yaml
production:
  sweep_upload_scans:
    class: ActiveStorageClamav::SweepJob
    schedule: every hour
  refresh_virus_signatures:
    class: ActiveStorageClamav::UpdateSignaturesJob
    schedule: every 4 hours
```

## 5. Create thumbnails only after a clean scan

A thumbnail means libvips decodes the file. Do not do that with a file nobody has scanned yet. Use `after_clean`:

```ruby
ActiveStorageClamav.configure do |config|
  config.after_clean = lambda do |blob|
    ActiveStorage::TransformJob.perform_later(blob, resize_to_limit: [400, 400]) if blob.variable?
  end
end
```

## 6. Tests

Your test machine does not need ClamAV. Use the fake scanner:

```ruby
ActiveStorageClamav.scanner = ActiveStorageClamav::FakeScanner.new(status: :clean)
```

It also accepts `:infected`, `:unavailable` and `:error`, so you can test every branch.

## Gotchas

- **`--max-scantime` reports clean.** When ClamAV reaches its time limit on part of a file, it reports that part as clean. The gem does not use this option. It sets its own deadline (`scan_timeout`, 120 seconds by default) and kills the whole ClamAV process group when the time is over.
- **Size limits report clean too.** By default, ClamAV skips content that is larger or more deeply nested than its limits, and the result is still "clean". The gem runs `clamscan` with `--alert-exceeds-max`, and treats that alert as a scan error. In daemon mode, set `AlertExceedsMax yes` in `clamd.conf`.
- **Only "infected" deletes a file.** "Scanner unavailable" says nothing about the file. An outage keeps it pending, and repeated errors mark it failed but keep it.
- **The scan job can be lost.** The job is queued after the database commit. If the process stops between the commit and the queue, nothing scans the file, and the guard refuses it forever. The sweep finds pending or unrecorded uploads older than one hour and queues them again. It runs on the `default` queue, so it does not wait behind the scans it must recover.
- **A `\u0000` in blob metadata.** Active Storage keeps blob metadata as text. Audio file tags can put a `\u0000` escape there, and Postgres refuses to parse that as JSON. So the sweep compares the metadata as text with `LIKE`, and does not cast it to JSON.
- **Your own download paths.** The guard covers Active Storage's own routes. If you serve a file from your own controller, put it in a ZIP export, or create a URL with `blob.url`, check `ActiveStorageClamav.servable?(blob)` first.
- **`clamscan` is slow to start.** It loads the full signature database for every scan. If you have many uploads, run `clamd` and set `config.daemonize = true`.
- **One scan per file in the queue.** The sweep queues a scan for every file that is still pending. During a backlog, those files are already in the queue. With GoodJob, the gem keeps one waiting scan per blob.

## Links

- GitHub: [yshmarov/active_storage_clamav](https://github.com/yshmarov/active_storage_clamav)
- RubyGems: [active_storage_clamav](https://rubygems.org/gems/active_storage_clamav)

It works well with [active_storage_authorization](https://github.com/yshmarov/active_storage_authorization), which decides who may download a file, and [active_storage_metadata_stripper](https://github.com/yshmarov/active_storage_metadata_stripper), which removes GPS and author data before the file is stored.
