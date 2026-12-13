# Scenarios and Workspaces

Fora.Deck provides two ways to automate your daily workflow.

**Scenarios** launch applications in a defined sequence.

**Workspaces** bring applications, documents, folders, browser tabs, and window layouts together.

## Which one should I use?

| Feature | Scenarios | Workspaces |
| --- | :---: | :---: |
| Launch multiple applications | ✓ | ✓ |
| Custom launch order | ✓ | ✓ |
| Delays between applications | ✓ | — |
| Browser profiles | ✓ | ✓ |
| Files and folders | — | ✓ |
| Web links | — | ✓ |
| Browser sets | — | ✓ |
| Window capture | — | ✓ |
| Window positioning | — | ✓ |

Window capture and positioning depend on platform support.

## Launch scenarios

A launch scenario is a sequence of applications that Fora.Deck opens in a specified order.

### Create a scenario

1. Open **Scenarios**.
2. Create a new scenario.
3. Enter a recognizable name.
4. Add applications in the desired launch order.
5. Configure optional delays and browser profiles.
6. Save the scenario.

### Example: Development

| Step | Application | Delay |
| --- | --- | --- |
| 1 | Visual Studio Code | None |
| 2 | Web browser | 2 seconds |
| 3 | Communication application | 1 second |

A delay can give an application additional time to initialize before the next step begins.

### Running a scenario

During execution, each step displays its current status.

- Waiting
- Delay
- Launching
- Success
- Error
- Skipped

A successful step means the launch command was accepted. The application may still be initializing.

Stopping a scenario skips remaining steps and leaves already launched applications running.

## Workspaces

A workspace represents everything you need for a particular activity or project.

A workspace can contain up to 32 resources.

### Supported resources

- Library applications.
- Local files.
- Folders.
- HTTP and HTTPS links.
- Browser sets.

### Create a workspace

1. Open **Workspaces**.
2. Select **New workspace**.
3. Enter a workspace name.
4. Add applications, files, folders, or links.
5. Arrange resources in the desired order.
6. Configure launch and window options.
7. Save the workspace.

Drag resources or use **Move up** and **Move down** to change their order.

Clear a resource's checkbox to temporarily exclude it from future runs.

## Example workspaces

### Development

- Code editor.
- Project directory.
- Terminal.
- GitHub repository.
- Framework documentation.

### Study

- Lecture notes.
- PDF textbook.
- Assignment folder.
- Educational websites.
- Web browser with a study profile.

### Gaming

- Game launcher.
- Communication application.
- Game-specific tools.
- Community website.

## Capture open windows

On Windows and compatible X11 desktops, Fora.Deck can create a workspace from currently open windows.

1. Arrange your application windows.
2. Open **Workspaces**.
3. Choose **Capture open windows**.
4. Review the detected windows.
5. Select the applications you want to include.
6. Choose **Review workspace**.
7. Enter a name and save the workspace.

If multiple library entries match the same executable, select the appropriate launch configuration.

If an application is missing from your library, use **Add file to library**.

## Window positioning

Fora.Deck saves window positions relative to the monitor's usable area.

When a previously used monitor is disconnected, Fora.Deck attempts to use the primary monitor.

Window restoration depends on the operating system, desktop environment, and behavior of the target application.

## Browser sets

A browser set stores multiple web addresses that should open together.

### Create a browser set

1. Open the workspace editor.
2. Choose **Browser set**.
3. Select a browser from your library.
4. Choose a window mode and browser profile if available.
5. Enter one web address per line.
6. Save the resource.

A browser set supports up to 64 links, subject to browser command-length limits.

### Import browser tabs

Choose **From browser** in the browser set editor.

Depending on the browser and available integration, you can use:

- **Read saved tabs** to import a saved browser session.
- **Read live tabs** to retrieve tabs through a supported local DevTools connection.

Review the detected tabs and select the addresses you want to save.

> [!NOTE]
> Saved browser sessions may differ from the tabs currently visible in the browser. Private tabs and non-web addresses are excluded from import.

### Browser compatibility

Saved session import supports detected profiles from:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Brave
- Opera
- Opera GX

Availability depends on whether the browser provides a readable session file.

## Run a workspace

Select a saved workspace and choose **Run workspace**.

Fora.Deck checks the configured resources and displays relevant warnings before launch.

You can also launch a workspace directly from quick search.

    @development

The run report displays the outcome of each processed resource, including missing targets, accepted launch requests, window reuse, and verified positioning.

Choose **Cancel run** to stop pending resources. Already opened applications remain running.

## Platform support

| Feature | Windows | Linux X11 | Linux Wayland |
| --- | :---: | :---: | :---: |
| Manual workspaces | ✓ | ✓ | ✓ |
| Application launching | ✓ | ✓ | ✓ |
| Files and folders | ✓ | ✓ | ✓ |
| Browser sets | ✓ | ✓ | ✓ |
| Window capture | ✓ | ✓* | — |
| Window positioning | ✓ | ✓* | — |
| Window reuse | ✓ | ✓* | — |

\* Requires a compatible X11 desktop and verifiable window information.

## Backup and recovery

Scenarios and workspaces are included in complete profile backups.

See [Profiles and Updates](Profiles-and-Updates) before moving your library to another computer.

---

[← Search and Files](Search-and-Files) · [Home](Home) · [Plugins →](Plugins)