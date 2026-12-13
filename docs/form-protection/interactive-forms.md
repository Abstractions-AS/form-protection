---
order: 30
summary: Protecting an interactive form in Blazor Server, WebAssembly or Auto, which sends a token with its request for the server to verify - with the proof of work, and with each service's provider.
---
# Interactive forms

<!-- navigation -->
[Form protection](index.md) › Interactive forms
<!-- /navigation -->

An interactive form does not post its fields: its handler runs in the component, and calls the site's server itself. `FormProtection` gives it a
**token**, with the ticket, the answer and the honeypot fields, which the form sends with its request, and the server verifies before it acts. The
example is one, protected by the proof of work; how a form is protected is on [protecting a form](protecting-a-form.md).

<!-- example: Components/FormProtectionInteractive -->
```razor
@* An interactive form, protected by FormProtection: the form gets a token, which the site sends with its request, and its server verifies. In Blazor
   Server the verifier is at hand (AddFormProtection()), and the line beneath shows what it said; in WebAssembly, the site's API has it. *@
@using System.ComponentModel.DataAnnotations
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.Extensions.DependencyInjection
@inject IServiceProvider Services

<EditForm Model="model" OnValidSubmit="SendAsync">
    <DataAnnotationsValidator />
    <div class="field">
        <label class="label" for="form-protection-interactive-name">Name</label>
        <InputText id="form-protection-interactive-name" class="input" @bind-Value="model.Name" />
        <ValidationMessage For="() => model.Name" class="help is-danger" />
    </div>
    <FormProtection @ref="protection" />
    <button type="submit" class="button is-primary" disabled="@sending">Send</button>
</EditForm>

<p data-verdict>@status</p>

@code {
    private readonly ContactMessage model = new();
    private FormProtection protection;
    private bool sending;
    private string status = "Not sent yet.";

    private async Task SendAsync()
    {
        sending = true;
        try
        {
            var token = await protection.GetTokenAsync();

            // the site's API verifies the token on the server, before it acts
            status = Services.GetService<IFormProtectionVerifier>() is { } verifier
                ? $"The form protection said: {await verifier.VerifyAsync(token)}"
                : $"A token of {token.Length} characters, which the site's API verifies on the server.";
        }
        finally
        {
            // the button again, whatever happened: a token that could not be had leaves the form to be sent again
            sending = false;
        }
    }

    public sealed class ContactMessage
    {
        [Required(ErrorMessage = "Your name, please")]
        public string Name { get; set; }
    }
}
```

<!-- navigation -->
**On this page**

- [The token](#the-token)
- [WebAssembly](#webassembly)
- [With Turnstile](#with-turnstile)
- [With hCaptcha](#with-hcaptcha)
- [With Friendly Captcha](#with-friendly-captcha)
- [With reCAPTCHA v3](#with-recaptcha-v3)
<!-- /navigation -->

## The token

```razor
<EditForm Model="model" OnValidSubmit="SendAsync">
    …the form's fields…
    <FormProtection @ref="protection" />
    <button type="submit">Send</button>
</EditForm>

@code {
    private FormProtection protection;

    private async Task SendAsync()
    {
        var token = await protection.GetTokenAsync();
        await Api.SendAsync(model, token);
    }
}
```

`GetTokenAsync` waits for the answer if the browser has not found it yet, then renders a new ticket, so that the next send of the form has its own.
On the server, the site's API verifies the token before it acts, and answers spam as it answers a message it sent:

```csharp
var protection = await verifier.VerifyAsync(request.Token, cancellationToken);
if (protection.IsSpam)
    return Results.Ok();
```

In Blazor Server the handler runs on the server, and can call `IFormProtectionVerifier.VerifyAsync(token)` itself, as the examples do.

## WebAssembly

WebAssembly asks the server for its tickets. The server maps the endpoint, and the client registers the source of the tickets:

```csharp
// the server's Program.cs
builder.Services.AddFormProtection();
app.MapFormProtection();

// the client's Program.cs
builder.Services.AddFormProtectionClient();
```

The endpoint is a `GET` of `_form-protection/ticket`, relative to the app's base address, and is not cached; `MapFormProtection(pattern)` and
`AddFormProtectionClient(path)` move it, together. A page that is prerendered and then runs in WebAssembly renders a ticket on the server, and asks
for a new one when it becomes interactive.

A client whose forms have a service's provider registers its widget too, as `AddFormProtectionClient().AddTurnstile()`.

## With Turnstile

A form of [Turnstile](providers/turnstile.md). This site's default is the proof of work, so the form names its provider, and the server verifies its
token with it (`ForProvider("turnstile")`), as on [using more than one provider](providers/using-more-than-one-provider.md); in an app whose default
is Turnstile, the form is the one above.

<!-- example: Components/FormProtectionTurnstileInteractive -->
```razor
@* An interactive form protected by Cloudflare Turnstile, on a site whose default is the proof of work: the form names its provider, and its token is
   verified with it. In Blazor Server the verifier is at hand, and the line beneath shows what it said; in WebAssembly, the site's API has it. *@
@using System.ComponentModel.DataAnnotations
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.Extensions.DependencyInjection
@inject IServiceProvider Services

<EditForm Model="model" OnValidSubmit="SendAsync">
    <DataAnnotationsValidator />
    <div class="field">
        <label class="label" for="form-protection-turnstile-interactive-name">Name</label>
        <InputText id="form-protection-turnstile-interactive-name" class="input" @bind-Value="model.Name" />
        <ValidationMessage For="() => model.Name" class="help is-danger" />
    </div>
    <FormProtection @ref="protection" Provider="turnstile" ErrorClass="notification is-danger" />
    <button type="submit" class="button is-primary" disabled="@sending">Send</button>
</EditForm>

<p data-verdict>@status</p>

@code {
    private readonly ContactMessage model = new();
    private FormProtection protection;
    private bool sending;
    private string status = "Not sent yet.";

    private async Task SendAsync()
    {
        sending = true;
        try
        {
            var token = await protection.GetTokenAsync();

            // the site's API verifies the token on the server with the form's provider, before it acts
            status = Services.GetService<IFormProtectionVerifier>() is { } verifier
                ? $"The form protection said: {await verifier.ForProvider("turnstile").VerifyAsync(token)}"
                : $"A token of {token.Length} characters, which the site's API verifies on the server.";
        }
        finally
        {
            // the button again, whatever happened: a token that could not be had leaves the form to be sent again
            sending = false;
        }
    }

    public sealed class ContactMessage
    {
        [Required(ErrorMessage = "Your name, please")]
        public string Name { get; set; }
    }
}
```

## With hCaptcha

A form of [hCaptcha](providers/hcaptcha.md), named as the one of Turnstile. With the invisible widget, hCaptcha runs when the form asks for its token
(`GetTokenAsync()`), and the token comes once the person has answered its puzzle, if it shows one.

<!-- example: Components/FormProtectionHCaptchaInteractive -->
```razor
@* An interactive form protected by hCaptcha, on a site whose default is the proof of work: the form names its provider, and its token is verified
   with it. The invisible widget runs when the form asks for its token. In Blazor Server the verifier is at hand, and the line beneath shows what it
   said; in WebAssembly, the site's API has it. *@
@using System.ComponentModel.DataAnnotations
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.Extensions.DependencyInjection
@inject IServiceProvider Services

<EditForm Model="model" OnValidSubmit="SendAsync">
    <DataAnnotationsValidator />
    <div class="field">
        <label class="label" for="form-protection-hcaptcha-interactive-name">Name</label>
        <InputText id="form-protection-hcaptcha-interactive-name" class="input" @bind-Value="model.Name" />
        <ValidationMessage For="() => model.Name" class="help is-danger" />
    </div>
    <FormProtection @ref="protection" Provider="hcaptcha" ErrorClass="notification is-danger" NoticeClass="help" />
    <button type="submit" class="button is-primary" disabled="@sending">Send</button>
</EditForm>

<p data-verdict>@status</p>

@code {
    private readonly ContactMessage model = new();
    private FormProtection protection;
    private bool sending;
    private string status = "Not sent yet.";

    private async Task SendAsync()
    {
        sending = true;
        try
        {
            var token = await protection.GetTokenAsync();

            // the site's API verifies the token on the server with the form's provider, before it acts
            status = Services.GetService<IFormProtectionVerifier>() is { } verifier
                ? $"The form protection said: {await verifier.ForProvider("hcaptcha").VerifyAsync(token)}"
                : $"A token of {token.Length} characters, which the site's API verifies on the server.";
        }
        finally
        {
            // the button again, whatever happened: a token that could not be had leaves the form to be sent again
            sending = false;
        }
    }

    public sealed class ContactMessage
    {
        [Required(ErrorMessage = "Your name, please")]
        public string Name { get; set; }
    }
}
```

## With Friendly Captcha

A form of [Friendly Captcha](providers/friendly-captcha.md), named as the one of Turnstile. The widget solves its puzzle when the person starts on the
form, or at the latest when the form asks for its token.

<!-- example: Components/FormProtectionFriendlyCaptchaInteractive -->
```razor
@* An interactive form protected by Friendly Captcha, on a site whose default is the proof of work: the form names its provider, and its token is
   verified with it. The widget solves its puzzle when the person starts on the form, or at the latest when the form asks for its token. In Blazor
   Server the verifier is at hand, and the line beneath shows what it said; in WebAssembly, the site's API has it. *@
@using System.ComponentModel.DataAnnotations
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.Extensions.DependencyInjection
@inject IServiceProvider Services

<EditForm Model="model" OnValidSubmit="SendAsync">
    <DataAnnotationsValidator />
    <div class="field">
        <label class="label" for="form-protection-friendly-captcha-interactive-name">Name</label>
        <InputText id="form-protection-friendly-captcha-interactive-name" class="input" @bind-Value="model.Name" />
        <ValidationMessage For="() => model.Name" class="help is-danger" />
    </div>
    <FormProtection @ref="protection" Provider="friendly-captcha" ErrorClass="notification is-danger" />
    <button type="submit" class="button is-primary" disabled="@sending">Send</button>
</EditForm>

<p data-verdict>@status</p>

@code {
    private readonly ContactMessage model = new();
    private FormProtection protection;
    private bool sending;
    private string status = "Not sent yet.";

    private async Task SendAsync()
    {
        sending = true;
        try
        {
            var token = await protection.GetTokenAsync();

            // the site's API verifies the token on the server with the form's provider, before it acts
            status = Services.GetService<IFormProtectionVerifier>() is { } verifier
                ? $"The form protection said: {await verifier.ForProvider("friendly-captcha").VerifyAsync(token)}"
                : $"A token of {token.Length} characters, which the site's API verifies on the server.";
        }
        finally
        {
            // the button again, whatever happened: a token that could not be had leaves the form to be sent again
            sending = false;
        }
    }

    public sealed class ContactMessage
    {
        [Required(ErrorMessage = "Your name, please")]
        public string Name { get; set; }
    }
}
```

## With reCAPTCHA v3

A form of [reCAPTCHA v3](providers/recaptcha.md), named as the one of Turnstile. reCAPTCHA scores the visit when the form asks for its token.

<!-- example: Components/FormProtectionReCaptchaInteractive -->
```razor
@* An interactive form protected by reCAPTCHA v3, on a site whose default is the proof of work: the form names its provider, and its token is
   verified with it. reCAPTCHA scores the visit when the form asks for its token. In Blazor Server the verifier is at hand, and the line beneath shows
   what it said; in WebAssembly, the site's API has it. *@
@using System.ComponentModel.DataAnnotations
@using Microsoft.AspNetCore.Components.Forms
@using Microsoft.Extensions.DependencyInjection
@inject IServiceProvider Services

<EditForm Model="model" OnValidSubmit="SendAsync">
    <DataAnnotationsValidator />
    <div class="field">
        <label class="label" for="form-protection-recaptcha-interactive-name">Name</label>
        <InputText id="form-protection-recaptcha-interactive-name" class="input" @bind-Value="model.Name" />
        <ValidationMessage For="() => model.Name" class="help is-danger" />
    </div>
    <FormProtection @ref="protection" Provider="recaptcha" ErrorClass="notification is-danger" />
    <button type="submit" class="button is-primary" disabled="@sending">Send</button>
</EditForm>

<p data-verdict>@status</p>

@code {
    private readonly ContactMessage model = new();
    private FormProtection protection;
    private bool sending;
    private string status = "Not sent yet.";

    private async Task SendAsync()
    {
        sending = true;
        try
        {
            var token = await protection.GetTokenAsync();

            // the site's API verifies the token on the server with the form's provider, before it acts
            status = Services.GetService<IFormProtectionVerifier>() is { } verifier
                ? $"The form protection said: {await verifier.ForProvider("recaptcha").VerifyAsync(token)}"
                : $"A token of {token.Length} characters, which the site's API verifies on the server.";
        }
        finally
        {
            // the button again, whatever happened: a token that could not be had leaves the form to be sent again
            sending = false;
        }
    }

    public sealed class ContactMessage
    {
        [Required(ErrorMessage = "Your name, please")]
        public string Name { get; set; }
    }
}
```

<!-- navigation -->
---

[‹ Previous: Static forms](static-forms.md) · [Up: Form protection](index.md) · [Next: Results and settings ›](results-and-settings.md)
<!-- /navigation -->
