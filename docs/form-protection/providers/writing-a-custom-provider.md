---
order: 70
summary: Writing a provider of your own, for another service - its server half, its component in the browser, and the events between its script and the form protection's element.
---
# Writing a custom provider

<!-- navigation -->
[Form protection](../index.md) › [Providers](index.md) › Writing a custom provider
<!-- /navigation -->

A provider of your own, for a service that the form protection has no package for, has two halves, as the form protection has: one on the server,
which gives the ticket its challenge and verifies the answer, and one in the browser, which gets the answer. The ticket, the honeypot fields and the
minimum time stay the form protection's.

<!-- navigation -->
**On this page**

- [On the server](#on-the-server)
- [In the browser](#in-the-browser)
- [The events](#the-events)
<!-- /navigation -->

## On the server

An `IFormProtectionProvider`, registered as one more of them on the builder that `AddFormProtection()` returns, and made the default with
`SetDefaultProvider` ([using more than one provider](using-more-than-one-provider.md)):

- `CreateChallenge()` gives the challenge, which the browser gets, and its secret, which only the server reads, in the protected ticket.
- `VerifyAsync` gets the secret, the posted answer, and the request's IP address and host, and returns `None` when the answer is right, or why not.

A provider of a service returns `ProviderUnavailable` when the service does not answer in time or answers with an error of its own, and
`ProviderMisconfigured` when it refuses the site's settings: the site's settings decide what such a post is, the same for every provider
([results and settings](../results-and-settings.md#when-a-service-does-not-answer)).

## In the browser

An `IFormProtectionProviderComponent`, registered in the server's services and a WebAssembly client's: the component that `FormProtection` renders
for the provider's tickets, with the challenge as its parameter `Challenge`. The `FormProtection` it is in cascades to it
(`[CascadingParameter] public FormProtection Protection { get; set; }`), for a component that renders a notice of its service's, with the site's
`NoticeClass` after its own class `form-protection-notice`, as hCaptcha's invisible widget does.

Keep everything the widget renders inside the component's own element: a static page's enhanced navigation and an enhanced post's update merge the
page's markup with the server's, and elements that a service's script adds to the end of the body break the merge.

## The events

The component's script tells the element `<form-protection>` it is in of the answer, with events that bubble to it; the element writes the answer into
the form's field, and holds a submit until it is there:

| Event | Detail | When |
| --- | --- | --- |
| `form-protection-answer` | `{ answer }` | The answer is there |
| `form-protection-answer` | `{ answer: null }` | There will be none, as the provider's script failed: the post goes without it, and fails as `Unsolved` |
| `form-protection-reset` | | The answer expired, and a new one is coming: the element empties the field and waits again |

The element tells the provider's script when something waits for an answer it does not have yet, a held submit or an interactive form's
`GetTokenAsync()`, with the event `form-protection-request` on itself, which does not bubble. A provider that starts only then, as hCaptcha's
invisible widget and reCAPTCHA v3, or that may not have started yet, as Friendly Captcha's, which starts when the person focuses the form, listens
for it on its `<form-protection>`; the others need not.

The browser never says that the service was unavailable: a marker that it posted would let any tool through.

<!-- navigation -->
---

[‹ Previous: Using more than one provider](using-more-than-one-provider.md) · [Up: Providers](index.md)
<!-- /navigation -->
