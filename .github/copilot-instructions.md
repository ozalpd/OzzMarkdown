# Copilot Instructions for OzzMarkdown

## Project Overview

OzzMarkdown is a modern Markdown reader (with editing features planned) targeting **.NET 10**.

## Architecture

### Projects

| Project | Role |
|---|---|
| `OzzMarkdown.Core` | Platform-agnostic Markdown rendering engine, app-settings/version primitives (`AbstractAppSettings`, `AppVersion`), and release-source models (`GitHubRelease`, `GitHubAsset`, `IReleaseSource`). No UI or platform dependencies. Shared by all frontends and by [OzzContextGen](https://github.com/ozalpd/OzzContextGen). |
| `OzzWpf.Core` | Shared WPF building blocks: the `MarkdownViewer` user control, `WindowPosition`, `BindingProxy`, and shared `Resources/Styles.xaml` + `Resources/BootstrapIcons.xaml` (Bootstrap Icons v1.13.1, MIT). Depends on `OzzMarkdown.Core` and `Microsoft.Web.WebView2`. |
| `OzzMarkdown.WPF` | WPF desktop frontend using MVVM. References `OzzWpf.Core`, `OzzMarkdown.Core`, and `OzzMarkdown.i18n`. |
| `OzzMarkdown.MAUI` | *(Planned)* .NET MAUI cross-platform frontend. Will mirror the WPF frontend's MVVM structure. |
| `OzzMarkdown.i18n` | Shared localization (English + Turkish `.resx` files) used across all frontends. |

### Core Types

| Type | Responsibility |
|---|---|
| `MarkdownHtmlRenderer` (`OzzMarkdown.Core`) | Renders Markdown to a temporary HTML file and returns a virtual-host URL for display in a `WebView2` control (bypasses the `NavigateToString` size limit). Also handles temp-file cleanup. |
| `MarkdownTheme` (`OzzMarkdown.Core`) | Record describing a named CSS theme (e.g., name + stylesheet body) applied when rendering Markdown to HTML. |
| `MarkdownThemeProvider` (`OzzMarkdown.Core`) | Static registry of built-in themes (`Light`, etc.). `GetTheme(name)` falls back to `Light` if the name is not found. `GetAllThemeNames()` supports UI population (e.g., a theme picker ComboBox). |
| `ResourceLoader` (`OzzMarkdown.Core.Helpers`) | Loads embedded resources (e.g., Prism.js minified JS/CSS assets under `Assets/`) as strings via `Load(name)`. |
| `MarkdownViewer` (`OzzWpf.Core.Controls`) | WPF `UserControl` wrapping a `WebView2` browser. Exposes `MarkdownContent` as a `DependencyProperty` (bindable) that re-renders via `MarkdownHtmlRenderer` whenever it changes. Constructor requires an `AbstractAppSettings` instance to resolve the settings folder name and initial theme. Initializes WebView2 with an explicit `CoreWebView2Environment` whose `UserDataFolder` is under `%LocalAppData%\<settingsFolderName>\WebView2` — required because the default (exe-adjacent) user-data folder is not writable when installed under `Program Files`. |
| `AbstractAppSettings` (`OzzMarkdown.Core.Models`) | Abstract base for app settings: `UiCulture`, `SelectedTheme`, `RecentFiles`, and JSON persistence via `Save`. `AddRecentFile(filePath, maxCount)` adds a path to the front of the recent-files list, removes case-insensitive duplicates, and trims it to the requested size. Subclasses provide `GetSettingsFolderName()` and app-specific settings file naming/singleton logic (see `OzzMarkdown.WPF.Models.AppSettings`). |
| `AppVersion` (`OzzMarkdown.Core.Models`) | Static helper exposing version/product metadata (`Version`, `FullVersion`, `Product`, `Copyright`, `Description`) read from assembly attributes. |
| `GitHubRelease` / `GitHubAsset` / `IReleaseSource` (`OzzMarkdown.Core.Models`) | Models and abstraction for retrieving release/version information (e.g., for update checks); `ReleaseSourceExtensions` (`OzzMarkdown.Core.Extensions`) provides related helper methods. |
| `WindowPosition` (`OzzWpf.Core.Models`) | Holds window geometry (`Top`, `Left`, `Width`, `Height`). `GetWindowPositions(window)` captures current state; `SetWindowPositions(window)` restores it. |
| `BindingProxy` (`OzzWpf.Core.Helpers`) | Freezable proxy enabling WPF data binding across elements that do not share a `DataContext` (e.g., in resource dictionaries). |
| `AbstractViewModel` (`OzzWpf.Core.ViewModels`) | Shared base ViewModel implementing `INotifyPropertyChanged`, with a `RaisePropertyChanged(string)` helper. Shared across WPF-based frontends. |
| `RelayCommand` / `AbstractCommand` (`OzzWpf.Core.Commands`) | Shared `ICommand` implementations supporting sync and async delegates with an optional `CanExecute` predicate. |
| `AboutDialog` (`OzzWpf.Core.Dialogs`) | Shared modal `Window` showing product name, version, description, copyright, and a GitHub link, bound to `AppVersion`. Exposes `LoadHighResolutionIcon(string iconPath)` which must be called (with a pack URI) *before* `ShowDialog()` to render a high-res app icon. `WindowStartupLocation="CenterOwner"`; closes automatically on deactivation. |

## Key Constraints

- **`OzzMarkdown.Core` must stay platform-agnostic.** Never add WPF, MAUI, Windows-only APIs, or any UI framework reference to it.
- **`OzzWpf.Core` is WPF-specific** but shared across WPF-based frontends/tools; keep it free of app-specific (i.e., `OzzMarkdown.WPF`-only) logic so it stays reusable.
- **New reusable rendering/theme logic goes into `OzzMarkdown.Core`**, not into a frontend project.
- **Each frontend owns its own MVVM layer** (ViewModels, Commands, Views/Pages). Keep ViewModels thin — push logic down to `OzzMarkdown.Core` / `OzzWpf.Core`.
- When adding a feature that applies to both WPF and the future MAUI project, implement the shared parts in `OzzMarkdown.Core` (or a future `OzzMaui.Core`) and expose a clean API.
- Keep ViewModels free of direct Win32/WPF dialog or file-system API usage — abstract such interactions behind an interface (e.g., `IFileDialogService`) with a concrete implementation living in the frontend project, so ViewModels stay testable and portable.

## Coding Conventions

- Prefer `record` types for immutable data/state models.
- Use `async/await` for all file I/O operations.
- Prefer short, concise type names.
- User-facing strings go into `OzzMarkdown.i18n` (`LocalizedStrings.resx` for English, `LocalizedStrings.tr.resx` for Turkish). Access via the generated `LocalizedStrings` static class.
- Expose control state intended for XAML/code binding as WPF `DependencyProperty`, not plain CLR properties (plain CLR properties cannot be used as `Binding`/`SetBinding` targets).

## WPF Frontend Notes (`OzzMarkdown.WPF`)

- ViewModels derive from `OzzWpf.Core.ViewModels.AbstractViewModel`; commands use `OzzWpf.Core.Commands.RelayCommand`. Both live in `OzzWpf.Core` for reuse across WPF-based frontends/tools.
- `MainViewModel` takes an `IFileDialogService` via constructor injection (with a parameterless overload defaulting to `Win32FileDialogService` for XAML/DataContext convenience).
- `AppSettings` (`Models/AppSettings.cs`): Singleton (thread-safe lazy init) extending `AbstractAppSettings`; persists settings, including recent-file history and `MainWindowPosition`, as JSON to `%AppData%/OzzMarkdown/wpfsettings.json`. `MainWindow.xaml` binds the toolbar's Recent Files ComboBox to `MainViewModel.RecentFiles` and `SelectedRecentFile`. Call `GetAppSettings()` to read, `Save()` to write.
- The toolbar's reload action uses `MainViewModel.ReloadFileCommand` to reload the current file from disk; keep toolbar actions exposed through ViewModel commands.
- App version/product metadata is read via `OzzMarkdown.Core.Models.AppVersion` (not project-local).
- Shared WPF resources (`Styles.xaml`, `BootstrapIcons.xaml`) live in `OzzWpf.Core\Resources` (not in `OzzMarkdown.WPF`), since they're also intended for reuse by new controls added to `OzzWpf.Core`. `OzzMarkdown.WPF\App.xaml` merges them via pack URIs, e.g. `pack://application:,,,/OzzWpf.Core;component/Resources/Styles.xaml`.
- Controls that require constructor arguments (like `MarkdownViewer`) cannot be declared directly in XAML with a parameterless tag; instantiate them in code-behind and use `FrameworkElement.SetBinding` to bind their `DependencyProperty` values to the `DataContext` ViewModel.
- `RelayCommand` only supports parameterless `Action` delegates (no `CommandParameter` support). For actions that need setup before showing a dialog (e.g. `ShowAboutDialog` loading `AboutDialog`'s icon via `LoadHighResolutionIcon` before `ShowDialog()`), define a private helper method in the ViewModel and wrap it in a `RelayCommand`, using `Application.Current.MainWindow` as the dialog owner rather than relying on a bound `CommandParameter`.
- Images/icons referenced via pack URI (`pack://application:,,,/<Assembly>;component/<path>`) must use the `Resource` MSBuild item type, not `Content` — `Content` items are only copied to the output directory when `CopyToOutputDirectory` is explicitly set, and pack URI resolution for embedded resources requires `Resource`.

## MAUI Frontend Notes (Planned)

- Must mirror the WPF frontend's MVVM structure so ViewModels can eventually be shared or easily ported.
- Do not use WPF-specific types (`PresentationCore`, `System.Windows.*`, etc.) anywhere that MAUI will also reference.
