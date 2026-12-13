# Abstractions.Components.FormProtection.Server

The server's half of `Abstractions.Components.FormProtection`, which protects a Blazor form from spam tools: it issues each form a
ticket, protected with ASP.NET Core's Data Protection (no secret to configure), and verifies a post: the proof of work, compared in constant time; the
honeypot fields; the minimum time to fill in the form; the ticket's expiry; and that no ticket is used twice, in the memory cache, or in the
distributed cache when the app registers one.

## Installing

```text
dotnet add package Abstractions.Components.FormProtection.Server
```

For .NET 9, 10 and 11, in the server's project. In `Program.cs`:

```csharp
using Abstractions.Components;

builder.Services.AddFormProtection();

// only for a protected form in WebAssembly: the endpoint it asks for its tickets
app.MapFormProtection();
```

## Verifying a post

`IFormProtectionVerifier.VerifyAsync()` reads the post the server handles now (a static form's), and `VerifyAsync(token)` an interactive form's token.
Each says `Passed`, or `IsSpam` with a `Reason` (`TooFast`, `HoneypotFilled`, `Unsolved`, `Replayed` and the rest) for the site's log. Answer spam as
a post that was sent, so that the tool learns nothing. Verifying uses the ticket up: call it once, where the post is acted on. A provider other than
the proof of work, as a service's, plugs in with `IFormProtectionProvider`; `AllowWhenProviderUnavailable` says whether a post passes when its
service does not answer (by default it does, with the reason `ProviderUnavailable`).

```csharp
builder.Services.AddFormProtection(options =>
{
    options.MinimumFillTime = TimeSpan.FromSeconds(5);
    options.MaximumNumber = 50_000;   // the work of the proof of work: about 0.8 seconds on a phone, on average
});
```

A site with more than one instance shares Data Protection's key ring between them. The documentation is at
https://docs.abstractions.no/form-protection.
