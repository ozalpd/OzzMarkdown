# OzzMarkdown

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![.NET](https://img.shields.io/badge/.NET-10-512BD4)](https://dotnet.microsoft.com/)

OzzMarkdown is a modern Markdown reader and some editing functionality will be available in the future. It is designed to be fast, efficient, and easy to use.

It focuses on clean rendering, developer‑friendly utilities, and optional workflows for LLM enthusiasts.

## Features

- Fast, clean Markdown rendering
- Cross-project shared core library (`OzzMarkdown.Core`)
- MVVM-based WPF desktop frontend
- Recent-file history with persistence and a toolbar selector
- Reload the currently open Markdown file from disk
- Built-in English and Turkish localization
- Bootstrap Icons integrated as native WPF resources

## Application Type

OzzMarkdown is a multi-frontend desktop utility targeting **.NET 10**.

| Project            | Status      | Technology     |
| :----------------- | :---------- | :------------- |
| `OzzMarkdown.Core` | ✅ Available | Shared Library, all platforms |
| `OzzWpf.Core` | ✅ Available | Shared Library, WPF only |
| `OzzMarkdown.WPF`  | ✅ Available | WPF, MVVM      |
| `OzzMarkdown.MAUI` | 🔜 Planned  | .NET MAUI      |

The core functionality lives in `OzzMarkdown.Core`, which is **platform-agnostic** and shared by two frontends and [OzzContextGen](https://github.com/ozalpd/OzzContextGen). `OzzMarkdown.i18n` provides shared localization (English and Turkish) across all projects.

The WPF frontend uses MVVM. Shared WPF resources — a `Styles.xaml` resource dictionary and [Bootstrap Icons v1.13.1](https://icons.getbootstrap.com) (MIT) as WPF `Geometry` resources in `BootstrapIcons.xaml` — live in `OzzWpf.Core\Resources` so they can be reused by future WPF-based frontends/tools (e.g. `MarkdownViewer` and other shared controls). The MAUI frontend will mirror the same MVVM structure.

## Project Structure

```
OzzMarkdown/
├── OzzMarkdown.Core/         # Platform-agnostic Markdown rendering engine
│   ├── Assets/                  # Embedded Prism.js syntax-highlighting assets (JS/CSS themes)
│   ├── Extensions/
│   │   └── ReleaseSourceExtensions.cs  # Extension helpers for release-source models
│   ├── Helpers/
│   │   └── ResourceLoader.cs    # Loads embedded resources (e.g., Prism.js assets) as strings
│   ├── Models/
│   │   ├── AbstractAppSettings.cs    # Base app settings, including persisted recent-file history
│   │   ├── AppVersion.cs             # Assembly version/metadata accessor
│   │   ├── GitHubAsset.cs            # GitHub release asset model
│   │   ├── GitHubRelease.cs          # GitHub release model
│   │   └── IReleaseSource.cs         # Abstraction over release-source providers
│   ├── MarkdownHtmlRenderer.cs   # Renders Markdown to a temp HTML file / virtual-host URL
│   ├── MarkdownTheme.cs          # CSS theme record
│   ├── MarkdownThemeProvider.cs  # Built-in theme registry (Light, etc.)
│   └── bundleconfig.json         # Bundling/minification config for Prism.js assets
│
├── OzzWpf.Core/               # Shared WPF building blocks (used by WPF-based frontends/tools)
│   ├── Commands/
│   │   ├── AbstractCommand.cs
│   │   └── RelayCommand.cs
│   ├── Controls/
│   │   └── MarkdownViewer.xaml(.cs)  # WebView2-based Markdown viewer control
│   ├── Dialogs/
│   │   └── AboutDialog.xaml(.cs)     # Shared About window (product/version/copyright info)
│   ├── Helpers/
│   │   └── BindingProxy.cs       # Enables data binding across elements without a shared DataContext
│   ├── Models/
│   │   └── WindowPosition.cs     # Window geometry capture/restore helper
│   ├── Resources/
│   │   ├── Styles.xaml           # Shared control styles
│   │   └── BootstrapIcons.xaml   # Bootstrap Icons v1.13.1 as Geometry resources
│   └── ViewModels/
│       └── AbstractViewModel.cs
│
├── OzzMarkdown.WPF/            # WPF desktop frontend (MVVM)
│   ├── Assets/
│   │   └── icon-M-03.ico         # Application icon
│   ├── Models/
│   │   ├── AppSettings.cs        # Concrete, persisted app settings singleton
│   │   └── ReleaseSource.cs      # WPF-specific release-source implementation
│   ├── Services/
│   │   ├── IFileDialogService.cs     # Abstraction over native file dialogs
│   │   └── Win32FileDialogService.cs # Win32-backed implementation
│   ├── ViewModels/
│   │   └── MainViewModel.cs
│   ├── App.xaml(.cs)
│   └── MainWindow.xaml(.cs)
│
├── OzzMarkdown.i18n/           # Shared localization (English + Turkish .resx)
│
├── OzzMarkdown.MAUI/           # 🔜 Planned .NET MAUI frontend
│
└── Scripts/                    # Release packaging: PrepareInstallerFiles.bat, Inno Setup script (OzzMarkdown.Setup.iss), and TagRelease.bat for tagging releases in git
```

## Getting Started

1. Clone the repository:

   ```powershell
   git clone https://github.com/ozalpd/OzzMarkdown.git
   ```

2. Open `OzzMarkdown.slnx` in Visual Studio 2022+ (or a compatible IDE) with the .NET 10 SDK installed.
3. Set `OzzMarkdown.WPF` as the startup project and run it.

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to check the [issues page](https://github.com/ozalpd/OzzMarkdown/issues).

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a history of notable changes.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
