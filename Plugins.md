# Plugins

Fora.Deck supports plugins that extend the application, customize its appearance, and interact with library data through the plugin API.

You can install packages from the integrated plugin market or add local packages manually.

[Browse the plugin registry](https://github.com/ForaSource/Fora.Deck.Plugins) · [Plugin development guide](https://github.com/ForaSource/Fora.Deck/blob/main/docs/plugins.md)

## Plugin market

The plugin market provides access to packages available in the Fora.Deck plugin registry.

Open **Plugins → Plugin market** to browse available packages.

You can:

- Search by name, ID, or author.
- Filter packages by type.
- Review package information.
- Inspect source code on GitHub.
- Install available packages.
- Refresh the catalog.

An internet connection is required to download packages.

## Install a plugin

1. Open **Plugins**.
2. Select **Plugin market**.
3. Find the desired package.
4. Review its description, author, and source.
5. Click **Install**.
6. Open **My plugins**.
7. Enable the installed plugin and review the approval prompt.

Installation and activation are separate actions.

## Install a theme

1. Open **Plugins → Plugin market**.
2. Find a theme.
3. Install and enable it.
4. Restart Fora.Deck if required by the plugin.
5. Open **Settings → Appearance**.
6. Select the installed theme.

## Plugin types

Fora.Deck supports JavaScript and native C++ API v1 plugins.

| Feature | JavaScript | C++ |
| --- | --- | --- |
| Entry file | `main.js` | `plugin.dll` or `plugin.so` |
| OS isolation | Required | No |
| Configurable catalog permissions | Yes | No |
| Activation | Immediate | After restart |
| Compatible native build required | No | Yes |

### JavaScript plugins

JavaScript plugins run in an isolated environment when the required operating-system facilities are available.

They can customize presentation and request access to supported catalog operations.

On Linux, JavaScript plugins require bubblewrap and permitted user namespaces.

### Native C++ plugins

Native plugins run inside the Fora.Deck process.

They require a compatible architecture, compiler, Qt version, and runtime ABI.

> [!WARNING]
> Native plugins have access to the application process. Enable them only when you trust their author, source, and build.

Source-only packages require a compatible build before they can be installed manually.

## Market labels

| Label | Meaning |
| --- | --- |
| Official | The listed author is ForaSource. |
| Trusted | Other JavaScript packages in the registry. |
| Reviewed by developers | Other C++ packages in the registry. |

Market labels are based on registry metadata. They do not verify digital signatures or automatically grant permissions.

## Plugin permissions

JavaScript plugins can operate without access to personal catalog data.

To manage permissions:

1. Open **Plugins → My plugins**.
2. Select an approved JavaScript plugin.
3. Open **Permissions…**.
4. Choose a preset or configure permissions manually.
5. Save your changes.

Available permission configurations include:

- No catalog access.
- Basic read access.
- Basic read access with permission to propose additions and edits.
- Custom permissions for individual collections and operations.

Fora.Deck previews proposed catalog changes and requests confirmation before applying them.

Grant only the permissions required by the plugin.

## Install a local plugin

A plugin package contains a JSON manifest and an entry file.

### JavaScript package

    my-plugin/
    ├── manifest.json
    └── main.js

### Native Windows package

    my-plugin/
    ├── manifest.json
    └── plugin.dll

### Native Linux package

    my-plugin/
    ├── manifest.json
    └── plugin.so

To install a local package:

1. Open **Plugins → My plugins**.
2. Choose **Add manifest…**.
3. Select the plugin's JSON manifest.
4. Review the package information.
5. Enable the plugin.

Fora.Deck remembers the manifest's absolute path. Keep the package in its original location.

Alternatively, place each package in a separate directory under `addons/` in the active profile.

## Remove a plugin

### Market packages

Select the installed package and choose **Uninstall**.

Confirm the operation to remove its package directory.

Move any personal files out of the package directory before uninstalling.

### Local packages

Use **Remove manifest from list** to remove a manually added manifest.

The original package files remain on disk.

## Safe mode

If a plugin prevents Fora.Deck from starting normally, launch the application in safe mode.

### Windows

Open PowerShell in the application directory.

    .\foradeck.exe --safe-mode

### Linux

    foradeck --safe-mode

### AppImage

    ./filename.AppImage --safe-mode

Safe mode starts Fora.Deck with its built-in interface and without loading user modules.

Open **Plugins**, disable the problematic package, and restart normally.

## Create your own plugin

Fora.Deck provides a plugin API for developers and a self-contained authoring guide suitable for AI-assisted development.

- [Plugin API documentation](https://github.com/ForaSource/Fora.Deck/blob/main/docs/plugins.md)
- [Plugin authoring manual](https://github.com/ForaSource/Fora.Deck/blob/main/docs/plugin-authoring.md)
- [Plugin SDK](https://github.com/ForaSource/Fora.Deck/tree/main/sdk)
- [Example plugins](https://github.com/ForaSource/Fora.Deck/tree/main/examples/plugins)
- [Plugin registry](https://github.com/ForaSource/Fora.Deck.Plugins)

---

[← Scenarios and Workspaces](Scenarios-and-Workspaces) · [Home](Home) · [Profiles and Updates →](Profiles-and-Updates)