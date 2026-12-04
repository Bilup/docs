---
title: The menu bar
sidebar_position: 2
---

The menu bar runs across the top of the editor. It holds the dropdown menus (**File**, **Edit**, **Tools**, **Bookmarks**), the **Settings** button, the project title, and, on the right, collaboration presence and your account. The Bilup logo on the far left links back to the home page.

When the window is narrow, the menus collapse behind a single **More** button. This page lists every menu and item.

## File

| Item | What it does |
| --- | --- |
| **New** | Starts an empty project, asking you to confirm if the current one has unsaved changes. |
| **New window** | Opens a second editor window. Desktop app only. |
| **Save now** | Saves to wherever the project currently lives. `Ctrl+S`. |
| **Save as a copy** | Saves a new, independent copy. `Ctrl+Shift+S`. |
| **Remix** | Starts a new project based on the current one. |
| **Remix to Bilup** | Uploads a remix to your [Bilup Accounts](/editor/project-management) account. Shown when signed in. |
| **See project page** | Opens this project's page on the community site, once it exists there. |
| **Load from your computer** | Opens a project file from disk. `Ctrl+O`. |
| **Save to your computer** | Downloads the project as a file. |
| **Package project** | Opens the current project in the [packager](/editor/packaging). `Ctrl+P`. |
| **Commit to Git…**, **Push to &#123;remote&#125;**, **Pull from &#123;remote&#125;** | Visible only when the project has a [git repository](/editor/git) with changes or a remote. |
| **Restore points** | Opens the [restore point](/editor/restore-points) manager. `Ctrl+Shift+P`. |
| **Create restore point** | Takes a manual restore point immediately. |
| **Pause autosave** / **Resume autosave** | Turns autosave on or off and shows a live countdown to the next automatic save. |

## Edit

| Item | What it does |
| --- | --- |
| **Restore Sprite / Sound / Costume** | Brings back the last thing you deleted. The label names the item. Disabled when nothing can be restored. |
| **Undo** | Reverts the last change. `Ctrl+Z`. |
| **Redo** | Reapplies it. `Ctrl+Y`. |
| **Switch to blocks / Switch to Fractch** | Flips the Code area between blocks and the text-based Fractch view (see below). |
| **Addons** | Opens the [addon settings](/editor/addons). |
| **Change Username** | Sets the username reported to projects and [cloud variables](/advanced/cloud-variables). |
| **Turn on / Turn off Turbo Mode** | Switches turbo mode. |
| **Turn on / Turn off custom FPS Mode** | Switches between 30 and 60 frames per second. See [custom FPS](/advanced/custom-fps). |
| **Enable / Disable Cloud Variables** | Toggles cloud variables for this session. When they are unavailable the item reads **Cloud Variables are not Available** and is disabled. |
| **Help** | Opens the in-editor help window. |

On the desktop app an additional item opens the desktop settings.

## Mode

A **Mode** menu appears only during the editor's April Fools period. It offers **Normal mode** and **Caturday mode** (cat-shaped blocks), with a tick beside the active one. It changes how blocks look, not how projects behave.

## Tools

| Item | What it does |
| --- | --- |
| **Git** | Opens the [version control](/editor/git) window. |
| **Terminal** | Opens a shell window over the project's virtual file system. |
| **Live Collaboration** | Opens the [collaboration](/editor/collaboration) dialog. |
| **Debugger** | Toggles the [debugger](/editor/debugger). |
| **Variable Manager** | Toggles the [variable manager](/editor/variable-manager). |
| **Project Assets Manager** | Browses the project's costumes, sounds, fonts, extensions, and stage assets as a folder tree, with search, grid and list views, and download or delete for the selection. |
| **Simple Project Analyzer** | Opens a statistics window with block counts, score-style metrics, and sprite breakdowns. |
| **Performance Profiler** | Starts or stops a 30-second profile of hot blocks, memory growth, blocked threads, and clones. |
| **ToDo** | Toggles a project to-do list. |
| **Add Extension** | Opens the [extension library](/extensions/overview). `Ctrl+.` |
| **Manage Extensions** | Lists the extensions loaded in the project. `Ctrl+Shift+E`. |

Most entries here come from built-in addons; disabling an addon removes its item from the menu.

**Terminal** gives you a command prompt on the project tree, with a `git` subset such as `status`, `add`, `commit`, and `log`; clone, pull, push and merges stay in the Git window. Mistakes edit the stored project files directly, so treat it as advanced.

## Bookmarks

The **Bookmarks** menu manages [workspace bookmarks](/editor/bookmarks): saved views of the block workspace. It has a search box, **Add Current Position**, the bookmark list grouped into categories, and **Export**, **Import**, and **Clear all**. Bookmarks are stored inside the project.

`Ctrl+Alt+T` adds a bookmark; `Ctrl+Alt+1` through `Ctrl+Alt+9` and `Ctrl+Alt+0` switch to the first ten.

## Settings

The **Settings** button (`Ctrl+,`) opens the [settings window](/editor/settings), which has a search field, section tabs and one page per section: Editor, Interface, Stage, Block Palette, Styles, Menu Bar, Autosave, Debugger, Version Control, Variable Manager, Cloud Service, Experimental, Remove Limits and Danger Zone. If nothing matches, the list shows **No settings match**.

## The right side

At the far right sit the collaboration presence indicator and your account controls; once you are signed in to Bilup Accounts, that area adds **My Stuff** and notifications, and nothing shows while signed out. The middle holds the project title on projects you own, the view counter, and **Share** and **Remix** where the project allows them.

You do not need an account to edit, load, or save a project to your computer; an account adds saving to Bilup, sharing and settings sync. Saving has no toolbar button: save state lives in the **File** menu, where **Save now** and the autosave countdown tell you what happens next.

## See also

- [The editor interface](/editor/interface)
- [Keyboard shortcuts](/editor/shortcuts)
- [Settings](/editor/settings)
- [Project management](/editor/project-management)
