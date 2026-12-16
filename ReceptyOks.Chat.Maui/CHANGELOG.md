# Changelog

## 1.0.0

First stable release. Includes everything from the previews plus:

- Moved to its own repository: https://github.com/DariuszTom/ReceptyOks.Chat.Maui
- Added `net10.0-android` / `net10.0-windows10.0.19041.0` targets alongside .NET 11. .NET 10 hosts need `Microsoft.Maui.Controls >= 10.0.71` (floor set by UraniumUI 3.0 / Indiko 1.10) and get `CommunityToolkit.Maui >= 14.0.0`.
- XAML namespaces use explicit `clr-namespace` declarations so XamlC resolves them on MAUI 10 (release builds).

## 1.0.0-preview.1

- Initial extraction of the chat view from the ReceptyOks app.
- `ChatPage` + `ChatBotViewModel` with streaming Markdown replies, attachments (image, PDF, text documents), conversation history.
- Abstractions: `IChatAgent`, `IChatAgentFactory`, `IChatConversationStore`, `IChatAttachmentProvider`, `IChatDialogService`.
- `UseChatView(options)` registration with `ChatViewOptions` / `ChatStrings`.
- English UI texts by default; built-in Polish preset via `ChatStrings.Polish()`.
- Themeable `Chat*` resource keys overridable from `Application.Resources`.
- `ChatBotViewModel` is `IDisposable`, de-duplicates concurrent `InitializeAsync` calls, marshals all UI state changes to the main thread and reports timeouts separately from user cancellation (`ChatStrings.TimedOut` / `SendTimedOut`).
- Clear / Save / New conversation commands are disabled while a reply is streaming; Save additionally requires at least one message.
- `MauiChatDialogService` resolves the current Shell page (falls back to the window root) so alerts are shown on the visible page.
- Package icon (`icon.png`, rendered from `icon.svg`).
- `ChatBotViewModel` is no longer registered in DI; `ChatPage` creates it with `ActivatorUtilities` and disposes it when the page is popped, so the root container does not retain disposable instances.
- A failed `InitializeAsync` can be retried (only an in-flight initialization is shared), and an agent produced after `Dispose()` is disposed instead of leaking.
- Derived theme resources (`ChatGray400Brush`, `ChatActionButton`, `ChatActionButtonDanger`) are built from the effective palette, so overriding a single `Chat*` color cascades into them.
