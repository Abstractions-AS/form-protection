---
order: 30
summary: hCaptcha as a form's provider - hCaptcha's checkbox or its invisible widget in the form, sometimes with a picture puzzle, and its token verified with hCaptcha on the server.
render: static
---
# hCaptcha

<!-- navigation -->
[Form protection](../index.md) › [Providers](index.md) › hCaptcha
<!-- /navigation -->

**hCaptcha** checks that a person fills in the form, with a free plan: a widget in the form gives a token, sometimes after a picture puzzle, which the
server asks hCaptcha to verify. `FormProtection` renders the widget itself, so **the pages do not change** when an app takes hCaptcha as its provider.

The example is a static form of hCaptcha on this site, whose other forms have the proof of work, with the site's own keys. hCaptcha refuses them on
a developer's machine (`localhost`), where the widget says so: a site that runs there uses hCaptcha's test keys, below, or a name of its own for
`127.0.0.1` in the hosts file, among the site key's domains.

<!-- example: Components/FormProtectionHCaptcha -->
```razor
@* A static form protected by hCaptcha, on a site whose default is the proof of work: the form names its provider, and the server verifies the post
   with it, with hCaptcha; the line beneath shows what the form protection said. The widget's mode is
   the site's setting: the invisible one shows hCaptcha's notice, with Bulma's classes (NoticeClass). *@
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
    <EditForm Model="Model" FormName="form-protection-hcaptcha" OnValidSubmit="SendAsync" Enhance>
        <DataAnnotationsValidator />
        <div class="field">
            <label class="label" for="form-protection-hcaptcha-name">Name</label>
            <InputText id="form-protection-hcaptcha-name" class="input" autocomplete="name" @bind-Value="Model.Name" />
            <ValidationMessage For="() => Model.Name" class="help is-danger" />
        </div>
        <div class="field">
            <label class="label" for="form-protection-hcaptcha-text">Message</label>
            <InputTextArea id="form-protection-hcaptcha-text" class="textarea" @bind-Value="Model.Text" />
            <ValidationMessage For="() => Model.Text" class="help is-danger" />
        </div>
        <FormProtection Provider="hcaptcha" ErrorClass="notification is-danger" NoticeClass="help" />
        <button type="submit" class="button is-primary">Send</button>
    </EditForm>
}

@code {
    private bool sent;
    private FormProtectionResult verdict;

    [SupplyParameterFromForm(FormName = "form-protection-hcaptcha")]
    private ContactMessage Model { get; set; }

    protected override void OnInitialized()
        => Model ??= new();

    private async Task SendAsync()
    {
        // the form's provider, so that a ticket of the site's default, the proof of work, does not pass for this form
        verdict = Services.GetService<IFormProtectionVerifier>() is { } verifier ? await verifier.ForProvider("hcaptcha").VerifyAsync() : null;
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
- [When hCaptcha does not answer](#when-hcaptcha-does-not-answer)
- [What the server checks](#what-the-server-checks)
- [What a site takes on](#what-a-site-takes-on)
<!-- /navigation -->

## Setting it up

In hCaptcha's dashboard, add a site with its hostnames, and put its keys in the configuration's section `FormProtection:HCaptcha`, the secret key in
the app's secrets, not in its code:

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

On the server, add hCaptcha to the form protection. It becomes the provider of every form:

```csharp
builder.Services.AddFormProtection().AddHCaptcha();
```

A WebAssembly client with a protected form registers the widget, which needs no settings: its mode and site key come with the form's ticket.

```csharp
builder.Services.AddFormProtectionClient().AddHCaptcha();
```

To keep the proof of work for most forms and have hCaptcha for some, as this site does, see
[using more than one provider](using-more-than-one-provider.md).

## What the person sees

`HCaptchaOptions.Mode` says how the widget shows, in every form of the app:

| Mode | What the person sees |
| --- | --- |
| `Checkbox` (the default) | hCaptcha's checkbox in the form, which they tick before they send it, with a puzzle when hCaptcha is not sure |
| `Invisible` | Nothing until they send the form: hCaptcha runs then, with a puzzle when it is not sure, and the form is sent when they have answered it |

On hCaptcha's free plan, both often show a puzzle; the invisible widget moves it from the form to the moment it is sent. The puzzle opens over the
page, as hCaptcha's own does: beside the checkbox, or in the middle of the window for the invisible widget and on a narrow screen; the form beneath
it does not move. A click beside the puzzle, or Escape, closes it. A person who closes the puzzle stays on the form, and the next send asks again.

**The invisible widget shows hCaptcha's notice**, as its terms require when nothing in the form names hCaptcha: "This site is protected by hCaptcha
and its Privacy Policy and Terms of Service apply", with the links, in a `<p class="form-protection-notice">` beneath the form's fields.
`FormProtection`'s `NoticeClass` adds the site's classes to it, as `NoticeClass="help"` with Bulma; a site that writes the notice itself, in its own
words or language, hides the class `form-protection-notice`.

## In an interactive form

An interactive form of hCaptcha is as [an interactive form](../interactive-forms.md) of the proof of work: `GetTokenAsync()` waits for the widget's
token, and the invisible widget runs then. Its example is [on that page](../interactive-forms.md#with-hcaptcha).

## When hCaptcha does not answer

The server asks hCaptcha's `siteverify` with each post, and waits for it at most `HCaptchaOptions.Timeout` (5 seconds). A post whose token hCaptcha
does not verify in time, or that it answers with an error of its own, has the reason `ProviderUnavailable`; keys that hCaptcha refuses,
`ProviderMisconfigured`, logged as an error. The site's settings say whether such a post passes
([results and settings](../results-and-settings.md#when-a-service-does-not-answer)).

## What the server checks

A token passes when hCaptcha says it is valid, for this site:

- **The site key**: the server sends the ticket's site key with the token, so that a token of another site's widget fails. hCaptcha binds a token to
  nothing more of the form: it has no data of the ticket's, as Turnstile has. Its own rules do more: a token is used once, and expires after 2 minutes.
- **The host**: the widget must have run on the request's host. Behind a reverse proxy, forward the headers (`UseForwardedHeaders`), so that the
  request's host is the site's. A form whose server is on another host than its page sets `HCaptchaOptions.Hostnames`. When hCaptcha answers without
  the host, as it may under load, the host is not checked.

**hCaptcha's test keys** (site key `10000000-ffff-ffff-ffff-000000000001`, secret key `0x0000000000000000000000000000000000000000`) pass the test
token, for any site key and on any host: the server skips the host for them, and logs a warning. A site with the test keys is not protected.

## What a site takes on

A third party: the person's browser loads hCaptcha's script and talks to hCaptcha, and the server sends hCaptcha the person's IP address with the
token. A site's privacy statement says so. A site with a Content Security Policy allows `https://hcaptcha.com` and `https://*.hcaptcha.com` in
`script-src`, `frame-src`, `style-src` and `connect-src`.

<!-- navigation -->
---

[‹ Previous: Turnstile](turnstile.md) · [Up: Providers](index.md) · [Next: Friendly Captcha ›](friendly-captcha.md)
<!-- /navigation -->
