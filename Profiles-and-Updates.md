# Profiles and Updates

Fora.Deck stores your library and application settings locally.

Your profile contains the information needed to preserve your personal configuration across application updates and computer migrations.

## Profile storage

Open **Settings → Profile** to view the active database location, settings paths, storage mode, and diagnostic information.

### Default storage locations

| Distribution | Location |
| --- | --- |
| Windows installer | `%LOCALAPPDATA%\Fora.Deck\` |
| Linux installed package | `~/.local/share/Fora.Deck/` by default |
| Portable ZIP | `data/` beside the executable |
| AppImage | `<AppImage filename>.data` beside the AppImage |

Operating-system configuration can change the default locations. Use the paths displayed in Settings to locate your active profile.

## Create a complete backup

1. Open **Settings**.
2. Select **Profile**.
3. Choose **Back up profile…**.
4. Select a destination.
5. Save the `.foradeckprofile` file.

### What is included?

A complete profile backup contains:

- Application entries and launch configurations.
- Custom search aliases.
- Tags and favorites.
- Launch scenarios.
- Workspaces and saved window placement.
- Application settings.
- Keyboard shortcut assignments.
- Saved file paths.
- File tags and favorites.
- Application and file usage history.
- Discovery sources.

### What is excluded?

- Original application executables.
- Original documents and media files.
- Plugin packages and local API v1 approvals.
- OS-stored GitHub authentication tokens.
- The rebuildable file index.

> [!IMPORTANT]
> Backups may contain private paths and launch arguments. Store them in a secure location. Copy your original documents separately when moving to another computer.

## Restore a profile

1. Open **Settings → Profile**.
2. Choose **Restore profile…**.
3. Select a compatible profile backup.
4. Review the backup date and contents.
5. Confirm restoration.
6. Restart Fora.Deck when prompted.

> [!WARNING]
> Restoring a backup replaces the active profile. Create a separate backup of your current configuration before proceeding.

Fora.Deck checks the backup format and schema before replacement and preserves recovery information during restoration.

## Catalog export or complete backup?

| Feature | Catalog JSON | Complete profile backup |
| --- | :---: | :---: |
| Application entries | ✓ | ✓ |
| Application settings | — | ✓ |
| Global shortcut assignments | — | ✓ |
| Launch scenarios | — | ✓ |
| Workspaces | — | ✓ |
| Saved file paths | — | ✓ |
| Usage history | — | ✓ |

Use JSON export to transfer application entries.

Use a complete profile backup to preserve your personal Fora.Deck configuration.

## Recover moved applications

Applications can become unavailable after moving a directory, changing drives, or reorganizing portable software.

To recover a moved directory:

1. Open **Settings → Profile**.
2. Select **Recover moved folder…**.
3. Review the suggested replacement paths.
4. Select the valid entries.
5. Apply the changes.

This allows you to update affected catalog entries while preserving their existing configuration.

## Application updates

Open **Settings → Update** to manage application updates.

### Update channels

| Channel | Description |
| --- | --- |
| Stable | Published stable releases. Recommended for everyday use. |
| Preview | Stable releases and pre-release builds. Intended for early testing. |

Fora.Deck uses Semantic Versioning and does not offer downgrades through the update checker.

### Check for updates

Fora.Deck checks for updates at startup.

To check manually:

1. Open **Settings → Update**.
2. Select the desired update channel.
3. Choose **Check for updates**.
4. Review the available version.
5. Confirm the update if you want to proceed.

Downloading and installation require confirmation.

## Update an installed Windows version

When a compatible installer and verification information are available, Fora.Deck can offer the installer through its update workflow.

Follow the displayed instructions to complete the update.

You can also download the installer directly from [GitHub Releases](https://github.com/ForaSource/Fora.Deck/releases).

## Update a portable Windows version

1. Create a complete profile backup.
2. Close Fora.Deck.
3. Download the new portable ZIP.
4. Extract it into a new writable directory.
5. Copy your existing `data` directory into the new installation.
6. Launch `foradeck.exe`.
7. Verify that your applications and settings are available.

Keep the previous installation until you have verified the new version.

## Update a Linux installation

### DEB

Download the new DEB package and install it using:

    sudo apt install ./filename.deb

Replace the filename with the downloaded package name.

### AppImage

An AppImage normally keeps its profile in an adjacent directory named after the complete AppImage filename.

For example:

    Fora.Deck.AppImage
    Fora.Deck.AppImage.data/

If the new AppImage has a different filename, rename the corresponding profile directory before launching it.

    Fora.Deck-New.AppImage
    Fora.Deck-New.AppImage.data/

## Migrating from XLibrary

Fora.Deck is the successor to XLibrary.

When upgrading from an installed XLibrary build, Fora.Deck copies the previous catalog and settings into its new profile directory on first launch.

For portable installations, Fora.Deck creates `foradeck.db` inside the existing `data` directory.

Before migrating:

1. Create a profile backup.
2. Close XLibrary.
3. Install or extract Fora.Deck.
4. Preserve your existing portable data directory if applicable.
5. Launch Fora.Deck.
6. Verify your catalog and settings.

Keep the original catalog until migration has been verified.

## Troubleshooting

### My library is empty after an update

Check the active database path in **Settings → Profile**.

Common causes include:

- A missing portable `data` directory.
- A renamed AppImage.
- Starting a different installation.
- Using a different operating-system account.

Locate your original profile before restoring a backup.

### My applications are marked as unavailable

Verify that their original drives and directories are accessible.

If a folder was moved, use **Recover moved folder…**.

### Fora.Deck fails to start after installing a plugin

Start Fora.Deck in [safe mode](Plugins#safe-mode) and disable the problematic plugin.

## Further reading

- [Profile documentation](https://github.com/ForaSource/Fora.Deck/blob/main/docs/profile.md)
- [Update documentation](https://github.com/ForaSource/Fora.Deck/blob/main/docs/updates.md)
- [Catalog management](https://github.com/ForaSource/Fora.Deck/blob/main/docs/catalog.md)
- [GitHub Releases](https://github.com/ForaSource/Fora.Deck/releases)

---

[← Plugins](Plugins) · [Home](Home)