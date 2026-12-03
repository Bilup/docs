---
title: The backpack
sidebar_position: 12
---

The backpack is a collapsible shelf along the bottom of the editor. It stores pieces of a project — scripts, whole sprites, costumes, and sounds — so you can move them between sprites and between projects. It is the quickest way to carry a block stack from one sprite to another, or to reuse artwork in a different project.

## The bar

Collapsed, the backpack is a single strip with a backpack icon, the word **Backpack**, and a count of the items inside. Click it to expand; click again to collapse. Expanded, the strip grows into a panel with:

| Control | Purpose |
| --- | --- |
| Filter buttons | Narrow the list to **All**, scripts, sprites, costumes, or sounds |
| Search box | Matches item names, and also words like "code", "image", or "audio" |
| **Refresh** | Reloads the contents from storage |
| Resize handle | Drag the top edge to make the panel taller |

The height you choose is remembered between sessions. When there is nothing to show, the panel says **Backpack is empty** and reminds you to drag scripts, sprites, costumes, or sounds in; a search with no hits says **No matching backpack items**.

## What it can hold

| Item | Where it comes from |
| --- | --- |
| **Scripts** | A stack of blocks dragged out of the [workspace](/editor/workspace) |
| **Sprites** | A tile dragged out of the [sprite pane](/editor/sprites) |
| **Costumes** | An entry dragged out of the [Costumes](/editor/costumes) list |
| **Sounds** | An entry dragged out of the [Sounds](/editor/sounds) list |

Scripts are stored with a generated name such as `Script · 5 blocks`, built from the top block's text and the number of blocks in the stack. Rename them to something you will recognise later.

## Adding and using items

Drag an item onto the bar and drop it. If the backpack is collapsed, the header highlights as a drop target while you hover over it, so you do not have to open it first.

You can also right-click a block in the workspace and choose **Add to backpack**. That saves the stack the block belongs to without dragging anything.

To use an item, drag it out of the backpack and drop it where it belongs:

- a script goes into the workspace and attaches to nothing until you place it;
- a costume goes into a sprite's costume list;
- a sound goes into a sound list;
- a sprite goes into the sprite pane as a new sprite.

Items in the backpack can be renamed and deleted from the item's own menu. Whether rename is offered depends on where the backpack is stored — see below.

## Where the items live

The backpack is not stored inside the project file. Bilup keeps it on a backpack host, keyed by your account, which is why items survive reloads and are available in other projects. Two consequences follow:

- If no backpack host is configured for the build, the bar cannot load anything and stays unavailable.
- With the remote host, the contents only load while you are signed in to Bilup Accounts; signing out hides your items rather than deleting them.

A build can also be pointed at a local backpack host, in which case no account is needed and items can be renamed freely, because there is no server-side name to keep unique.

Because the backpack is outside the project, a shared `.sb3` does not carry it. If you need a script to travel with a project, keep a copy in the project itself.

## Hiding it

**Hide Backpack** in the Interface section of [Settings](/editor/settings) removes the bar entirely, which is useful on small screens where every row of pixels counts. The shortcut `Ctrl+Shift+B` toggles the same thing.

Hiding the bar does not delete anything. Turn the setting off and the items are still there.

## Addons that change the backpack

| Addon | Effect |
| --- | --- |
| **Multiple rows in backpack** | Lays the contents out as a two-way scrolling grid, like the costume library. Its settings are **Number of displayed rows** (1 to 4, default 2) and **Larger costume and script thumbnails**. |
| **Hide backpack** | Removes the backpack feature from the editor, as an alternative to the setting above. |

## See also

- [The block workspace](/editor/workspace)
- [Sprites](/editor/sprites), [costumes](/editor/costumes), and [sounds](/editor/sounds)
- [Settings](/editor/settings) and [addons](/editor/addons)
