# Release channels

The packages are published as a stable version and as prereleases in four channels, as the other Abstractions packages
are. A prerelease lets you try a change before it is released, and the channel says how far the change has come.

The preview, release candidate and stable versions are on nuget.org. Every channel, alpha and beta included, is on the public Abstractions feed,
`https://pkgs.dev.azure.com/abstractions-no/Public/_packaging/public/nuget/v3/index.json`.

## The channels

| Channel | Example | For | The API |
| --- | --- | --- | --- |
| Alpha | `1.0.0-alpha.30` | Abstractions only, for testing with its internal applications. Do not use it in an application of your own. | Can change at any time. |
| Beta | `1.0.0-beta.12` | Anyone who wants to test what is coming. | Unstable: can change, and features can be removed again. |
| Preview | `1.0.0-preview.3` | Anyone who wants to test what is coming, in a version that is close to done. | More stable than beta, but not promised. |
| Release candidate | `1.0.0-rc.2` | Anyone who wants to test the coming release. | Stable: the API is the one that will be released. Only fixes are added. |
| Stable | `1.0.0` | Every application. | Stable, and kept compatible within the major version. |

A change goes through the channels in that order. Compatible means that a component, parameter or type that your application uses is still there, and
does the same, in a later stable version of the same major version. A name that changes keeps the old one as obsolete. What changes is in the
changelog of the repository.

## The version numbers

A stable version is `major.minor.patch`. A prerelease is the stable version that it leads to, with the channel and a number after it: `1.0.0-beta.12`
is a beta of `1.0.0`. The number counts the builds of that channel for the minor version.

Prereleases sort before the stable version that they lead to, and the channels sort in their order: `1.0.0-alpha.30` < `1.0.0-beta.12` <
`1.0.0-preview.3` < `1.0.0-rc.2` < `1.0.0`. A channel does not publish a version after a later channel has.

## Choosing a version

Use the stable version unless you are testing something that is not released yet. Prereleases are only found when you ask for them:

```
dotnet add package Abstractions.Components.FormProtection --prerelease
```

To follow a channel, float on its name:

| Version | Takes |
| --- | --- |
| `1.0.*` | The newest stable 1.0. |
| `2.*` | The newest stable version of 2. |
| `1.0.*-beta*` | The newest beta or stable version of 1.0, whichever is newer. |
| `1.0.*-rc*` | The newest release candidate or stable version of 1.0. |
| `1.0.*-*` | The newest version of 1.0 in any channel, alpha included. |

A pattern that ends in `-*` follows every channel, and so takes alpha versions, which are not for use outside Abstractions. With central package
management, a floating version needs `<CentralPackageFloatingVersionsEnabled>true</CentralPackageFloatingVersionsEnabled>`.
