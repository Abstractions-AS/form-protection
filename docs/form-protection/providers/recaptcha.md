---
order: 50
summary: Google reCAPTCHA v3 as a form's provider - it scores the visit when the form is sent, with nothing for the person to do, and the server verifies the token and its score with Google.
render: static
---
# reCAPTCHA v3

<!-- navigation -->
[Form protection](../index.md) › [Providers](index.md) › reCAPTCHA v3
<!-- /navigation -->

**reCAPTCHA v3** is Google's: it shows nothing to answer, and scores the visit, from 0.0 (a tool, very likely) to 1.0 (a person, very likely), when
the form is sent. `FormProtection` renders it itself, so **the pages do not change** when an app takes reCAPTCHA as its provider.

The example is a static form of reCAPTCHA on this site, whose other forms have the proof of work. It has the site's own keys: reCAPTCHA v3 has no
test keys.

<!-- example: Components/FormProtectionReCaptcha -->
```razor
@* A static form protected by reCAPTCHA v3, on a site whose default is the proof of work: the form names its provider, and the server verifies the
   post with it. reCAPTCHA scores the visit when the form is sent, with nothing for the person to do; the line beneath shows what the form protection
   said, a score too low included. *@
@using System.ComponentModel.DataAnnotations
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.Extensions.DependencyInjection
@inject IServiceProvider Services

@if (sent)
{
    <p class="notification is-success">Thank you: the message is sent.</p>
    <p data-verdict>The form protection said: @(verdict?.ToString() ?? "nothing, as this site does not verify posts")</p>
}
else
{
    <EditForm Model="Model" FormName="form-protection-recaptcha" OnValidSubmit="SendAsync" Enhance>
        <DataAnnotationsValidator />
        <div class="field">
            <label class="label" for="form-protection-recaptcha-name">Name</label>
            <InputText id="form-protection-recaptcha-name" class="input" autocomplete="name" @bind-Value="Model.Name" />
            <ValidationMessage For="() => Model.Name" class="help is-danger" />
        </div>
        <div class="field">
            <label class="label" for="form-protection-recaptcha-text">Message</label>
            <InputTextArea id="form-protection-recaptcha-text" class="textarea" @bind-Value="Model.Text" />
            <ValidationMessage For="() => Model.Text" class="help is-danger" />
        </div>
        <FormProtection Provider="recaptcha" ErrorClass="notification is-danger" />
        <button type="submit" class="button is-primary">Send</button>
    </EditForm>
}

@code {
    private bool sent;
    private FormProtectionResult verdict;

    [SupplyParameterFromForm(FormName = "form-protection-recaptcha")]
    private ContactMessage Model { get; set; }

    protected override void OnInitialized()
        => Model ??= new();

    private async Task SendAsync()
    {
        // the form's provider, so that a ticket of the site's default, the proof of work, does not pass for this form
        verdict = Services.GetService<IFormProtectionVerifier>() is { } verifier ? await verifier.ForProvider("recaptcha").VerifyAsync() : null;
        sent = true;
    }

    public sealed class ContactMessage
    {
        [Required(ErrorMessage = "Your name, please")]
        public string Name { get; set; }

        [Required(ErrorMessage = "A message, please")]
        public string Text { get; set; }
    }
}
```

<!-- navigation -->
**On this page**

- [Setting it up](#setting-it-up)
- [What the person sees](#what-the-person-sees)
- [The score](#the-score)
- [In an interactive form](#in-an-interactive-form)
- [When Google does not answer](#when-google-does-not-answer)
- [What the server checks](#what-the-server-checks)
- [What a site takes on](#what-a-site-takes-on)
<!-- /navigation -->

## Setting it up

In Google's admin console (`https://www.google.com/recaptcha/admin/create`), create a key of reCAPTCHA v3 ("score based") with the site's domains
(`localhost` too, for a key that runs on a developer's machine; Google advises a key of its own for that), and put its site key and secret key in the
configuration's section `FormProtection:ReCaptcha`, the secret key in the app's secrets, not in its code. A key of Google Cloud has a legacy secret
key, under the key's details, Integration, which is the one:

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

On the server, add reCAPTCHA to the form protection. It becomes the provider of every form:

```csharp
builder.Services.AddFormProtection().AddReCaptcha();
```

A WebAssembly client with a protected form registers it, which needs no settings: its site key comes with the form's ticket.

```csharp
builder.Services.AddFormProtectionClient().AddReCaptcha();
```

To keep the proof of work for most forms and have reCAPTCHA for some, as this site does, see
[using more than one provider](using-more-than-one-provider.md).

## What the person sees

Nothing to answer: reCAPTCHA's badge in the form, beneath its fields, with Google's terms, where reCAPTCHA puts a key's errors too (a domain the key
does not have, as `localhost`). When the form is sent, the browser asks Google for a token for the action `form_protection`, as Google recommends, so
that the token is fresh: it lasts two minutes, and is used once. The form waits for the moment it takes, and the next send gets a new one.

## The score

Google scores each visit from 0.0 (a tool, very likely) to 1.0 (a person, very likely). A post below `ReCaptchaOptions.MinimumScore` (0.5, Google's
default) is spam, with the reason `LowScore`, which a site's log tells apart from a token that is not valid. Google advises watching the scores in its
admin console before raising the minimum.

## In an interactive form

An interactive form of reCAPTCHA is as [an interactive form](../interactive-forms.md) of the proof of work: `GetTokenAsync()` asks Google for the
token, and waits for it. Its example is [on that page](../interactive-forms.md#with-recaptcha-v3).

## When Google does not answer

The server asks reCAPTCHA's `siteverify` with each post, and waits for it at most `ReCaptchaOptions.Timeout` (5 seconds). A post whose token Google
does not verify in time, or that it answers with an error of its own, has the reason `ProviderUnavailable`; a secret key that Google refuses, or an
answer without a score, as a key of reCAPTCHA v2 gives, `ProviderMisconfigured`, logged as an error. **Over its free quota**, Google answers every token
with a fixed score of 0.9, and says so: that is `ProviderUnavailable` too, as the score means nothing then. The site's settings say whether such a
post passes ([results and settings](../results-and-settings.md#when-a-service-does-not-answer)).

## What the server checks

A token passes when Google says it is valid, for this form:

- **The action**: `form_protection`, the one the browser asks for.
- **The host**: the token must come from the request's host. Behind a reverse proxy, forward the headers (`UseForwardedHeaders`), so that the request's
  host is the site's. A form whose server is on another host than its page sets `ReCaptchaOptions.Hostnames`.
- **The score**: at least the minimum.

reCAPTCHA binds a token to nothing of the ticket's. reCAPTCHA v3 has no test keys: a site tries it with a key of its own, as Google advises.

## What a site takes on

A third party: the person's browser loads Google's script and talks to Google, which sets a cookie (`_GRECAPTCHA`), and the server sends Google the
person's IP address with the token. A site's privacy statement says so. The badge, with Google's terms, stays in the form: Google allows hiding it only
with its text in the form instead. A site with a Content Security Policy allows `https://www.google.com/recaptcha/` and
`https://www.gstatic.com/recaptcha/` in `script-src`, and `https://www.google.com/recaptcha/` in `frame-src`, which the badge is.

<!-- navigation -->
---

[‹ Previous: Friendly Captcha](friendly-captcha.md) · [Up: Providers](index.md) · [Next: Using more than one provider ›](using-more-than-one-provider.md)
<!-- /navigation -->
