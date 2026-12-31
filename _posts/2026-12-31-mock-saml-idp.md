---
layout: post
title: "Test SAML SSO in Rails with real signed responses"
author: Yaroslav Shmarov
tags: ruby-on-rails saml sso testing security
---

Larger customers ask for SAML single sign-on with Okta or Microsoft Entra ID. Testing it is hard. You need a test account at an identity provider, and OmniAuth's test mode skips the part that matters most: the signature check.

In [EthicsPortal](https://ethicsportal.eu), I test SAML with a small mock identity provider. It signs real SAML responses with a real key, so your app runs its real validation on them. I extracted it into [mock_saml_idp](https://github.com/yshmarov/mock_saml_idp). It is on RubyGems and MIT licensed. It needs Ruby 3.2 or later and works in plain Ruby and in Rails.

**In short:**

- It creates a signed SAML 2.0 response for any test user.
- You post it to the same callback your app uses in production.
- Every part of the response is an option, so you can also send a bad response and check that your app refuses it.
- It refuses to run outside the `development` and `test` environments.

## 1. Install

```ruby
group :development, :test do
  gem "mock_saml_idp"
end
```

## 2. An integration test

Create an identity provider and configure your app to trust its certificate (`idp.certificate_pem`). If your app imports IdP metadata, use `idp.metadata.to_s`.

This example uses `omniauth-saml`. Start the sign-in flow first, so your callback gets the session state it expects. Then answer the request your app sent:

```ruby
class SamlSignInTest < ActionDispatch::IntegrationTest
  ACS_URL = "http://www.example.com/auth/saml/callback"
  SP_ENTITY_ID = "http://www.example.com/auth/saml/metadata"

  setup do
    @idp = MockSamlIdp::IdentityProvider.new(
      entity_id: "https://idp.example.test/entity",
      sso_url: "https://idp.example.test/sso"
    )
    # Configure your SAML settings to trust @idp.certificate_pem
  end

  test "a signed response signs the user in" do
    post "/auth/saml"
    saml_request = Rack::Utils.parse_query(URI(response.location).query)["SAMLRequest"]
    request_id = MockSamlIdp.parse_authn_request(saml_request).fetch(:id)

    saml_response = @idp.sign_in(
      email: "alice@example.test",
      acs_url: ACS_URL,
      sp_entity_id: SP_ENTITY_ID,
      in_response_to: request_id
    )
    post "/auth/saml/callback", params: { SAMLResponse: saml_response }

    assert_redirected_to root_path
  end
end
```

`parse_authn_request` reads both the deflated Redirect binding and the plain POST binding.

## 3. Test the bad responses

A sign-in test that only checks the good response proves little. Your app must also refuse a bad response. Each option below changes one part of the response:

| Test | Option |
| --- | --- |
| Response for another service provider | `audience:` |
| Response for another callback URL | `destination:` or `recipient:` |
| Response from another identity provider | `issuer:` |
| Expired response | `not_before:`, `not_on_or_after:` |
| Assertion without a signature | `sign_assertion: false` |
| Signed with a key your app does not trust | `signing_keypair: MockSamlIdp.generate_keypair` |
| Extra attributes, like groups | `attributes: { groups: %w[engineering support] }` |

Also change the XML after signing. If you replace the email with another one, the signature must fail:

```ruby
xml = Base64.decode64(saml_response).sub("alice@example.test", "mallory@example.test")
post "/auth/saml/callback", params: { SAMLResponse: Base64.strict_encode64(xml) }
```

For each bad response, check the result in your app: no session, and the user sees an error. If your app accepts two certificates during a certificate rotation, test both keys, and test that a third key fails.

## 4. Use it in the browser

For local development, add two routes in development only: one returns `idp.metadata.to_s`, one shows a small form that calls `idp.sign_in` and posts the result to your callback. Then you can test the full sign-in flow in a browser without an Okta account.

Keep the key between restarts, so your local SSO settings keep working:

```ruby
# config/initializers/mock_saml_idp.rb
MockSamlIdp.keypair_path = Rails.root.join("tmp/mock_saml_idp.pem") if Rails.env.development?
```

## Gotchas

These are useful if you ever build SAML XML yourself.

- **Sign in place.** If you sign the assertion as its own document and then put it inside the response, the signature does not verify any more. With exclusive canonicalization and an `InclusiveNamespaces` prefix list, the namespace declaration of the response root becomes part of the signed assertion. So the gem signs the assertion inside the finished response.
- **Sign the assertion first.** If you also sign the response, the response digest must include the assertion's signature. So the assertion signature comes first.
- **Element order is fixed.** The SAML schema sets the order: `Issuer`, `Signature`, `Subject`, `Conditions`, then the statements. ruby-saml validates the response against the schema, so the signature goes right after the issuer.
- **An allowlist of environments.** A check like "not in production" still allows staging, and staging is also the wrong place to create sign-in responses. The gem allows only `development` and `test`.

## Links

- GitHub: [yshmarov/mock_saml_idp](https://github.com/yshmarov/mock_saml_idp)
- RubyGems: [mock_saml_idp](https://rubygems.org/gems/mock_saml_idp)
