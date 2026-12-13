# Abstractions.Components.FormProtection

Protects a Blazor form from the tools that post forms for spam, in every render mode, a static form with enhanced navigation included: a proof of
work that the browser solves in about a second, in a worker; two or three honeypot fields that people do not see; and a minimum time to fill in the
form. No puzzle, no cookie, no third party and no personal data. This package has the component, its script and styles, and the interfaces; the
server's half, which issues the tickets and verifies the posts, is `Abstractions.Components.FormProtection.Server`. The proof of work is the bundled
provider of the form's challenge; Cloudflare Turnstile, hCaptcha, Friendly Captcha and Google reCAPTCHA v3 are providers in packages of their own
(`Abstractions.Components.FormProtection.Turnstile` and the like).

## Installing

```text
dotnet add package Abstractions.Components.FormProtection
dotnet add package Abstractions.Components.FormProtection.Server
```

For .NET 9, 10 and 11. This package goes into every project whose components have a protected form, the `.Server` package into the server. The types
are in `Abstractions.Components`. On the server:

```csharp
builder.Services.AddFormProtection();
```

## A static form

```razor
<EditForm Model="Model" FormName="contact" OnValidSubmit="SendAsync" Enhance>
    …the form's fields…
    <FormProtection />
    <button type="submit">Send</button>
</EditForm>
```

The component's fields are posted with the form, and are not on its model. On the server, where the post is handled, ask whether it passed, and
answer spam as a message that was sent, without acting on it:

```csharp
var protection = await verifier.VerifyAsync(cancellationToken);   // IFormProtectionVerifier
if (protection.IsSpam)
    return ContactResult.Sent;
```

An interactive form gets a token with `GetTokenAsync()`, which the server verifies with `VerifyAsync(token)`. In WebAssembly, the server maps the
tickets' endpoint (`app.MapFormProtection()`) and the client registers `builder.Services.AddFormProtectionClient()`.

It does not stop a person, or a tool that drives a real browser: proof of work makes posting cost something, it is not detection. The documentation
is at https://docs.abstractions.no/form-protection, and starts with https://docs.abstractions.no/form-protection/protecting-a-form.
