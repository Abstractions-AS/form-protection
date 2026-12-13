# Abstractions.Components.FormProtection.HCaptcha.Server

The server's half of hCaptcha as the provider of `Abstractions.Components.FormProtection`: it gives each form's ticket the widget's
mode and site key, and verifies the widget's token with hCaptcha's `siteverify`, with the secret key, which stays on the server. A token passes when
hCaptcha says it is valid, for the site's site key, and on the site's own host. The ticket, the honeypot fields and the minimum time to fill in the form
apply as with the proof of work.

## Installing

```text
dotnet add package Abstractions.Components.FormProtection.HCaptcha.Server
```

For .NET 9, 10 and 11, in the server's project. Add the site in hCaptcha's dashboard, with its hostnames, and put its keys in the configuration's
section `FormProtection:HCaptcha`, the secret key in the app's secrets, not in its code:

```json
{
  "FormProtection": {
    "HCaptcha": {
      "SiteKey": "a1b2c3d4-…",
      "SecretKey": "from the app's secrets",
      "Mode": "Checkbox"
    }
  }
}
```

In `Program.cs`:

```csharp
using Abstractions.Components;

builder.Services.AddFormProtection().AddHCaptcha();
```

## The checkbox, or invisible

`Mode` is `Checkbox` (the default), hCaptcha's checkbox in the form, or `Invisible`: nothing until the form is sent, when hCaptcha runs, with its
notice beneath the form's fields, as its terms require. The mode is the app's, for every form.

## When hCaptcha does not answer

A token that hCaptcha does not verify in time (`HCaptchaOptions.Timeout`, 5 seconds) is `ProviderUnavailable`, and keys it refuses
`ProviderMisconfigured`. The form protection's settings say whether such a post passes: by default it does, with the reason, so that an outage loses no
person's post; `AllowWhenProviderUnavailable` set to `false` takes it for spam.

## The host

The token must come from a widget on the request's host. Behind a reverse proxy, forward the headers (`UseForwardedHeaders`), so that the request's
host is the site's. A form whose server is on another host than its page sets `HCaptchaOptions.Hostnames`. The documentation is at
https://docs.abstractions.no/form-protection.
