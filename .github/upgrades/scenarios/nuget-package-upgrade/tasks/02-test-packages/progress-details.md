# 02-test-packages — Progress Details

## Changes
File: `ReceptyOks.Chat.Maui.Tests/ReceptyOks.Chat.Maui.Tests.csproj`
- coverlet.collector 10.1.0 → 10.1.1
- Microsoft.NET.Test.Sdk 18.11.1 → 18.13.0
- NUnit3TestAdapter 6.3.1 → 6.4.0
- Microsoft.Maui.Resizetizer net10 10.0.71 → 10.0.130, net11 11.0.0 → 11.0.20 (same versions as Maui.Controls from task 01)

## Validation
- `dotnet test`: **76/76 passed on net10.0 and 76/76 on net11.0**, 0 errors.
- Warnings: CS8602 (ChatViewExtensionsTests.cs lines 23–27), MVVMTK0045, CsWinRT1032. A baseline build of the original `main` in a temporary git worktree shows the same warnings (20 CS8602 occurrences, 48 total warnings), so they were already there and are not caused by the bumps. Left unchanged.

## Issues
- My first baseline attempt (stashing only this csproj) failed restore with 2 errors, because the upgraded app now needs Resizetizer to match Maui.Controls. That confirms the Resizetizer bump is required. I re-ran the baseline from a clean `main` worktree.

## Self-review
- Quality: the diff contains only the planned version bumps. The Resizetizer versions match Maui.Controls per TFM.
- Integrity: all versions exist on nuget.org; no substitutions, drift, or suppressions; no tests changed or skipped. **Verdict: clean.**
