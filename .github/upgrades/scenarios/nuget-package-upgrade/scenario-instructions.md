# NuGet Package Upgrade

## Preferences
- **Flow Mode**: Automatic
- **Scope**: Solution `ReceptyOks.Chat.Maui.slnx` (all projects)
- **Packages**: All packages in the solution
- **Version Policy**: Latest stable (no prerelease)
- **Assessment Mode**: Quick (full scan opt-in)
- **Commit Strategy**: After Each Task

## Decisions
- Per-project references (no CPM) — repo has no Directory.Packages.props; not introducing CPM for 2 projects
- MAUI-family packages keep their separate per-framework references: net10 → CommunityToolkit.Maui 16.0.0, Maui.Controls/Resizetizer 10.0.130; net11 → CommunityToolkit.Maui 18.0.0, Maui.Controls/Resizetizer 11.0.20
- Shared versions: Microsoft.Extensions.AI.Abstractions 11.1.0, coverlet.collector 10.1.1, Microsoft.NET.Test.Sdk 18.13.0, NUnit3TestAdapter 6.4.0; all others already latest
- CommunityToolkit.Maui removed APIs accepted — no usages in repo

## Source Control
- **Source Branch**: main
- **Working Branch**: nuget-package-upgrade
- **Commit Strategy**: After Each Task
- **Branch Sync**: Auto (Merge)
