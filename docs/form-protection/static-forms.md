---
order: 20
summary: Protecting a static form, as most contact forms are - the browser posts it, and the server verifies the post where it acts on it.
render: static
---
# Static forms

<!-- navigation -->
[Form protection](index.md) › Static forms
<!-- /navigation -->

A static form is what most contact forms are: the page has no render mode, the browser posts the form, and the server renders the answer, which
Blazor's enhanced navigation puts in the page without reloading it. The example is one, protected by the proof of work; how a form is protected is
on [protecting a form](protecting-a-form.md).

<!-- example: Components/FormProtectionStatic -->
```razor
@* A static form, which the browser posts and Blazor enhances, protected by FormProtection: the server verifies the post where it acts on it, and
   answers a post that is spam as one that was sent. The verifier is the site's (AddFormProtection()); the line beneath shows what it said. *@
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
    <EditForm Model="Model" FormName="form-protection-static" OnValidSubmit="SendAsync" Enhance>
        <DataAnnotationsValidator />
        <div class="field">
            <label class="label" for="form-protection-static-name">Name</label>
            <InputText id="form-protection-static-name" class="input" autocomplete="name" @bind-Value="Model.Name" />
            <ValidationMessage For="() => Model.Name" class="help is-danger" />
        </div>
        <div class="field">
            <label class="label" for="form-protection-static-text">Message</label>
            <InputTextArea id="form-protection-static-text" class="textarea" @bind-Value="Model.Text" />
            <ValidationMessage For="() => Model.Text" class="help is-danger" />
        </div>
        <FormProtection />
        <button type="submit" class="button is-primary">Send</button>
    </EditForm>
}

@code {
    private bool sent;
    private FormProtectionResult verdict;

    [SupplyParameterFromForm(FormName = "form-protection-static")]
    private ContactMessage Model { get; set; }

    protected override void OnInitialized()
        => Model ??= new();

    private async Task SendAsync()
    {
        // the post's own fields, read from the request: spam is answered as sent, and not acted on
        verdict = Services.GetService<IFormProtectionVerifier>() is { } verifier ? await verifier.VerifyAsync() : null;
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

- [Verifying the post](#verifying-the-post)
- [What the person sees](#what-the-person-sees)
<!-- /navigation -->

## Verifying the post

`FormProtection`'s fields are posted with the form, and are not on the form's model: `IFormProtectionVerifier.VerifyAsync()` reads them from the
request that the server handles now, so it is called on the server, while the post is handled, in the page's handler or a service it calls:

```csharp
var protection = await verifier.VerifyAsync(cancellationToken);
```

**Verifying uses the ticket up** once it has read it, a ticket of this site, for the form's provider and not expired, whatever the rest of the result
(a honeypot filled, too fast, a wrong answer): call it once, where the post is acted on. A second call for the same post says `Replayed`. A post
without a ticket, or with one that is changed, expired or of another provider, uses nothing up.

## What the person sees

A form sent before the browser has found the answer waits for it, and is then sent: the person sees a short wait, at most a second or two on a slow
phone. A form whose provider shows a widget shows it among the form's fields ([the providers](providers/index.md)).

A post that fails the form's validation renders the form again, with a new ticket, which keeps the time the form was first shown: a person who
corrects a field and sends at once is not taken for a tool.

<!-- navigation -->
---

[‹ Previous: Protecting a form](protecting-a-form.md) · [Up: Form protection](index.md) · [Next: Interactive forms ›](interactive-forms.md)
<!-- /navigation -->
