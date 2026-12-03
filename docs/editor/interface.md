---
title: The editor interface
sidebar_position: 1
---

The Bilup editor is where you build projects. It runs in the browser at [com.bilup.org](https://com.bilup.org/) and in the desktop app, with the same layout in both. This page is a map of the window.

## The regions of the window

| Region | Where it is | What it is for |
| --- | --- | --- |
| [Menu bar](/editor/menu-bar) | Across the top | File, Edit, Tools, Bookmarks, Settings, project title, account |
| Tab strip | Top of the editing area | Switches between **Code**, **Costumes** (or **Backdrops**), and **Sounds** |
| [Blocks palette](/editor/blocks-palette) | Left column of the Code tab | Every block, grouped by category, plus search and add-extension buttons |
| [Workspace](/editor/workspace) | Centre of the Code tab | The canvas where scripts are assembled |
| Stage header | Above the stage | Green flag, pause, frame step, stop, stage size, fullscreen |
| [Stage](/editor/stage) | Right side, upper half | Where the project runs, plus monitors and the answer box |
| [Sprite pane](/editor/sprites) | Right side, below the stage | The sprite list, sprite properties, and the stage tile |
| [Backpack](/editor/backpack) | Bottom of the window | A shelf for scripts, sprites, costumes, and sounds |

## The menu bar

The bar holds the dropdown menus, the Settings button, and the project title. See [the menu bar](/editor/menu-bar) for every item, and read on for the parts of the bar that are not menus.

- The **Bilup logo** on the far left is a link to the home page.
- The **project title** sits in the middle of the bar on projects you own. On shared projects the same space shows the author, the view counter, and the **Share** and **Remix** buttons.
- On the right, the **collaboration presence** area shows who else is in the session, and the **account** area holds **My Stuff** and notifications once you are signed in.
- If the compiler finds errors, a warning item appears next to the menus with a count. It lists each error by sprite and block so you can track it down.

Saving is not a button in the bar. **File → Save now** and the autosave countdown are the place to look.

## The three tabs

The tabs at the top-left of the editing area decide what the big panel shows for the selected sprite or for the stage:

- **Code** shows the [blocks palette](/editor/blocks-palette) and the [workspace](/editor/workspace).
- **Costumes** shows the [paint editor](/editor/costumes). With the stage selected the same tab is labelled **Backdrops**.
- **Sounds** shows the [sound editor](/editor/sounds).

The tabs only change the editing area. The stage, sprite pane, and menu bar stay put, and the panel follows the selection when you switch sprites.

## The Code tab

The palette is the narrow strip on the left, with one colour per category, and the workspace is the large canvas beside it. At the bottom-left of the palette sit two round buttons:

- **Find Blocks** (a magnifier) opens the [find bar](/editor/find-bar) over the workspace.
- **Add Extension** opens the [extension library](/extensions/overview).

**Hide Extension Button** removes the second one, and the auto-hiding block palette addon can take over the whole strip.

## The stage side

The right side of the window is a column with the stage on top and the sprite pane underneath.

The **stage header** sits above the canvas and holds the run controls (green flag, optional pause button, optional frame step, stop), the turbo and frame-rate indicators, the stage-size buttons, and the fullscreen button. See [the stage](/editor/stage).

The **sprite pane** lists sprites as tiles with thumbnails and names, shows the selected sprite's name, position, visibility, size, and direction, and ends with a round add-sprite button. The stage has its own tile at the right of the list, because it also has scripts, backdrops, and sounds. See [sprites](/editor/sprites).

The stage-size buttons (hide, small, large, full) change how much room the stage takes and how much detail the sprite pane shows. In the small layout the sprite properties shrink to the name plus `x` and `y`.

## The backpack

The backpack is a collapsible bar along the bottom edge of the window, under the editing area. Drag a script, sprite, costume, or sound onto it to keep a copy, and drag items back out to reuse them. The **Hide Backpack** setting removes the bar entirely. See [the backpack](/editor/backpack).

## Small controls in the corners

- **Bottom-left of the palette**: the Find Blocks and Add Extension buttons.
- **Bottom-right of the workspace**: the zoom controls, with buttons to zoom in, zoom out, and reset the zoom.
- **Bottom-right of the sprite pane**: the add-sprite button, which offers **Choose a Sprite**, **Paint**, **Surprise**, and **Upload Sprite**.
- **Hovering a list item**: a delete button appears on sprites, costumes, and sounds. **Hide Delete Button** turns those off.

## Editor view and player view

The same build renders two ways. The **editor** shows everything above. The **player** shows only the stage and its controls, which is what visitors see on a project page or in an [embed](/advanced/embedding). The stage-size buttons disappear and only the run controls and the fullscreen button remain.

## See also

- [Editor tour](/getting-started/editor-tour) for a guided first look
- [The menu bar](/editor/menu-bar) and [keyboard shortcuts](/editor/shortcuts)
- [Settings](/editor/settings) and [addons](/editor/addons)
- [Project management](/editor/project-management): new, save, load, and share
