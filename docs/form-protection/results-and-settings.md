---
order: 40
summary: What the verifier says of a post and why, what a post is when a provider's service does not answer, the form protection's settings, and a site on more than one server.
---
# Results and settings

<!-- navigation -->
[Form protection](index.md) › Results and settings
<!-- /navigation -->

What `IFormProtectionVerifier` says of a post, and the settings that decide it, for every provider. A provider's own settings, as its keys, are on
its page ([the providers](providers/index.md)).

<!-- navigation -->
**On this page**

- [The result](#the-result)
- [When a service does not answer](#when-a-service-does-not-answer)
- [The settings](#the-settings)
- [More than one server](#more-than-one-server)
<!-- /navigation -->

## The result

`FormProtectionResult.Passed`, or `IsSpam` with its `Reason`, for the site's log:

| Reason | The post |
| --- | --- |
| `Missing` | Has no ticket: it is not from the form, or a tool left the field out. Also outside a post |
| `InvalidTicket` | Has a ticket that this site did not issue, or that was changed |
| `Expired` | Came after the ticket expired (20 minutes) |
| `Replayed` | Has a ticket that was posted before |
| `HoneypotFilled` | Has a honeypot field filled in |
| `TooFast` | Came sooner than the minimum time after the form (3 seconds) |
| `Unsolved` | Has no answer: the browser did not run the form's script, or the provider's widget gave none |
| `WrongAnswer` | Has a wrong answer, or one that the provider's service says is not valid |
| `TooEasy` | Has a ticket of the proof of work issued before `MaximumNumber` was raised ([proof of work](providers/proof-of-work.md)) |
| `ProviderUnavailable` | Has an answer that the provider's service could not verify, as it did not answer: the post passes with this reason, unless `AllowWhenProviderUnavailable` is `false` |
| `ProviderMisconfigured` | Has an answer that the provider's service could not verify, as it refused the site's settings (a wrong secret key): the post passes or not as `AllowWhenProviderMisconfigured` says |
| `WrongProvider` | Has a ticket of another provider than the form's: a tool took an easier one, or the site verifies a form of its own provider without `ForProvider` ([using more than one provider](providers/using-more-than-one-provider.md)) |
| `LowScore` | Has a valid answer of a provider that scores the visit, and a score lower than the site asks for ([reCAPTCHA v3](providers/recaptcha.md)) |

A post that passes with a reason, `ProviderUnavailable` or `ProviderMisconfigured`, is `Passed`, with the reason for the site's log: `Passed` is
not the same as a `Reason` of `None`.

## When a service does not answer

A service's provider asks the service to verify each post's answer, and waits for it at most its `Timeout` (5 seconds). A post whose answer the
service does not verify in time, or that it answers with an error of its own, has the reason `ProviderUnavailable`; keys that the service refuses,
`ProviderMisconfigured`, logged as an error. The site's settings say whether such a post passes, the same for every provider:

| Setting | Default | What it says |
| --- | --- | --- |
| `AllowWhenProviderUnavailable` | `true` | A post passes when the service does not answer, with the reason, so that an outage loses no person's post; `false` takes it for spam |
| `AllowWhenProviderMisconfigured` | As `AllowWhenProviderUnavailable` | A post passes when the service refuses the site's keys; `false` stops the posts when a key is wrong, and still lets them through in an outage |

The browser never says that the service was unavailable: a marker that it posted would let any tool through.

## The settings

```csharp
builder.Services.AddFormProtection(options =>
{
    options.MinimumFillTime = TimeSpan.FromSeconds(5);
    options.HoneypotNames.Remove("budget");   // a name the site's own form has
});
```

| Setting | What it does | Default |
| --- | --- | --- |
| `MinimumFillTime` | How soon after the form a post can come | 3 seconds |
| `Expiry` | How long after the form a post can come | 20 minutes |
| `HoneypotNames` | The names the honeypot fields are picked from | `url`, `homepage`, `website_url`, `your_website`, `link`, `fax`, `skype`, `twitter`, `referrer`, `how_found`, `budget`, `extra_info` |
| `MinimumHoneypotFields`, `MaximumHoneypotFields` | How many honeypot fields a form gets | 2 and 3 |
| `MaximumNumber` | The proof of work's largest number ([proof of work](providers/proof-of-work.md)) | 50,000 |
| `Provider` | The provider of a form without one of its own, by its name; `SetDefaultProvider` on the builder sets it ([using more than one provider](providers/using-more-than-one-provider.md)) | The proof of work, or the provider added last |
| `AllowWhenProviderUnavailable`, `AllowWhenProviderMisconfigured` | Whether a post passes when a provider's service does not answer, or refuses the site's keys ([above](#when-a-service-does-not-answer)) | `true`, and as the first |

The component's own text: `HoneypotLabel`, the label of each honeypot field, which tells a screen reader that does not keep to `aria-hidden` to
leave it empty ("Leave this field empty"), and `NoScriptText`, what a browser without JavaScript shows ("This form needs JavaScript to be sent.").

**The honeypot names** are chosen so that browsers' autofill and password managers leave them alone: checked with Edge's own predictions of the
type of each field, as a field of a contact form, by its name and by its label. Left out, as autofill fills them: `company`, `organization`,
`address`, `city`, `zip`, `first_name`, `lastname`, `fullname`, `email2`, `confirm_email`, `phone2`, `mobile`, `promo`, `coupon`; and `username`,
`user`, `login`, which password managers fill. Take a name that the site's own form has out of `HoneypotNames`. The fields are hidden
off-screen by the component's scoped CSS, not by `display: none` or a known class, and have `autocomplete="off"`, `tabindex="-1"` and
`aria-hidden="true"`.

## More than one server

The tickets are protected with ASP.NET Core's Data Protection, which `AddFormProtection()` adds: a site with more than one instance shares its key
ring between them, as it does for its antiforgery tokens. The used tickets are kept until they expire, in the site's distributed cache
(`IDistributedCache`) when it registers one, and otherwise in the memory cache of each instance, where a ticket can be used once on each.

<!-- navigation -->
---

[‹ Previous: Interactive forms](interactive-forms.md) · [Up: Form protection](index.md) · [Next: Providers ›](providers/index.md)
<!-- /navigation -->
