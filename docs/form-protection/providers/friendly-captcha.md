---
order: 40
summary: Friendly Captcha as a form's provider - its widget solves a puzzle in the browser when the person starts on the form, usually with nothing for them to do, and the server verifies the solution with Friendly Captcha.
render: static
---
# Friendly Captcha

<!-- navigation -->
[Form protection](../index.md) › [Providers](index.md) › Friendly Captcha
<!-- /navigation -->

**Friendly Captcha** checks that a form is filled in by a browser that did the work a person's does: its widget solves a puzzle in the background when
the person starts on the form, with no picture to pick, and the server asks Friendly Captcha to verify the solution. `FormProtection` renders the
widget itself, so **the pages do not change** when an app takes Friendly Captcha as its provider.

The example is a static form of Friendly Captcha on this site, whose other forms have the proof of work. It has the site's own keys: Friendly
Captcha has no test keys.

<!-- example: Components/FormProtectionFriendlyCaptcha -->
```razor
@* A static form protected by Friendly Captcha, on a site whose default is the proof of work: the form names its provider, and the server verifies
   the post with it. The widget solves its puzzle when the person starts on the form, with nothing for them to do; the line beneath shows what the form
   protection said. *@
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
    <EditForm Model="Model" FormName="form-protection-friendly-captcha" OnValidSubmit="SendAsync" Enhance>
        <DataAnnotationsValidator />
        <div class="field">
            <label class="label" for="form-protection-friendly-captcha-name">Name</label>
            <InputText id="form-protection-friendly-captcha-name" class="input" autocomplete="name" @bind-Value="Model.Name" />
            <ValidationMessage For="() => Model.Name" class="help is-danger" />
        </div>
        <div class="field">
            <label class="label" for="form-protection-friendly-captcha-text">Message</label>
            <InputTextArea id="form-protection-friendly-captcha-text" class="textarea" @bind-Value="Model.Text" />
            <ValidationMessage For="() => Model.Text" class="help is-danger" />
        </div>
        <FormProtection Provider="friendly-captcha" ErrorClass="notification is-danger" />
        <button type="submit" class="button is-primary">Send</button>
    </EditForm>
}

@code {
    private bool sent;
    private FormProtectionResult verdict;

    [SupplyParameterFromForm(FormName = "form-protection-friendly-captcha")]
    private ContactMessage Model { get; set; }

    protected override void OnInitialized()
        => Model ??= new();

    private async Task SendAsync()
    {
        // the form's provider, so that a ticket of the site's default, the proof of work, does not pass for this form
        verdict = Services.GetService<IFormProtectionVerifier>() is { } verifier ? await verifier.ForProvider("friendly-captcha").VerifyAsync() : null;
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
- [When Friendly Captcha does not answer](#when-friendly-captcha-does-not-answer)
- [What the server checks](#what-the-server-checks)
- [What a site takes on](#what-a-site-takes-on)
<!-- /navigation -->

## Setting it up

In Friendly Captcha's dashboard, create an application for the site, whose **site key** (`FC…`) is shown under its name, and an **API key**, which
is shown once, when it is created, and verifies the solutions of every application of the account. Put them in the configuration's section
`FormProtection:FriendlyCaptcha`, the API key in the app's secrets, not in its code:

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

On the server, add Friendly Captcha to the form protection. It becomes the provider of every form:

```csharp
builder.Services.AddFormProtection().AddFriendlyCaptcha();
```

A WebAssembly client with a protected form registers the widget, which needs no settings: its endpoint and site key come with the form's ticket.

```csharp
builder.Services.AddFormProtectionClient().AddFriendlyCaptcha();
```

To keep the proof of work for most forms and have Friendly Captcha for some, as this site does, see
[using more than one provider](using-more-than-one-provider.md).

**The EU endpoint**: `FriendlyCaptchaOptions.Endpoint` set to `Eu` has the widget get its puzzles from, and the server verify its solutions with,
Friendly Captcha's servers in the EU only, so that the person's IP address does not leave it. Friendly Captcha's paid plans have it.

## What the person sees

Friendly Captcha's widget in the form, beneath its fields. It starts when the person focuses the form, and solves its puzzle in the background, in the
browser. Friendly Captcha's dashboard decides whether the widget then asks for a click ("I am human") before it gives its solution: in its default
mode it decides for each visit. A form sent before the widget has started starts it, and waits for the solution.

## In an interactive form

An interactive form of Friendly Captcha is as [an interactive form](../interactive-forms.md) of the proof of work: `GetTokenAsync()` waits for the
widget's solution, and starts the widget if the person has not focused the form. Its example is
[on that page](../interactive-forms.md#with-friendly-captcha).

## When Friendly Captcha does not answer

The server asks Friendly Captcha's `siteverify` with each post, and waits for it at most `FriendlyCaptchaOptions.Timeout` (5 seconds). A post whose
solution Friendly Captcha does not verify in time, or that it answers with an error of its own, has the reason `ProviderUnavailable`; keys that it
refuses (the API key, or the site key), `ProviderMisconfigured`, logged as an error. The site's settings say whether such a post passes
([results and settings](../results-and-settings.md#when-a-service-does-not-answer)); Friendly Captcha recommends letting it through, as the default
does.

## What the server checks

A solution passes when Friendly Captcha says it is valid, for this site:

- **The site key**: the server sends the ticket's site key with the solution, so that a solution of another site's widget fails. Friendly Captcha binds
  a solution to nothing more of the form: it has no data of the ticket's. Its own rules do more: a solution is used once, and expires.
- **The origin**: the widget must have run on the request's host. Behind a reverse proxy, forward the headers (`UseForwardedHeaders`), so that the
  request's host is the site's. A form whose server is on another host than its page sets `FriendlyCaptchaOptions.Hostnames`. When Friendly Captcha
  answers without the origin, the host is not checked.

Friendly Captcha has no test keys: a site tries it with its own, and its tests mock `siteverify`, as Friendly Captcha suggests.

## What a site takes on

A third party: the person's browser talks to Friendly Captcha's API, whose frames the widget is. The server sends Friendly Captcha the solution, and
not the person's IP address. A site's privacy statement says so. Friendly Captcha's SDK is bundled in the package's script, unchanged, under MPL-2.0,
whose notice is in the package's `THIRD-PARTY-NOTICES.md`, and beside the script. A site with a Content Security Policy allows
`https://global.frcapi.com` (or `https://eu.frcapi.com` with the EU endpoint) in `frame-src` and `connect-src`.

<!-- navigation -->
---

[‹ Previous: hCaptcha](hcaptcha.md) · [Up: Providers](index.md) · [Next: reCAPTCHA v3 ›](recaptcha.md)
<!-- /navigation -->
