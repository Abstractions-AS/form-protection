---
order: 20
summary: Cloudflare Turnstile as a form's provider - Cloudflare's widget in the form, usually with nothing for the person to do, and its token verified with Cloudflare on the server.
render: static
---
# Turnstile

<!-- navigation -->
[Form protection](../index.md) › [Providers](index.md) › Turnstile
<!-- /navigation -->

**Turnstile** is Cloudflare's check that a person fills in the form, free, and without Cloudflare hosting the site: a widget in the form runs its
checks in the background, and gives a token, which the server asks Cloudflare to verify. `FormProtection` renders the widget itself, so **the pages
do not change** when an app takes Turnstile as its provider.

The example is a static form of Turnstile on this site, whose other forms have the proof of work, with the site's own keys.

<!-- example: Components/FormProtectionTurnstile -->
```razor
@* A static form protected by Cloudflare Turnstile, on a site whose default is the proof of work: the form names its provider, and the server verifies
   the post with it, with Cloudflare; the line beneath shows what the form protection said. *@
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
    <EditForm Model="Model" FormName="form-protection-turnstile" OnValidSubmit="SendAsync" Enhance>
        <DataAnnotationsValidator />
        <div class="field">
            <label class="label" for="form-protection-turnstile-name">Name</label>
            <InputText id="form-protection-turnstile-name" class="input" autocomplete="name" @bind-Value="Model.Name" />
            <ValidationMessage For="() => Model.Name" class="help is-danger" />
        </div>
        <div class="field">
            <label class="label" for="form-protection-turnstile-text">Message</label>
            <InputTextArea id="form-protection-turnstile-text" class="textarea" @bind-Value="Model.Text" />
            <ValidationMessage For="() => Model.Text" class="help is-danger" />
        </div>
        <FormProtection Provider="turnstile" ErrorClass="notification is-danger" />
        <button type="submit" class="button is-primary">Send</button>
    </EditForm>
}

@code {
    private bool sent;
    private FormProtectionResult verdict;

    [SupplyParameterFromForm(FormName = "form-protection-turnstile")]
    private ContactMessage Model { get; set; }

    protected override void OnInitialized()
        => Model ??= new();

    private async Task SendAsync()
    {
        // the form's provider, so that a ticket of the site's default, the proof of work, does not pass for this form
        verdict = Services.GetService<IFormProtectionVerifier>() is { } verifier ? await verifier.ForProvider("turnstile").VerifyAsync() : null;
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
- [In an interactive form](#in-an-interactive-form)
- [When Cloudflare does not answer](#when-cloudflare-does-not-answer)
- [What the server checks](#what-the-server-checks)
- [What a site takes on](#what-a-site-takes-on)
<!-- /navigation -->

## Setting it up

In Cloudflare's dashboard, add a Turnstile widget with the site's hostnames, and put its keys in the configuration's section
`FormProtection:Turnstile`, the secret key in the app's secrets, not in its code:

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

On the server, add Turnstile to the form protection. It becomes the provider of every form:

```csharp
builder.Services.AddFormProtection().AddTurnstile();
```

A WebAssembly client with a protected form registers the widget, which needs no settings: its site key comes with the form's ticket.

```csharp
builder.Services.AddFormProtectionClient().AddTurnstile();
```

To keep the proof of work for most forms and have Turnstile for some, as this site does, see
[using more than one provider](using-more-than-one-provider.md).

## What the person sees

Cloudflare's widget in the form, beneath its fields, which runs its checks when the page loads, usually with nothing for the person to do, and
sometimes with a checkbox to tick, as Cloudflare decides for the visit. A form sent before the widget has its token waits for it. The token expires
after 5 minutes, when the widget gets a new one.

## In an interactive form

An interactive form of Turnstile is as [an interactive form](../interactive-forms.md) of the proof of work: `GetTokenAsync()` waits for the widget's
token. Its example is [on that page](../interactive-forms.md#with-turnstile).

## When Cloudflare does not answer

The server asks Cloudflare's `siteverify` with each post, and waits for it at most `TurnstileOptions.Timeout` (5 seconds). A post whose token Cloudflare
does not verify in time, or that it answers with an error of its own, has the reason `ProviderUnavailable`; a secret key that Cloudflare refuses,
`ProviderMisconfigured`, logged as an error. The site's settings say whether such a post passes
([results and settings](../results-and-settings.md#when-a-service-does-not-answer)).

## What the server checks

A token passes when Cloudflare says it is valid, and it is the token of this site's widget, for this form:

- **The action**: the widget's is `form-protection`.
- **The ticket**: the widget gets a random value of the ticket, which Cloudflare gives back with the token. It binds the token to the ticket weakly, as
  the value is in the page; Cloudflare's own rules do more: a token is used once, and expires after 5 minutes.
- **The host**: the widget must have run on the request's host, so that a token solved on another site with the site key fails. Behind a reverse
  proxy, forward the headers (`UseForwardedHeaders`), so that the request's host is the site's. A form whose server is on another host than its page
  sets `TurnstileOptions.Hostnames`.

**Cloudflare's test keys** answer without the action, the ticket's value and the host, and pass every token: the server skips these checks for them,
and logs a warning. A site with the test keys is not protected.

## What a site takes on

A third party: the person's browser loads Cloudflare's script and talks to Cloudflare, and the server sends Cloudflare the person's IP address with the
token. A site's privacy statement says so. A site with a Content Security Policy allows `https://challenges.cloudflare.com` in `script-src` and
`frame-src`.

<!-- navigation -->
---

[‹ Previous: Proof of work](proof-of-work.md) · [Up: Providers](index.md) · [Next: hCaptcha ›](hcaptcha.md)
<!-- /navigation -->
