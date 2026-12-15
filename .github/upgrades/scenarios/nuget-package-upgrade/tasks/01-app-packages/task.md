# 01-app-packages: Upgrade ReceptyOks.Chat.Maui packages

Update the package references in `ReceptyOks.Chat.Maui.csproj`. MAUI-family packages use separate references per framework, so each framework gets the newest stable version it supports:

- net10 group: `CommunityToolkit.Maui` 14.0.0 → 16.0.0 (the latest version that targets net10), `Microsoft.Maui.Controls` 10.0.71 → 10.0.130
- net11 group: `CommunityToolkit.Maui` 17.0.0 → 18.0.0, `Microsoft.Maui.Controls` 11.0.0 → 11.0.20
- Shared: `Microsoft.Extensions.AI.Abstractions` 11.0.1 → 11.1.0
- Already latest: CommunityToolkit.Mvvm 8.4.2, Indiko.Maui.Controls.Markdown 1.10.0, UraniumUI* 3.0.0

Breaking changes: [`apidiff/CommunityToolkit.Maui.apidiff.md`](apidiff/CommunityToolkit.Maui.apidiff.md) lists removed members (`BindablePropertyAttribute.PropertyName`, `NavigatedFrom/ToEventArgsExtensions`, `StateContainerException(string)` ctor). A search found no usages in the repo, so these are **accepted**. Any remaining issues will show up in the build.

**Done when**: the versions above are in the project file, and the project restores and builds with no errors or new warnings for all TFMs that build on this machine.

## Research (confirmed against repo)

- Only file affected: `ReceptyOks.Chat.Maui/ReceptyOks.Chat.Maui.csproj`. No CPM, no Directory.Build.props/Directory.Packages.props in repo.
- Observed current versions match the plan (CTM 14.0.0/17.0.0, Maui.Controls 10.0.71/11.0.0, M.E.AI.Abstractions 11.0.1).
- NuGet: CommunityToolkit.Maui 16.0.0 is the last version with net10 assets (deps: Maui.Controls >= 10.0.90); 18.0.0 is net11-only (deps: Maui.Controls >= 11.0.10). Latest Maui.Controls 10.x = 10.0.130, 11.x = 11.0.20.
- The csproj comment says the net10 versions are the *lowest allowed* (library floors). Raising them is what the user asked for ("newest"); the comment gets updated to match.
- Removed CTM APIs (BindablePropertyAttribute.PropertyName, NavigatedFrom/ToEventArgsExtensions, StateContainerException(string)): grep over *.cs/*.xaml found no usages.
