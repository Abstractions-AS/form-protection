---
order: 10
summary: The bundled provider, and the default - the browser searches for a number the server picked, in about a second, with nothing for the person to do, no third party and no personal data.
---
# Proof of work

<!-- navigation -->
[Form protection](../index.md) › [Providers](index.md) › Proof of work
<!-- /navigation -->

The **proof of work** is the form protection's own provider, bundled with `AddFormProtection()`, and the default. It makes each post cost the browser
about a second of work, which a person does not notice and a tool that posts many forms pays for every one. A tool that posts the form without
running its script has no answer at all. The examples of [static forms](../static-forms.md) and [interactive forms](../interactive-forms.md) have
it.

<!-- navigation -->
**On this page**

- [Setting it up](#setting-it-up)
- [What the person sees](#what-the-person-sees)
- [How it works](#how-it-works)
- [What the server checks](#what-the-server-checks)
- [What a site takes on](#what-a-site-takes-on)
<!-- /navigation -->

## Setting it up

Nothing to set up: `AddFormProtection()` registers it, and makes it the default. An app that adds a service's provider, which becomes the default, and
keeps the proof of work for most forms, says so ([using more than one provider](using-more-than-one-provider.md)):

```csharp
builder.Services.AddFormProtection()
    .AddTurnstile()
    .SetDefaultProvider(FormProtectionProviders.ProofOfWork);
```

## What the person sees

Nothing. The browser searches for the answer in a worker as soon as the form is on the page, about a second on a phone and less on a desktop. A form
sent before the answer is found waits for it, and is then sent: a short wait, at most a second or two on a slow phone.

## How it works

The server picks a secret number from 0 to `MaximumNumber` (50,000), and gives the browser a random salt and the SHA-256 of the salt and the number.
The browser tries the numbers from 0, with Web Crypto, until the hash matches, and posts the number it found; the server checks it against the
number in the ticket, which only the server can read. The browser tries half of the numbers on average, all of them at most.

**`MaximumNumber`** sets the work: a higher number makes each post cost more, for the person's browser and the tool alike.

```csharp
builder.Services.AddFormProtection(options => options.MaximumNumber = 100_000);
```

A ticket issued before `MaximumNumber` was raised is spam, with the reason `TooEasy`, so that a tool can not keep easier tickets.

## What the server checks

- **The answer**: the number of the ticket. A post without one has the reason `Unsolved`; with another, `WrongAnswer`.
- **The work**: the ticket's maximum is at least `MaximumNumber`.

## What a site takes on

Nothing of a third party: the browser talks to the site only, and no personal data leaves it. A tool that implements the proof of work natively
solves it in milliseconds, as SHA-256 in native code is fast: the proof of work makes posting cost something, and is not detection. A site with a
Content Security Policy allows the site itself in `worker-src` (`'self'`), as the worker is the package's script.

<!-- navigation -->
---

[Up: Providers](index.md) · [Next: Turnstile ›](turnstile.md)
<!-- /navigation -->
