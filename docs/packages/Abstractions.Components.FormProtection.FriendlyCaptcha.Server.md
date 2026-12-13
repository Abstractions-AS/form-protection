# Abstractions.Components.FormProtection.FriendlyCaptcha.Server

The server's half of Friendly Captcha as the provider of `Abstractions.Components.FormProtection`: it gives each form's ticket the
widget's endpoint and site key, and verifies the widget's solution with Friendly Captcha's `siteverify` (v2), with the account's API key, which stays
on the server. A solution passes when Friendly Captcha says it is valid, for the site's site key, and from the site's own host. The ticket, the
honeypot fields and the minimum time to fill in the form apply as with the proof of work.

## Installing

```text
dotnet add package Abstractions.Components.FormProtection.FriendlyCaptcha.Server
```

For .NET 9, 10 and 11, in the server's project. Create an application in Friendly Captcha's dashboard for its site key, and an API key, and put them
in the configuration's section `FormProtection:FriendlyCaptcha`, the API key in the app's secrets, not in its code:

```json
{
  "FormProtection": {
    "FriendlyCaptcha": {
      "SiteKey": "FC…",
      "ApiKey": "from the app's secrets"
    }
  }
}
```

In `Program.cs`:

```csharp
using Abstractions.Components;

builder.Services.AddFormProtection().AddFriendlyCaptcha();
```

`Endpoint` set to `Eu` uses Friendly Captcha's servers in the EU only, for the widget's puzzles and the verifying alike, which its paid plans have.

## When Friendly Captcha does not answer

A solution that Friendly Captcha does not verify in time (`FriendlyCaptchaOptions.Timeout`, 5 seconds), or that it answers with an error of its own,
is `ProviderUnavailable`, and keys it refuses `ProviderMisconfigured`. The form protection's settings say whether such a post passes: by default it
does, with the reason, as Friendly Captcha recommends, so that an outage loses no person's post; `AllowWhenProviderUnavailable` set to `false` takes it
for spam.

## The host

The solution must come from a widget on the request's host. Behind a reverse proxy, forward the headers (`UseForwardedHeaders`), so that the request's
host is the site's. A form whose server is on another host than its page sets `FriendlyCaptchaOptions.Hostnames`. The documentation is at
https://docs.abstractions.no/form-protection.
