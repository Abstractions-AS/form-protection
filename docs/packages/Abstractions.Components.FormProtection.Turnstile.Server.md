# Abstractions.Components.FormProtection.Turnstile.Server

The server's half of Cloudflare Turnstile as the provider of `Abstractions.Components.FormProtection`: it gives each form's ticket
the widget's site key, and verifies the widget's token with Cloudflare's `siteverify`, with the secret key, which stays on the server. A token
passes when Cloudflare says it is valid, for the form protection's action, for the form's ticket, and on the site's own host. The ticket, the
honeypot fields and the minimum time to fill in the form apply as with the proof of work.

## Installing

```text
dotnet add package Abstractions.Components.FormProtection.Turnstile.Server
```

For .NET 9, 10 and 11, in the server's project. Add a widget to the site in Cloudflare's dashboard (Turnstile), with the site's hostnames, and put its
keys in the configuration's section `FormProtection:Turnstile`, the secret key in the app's secrets, not in its code:

```json
{
  "FormProtection": {
    "Turnstile": {
      "SiteKey": "0x4AAAAAAA…",
      "SecretKey": "from the app's secrets"
    }
  }
}
```

In `Program.cs`:

```csharp
using Abstractions.Components;

builder.Services.AddFormProtection().AddTurnstile();
```

## When Cloudflare does not answer

A token that Cloudflare does not verify in time (`TurnstileOptions.Timeout`, 5 seconds) is `ProviderUnavailable`, and a secret key it refuses
`ProviderMisconfigured`. The form protection's settings say whether such a post passes: by default it does, with the reason, so that an outage loses no
person's post; `AllowWhenProviderUnavailable` set to `false` takes it for spam.

## The host

The token must come from a widget on the request's host. Behind a reverse proxy, forward the headers (`UseForwardedHeaders`), so that the request's
host is the site's. A form whose server is on another host than its page sets `TurnstileOptions.Hostnames`. The documentation is at
https://docs.abstractions.no/form-protection.
