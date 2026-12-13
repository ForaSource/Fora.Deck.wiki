# Welcome to the Fora.Deck Wiki

**Your apps, organized your way.**

Fora.Deck (formerly XLibrary) is an application launcher and organizer for Windows and Linux.

Keep everyday tools, games, and portable applications in one library, find them instantly, and open everything you need for a project with a single workspace.

[Download Fora.Deck](https://github.com/ForaSource/Fora.Deck/releases) · [Source code](https://github.com/ForaSource/Fora.Deck) · [Report an issue](https://github.com/ForaSource/Fora.Deck/issues)

## What can Fora.Deck do?

- **Build your library.** Discover installed applications and Steam games, add entries manually, or import an existing catalog.
- **Organize applications.** Use tags, favorites, custom icons, and search aliases.
- **Find and launch quickly.** Search by name, executable filename, or alias, with typo correction and English/Russian keyboard layout correction.
- **Work with files.** Search indexed filenames, browse folders, and save frequently used documents to My files.
- **Monitor applications.** View running applications, their CPU and memory usage, and switch between windows where supported.
- **Create launch scenarios.** Launch applications in a defined order with optional delays and browser profiles.
- **Restore workspaces.** Open applications, documents, folders, and browser tabs together, with window positioning on supported desktops.
- **Extend functionality.** Browse the plugin market, install themes, and manage plugin permissions.
- **Customize the interface.** Choose a light, dark, or system theme, adjust text size, and switch between English and Russian.
- **Protect your library.** Create complete profile backups and recover moved applications.

Your catalog and settings are stored locally. File search indexes filenames and metadata without indexing document contents.

## Get started

1. Download a package from [GitHub Releases](https://github.com/ForaSource/Fora.Deck/releases).
2. Start Fora.Deck and complete the optional quick tour.
3. Discover installed applications or drag an application into your library.
4. Add tags and mark your most-used applications as favorites.
5. Press **Ctrl+Alt+Space**, enter an application name, and press **Enter**.

Use **Ctrl+Alt+Shift+Space** to open the full library.

Shortcuts can be changed in settings. Fora.Deck must be running for its built-in global shortcuts.

> [!NOTE]
> On Wayland, global shortcuts require configuration through a supported desktop portal or your desktop's shortcut settings.

## Try a search

| Query | Result |
| --- | --- |
| `code` | Find matching applications. |
| `#dev` | Show applications tagged `dev`. |
| `#dev code` | Search within the `dev` tag. |
| `#work -#games` | Include `work` and exclude `games`. |
| `*.pdf` | Find PDF files with file search enabled and Files selected. |
| `@research` | Find a workspace in quick search. |
| `(2 + 3) * 4` | Calculate a result and press Enter to copy it. |

## Explore the Wiki

| Page | Description |
| --- | --- |
| [Getting Started](Getting-Started) | Installation, first launch, application discovery, and personalization. |
| [Search and Files](Search-and-Files) | Search syntax, keyboard shortcuts, file indexing, and calculator. |
| [Scenarios and Workspaces](Scenarios-and-Workspaces) | Launch automation, browser sets, and window layouts. |
| [Plugins](Plugins) | Plugin market, installation, permissions, and safe mode. |
| [Profiles and Updates](Profiles-and-Updates) | Backups, restoration, migration, and application updates. |

## Supported platforms

| Platform | Distribution |
| --- | --- |
| Windows 10/11 x64 | Installer or portable ZIP |
| Debian 13 x86_64 | DEB package |
| Compatible Linux x86_64 systems | AppImage |

AppImage compatibility depends on the host system.

## Developer resources

Interested in contributing to Fora.Deck or creating your own plugins?

- [Developer documentation](https://github.com/ForaSource/Fora.Deck/blob/main/docs/README.md)
- [Build from source](https://github.com/ForaSource/Fora.Deck/blob/main/docs/building.md)
- [Application architecture](https://github.com/ForaSource/Fora.Deck/blob/main/docs/architecture.md)
- [Plugin development](https://github.com/ForaSource/Fora.Deck/blob/main/docs/plugins.md)
- [Create a plugin with AI](https://github.com/ForaSource/Fora.Deck/blob/main/docs/plugin-authoring.md)
- [Plugin registry](https://github.com/ForaSource/Fora.Deck.Plugins)

## Help and feedback

Found a problem or have an idea for a new feature?

[Open an issue](https://github.com/ForaSource/Fora.Deck/issues) and include your Fora.Deck version, operating system, reproduction steps, and relevant screenshots.

On Linux, include your desktop environment and whether you use X11 or Wayland.

## License

Fora.Deck is free and open-source software released under the [MIT License](https://github.com/ForaSource/Fora.Deck/blob/main/LICENSE).