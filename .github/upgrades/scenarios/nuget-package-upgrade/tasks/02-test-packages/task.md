# 02-test-packages: Upgrade ReceptyOks.Chat.Maui.Tests packages

Update the package references in `ReceptyOks.Chat.Maui.Tests.csproj`:

- `coverlet.collector` 10.1.0 → 10.1.1
- `Microsoft.NET.Test.Sdk` 18.11.1 → 18.13.0
- `NUnit3TestAdapter` 6.3.1 → 6.4.0
- `Microsoft.Maui.Resizetizer` net10 10.0.71 → 10.0.130, net11 11.0.0 → 11.0.20 (kept in step with Maui.Controls)
- Already latest: Moq 4.21.0, NUnit 5.0.0, NUnit.Analyzers 4.15.0

No source-breaking API changes are expected.

**Done when**: the test project builds and all tests pass.

## Research (confirmed against repo)

- Only file affected: `ReceptyOks.Chat.Maui.Tests/ReceptyOks.Chat.Maui.Tests.csproj` (TFMs net10/net11 windows; ProjectReference to the app project).
- Observed current versions match the plan.
- `Microsoft.Maui.Resizetizer` is referenced with `ExcludeAssets="all"` to override the transitive version that comes in through Maui.Controls. It must stay at the same version as Maui.Controls from task 01 (10.0.130 / 11.0.20), otherwise restore reports an NU1605 downgrade.
- No API diffs flagged for the test packages.
