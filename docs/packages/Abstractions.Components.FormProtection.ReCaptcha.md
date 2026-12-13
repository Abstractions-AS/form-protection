# Abstractions.Components.FormProtection.ReCaptcha

Google reCAPTCHA v3 as the provider of `Abstractions.Components.FormProtection`, in place of its proof of work: nothing for the
person to answer, and a score of the visit when the form is sent. This package has what `<FormProtection />` renders by itself, reCAPTCHA's badge
included; the server's half, which verifies the token and its score with Google, is
`Abstractions.Components.FormProtection.ReCaptcha.Server`.

## Installing

```text
dotnet add package Abstractions.Components.FormProtection.ReCaptcha.Server
```

For .NET 9, 10 and 11. The server's package brings this one; add this one to a WebAssembly client with a protected form, and register it in the
client's `Program.cs`:

```csharp
builder.Services.AddFormProtectionClient().AddReCaptcha();
```

It needs no settings in the browser: its site key comes with the form's ticket.

## The pages do not change

A form has `<FormProtection />`, with the proof of work or with reCAPTCHA: the server's registration chooses the provider
(`AddFormProtection().AddReCaptcha()`), and the form's fields, its token and the server's `IFormProtectionVerifier` are the same.

## What a site takes on

A third party, which the proof of work does not have: the person's browser loads Google's script and talks to Google, which sets a cookie
(`_GRECAPTCHA`), and the server sends Google the person's IP address. A site's privacy statement says so. reCAPTCHA's badge shows in the form, with
Google's terms. A site with a Content Security Policy allows `https://www.google.com/recaptcha/` and `https://www.gstatic.com/recaptcha/` in
`script-src`, and `https://www.google.com/recaptcha/` in `frame-src`. The documentation is at https://docs.abstractions.no/form-protection.
