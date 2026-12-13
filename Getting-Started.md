# Getting Started

Welcome to Fora.Deck! This guide will help you install the application, create your library, and launch your first application.

## Installation

Download the latest stable version from [GitHub Releases](https://github.com/ForaSource/Fora.Deck/releases).

Releases marked **Pre-release** are intended for testing and may contain experimental features.

### Windows

Fora.Deck is available in two distributions.

| Distribution | Description |
| --- | --- |
| Installer | Recommended for regular desktop installation. |
| Portable ZIP | Keeps application data alongside the executable. Suitable for portable environments. |

#### Installer

1. Download the Windows installer.
2. Run the downloaded executable.
3. Follow the installation instructions.
4. Launch Fora.Deck.

#### Portable version

1. Download the portable ZIP archive.
2. Extract its contents into a writable directory.
3. Run `foradeck.exe`.

> [!IMPORTANT]
> Keep the `data` directory when updating a portable installation. It contains your profile.

### Linux

#### Debian 13

Download the DEB package and open a terminal in the download directory.

    sudo apt install ./filename.deb

Replace `filename.deb` with the downloaded package name.

#### AppImage

Download the AppImage and make it executable.

    chmod +x filename.AppImage
    ./filename.AppImage

Replace `filename.AppImage` with the actual filename.

The AppImage requires a compatible Linux x86_64 system.

## First launch

When you open the library for the first time, Fora.Deck offers a quick tour introducing the main interface.

You can complete the tour, dismiss it with **Esc**, or revisit it later through **Settings → Quick help**.

The welcome screen is available from **Settings → General**.

## Add applications

### Automatic discovery

Fora.Deck can discover applications from supported system sources, including:

- Installed Windows applications.
- Windows Start menu shortcuts.
- Linux desktop entries.
- Installed Steam games.

To start discovery:

1. Open **Library actions** (…).
2. Select **Find installed applications**.
3. Review the discovered applications and their paths.
4. Select the applications you want to keep.
5. Choose **Add selected**.

### Manual addition

You can add applications that discovery does not find.

1. Click **Add** or press **Ctrl+N**.
2. Select an application or shortcut.
3. Review its name and launch target.
4. Configure additional options if necessary.
5. Click **Add**.

You can also drag application files directly into the main window.

For advanced launch targets, use **Add application manually…**.

### Supported application targets

| Windows | Linux |
| --- | --- |
| EXE executables | Executable files |
| LNK shortcuts | Desktop entries |
| BAT and CMD scripts | AppImages |
| Steam games | Steam games |

## Organize your library

### Tags

Tags allow an application to belong to multiple categories.

For example, a browser can have both `work` and `personal` tags.

1. Right-click an application.
2. Open **Tags**.
3. Assign the desired tags.
4. Search using `#work` or select a tag in the sidebar.

You can customize a sidebar tag's icon and color through its context menu.

### Favorites

Mark frequently used applications as favorites for easier access.

- **Favorites** in the sidebar displays only favorite applications.
- **Favorites first** places favorite applications at the beginning of the full library.

### List and card views

Open **Library actions** (…) and choose **List** or **Cards**.

Switching views preserves the current application selection.

## Launch your first application

Press **Ctrl+Alt+Space** to open quick search.

Enter an application name, select a result using the arrow keys, and press **Enter**.

Use **Ctrl+Alt+Shift+Space** to open the full library.

## Personalization

Open **Settings → Appearance** to customize:

- Light, dark, or system theme.
- Interface text size.
- Interface animations.
- Number of visible quick-search results.

To change the interface language, open **Settings → General**, select English or Russian, and restart Fora.Deck.

## Wayland shortcuts

Global shortcuts start unassigned on Wayland.

Open **Settings → Keyboard shortcuts**, assign a shortcut, and approve the desktop permission request when available.

If your desktop does not provide a compatible shortcut portal, create a custom system shortcut using:

    foradeck --overlay

To open the full library, use:

    foradeck

Use the full executable or AppImage path if Fora.Deck is not available in your system PATH.

## What next?

- [Learn search syntax and keyboard shortcuts](Search-and-Files)
- [Create your first workspace](Scenarios-and-Workspaces)
- [Explore plugins and themes](Plugins)
- [Back up your profile](Profiles-and-Updates)

---

[← Home](Home) · [Search and Files →](Search-and-Files)