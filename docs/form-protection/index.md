---
order: 10
summary: Protects a Blazor form from spam tools, in every render mode, a static form included - a ticket, honeypot fields, a minimum time to fill it in, and the challenge of a provider, the bundled proof of work or a service as Turnstile, hCaptcha, Friendly Captcha or reCAPTCHA v3.
---
# Form protection

`FormProtection` protects the form it is in from the tools that post forms for spam. The server issues each form a **ticket**, and checks the post
four ways:

- **The ticket**: protected with ASP.NET Core's Data Protection, so that only the server can read it, with the form's challenge, the names of its
  honeypot fields and the time it was issued. It can be used once, and expires.
- **The challenge of a provider**: by default the **proof of work**, which is bundled: the browser searches for a number the server picked, in a
  worker, about a second on a phone and less on a desktop. A tool that posts the form without running its script has no answer. A service can be the
  provider instead: Cloudflare Turnstile, hCaptcha, Friendly Captcha or Google reCAPTCHA v3.
- **Honeypot fields**: two or three fields that people do not see, with names that tempt a tool (`homepage`, `fax`, `budget` and the like), picked
  anew for each form. A tool that fills them in is caught.
- **A minimum time**: a post that comes sooner after the form than a person can fill it in (3 seconds) is from a tool.

A post that fails is **spam, not an error**: the site answers it as it answers a post it sent, and does not act on it, so that the tool learns
nothing. With the proof of work, the form protection needs nothing from the person filling in the form: no puzzle, no cookie, no third party, and no
personal data, so nothing to consent to.

It works in every render mode: a static form, which the browser posts, with Blazor's enhanced navigation or without, and an interactive form in Blazor
Server, WebAssembly or Auto.

<!-- overview -->

<!-- navigation -->
1. [Protecting a form](protecting-a-form.md): Adding the form protection to an app and a form - the packages, the registration, the component in the form, and verifying the post on the server.
2. [Static forms](static-forms.md): Protecting a static form, as most contact forms are - the browser posts it, and the server verifies the post where it acts on it.
3. [Interactive forms](interactive-forms.md): Protecting an interactive form in Blazor Server, WebAssembly or Auto, which sends a token with its request for the server to verify - with the proof of work, and with each service's provider.
4. [Results and settings](results-and-settings.md): What the verifier says of a post and why, what a post is when a provider's service does not answer, the form protection's settings, and a site on more than one server.
5. [Providers](providers/index.md): The providers of a form's challenge, and choosing one - the proof of work, bundled, and Turnstile, hCaptcha, Friendly Captcha and reCAPTCHA v3, each a service in two packages of its own.
<!-- /navigation -->

## What it does not stop

- **A person.** A person who fills in the form by hand, as for sales outreach, passes every check: only the content tells such a message. Score the
  content where the site sends it.
- **A tool that drives a real browser**, or one that solves the challenge: a native implementation of the proof of work takes milliseconds, not a
  second. The proof of work makes posting cost something, and stops the tools that post without running the script; it is not detection. The
  services' providers look at the visit too, each in its own way ([the providers](providers/index.md)).
- **A visitor without JavaScript** can not send the form: the post has no answer, and is taken for spam. The component says so to them
  (`NoScriptText`).
