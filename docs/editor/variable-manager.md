---
title: The variable manager
sidebar_position: 20
---

The variable manager is an editor tool that lists every [variable and list](/editor/variables) in the project in one window, shows their current values, and lets you edit those values while the project runs. It is much quicker than covering the stage in monitors when you want to watch a dozen values at once.

It is not part of the Code tab's variable UI. The **Make a Variable** and **Make a List** buttons in the [blocks palette](/editor/blocks-palette) still create variables, and the palette's right-click menu still deletes them. The manager reads and edits what already exists.

## Opening it

Choose **Tools → Variable Manager** in the [menu bar](/editor/menu-bar) and pick it again to close it. The window opens as a floating panel that you can move and resize like the editor's other tool windows.

The entry is provided by the built-in variable manager addon. If the addon is disabled in [addon settings](/editor/addons), the item is absent from the Tools menu.

## What it lists

The window is split into two sections:

| Section | Contents |
| --- | --- |
| **For this Sprite** | The local variables and lists of the sprite currently selected in the [sprite pane](/editor/sprites) |
| **For All Sprites** | The global variables and lists, which belong to the stage |

Each row shows a name field, the current value, and, where relevant, a **List** or **Cloud** badge. A header on each section counts how many rows it holds.

Above the list there is a search box and four filter buttons, **All**, **Vars**, **Lists**, and **Cloud**, each with a live count. Search matches names and values, so you can look for a variable by typing part of what it currently contains. If nothing matches, the window says **No variables found** and suggests clearing the search or filters. A **Refresh** button reloads the contents.

Lists show one item per line in a multi-line box. Values longer than the display limit are replaced by a button that reads **Variable too large to display** until you click it.

## Editing values

Click a value and type a new one. For a variable the whole string is replaced; for a list each line becomes one item, so an empty line is dropped. The change goes straight into the running project, which means a script reading the variable sees the new value on its next frame.

While a value field has focus, live updates for that row pause so your typing is not overwritten. Press `Escape` to abandon the edit and restore the current value.

The button beside each row shows or hides that variable's [monitor](/editor/stage) on the stage, so you can move a value you care about out of the manager and onto the stage without hunting through the palette.

## Renaming

Edit the name field to rename. The manager refuses a blank name and refuses a name that is already taken, either by another variable of the same type in the sprite or by a global when the target is the stage; the field flashes and reverts. Renaming a cloud variable keeps its `☁` prefix.

Renaming here is the same operation as renaming in the palette, so the blocks that reference the variable follow the new name.

## Deleting and unused variables

The manager has no delete button. To remove a variable or list, right-click it in the blocks palette and choose the delete item, which also reports how many blocks use it.

Finding variables that nothing uses is a separate job. The **Developer tools** addon adds **Clean up Blocks +** to the canvas right-click menu; after tidying the workspace it scans for local variables and lists with no references and offers to delete them, listing the names first. Only local ones are considered — a global with no visible use may still be read by a sprite you have not checked.

Keeping the manager open while you tidy is a useful habit: the counts in its section headers drop as the unused entries go away.

## Settings

The **Variable Manager** page of the [settings window](/editor/settings) holds its options:

| Setting | Default | Effect |
| --- | --- | --- |
| **Default view** | All | Which filter is selected when the window opens: All, Variables, Lists, or Cloud |
| **Live update** | On | Refreshes values continuously while the project runs; turning it off helps large projects |
| **Update interval (ms)** | 50 | Minimum time between refreshes; higher values reduce CPU use |
| **Variable display limit** | 1,000,000 | Character count above which a variable value hides behind the "too large" button |
| **List display limit** | 5,000,000 | The same limit for list contents |

These are editor preferences, stored per browser rather than in the project, so they do not travel with a shared `.sb3`.

## See also

- [Variables and lists](/editor/variables)
- [The debugger](/editor/debugger)
- [Cloud variables](/advanced/cloud-variables)
- [Settings](/editor/settings) and [addons](/editor/addons)
