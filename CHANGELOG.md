# Changelog

What changes for the people who use the packages: what you can do now, what behaves differently, and what to change.

## 1.0.0 (2026-12-13)

The first version. The form protection was built in `Herreruud.Framework.AspNetCore.Components`, and moved here before any of it was released: it has
never been published under another name.

### Added

- **Form protection**, in two packages: `Abstractions.Components.FormProtection`, with `FormProtection`, a component that protects the form it is in
  from spam tools, and `….FormProtection.Server`, with `AddFormProtection()`, which issues each form a ticket and verifies its post. A post passes when
  the browser has solved a proof of work (about a second on a phone, in a worker), left the honeypot fields that people do not see empty, and taken
  longer than a person needs to fill in the form; `IFormProtectionVerifier` says whether it did, and why not. It works in every render mode, a static
  form with enhanced navigation included, with no cookie, no third party and no personal data. For .NET 9, 10 and 11.
  Another provider, as a service, can take the proof of work's place, in a package of its own (`IFormProtectionProvider`,
  `IFormProtectionProviderComponent`); whether a post passes when its service does not answer is the site's setting. An app can have more than one
  provider: a form names another than the default (`<FormProtection Provider="turnstile" />`), and the server verifies it with the same
  (`verifier.ForProvider("turnstile")`), so that a ticket of another provider fails (`WrongProvider`). A provider that the app has not registered is
  an error that the form shows in place of its fields (`ErrorClass`). A provider's widget has the same space beneath it whatever the provider, the
  component's (`--form-protection-spacing`, 0.75rem), and the proof of work takes none.
- **Cloudflare Turnstile as the form protection's provider**, in two packages: `….FormProtection.Turnstile`, with Cloudflare's widget, which
  `FormProtection` renders by itself, and `….FormProtection.Turnstile.Server`, with `AddFormProtection().AddTurnstile()`, which verifies the widget's
  token with Cloudflare, with the secret key from the app's settings. It becomes the default provider, unless the app says which
  (`SetDefaultProvider(FormProtectionProviders.ProofOfWork)`), and a WebAssembly client registers the widget with
  `AddFormProtectionClient().AddTurnstile()`. A page does not change: it has `FormProtection`, whatever the provider. Turnstile is a third party:
  the person's browser talks to Cloudflare, and the server sends it the person's IP address. For .NET 9, 10 and 11.
- **hCaptcha as the form protection's provider**, in two packages: `….FormProtection.HCaptcha`, with hCaptcha's widget, and
  `….FormProtection.HCaptcha.Server`, with `AddFormProtection().AddHCaptcha()`, which verifies the widget's token with hCaptcha, for the site's site
  key and host. The widget is a checkbox, or invisible (`HCaptchaOptions.Mode`), which runs when the form is sent and shows hCaptcha's notice;
  `<FormProtection NoticeClass="…" />` gives the notice the site's classes. hCaptcha is a third party, as Turnstile is. For .NET 9, 10 and 11.
- **Friendly Captcha as the form protection's provider**, in two packages: `….FormProtection.FriendlyCaptcha`, with Friendly Captcha's widget and its
  SDK, bundled, and `….FormProtection.FriendlyCaptcha.Server`, with `AddFormProtection().AddFriendlyCaptcha()`, which verifies the widget's solution
  with Friendly Captcha (v2), for the site's site key and host, on its servers around the world or in the EU (`FriendlyCaptchaOptions.Endpoint`). The
  widget solves a puzzle in the browser when the person starts on the form. Friendly Captcha is a third party, as Turnstile is; the server does not
  send it the person's IP address. For .NET 9, 10 and 11.
- **Google reCAPTCHA v3 as the form protection's provider**, in two packages: `….FormProtection.ReCaptcha`, which gets a token when the form is sent,
  with reCAPTCHA's badge in the form, and `….FormProtection.ReCaptcha.Server`, with `AddFormProtection().AddReCaptcha()`, which verifies the token with
  Google, for the action and the site's host, with a score of at least `ReCaptchaOptions.MinimumScore` (0.5); a lower one is the reason `LowScore`.
  Google's answer over its free quota, a fixed score, lets a post through only as the site's `AllowWhenProviderUnavailable` says. reCAPTCHA is a third
  party, as Turnstile is, and sets a cookie. For .NET 9, 10 and 11.
