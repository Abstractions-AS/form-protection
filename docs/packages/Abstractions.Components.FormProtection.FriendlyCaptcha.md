# Abstractions.Components.FormProtection.FriendlyCaptcha

Friendly Captcha as the provider of `Abstractions.Components.FormProtection`, in place of its proof of work: Friendly Captcha's
widget in the protected form, which solves a puzzle in the background when the person starts on the form, with no picture to pick, sometimes with a
click. This package has the widget, which `<FormProtection />` renders by itself, with Friendly Captcha's SDK bundled; the server's half, which
verifies the widget's solution with Friendly Captcha, is `Abstractions.Components.FormProtection.FriendlyCaptcha.Server`.

## Installing

```text
dotnet add package Abstractions.Components.FormProtection.FriendlyCaptcha.Server
```

For .NET 9, 10 and 11. The server's package brings this one; add this one to a WebAssembly client with a protected form, and register the widget in
the client's `Program.cs`:

```csharp
builder.Services.AddFormProtectionClient().AddFriendlyCaptcha();
```

The widget needs no settings in the browser: its endpoint and site key come with the form's ticket.

## The pages do not change

A form has `<FormProtection />`, with the proof of work or with Friendly Captcha: the server's registration chooses the provider
(`AddFormProtection().AddFriendlyCaptcha()`), and the form's fields, its token and the server's `IFormProtectionVerifier` are the same.

## What a site takes on

A third party, which the proof of work does not have: the person's browser talks to Friendly Captcha's API. Its SDK is in the package's script,
unchanged, under MPL-2.0, whose notice is in `THIRD-PARTY-NOTICES.md`. A site with a Content Security Policy allows Friendly Captcha's API,
whose frames the widget is (`https://global.frcapi.com`, or `https://eu.frcapi.com` with the EU endpoint), in `frame-src` and `connect-src`. The
documentation is at https://docs.abstractions.no/form-protection.
