# Abstractions.Components.FormProtection.ReCaptcha.Server

The server's half of Google reCAPTCHA v3 as the provider of `Abstractions.Components.FormProtection`: it gives each form's ticket
the site key, and verifies the token with reCAPTCHA's `siteverify`, with the secret key, which stays on the server. A token passes when Google says it
is valid, for the form protection's action, on the site's own host, with a score of at least the site's minimum. The ticket, the honeypot fields and
the minimum time to fill in the form apply as with the proof of work.

## Installing

```text
dotnet add package Abstractions.Components.FormProtection.ReCaptcha.Server
```

For .NET 9, 10 and 11, in the server's project. Create a key of reCAPTCHA v3 ("score based") in Google's admin console, with the site's domains, and
put its site key and secret key (the legacy secret key, for a key of Google Cloud) in the configuration's section `FormProtection:ReCaptcha`, the
secret key in the app's secrets, not in its code:

```json
{
  "FormProtection": {
    "ReCaptcha": {
      "SiteKey": "6L…",
      "SecretKey": "from the app's secrets",
      "MinimumScore": 0.5
    }
  }
}
```

In `Program.cs`:

```csharp
using Abstractions.Components;

builder.Services.AddFormProtection().AddReCaptcha();
```

## The score

Google scores each visit from 0.0 (a tool, very likely) to 1.0 (a person, very likely). A post below `MinimumScore` (0.5, Google's default) is spam,
with the reason `LowScore`, which the site's log tells apart from a token that is not valid.

## When Google does not answer

A token that Google does not verify in time (`ReCaptchaOptions.Timeout`, 5 seconds) is `ProviderUnavailable`, and a secret key it refuses
`ProviderMisconfigured`. Over its free quota, Google answers every token with a fixed score of 0.9: that is `ProviderUnavailable` too, as the score
means nothing then. The form protection's settings say whether such a post passes: by default it does, with the reason, so that an outage loses no
person's post; `AllowWhenProviderUnavailable` set to `false` takes it for spam. The documentation is at
https://docs.abstractions.no/form-protection.
