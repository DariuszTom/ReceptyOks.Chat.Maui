# ReceptyOks.Chat.Maui

[![NuGet](https://img.shields.io/nuget/vpre/ReceptyOks.Chat.Maui.svg)](https://www.nuget.org/packages/ReceptyOks.Chat.Maui)
[![.NET](https://github.com/DariuszTom/ReceptyOks.Chat.Maui/actions/workflows/dotnet.yml/badge.svg)](https://github.com/DariuszTom/ReceptyOks.Chat.Maui/actions/workflows/dotnet.yml)
[![CodeQL](https://github.com/DariuszTom/ReceptyOks.Chat.Maui/actions/workflows/codeql.yml/badge.svg)](https://github.com/DariuszTom/ReceptyOks.Chat.Maui/actions/workflows/codeql.yml)

Reusable .NET MAUI AI chat view: streaming replies, Markdown rendering, attachments (image / PDF / text),
conversation history, themeable resources, English UI by default with a built-in Polish preset.

```
dotnet add package ReceptyOks.Chat.Maui --prerelease
```

Full usage, required host registrations, theming keys and permissions: **[package README](ReceptyOks.Chat.Maui/README.md)**.

## Repository layout

| Path | Purpose |
|---|---|
| `ReceptyOks.Chat.Maui/` | The package (`net10.0` and `net11.0` × Android / Windows 10.0.19041) |
| `ReceptyOks.Chat.Maui.Tests/` | NUnit + Moq unit tests |
| `docs/ChatPackagePlan.md` | Design decisions and roadmap |

## Build & test

```powershell
dotnet workload install maui
dotnet test ReceptyOks.Chat.Maui.Tests/ReceptyOks.Chat.Maui.Tests.csproj
dotnet pack ReceptyOks.Chat.Maui/ReceptyOks.Chat.Maui.csproj -c Release -o artifacts
```

## Release

1. Bump `<Version>` in `ReceptyOks.Chat.Maui/ReceptyOks.Chat.Maui.csproj` and update `ReceptyOks.Chat.Maui/CHANGELOG.md`.
2. `git tag -a v1.0.0-preview.2 -m "v1.0.0-preview.2"` and `git push origin v1.0.0-preview.2`.
3. `release.yml` tests, packs, publishes to NuGet.org via Trusted Publishing (OIDC) and creates a GitHub release.

Originally extracted from [ReceptyOksSolution](https://github.com/DariuszTom/ReceptyOksSolution).

## License

MIT