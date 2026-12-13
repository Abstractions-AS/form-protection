---
order: 60
summary: Choosing the provider of each form - the app's default, a form that names another, verifying its post with the same provider, and a provider that the app has not registered.
---
# Using more than one provider

<!-- navigation -->
[Form protection](../index.md) › [Providers](index.md) › Using more than one provider
<!-- /navigation -->

An app can have several providers, as the proof of work for most forms and Turnstile for one that tools find. A form without a provider of its own has
the app's default; another form names its provider, and the server verifies its post with the same.

<!-- navigation -->
**On this page**

- [The default provider](#the-default-provider)
- [A form of another provider](#a-form-of-another-provider)
- [A provider that is not registered](#a-provider-that-is-not-registered)
<!-- /navigation -->

## The default provider

The proof of work is the default, and each provider's package makes its own the default when it is added, so that an app changes its provider by its
registration, and not its pages. `SetDefaultProvider` says which, when it is another:

```csharp
builder.Services.AddFormProtection()
    .AddTurnstile()
    .SetDefaultProvider(FormProtectionProviders.ProofOfWork);
```

The names of the known providers are constants of `FormProtectionProviders`: `ProofOfWork`, `Turnstile`, `HCaptcha`, `FriendlyCaptcha` and
`ReCaptcha`. A provider of another package has a name of its own.

## A form of another provider

The form names its provider, and **the server verifies its post with the same provider**:

```razor
<FormProtection Provider="turnstile" />
```

```csharp
var protection = await verifier.ForProvider("turnstile").VerifyAsync(cancellationToken);
```

The verifier checks that the post's ticket is of the form's provider: a ticket of another is spam, with the reason `WrongProvider`. Without it, a
tool could take a ticket of the proof of work, which is easier for it, for a form of Turnstile. A form of the default is verified with
`VerifyAsync()`, and a ticket of another provider fails it the same way. The examples of the services' pages are such forms, on this site, whose
default is the proof of work.

A WebAssembly client registers the widget of each provider that its forms have, as `AddFormProtectionClient().AddTurnstile()`.

## A provider that is not registered

A form of a provider that the app has not registered shows an error in place of its fields, and its post has no ticket. The error has the class
`form-protection-error`, with a style of the component's; a site gives it one of its own with `ErrorClass`, as Bulma's
`ErrorClass="notification is-danger"`. In WebAssembly, the server's endpoint answers the error, and the client needs the provider's widget too.

<!-- navigation -->
---

[‹ Previous: reCAPTCHA v3](recaptcha.md) · [Up: Providers](index.md) · [Next: Writing a custom provider ›](writing-a-custom-provider.md)
<!-- /navigation -->
