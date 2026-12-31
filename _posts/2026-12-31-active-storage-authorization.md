---
layout: post
title: "Private by default: who may download an Active Storage file"
author: Yaroslav Shmarov
tags: ruby-on-rails active-storage security
---

By default, Rails serves an Active Storage file to anyone who has its URL. Nobody can guess the URL, but URLs travel: browser history, a forwarded email, a log line, a link pasted in a chat.

In [EthicsPortal](https://ethicsportal.eu), a file can be evidence in a whistleblowing report. For that, I need a stricter rule: only the people who may see the report may download the file. So I wrote [active_storage_authorization](https://github.com/yshmarov/active_storage_authorization). It is on RubyGems, MIT licensed, and works with Rails 7.2 and later.

**In short:**

- Every file returns 403 until a record it is attached to allows it.
- The record decides, with two methods: one for public files, one for a specific viewer.
- Private responses get `Cache-Control: no-store`.
- A file inside Action Text follows the access of the record that owns the rich text.
- Direct uploads need a signed-in user, have a rate limit, and remember who uploaded each file.

## 1. Install

```sh
bundle add active_storage_authorization
```

The gem needs to know who is signed in. Active Storage controllers do not inherit from your `ApplicationController`, so your `current_user` helper does not exist there. You give the gem a lambda instead. It runs inside the Active Storage controller, so `cookies`, `session` and `request` work:

```ruby
# config/initializers/active_storage_authorization.rb
ActiveStorageAuthorization.configure do |config|
  # Rails 8 authentication generator
  config.current_user = -> { Current.user || Session.find_by(id: cookies.signed[:session_id])&.user }
end
```

With another authentication library, find the user from the session or cookies in the same way.

## 2. Open the files that must be public

After you install the gem, every file is a 403. Start with the public ones: avatars, logos, banners, Open Graph images.

```ruby
class User < ApplicationRecord
  has_one_attached :avatar

  def active_storage_publicly_accessible? = true
end
```

Public files keep the long cache headers Rails gives them.

## 3. Write an access rule for private files

```ruby
class Invoice < ApplicationRecord
  belongs_to :organization
  has_one_attached :pdf

  def active_storage_accessible_to?(user, session:)
    user.present? && organization.members.include?(user)
  end
end
```

The gem serves a file when **any** record it is attached to returns true. If no record says yes, the answer is 403.

The `session:` argument is for access without a user account. In a whistleblowing channel, the reporter is anonymous. They have no account, only a case key in their session. If you do not need the session, ignore it with `**`:

```ruby
def active_storage_accessible_to?(user, **) = user == author
```

## 4. Direct uploads

With direct uploads, the browser asks Rails for an upload URL before the form is saved. By default, Rails gives that URL to anyone. The gem changes three things:

- Only a signed-in user can create a direct upload.
- There is a rate limit per IP: 60 uploads in 10 minutes by default.
- The gem saves the uploader's id in the blob metadata. Until the form is saved, the file has no record, so only its uploader can read it. Editors like Lexxy need this to show a preview of the file.

If your app does not use direct uploads, disable them:

```ruby
config.direct_uploads = :deny
```

Forms that upload the file together with the record still work.

## 5. Add your own checks

`ActiveStorageAuthorization.serving_controllers` lists the four controllers that serve file bytes or redirect to them. You can add your own checks to the same list. They run after the access check. For example, refuse a file until a virus scan says it is clean:

```ruby
module VirusScanGuard
  extend ActiveSupport::Concern

  included do
    before_action -> { head :forbidden if @blob.metadata["scan"] == "pending" }
    before_action :set_representation if private_method_defined?(:set_representation)
  end
end

Rails.application.config.to_prepare do
  ActiveStorageAuthorization.serving_controllers.each { it.include(VirusScanGuard) }
end
```

The second `before_action` is easy to miss. Two of the four controllers serve image variants and previews, and Rails generates the variant in its own callback, `set_representation`. That callback runs before your check. The visitor gets a 403, but Rails has already opened and processed the file you wanted to block. When you declare the callback again, Rails moves it after your check.

For a complete version of this, see [Virus scanning for Active Storage](/active-storage-clamav-kamal).

## Gotchas

- **Check every attachment before you deploy.** Search your models for `has_one_attached` and `has_many_attached`. A logo without `active_storage_publicly_accessible?` is a broken image in production.
- **Proxy mode and CDNs.** In proxy mode, Rails marks every file as publicly cacheable for a long time. Behind a CDN, a private file can stay in the CDN cache and reach the next visitor. The gem replaces this with `no-store` for private files.
- **The rate limit needs a real cache store.** It uses the controller cache store. With `:null_store`, which is the Rails default in the test environment, the limit does not work.
- **HTTP basic auth on staging.** The option `reject_authorization_header` refuses every Active Storage request that carries an `Authorization` header. This stops an API bearer token from using a browser session cookie to reach a file. But browsers send basic auth on every request to a protected staging site, so with this option on, every file there is a 403. It is off by default.

## What the gem does not cover

- **Storage URLs you create yourself.** `blob.url` and `rails_storage_redirect` give a signed URL to the storage service. Anyone with that URL can download the file until it expires (`config.active_storage.service_urls_expire_in`, 5 minutes by default). The access check runs only once, before the redirect.
- **Public services.** On a service with `public: true`, the redirect still checks access, but it points to a permanent bucket URL that anyone can use again.
- **`ActiveStorage::DiskController`.** It serves signed keys that expire, and one of the checked controllers already issued them.

## Links

- GitHub: [yshmarov/active_storage_authorization](https://github.com/yshmarov/active_storage_authorization)
- RubyGems: [active_storage_authorization](https://rubygems.org/gems/active_storage_authorization)

I extracted it from EthicsPortal together with two other upload gems. One [scans uploads for malware](/active-storage-clamav-kamal), the other [removes GPS and author data from files](/active-storage-metadata-stripper).
