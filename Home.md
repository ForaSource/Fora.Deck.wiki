# Welcome to the XLibrary Wiki

**Your apps, organized your way.**

XLibrary is an application launcher and organizer for Windows and Linux. Keep everyday tools, games, and portable applications in one library, find them quickly, and launch groups of applications for different tasks.

This wiki covers **XLibrary 0.8.0**. XLibrary is under active development, so features and interfaces may change.

[Download XLibrary](https://github.com/lappland-open/XLibrary/releases) · [Source code](https://github.com/lappland-open/XLibrary) · [Report an issue](https://github.com/lappland-open/XLibrary/issues)

## What can XLibrary do?

- **Build your library.** Discover installed applications and Steam games, add entries manually, or import an existing catalog.
- **Organize applications.** Use tags, favorites, and custom search aliases.
- **Find and launch quickly.** Search by name or executable filename, with typo correction and English/Russian keyboard layout correction.
- **Work with files.** Search indexed filenames, browse folders, and save frequently used paths to **My files**.
- **Automate your workspace.** Create launch scenarios with ordered steps, optional delays, and browser profiles.
- **Customize the interface.** Choose a light, dark, or system theme, adjust text size, and switch between English and Russian.
- **Back up your profile.** Preserve your catalog, settings, scenarios, and other profile data in a complete backup.

Your catalog and settings are stored locally. File search indexes filenames and metadata, not document contents.

## Get started

1. Download a package from [GitHub Releases](https://github.com/lappland-open/XLibrary/releases).
2. Start XLibrary and choose application discovery, manual entry, or profile restoration.
3. Add tags and mark your most-used applications as favorites.
4. Press **Ctrl+Alt+Space**, enter an application name, and press **Enter**.

Use **Ctrl+Alt+Shift+Space** to open the full library. Shortcuts can be changed in settings; XLibrary must be running for its built-in global shortcuts.

> **Wayland:** Global shortcuts require configuration through a supported desktop portal or your desktop's shortcut settings. See the Linux setup guide below.

Try these searches:

| Query | Purpose |
| --- | --- |
| `code` | Find matching applications. |
| `#dev code` | Search within the `dev` tag. |
| `#work -#games` | Include `work` and exclude `games`. |
| `*.pdf` | Find PDF filenames with file search enabled. |
| `(2 + 3) * 4` | Calculate a result; press Enter to copy it. |

## Documentation

The following guides are maintained in the main repository:

- [User guide](https://github.com/lappland-open/XLibrary/blob/HEAD/docs/usage.md) — first launch, search, shortcuts, scenarios, and Linux setup.
- [Catalog management](https://github.com/lappland-open/XLibrary/blob/HEAD/docs/catalog.md) — discovery, Steam games, import/export, and bulk editing.
- [Profiles and recovery](https://github.com/lappland-open/XLibrary/blob/HEAD/docs/profile.md) — storage, backups, restoration, and moved applications.
- [Updates](https://github.com/lappland-open/XLibrary/blob/HEAD/docs/updates.md) — Stable and Preview channels and platform-specific upgrade procedures.
- [Native UI plugins](https://github.com/lappland-open/XLibrary/blob/HEAD/docs/plugins.md) — enabling modules, compatibility, and safe mode.
- [Developer documentation](https://github.com/lappland-open/XLibrary/blob/HEAD/docs/README.md#developing-and-maintaining-xlibrary) — building, architecture, verification, and packaging.

## Supported platforms

| Platform | Distribution |
| --- | --- |
| Windows 10/11 x64 | Installer or portable ZIP. |
| Linux x86_64 | DEB for Debian 13 or AppImage for compatible systems. |

AppImage compatibility depends on the host system. See the user guide for Linux requirements and setup.

## Help and feedback

Found a problem? [Open an issue](https://github.com/lappland-open/XLibrary/issues) with reproduction steps, your operating system, and relevant screenshots. On Linux, include your desktop environment and whether you use X11 or Wayland.

XLibrary is available under the [MIT License](https://github.com/lappland-open/XLibrary/blob/HEAD/LICENSE).
