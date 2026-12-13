---
order: 50
summary: The providers of a form's challenge, and choosing one - the proof of work, bundled, and Turnstile, hCaptcha, Friendly Captcha and reCAPTCHA v3, each a service in two packages of its own.
---
# Providers

<!-- navigation -->
[Form protection](../index.md) › Providers
<!-- /navigation -->

A form's **provider** gives its ticket a challenge, and verifies the answer that the browser posts. The ticket, the honeypot fields and the minimum
time are the form protection's, whatever the provider. The **proof of work** is bundled with `AddFormProtection()`, and is the default; the others
are services, each in two packages of its own, one for the browser and one for the server.

| Provider | What the person sees | The third party | Packages |
| --- | --- | --- | --- |
| [Proof of work](proof-of-work.md) | Nothing | None | Bundled |
| [Turnstile](turnstile.md) | Usually nothing, sometimes a checkbox | Cloudflare: its script, and the person's IP address from the server | `….FormProtection.Turnstile`, `.Turnstile.Server` |
| [hCaptcha](hcaptcha.md) | A checkbox, or nothing until the form is sent; often a puzzle | hCaptcha: its script, and the person's IP address from the server | `….FormProtection.HCaptcha`, `.HCaptcha.Server` |
| [Friendly Captcha](friendly-captcha.md) | A puzzle solved in the background; sometimes a click | Friendly Captcha: its frames; not the IP address from the server | `….FormProtection.FriendlyCaptcha`, `.FriendlyCaptcha.Server` |
| [reCAPTCHA v3](recaptcha.md) | Nothing to answer; Google's badge in the form | Google: its script and a cookie, and the person's IP address from the server | `….FormProtection.ReCaptcha`, `.ReCaptcha.Server` |

The proof of work makes a post cost the tool something; the services look at the visit too, each in its own way, and are third parties, which a site's
privacy statement names. A provider changes no page: `FormProtection` renders the provider's widget itself, and the app changes its provider by its
registration:

```csharp
builder.Services.AddFormProtection().AddTurnstile();   // every form has Turnstile
```

<!-- overview -->

<!-- navigation -->
1. [Proof of work](proof-of-work.md): The bundled provider, and the default - the browser searches for a number the server picked, in about a second, with nothing for the person to do, no third party and no personal data.
2. [Turnstile](turnstile.md): Cloudflare Turnstile as a form's provider - Cloudflare's widget in the form, usually with nothing for the person to do, and its token verified with Cloudflare on the server.
3. [hCaptcha](hcaptcha.md): hCaptcha as a form's provider - hCaptcha's checkbox or its invisible widget in the form, sometimes with a picture puzzle, and its token verified with hCaptcha on the server.
4. [Friendly Captcha](friendly-captcha.md): Friendly Captcha as a form's provider - its widget solves a puzzle in the browser when the person starts on the form, usually with nothing for them to do, and the server verifies the solution with Friendly Captcha.
5. [reCAPTCHA v3](recaptcha.md): Google reCAPTCHA v3 as a form's provider - it scores the visit when the form is sent, with nothing for the person to do, and the server verifies the token and its score with Google.
6. [Using more than one provider](using-more-than-one-provider.md): Choosing the provider of each form - the app's default, a form that names another, verifying its post with the same provider, and a provider that the app has not registered.
7. [Writing a custom provider](writing-a-custom-provider.md): Writing a provider of your own, for another service - its server half, its component in the browser, and the events between its script and the form protection's element.
<!-- /navigation -->

## The widget in the form

A provider's widget has the same space beneath it whatever the provider, `0.75rem`, the component's, as the widgets' own markup differs; a site
changes it with the CSS variable `--form-protection-spacing`, as `0` for a form whose fields the site spaces itself (Bulma's `field`). The proof of
work shows nothing, and takes no space.

A widget that shows a notice of its service's, as hCaptcha's invisible widget, gives it the class `form-protection-notice`, and the site's classes
from `FormProtection`'s `NoticeClass`, as `NoticeClass="help"` with Bulma.

<!-- navigation -->
---

[‹ Previous: Results and settings](../results-and-settings.md) · [Up: Form protection](../index.md)
<!-- /navigation -->
