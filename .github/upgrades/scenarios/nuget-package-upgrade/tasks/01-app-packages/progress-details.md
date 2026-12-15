# 01-app-packages — Progress Details

## Changes
File: `ReceptyOks.Chat.Maui/ReceptyOks.Chat.Maui.csproj`
- Microsoft.Extensions.AI.Abstractions 11.0.1 → 11.1.0
- net10 group: CommunityToolkit.Maui 14.0.0 → 16.0.0, Microsoft.Maui.Controls 10.0.71 → 10.0.130
- net11 group: CommunityToolkit.Maui 17.0.0 → 18.0.0, Microsoft.Maui.Controls 11.0.0 → 11.0.20
- Updated the per-TFM ItemGroup comment (the previous text described the net10 versions as the lowest allowed, which no longer applies)

## Validation
- `dotnet build` (all 4 TFMs: net10/net11 × android/windows): **succeeded, 0 errors**.
- `dotnet list package` confirms the resolved versions per TFM match the plan.
- Warnings: 44 MVVMTK0045 + 32 CsWinRT1032. The same counts appear on a baseline build of the original versions (git stash). They come from existing `[ObservableProperty]` fields and collection expressions, are unrelated to the package bumps, and were left alone (out of scope for a package upgrade).
- No NU restore warnings.

## Issues
- None. The removed CommunityToolkit.Maui APIs are not used in the repo.

## Self-review
- Quality: the diff contains only the planned version bumps and the comment update. Versions exist on nuget.org and match TFM assets (CTM 16 has net10 assets; CTM 18 needs Maui.Controls ≥ 11.0.10, satisfied by 11.0.20; CTM 16 needs ≥ 10.0.90, satisfied by 10.0.130).
- Integrity: no invented versions, no substitutions, no drift beyond the requested packages, no suppressions added. **Verdict: clean.**
