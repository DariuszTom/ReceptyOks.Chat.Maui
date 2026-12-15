# 02-test-packages: Upgrade ReceptyOks.Chat.Maui.Tests packages

Update the package references in `ReceptyOks.Chat.Maui.Tests.csproj`:

- `coverlet.collector` 10.1.0 → 10.1.1
- `Microsoft.NET.Test.Sdk` 18.11.1 → 18.13.0
- `NUnit3TestAdapter` 6.3.1 → 6.4.0
- `Microsoft.Maui.Resizetizer` net10 10.0.71 → 10.0.130, net11 11.0.0 → 11.0.20 (kept in step with Maui.Controls)
- Already latest: Moq 4.21.0, NUnit 5.0.0, NUnit.Analyzers 4.15.0

No source-breaking API changes are expected.

**Done when**: the test project builds and all tests pass.
