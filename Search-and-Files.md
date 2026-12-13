# Search and Files

Fora.Deck provides application search, file search, folder browsing, workspace search, and a built-in calculator.

## Quick search

Press **Ctrl+Alt+Space** to open quick search from anywhere on supported desktops.

Start typing to find an application. Use the arrow keys to select a result and press **Enter** to launch it.

Press **Esc** to dismiss quick search.

The button on the right opens the full library with the current query.

## Application search

Fora.Deck searches application names, executable filenames, and custom aliases.

Search supports:

- Case-insensitive matching.
- Word prefixes and abbreviations.
- Limited typo correction.
- English/Russian keyboard layout correction.
- Multiple tag conditions.
- Search aliases.

For example, `vsc` can match Visual Studio Code, and `пщщпду` can match Google.

### Search syntax

| Query | Description |
| --- | --- |
| `chrome` | Find matching applications. |
| `#dev` | Show applications tagged `dev`. |
| `#work #chat` | Require both tags. |
| `-#games` | Exclude applications tagged `games`. |
| `#work -#games` | Include work applications and exclude games. |
| `#dev code` | Combine a tag filter with a text query. |

Tag conditions are exact. All required tags must match.

### Search aliases

Aliases allow you to find applications using alternative names.

For example, you can assign `editor` to Visual Studio Code.

1. Open **Edit application**.
2. Expand **More options**.
3. Open **In the library**.
4. Add the desired search aliases.
5. Save your changes.

## Keyboard shortcuts

### General shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+Alt+Space | Open quick search |
| Ctrl+Alt+Shift+Space | Open the full library |
| Ctrl+K | Focus library search |
| Ctrl+N | Add an application or file |
| Enter | Launch or switch to the selected application |
| Ctrl+Enter | Request a new application instance |
| Alt+Enter | Open the application's folder |
| Ctrl+Shift+C | Copy the application's path |
| Delete | Remove the selected catalog entry after confirmation |

### Quick-search shortcuts

| Shortcut | Action |
| --- | --- |
| ↑ / ↓ | Navigate results |
| Alt+1 through Alt+9 | Open one of the first nine results |
| Alt+0 | Open the tenth result |
| Tab | Open result actions |
| Shift+F10 | Open result actions |
| Esc | Close the menu or dismiss quick search |

Customize shortcuts in **Settings → Keyboard shortcuts**.

> [!NOTE]
> Applications may reuse an existing window even when a new instance is requested.

## File search

File search is disabled by default.

To enable it:

1. Open **Settings → File search**.
2. Select an indexing mode.
3. Save your settings.
4. Select **Files** in the library or quick search.

Application and file results are displayed separately. Both search windows share the selected mode.

### Indexing modes

| Mode | Behavior |
| --- | --- |
| Off | Disables indexing and automatic refreshes. |
| Basic | Recursively indexes Desktop, Documents, and Downloads. Other accessible local drives are checked at their root and one directory level below it. |
| Full | Recursively scans accessible local drives, including system and build directories. |

> [!WARNING]
> Full indexing can take a long time. Basic mode with additional folders is recommended for most users.

### Additional folders and exclusions

Use **Additional recursive folders** to include directories outside the standard indexing scope.

Use **Excluded folders and files** to prevent selected locations from appearing in indexed search.

Exclusions take priority over additional folders.

### File search examples

| Query | Description |
| --- | --- |
| `report` | Find filenames containing report. |
| `.pdf` | Find PDF documents. |
| `*.png` | Find PNG images. |
| `report-??.txt` | Match filenames such as report-01.txt. |
| `#work *.pdf` | Find PDF files tagged work. |
| `-#archive *.docx` | Find Word documents excluding the archive tag. |

The `*` wildcard matches any number of characters. The `?` wildcard matches one character.

### File indexing and privacy

The file index stores paths and metadata locally.

Document contents are not indexed or uploaded by file search.

The completed index is automatically refreshed no sooner than six hours after the previous complete scan.

To request an immediate update, choose **Refresh file index**.

## My files

**My files** is a collection of saved links to frequently used documents.

To save a file:

1. Find it using file search.
2. Right-click the result.
3. Select **Save to My files**.

You can also add documents directly through **Add** or drag them into the main window.

Saved files remain available in the collection after restarting Fora.Deck, independently of the indexing scope.

> [!IMPORTANT]
> My files stores references to original documents. Removing a saved entry leaves the original file on disk.

## Folder browsing

With file search enabled and **Files** selected, enter a folder path to browse its contents.

Examples:

| Path | Description |
| --- | --- |
| `C:\Users\` | Browse a Windows directory. |
| `%USERPROFILE%` | Open the current Windows user directory. |
| `/home/` | Browse a Linux directory. |
| `~/` | Browse the current user's home directory. |
| `$HOME/` | Expand the home environment variable. |

Press **Enter** on a folder to browse it or on a document to open it using its associated application.

## Calculator

Enter an arithmetic expression directly into search.

| Expression | Result |
| --- | --- |
| `2+3*4` | 14 |
| `(2+3)*4` | 20 |
| `sqrt(81)` | 9 |
| `2^8` | 256 |
| `(12+6)/3` | 6 |

Press **Enter** to copy the calculated result.

## Workspace search

Enter `@` in quick search to display available workspaces.

Type a workspace name after it to filter the results.

For example:

    @development

Select a workspace and press **Enter** to start its launch process.

See [Scenarios and Workspaces](Scenarios-and-Workspaces).

## Troubleshooting

### An application is missing from search

- Clear the current search query.
- Check the selected sidebar section.
- Remove active tag filters.
- Verify that the application exists in the library.
- Check whether Applications or Files is selected.

### A file is missing from search

- Verify that file search is enabled.
- Check the selected indexing mode.
- Add the containing folder to additional recursive folders.
- Review excluded folders and files.
- Refresh the file index.
- Check the indexing diagnostics for unavailable sources.

---

[← Getting Started](Getting-Started) · [Home](Home) · [Scenarios and Workspaces →](Scenarios-and-Workspaces)