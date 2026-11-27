# QuPath extension bentofx

This repo contains an extension which integrates BentoFX docking panels into QuPath.

![Screenshot with extension enabled](assets/qupath-bentofx-screenshot.png)

You can follow its progress over at https://forum.image.sc/t/qupath-gui-with-dockable-panels-experimental-proof-of-concept/115582

BentoFX is available over at https://github.com/Col-E/BentoFX/

No need to download the BentoFX jar though, it gets integrated in the extension through gradle and shadowJar.

It started out as a UX experiment, and it has become quite useful. Expect some rough edges, and note that it replaces
QuPath's own layout while it is on (it can be switched off again at any time, see below).

## Using it

Install the extension, then choose **Extensions > BentoFX extension > Initialisation**. QuPath's analysis tabs and
viewers are turned into dockable panels. To have this happen every time QuPath starts, tick *Enable BentoFX when
QuPath starts* in QuPath's Preferences (it takes effect at the next start).

**Extensions > BentoFX extension** has:

| Item | What it does |
|------|--------------|
| Initialisation | Turns QuPath's layout into BentoFX panels |
| Capture floating windows | Docks the floating dialogs that are open now (see *Dialogs*) |
| Save layout / Restore layout | Saves the arrangement of panels, or puts it back |
| Deactivate BentoFX | Gives QuPath its own layout back |

## Features

### Panels and viewers
- **Dockable analysis tabs.** Project, Image, Annotations, Workflow and the other analysis tabs are panels that can be
  dragged anywhere: split the window, stack them, or tear them out into windows of their own.
- **Several viewers, freely arranged.** Viewers are tabs too. Drag them next to each other, above or below, or into
  separate windows. The *Add row* and *Add column* menu items split the current viewer's pane, and every viewer pane
  has a browser-style **+** button to open a new viewer. Tabs are titled with the image name (respecting QuPath's
  *mask image names* preference), or "New Viewer" when there is no image.
- **Viewer menu items work as expected.** Close, detach and attach viewer act on the panels. Items that only make sense
  for QuPath's fixed grid (grid sizes, remove row/column, reset sizes) tell you they are not available instead of
  acting on a grid that is no longer shown. Viewers that were already detached when BentoFX starts are brought back in.
- **Dropping images and files onto a viewer still works**, without getting in the way of dragging tabs.
- **Show analysis pane** (View menu, toolbar, Shift+A) hides and shows the analysis panel as usual.
- **Tabs added by scripts** to QuPath's analysis tab pane show up as panels, can be closed (the script's close handlers
  still run), and follow later changes to their title and tooltip.
- The annotation list, measurement table and hierarchy keep updating even when their tab is not the one in front.

### Dialogs
Floating QuPath windows (Log, Script editor, Context help, plugin dialogs such as InstanSeg, ...) are **captured** into
BentoFX panels.
- **Automatic by default**: a dialog is docked as soon as it opens, and docked again if you close its tab and reopen
  it. Narrow dialogs go into the analysis area, wide ones next to the viewers; from there you can drag them anywhere.
- **Manual capture** (preference *Capture windows manually*): dialogs are left alone until you ask. A magnet button is
  added to the toolbar, and *Capture floating windows* is in the menu too. Either also brings torn-off panels and
  detached viewers back into the main window.
- Closing a captured tab gives the dialog back to its own window, and deactivating BentoFX releases all of them.
- QuPath's keyboard shortcuts (such as `-` or `m`) do not fire while you type in a docked text editor.
- QuPath's *Context help* keeps working while docked.
- Panels keep their pixel size when the window is resized or other panels are added; viewers share the remaining
  space. The drop hint shows the size a panel will really get.

### Tabs
- **Right-click a tab** to choose where its pane's tab bar sits (top, left, bottom or right) and to minimise the pane
  down to just its tab bar. A pane at the window edge with its tabs on the left or right becomes a slim rail.
- Tabs scroll with the mouse wheel when there are too many to fit.
- Tab titles follow the QuPath theme (light or dark) and are evenly spaced.

### Layouts
- **Save layout** stores how the panes are split and sized, which tabs each holds, which is selected, where the tab
  bars are, which panes are minimised and which windows were torn out. It is saved as `bentofx-layout.json` in your
  QuPath user directory.
- **Restore layout** puts it back; extra viewers are created if the saved layout had more. Dialogs that are not open
  yet are docked into their saved place when they are next opened.
- Tick *Restore saved layout when BentoFX starts* in the Preferences to do this automatically.

### Preferences
Under the *BentoFX extension* heading in QuPath's Preferences:

| Preference | Default |
|------------|---------|
| Enable BentoFX when QuPath starts | off |
| Restore saved layout when BentoFX starts | off |
| Capture windows manually (adds the toolbar capture button) | off |

## Build the extension

Building the extension with Gradle should be pretty easy - you don't even need to install Gradle separately, because the 
[Gradle Wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html) will take care of that.

Open a command prompt, navigate to where the code lives, and use
```bash
gradlew shadowJar
```

The built extension should be found inside `build/libs`.
You can drag this onto QuPath to install it.
You'll be prompted to create a user directory if you don't already have one.

## License

This started as an experiment, and you're free to use it however you like.
You can treat the contents of *this repository only* as being under [the Unlicense](https://unlicense.org) (except for the Gradle wrapper, which has its own license included).

If you use it to create a new QuPath extension, I'd strongly encourage you to select a suitable open-source license for the extension.

Note that *QuPath itself* is available under the GPL, so you do have to abide by those terms: see https://github.com/qupath/qupath for more.
