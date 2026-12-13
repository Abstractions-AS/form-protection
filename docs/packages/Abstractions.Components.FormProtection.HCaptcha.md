# Abstractions.Components.FormProtection.HCaptcha

hCaptcha as the provider of `Abstractions.Components.FormProtection`, in place of its proof of work: hCaptcha's widget in the
protected form, as a checkbox or invisible, with a picture puzzle when hCaptcha is not sure. This package has the widget, which `<FormProtection />`
renders by itself; the server's half, which verifies the widget's token with hCaptcha, is
`Abstractions.Components.FormProtection.HCaptcha.Server`.

## Installing

```text
dotnet add package Abstractions.Components.FormProtection.HCaptcha.Server
```

For .NET 9, 10 and 11. The server's package brings this one; add this one to a WebAssembly client with a protected form, and register the widget in
the client's `Program.cs`:

```csharp
builder.Services.AddFormProtectionClient().AddHCaptcha();
```

The widget needs no settings in the browser: its mode and site key come with the form's ticket.

## The pages do not change

A form has `<FormProtection />`, with the proof of work or with hCaptcha: the server's registration chooses the provider
(`AddFormProtection().AddHCaptcha()`), and the form's fields, its token and the server's `IFormProtectionVerifier` are the same. The invisible widget
shows hCaptcha's notice, which its terms require, with the classes of `FormProtection`'s `NoticeClass`.

## What a site takes on

A third party, which the proof of work does not have: the person's browser talks to hCaptcha, and the server sends hCaptcha the person's IP address,
which a site's privacy statement says. A site with a Content Security Policy allows `https://hcaptcha.com` and `https://*.hcaptcha.com` in
`script-src`, `frame-src`, `style-src` and `connect-src`. The documentation is at https://docs.abstractions.no/form-protection.
