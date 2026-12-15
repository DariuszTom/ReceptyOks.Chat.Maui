# NuGet Package Upgrade Plan

## Overview

**Target**: Move every NuGet package in `ReceptyOks.Chat.Maui.slnx` to its latest stable version.
**Scope**: 2 projects (MAUI app + NUnit test project), both multi-targeting net10 and net11. Packages are referenced per project (no Central Package Management).

## Tasks

### 01-app-packages: Upgrade ReceptyOks.Chat.Maui packages

Update the package references in `ReceptyOks.Chat.Maui.csproj`. MAUI-family packages use separate references per framework, so each framework gets the newest stable version it supports:

- net10 group: `CommunityToolkit.Maui` 14.0.0 → 16.0.0 (the latest version that targets net10), `Microsoft.Maui.Controls` 10.0.71 → 10.0.130
- net11 group: `CommunityToolkit.Maui` 17.0.0 → 18.0.0, `Microsoft.Maui.Controls` 11.0.0 → 11.0.20
- Shared: `Microsoft.Extensions.AI.Abstractions` 11.0.1 → 11.1.0
- Already latest: CommunityToolkit.Mvvm 8.4.2, Indiko.Maui.Controls.Markdown 1.10.0, UraniumUI* 3.0.0

Breaking changes: [`apidiff/CommunityToolkit.Maui.apidiff.md`](apidiff/CommunityToolkit.Maui.apidiff.md) lists removed members (`BindablePropertyAttribute.PropertyName`, `NavigatedFrom/ToEventArgsExtensions`, `StateContainerException(string)` ctor). A search found no usages in the repo, so these are **accepted**. Any remaining issues will show up in the build.

**Done when**: the versions above are in the project file, and the project restores and builds with no errors or new warnings for all TFMs that build on this machine.

---

### 02-test-packages: Upgrade ReceptyOks.Chat.Maui.Tests packages

Update the package references in `ReceptyOks.Chat.Maui.Tests.csproj`:

- `coverlet.collector` 10.1.0 → 10.1.1
- `Microsoft.NET.Test.Sdk` 18.11.1 → 18.13.0
- `NUnit3TestAdapter` 6.3.1 → 6.4.0
- `Microsoft.Maui.Resizetizer` net10 10.0.71 → 10.0.130, net11 11.0.0 → 11.0.20 (kept in step with Maui.Controls)
- Already latest: Moq 4.21.0, NUnit 5.0.0, NUnit.Analyzers 4.15.0

No source-breaking API changes are expected.

**Done when**: the test project builds and all tests pass.
