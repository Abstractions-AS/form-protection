# Abstractions.Components.FormProtection.Turnstile

Cloudflare Turnstile as the provider of `Abstractions.Components.FormProtection`, in place of its proof of work: Cloudflare's
widget in the protected form, which runs its checks in the background, usually with nothing for the person to do, sometimes with a checkbox. This
package has the widget, which `<FormProtection />` renders by itself; the server's half, which verifies the widget's token with Cloudflare, is
`Abstractions.Components.FormProtection.Turnstile.Server`.

## Installing

```text
dotnet add package Abstractions.Components.FormProtection.Turnstile.Server
```

For .NET 9, 10 and 11. The server's package brings this one; add this one to a WebAssembly client with a protected form, and register the widget in
the client's `Program.cs`:

```csharp
builder.Services.AddFormProtectionClient().AddTurnstile();
```

The widget needs no settings in the browser: its site key comes with the form's ticket.

## The pages do not change

A form has `<FormProtection />`, with the proof of work or with Turnstile: the server's registration chooses the provider
(`AddFormProtection().AddTurnstile()`), and the form's fields, its token and the server's `IFormProtectionVerifier` are the same.

## What a site takes on

A third party, which the proof of work does not have: the person's browser talks to Cloudflare, and the server sends Cloudflare the person's IP
address, which a site's privacy statement says. A site with a Content Security Policy allows `https://challenges.cloudflare.com` in `script-src` and
`frame-src`. The documentation is at https://docs.abstractions.no/form-protection.
