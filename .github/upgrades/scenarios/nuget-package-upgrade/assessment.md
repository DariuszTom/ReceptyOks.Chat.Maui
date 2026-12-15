# NuGet package upgrade assessment

_Mode: **quick assessment** — package API diffs only; no per-project source scan was run._

## Recommended versions

- **CommunityToolkit.Maui**: **18.0.0** (unified across 1 project(s)).
- **CommunityToolkit.Mvvm**: **8.4.2** (unified across 1 project(s)).
- **coverlet.collector**: **10.1.1** (unified across 1 project(s)).
- **Indiko.Maui.Controls.Markdown**: **1.10.0** (unified across 1 project(s)).
- **Microsoft.Extensions.AI.Abstractions**: **11.1.0** (unified across 1 project(s)).
- **Microsoft.Maui.Controls**: **11.0.20** (unified across 1 project(s)).
- **Microsoft.Maui.Resizetizer**: **11.0.20** (unified across 1 project(s)).
- **Microsoft.NET.Test.Sdk**: **18.13.0** (unified across 1 project(s)).
- **Moq**: **4.21.0** (unified across 1 project(s)).
- **NUnit**: **5.0.0** (unified across 1 project(s)).
- **NUnit.Analyzers**: **4.15.0** (unified across 1 project(s)).
- **NUnit3TestAdapter**: **6.4.0** (unified across 1 project(s)).
- **UraniumUI**: **3.0.0** (unified across 1 project(s)).
- **UraniumUI.Icons.MaterialSymbols**: **3.0.0** (unified across 1 project(s)).
- **UraniumUI.Material**: **3.0.0** (unified across 1 project(s)).

## Public API changes

> **Types moved (namespace changed) are not removals.** A moved type keeps its name and members;
> the fix is a `using`-directive change, not a rewrite. Do not treat a moved type as deleted.

- **Microsoft.Extensions.AI.Abstractions**: no source-breaking public API changes detected — see [`apidiff/Microsoft.Extensions.AI.Abstractions.apidiff.md`](apidiff/Microsoft.Extensions.AI.Abstractions.apidiff.md).
- **CommunityToolkit.Maui**: 2 type(s) removed, 3 member(s) removed — see [`apidiff/CommunityToolkit.Maui.apidiff.md`](apidiff/CommunityToolkit.Maui.apidiff.md).
- **Microsoft.Maui.Controls**: no source-breaking public API changes detected — see [`apidiff/Microsoft.Maui.Controls.apidiff.md`](apidiff/Microsoft.Maui.Controls.apidiff.md).
- **coverlet.collector**: no source-breaking public API changes detected — see [`apidiff/coverlet.collector.apidiff.md`](apidiff/coverlet.collector.apidiff.md).
- **Microsoft.NET.Test.Sdk**: no source-breaking public API changes detected — see [`apidiff/Microsoft.NET.Test.Sdk.apidiff.md`](apidiff/Microsoft.NET.Test.Sdk.apidiff.md).
- **Microsoft.Maui.Resizetizer**: no source-breaking public API changes detected — see [`apidiff/Microsoft.Maui.Resizetizer.apidiff.md`](apidiff/Microsoft.Maui.Resizetizer.apidiff.md).
- **NUnit3TestAdapter**: no source-breaking public API changes detected — see [`apidiff/NUnit3TestAdapter.apidiff.md`](apidiff/NUnit3TestAdapter.apidiff.md).

## Breaking-change findings

- Version divergence findings (Pkg.0003): 0
- Requested-version-unsupported findings (Pkg.0002): 0

- Quick mode does not scan source, so there are no per-line `PkgApi` usage findings. Review the
  per-package API diffs above and rely on build errors during execution to pinpoint affected code.
- A full code scan can locate the exact source location of every breaking-change usage across the repo.
  It is opt-in and slower — re-run the assessment with `fullScan=true` only if the user requests it.

## Next steps

1. Proceed to planning to triage the API changes above and plan the code fixes (if any).

