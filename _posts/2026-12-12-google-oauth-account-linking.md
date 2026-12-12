---
layout: post
title: "Sign in with Google: link existing accounts without handing them over"
author: Yaroslav Shmarov
tags: rails devise omniauth google oauth security
thumbnail: /assets/thumbnails/google.png
---

Most "Sign in with Google" tutorials, [including]({% post_url 2025-05-04-google-onetap-oauth %}) [mine]({% post_url 2021-05-31-devise-omniauth-github %}), find the user by email:

```ruby
user = User.where(email: auth.info.email).first
```

If someone signs in with Google using `alice@company.com`, they get Alice's account. That is only safe when Google actually controls the `alice@company.com` mailbox. Often it does not.

### Who controls the email?

A Google account can be registered with **any** email address, not just Gmail. Google sends a confirmation link once, when the account is created, and from then on reports `email_verified: true`.

Here's the scenario: Alice signs up for a personal Google account with her work address. She leaves the company, and her work mailbox is deleted or handed to someone else. Her personal Google account still exists, and it still says `alice@company.com`, verified. If your app finds users by email, Alice can sign in to her old employer's account in your app.

Google says this directly in [Verify the Google ID token](https://developers.google.com/identity/gsi/web/guides/verify-google-id-token):

> Cases where Google is authoritative:
> - `email` has a `@gmail.com` suffix, this is a Gmail account.
> - `email_verified` is true and `hd` is set, this is a Google Workspace account.

and, a few lines later:

> `email_verified` can also be true as Google initially verified the user when the Google account was created, however ownership of the third party email account may have since changed.

`hd` is the Workspace domain. If it is present, the company's Google Workspace admin controls the account. Whoever removes a departed employee's mailbox also removes their Google account.

The [ID token reference](https://developers.google.com/identity/openid-connect/reference) adds one more rule: an email can change, so the Google user ID (`sub`) is the identifier to store.

That gives us the rules:

1. Look users up by Google's `sub`, not by email.
2. Use the email only **once**, to attach Google to an existing account, and only when Google is authoritative for it.
3. Otherwise, make the user sign in with their password.

### Store the Google user ID

```sh
rails g migration AddGoogleUidToUsers google_uid:string:uniq
```

The unique index matters. It stops two users from claiming the same Google account.

### Find or link the user

With [omniauth-google-oauth2](https://github.com/zquestz/omniauth-google-oauth2), `auth.uid` is Google's `sub`. `email_verified` and `hd` are in `auth.extra.raw_info` (from Google's userinfo endpoint), so don't set `skip_info: true`.

```ruby
# app/models/user.rb
def self.from_omniauth(auth)
  return unless auth.provider == "google_oauth2" && auth.uid.present?

  uid = auth.uid.to_s

  # 1. Already linked: the Google user ID is the only lookup key.
  linked_user = find_by(google_uid: uid)
  return linked_user if linked_user&.active_for_authentication?

  # 2. Not linked yet: attach Google only when Google controls the mailbox.
  data = auth.dig("extra", "raw_info") || {}
  email = auth.dig("info", "email").to_s.downcase
  return unless data["email_verified"] == true && email.present? && email == data["email"].to_s.downcase
  return unless email.end_with?("@gmail.com") || data["hd"].present?

  user = find_by(email: email)
  return unless user&.active_for_authentication?

  user.with_lock do
    # Never move an account to a different Google account.
    return if user.google_uid.present? && user.google_uid != uid

    user.update!(google_uid: uid)
  end
  user
end
```

What each guard does:

- **`find_by(google_uid:)` first.** Once linked, it doesn't matter if the person changes their Google email, or if someone else ends up with the old address.
- **`email_verified == true`.** An unverified address proves nothing. The gem already sets `info.email` to `nil` when it is unverified. Comparing it with `raw_info` keeps the check working if that ever changes.
- **`@gmail.com` or `hd`.** Google's own authority rule from above. Google doesn't require `email_verified` for Gmail, but requiring it costs nothing.
- **`active_for_authentication?`.** Devise's check for locked, unconfirmed or deactivated accounts. Without it, Google sign-in would let those users skip the block.
- **`with_lock` and the `google_uid` comparison.** If the account is already linked to a different Google account, don't replace the link. The lock stops two simultaneous callbacks from both linking.

My app is invite-only, so an unknown email returns `nil` and nobody is created. If you allow sign-up with Google, apply the same rule there. Creating an account for a `company.com` address that Google isn't authoritative for lets a former owner of that mailbox set it up first. When the real owner later resets the password, the old Google link still lets the first person in. Either require Google to be authoritative, or confirm the email before the account is usable.

### Tell users what to do instead

```ruby
# app/controllers/users/omniauth_callbacks_controller.rb
class Users::OmniauthCallbacksController < Devise::OmniauthCallbacksController
  def google_oauth2
    @user = User.from_omniauth(request.env["omniauth.auth"])

    if @user.present?
      flash[:notice] = I18n.t("devise.omniauth_callbacks.success", kind: "Google")
      sign_in_and_redirect @user, event: :authentication
    else
      redirect_to new_user_session_path,
                  alert: "Google sign-in is unavailable for this account. Please sign in with your password.",
                  status: :see_other
    end
  end
end
```

A `company.com` user without Workspace sees this message whenever they try Google, and signs in with their password instead. If you want them to use Google afterwards, add a "Connect Google" button on their settings page. They have just signed in with a password, so linking their current Google account there is safe.

### Test it

These tests use [OmniAuth::AuthHash](https://github.com/omniauth/omniauth/wiki/Integration-Testing) directly, so they don't need a browser or the network:

```ruby
# test/models/google_authentication_test.rb
require "test_helper"

class GoogleAuthenticationTest < ActiveSupport::TestCase
  setup { @user = users(:staff) } # email: staff@gmail.com

  test "verified Gmail login links the Google ID and later logins use it" do
    assert_equal @user, User.from_omniauth(auth)
    assert_equal "google-subject-1", @user.reload.google_uid
    assert_equal @user, User.from_omniauth(auth(email: "changed@gmail.com"))
  end

  test "unverified and third-party emails cannot claim an account" do
    assert_nil User.from_omniauth(auth(verified: false))
    @user.update!(email: "staff@example.com")
    assert_nil User.from_omniauth(auth(email: @user.email))
    assert_nil @user.reload.google_uid
  end

  test "verified Workspace accounts can link" do
    @user.update!(email: "staff@example.com")
    assert_equal @user, User.from_omniauth(auth(email: @user.email, hosted_domain: "example.com"))
  end

  test "a different Google account cannot replace an existing link" do
    @user.update!(google_uid: "original-subject")
    assert_nil User.from_omniauth(auth)
    assert_equal "original-subject", @user.reload.google_uid
  end

  private

  def auth(email: @user.email, verified: true, hosted_domain: nil)
    OmniAuth::AuthHash.new(
      provider: "google_oauth2", uid: "google-subject-1",
      info: { email: },
      extra: { raw_info: { email:, email_verified: verified, hd: hosted_domain } }
    )
  end
end
```

### Other providers

The same question applies to every provider: does it control the mailbox, or did it just check it once?

- **GitHub** and most others check an email once, like Google does for non-Gmail addresses. Store their `uid`, and don't link by email unless you trust that.
- **Microsoft Entra ID**: the `email` claim is an editable attribute. Before June 2023 it could carry an address from a domain the tenant never verified, and apps that linked by it were open to the "nOAuth" account takeover. Microsoft now strips those addresses from new multi-tenant apps by default, but still [says not to identify users by email](https://learn.microsoft.com/entra/identity-platform/migrate-off-email-claim-authorization). Use the tenant and object IDs (`tid` + `oid`).

That's it! Store the provider's ID, and only trust the email when the provider owns the mailbox.
