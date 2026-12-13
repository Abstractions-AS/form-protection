---
order: 10
summary: Adding the form protection to an app and a form - the packages, the registration, the component in the form, and verifying the post on the server.
---
# Protecting a form

<!-- navigation -->
[Form protection](index.md) › Protecting a form
<!-- /navigation -->

Protecting a form takes four steps: the packages, the registration on the server, `FormProtection` in the form, and the verifying of the post where
the site acts on it. How a post is checked, and what the form protection does not stop, is on [the form protection's page](index.md).

<!-- navigation -->
**On this page**

- [The packages](#the-packages)
- [Registering it](#registering-it)
- [Putting it in a form](#putting-it-in-a-form)
- [Verifying the post](#verifying-the-post)
<!-- /navigation -->

## The packages

| Package | Where | What it has |
| --- | --- | --- |
| `Abstractions.Components.FormProtection` | Every project whose components have a protected form: the server, and the WebAssembly client | `FormProtection`, its script and styles; `IFormProtectionVerifier`, `FormProtectionResult`; `AddFormProtectionClient()` for WebAssembly |
| `Abstractions.Components.FormProtection.Server` | The server | `AddFormProtection()`, which issues the tickets and verifies the posts, with the proof of work; `MapFormProtection()`, the tickets' endpoint for WebAssembly |
| A provider's two packages, as `….FormProtection.Turnstile` and `….FormProtection.Turnstile.Server` | The same, when the site has a service as its provider | The provider's widget, and its verifying on the server ([the providers](providers/index.md)) |

They are for .NET 9, 10 and 11, and their types are in the namespace `Abstractions.Components`.

## Registering it

On the server, in `Program.cs`:

```csharp
builder.Services.AddFormProtection();
```

That is the form protection with its bundled provider, the proof of work. A site with WebAssembly also maps the endpoint that WebAssembly asks for its
tickets, and registers the client in the client's `Program.cs`, as on [interactive forms](interactive-forms.md#webassembly):

```csharp
// the server
app.MapFormProtection();

// the WebAssembly client
builder.Services.AddFormProtectionClient();
```

The settings, as the minimum time, are on [results and settings](results-and-settings.md#the-settings).

## Putting it in a form

Put `FormProtection` in the form, anywhere among its fields:

```razor
<EditForm Model="Model" FormName="contact" OnValidSubmit="SendAsync" Enhance>
    …the form's fields…
    <FormProtection />
    <button type="submit">Send</button>
</EditForm>
```

The component brings its own script, which Blazor loads from the package (its JavaScript initializer), and its own styles: a site adds no script
tag or stylesheet. Its fields are not on the form's model.

## Verifying the post

Where the site acts on the post, it asks `IFormProtectionVerifier` whether the post passed, and answers spam as it answers a post it sent:

```csharp
var protection = await verifier.VerifyAsync(cancellationToken);
if (protection.IsSpam)
{
    logger.LogInformation("A message of the contact form was taken for spam: {Reason}", protection.Reason);
    return ContactResult.Sent;
}
```

**Verifying uses the ticket up**: call it once, where the post is acted on. A static form's post is verified from the request
([static forms](static-forms.md)), and an interactive form's from the token that it sends with its request ([interactive forms](interactive-forms.md)).
What the result says, and why a post fails, is on [results and settings](results-and-settings.md#the-result).

<!-- navigation -->
---

[Up: Form protection](index.md) · [Next: Static forms ›](static-forms.md)
<!-- /navigation -->
