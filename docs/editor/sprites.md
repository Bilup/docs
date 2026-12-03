---
title: Sprites
sidebar_position: 4
---

Sprites are the objects in a project: characters, buttons, scenery that moves, anything with its own scripts, costumes, and sounds. The sprite pane sits below the [stage](/editor/stage) and does three things: it lists every sprite, it shows the properties of the selected sprite, and it adds new ones.

## The sprite list

Each sprite is a tile showing a thumbnail and its name, laid out in a grid. Click a tile to select that sprite; the **Code**, **Costumes**, and **Sounds** tabs then edit it, and the tile is highlighted. Drag tiles to reorder them.

Right-clicking a tile opens a small menu:

| Item | Effect |
| --- | --- |
| **duplicate** | Makes a full copy, including scripts, costumes, and sounds. |
| **export** | Saves the sprite as a `.sprite3` file you can import into any project. |
| **delete** | Removes the sprite. **Edit → Restore Sprite** brings it back until the next deletion. |

To rename a sprite, edit the **Sprite** name field above the list rather than using the menu.

## Sprite properties

When a sprite is selected, its properties appear above the list:

| Property | Meaning |
| --- | --- |
| **Sprite** | The sprite's name. |
| **x** and **y** | Its position on the stage. `(0, 0)` is the centre. |
| **Show** | Whether the sprite is visible, as a pair of eye buttons. |
| **Size** | Scale as a percentage, where 100 is the costume's natural size. |
| **Direction** | Where the sprite points, set with the dial. |

These are the same values the sprite's own scripts read and write with [motion](/blocks/motion) and [looks](/blocks/looks) blocks; editing them here changes the sprite straight away.

In the small stage layout the pane shrinks: only the name, `x`, and `y` remain.

## Rotation style

The direction dial also carries the rotation style, which decides how the costume follows the direction:

| Style | Behaviour |
| --- | --- |
| **All around** | The costume rotates freely to face its direction. |
| **Left-right** | The costume only flips horizontally, so it never appears upside down. |
| **Don't rotate** | The costume never turns, whatever the direction. |

The style is saved with the sprite and can be changed from scripts with `set rotation style`.

## Adding sprites

The round button at the bottom-right of the pane offers four ways to add a sprite:

| Option | Effect |
| --- | --- |
| **Choose a Sprite** | Opens the built-in sprite library, with a search box and category filters. |
| **Paint** | Creates a blank sprite and opens the [paint editor](/editor/costumes) on it. |
| **Surprise** | Adds a random sprite from the library. |
| **Upload Sprite** | Loads files from your computer. Accepts `.svg`, `.png`, `.bmp`, `.jpg`, `.jpeg`, `.jfif`, `.webp`, `.gif`, `.sprite2`, and `.sprite3`, one or many at a time. |

Each new sprite gets a default name, one costume, and an empty script area. Uploaded images become costumes of the new sprite.

## Moving scripts between sprites

The pane is also a drop target. Drag a script from the [workspace](/editor/workspace) and drop it on another sprite's tile: a copy of the stack is added to that sprite's workspace and removed from the original, which is faster than copy and paste when both sprites are visible. Dropping a costume or sound on a sprite tile adds it to that sprite.

## The stage tile

At the right end of the list is the stage's own tile. Selecting it switches the editing area to the stage: the **Costumes** tab becomes **Backdrops**, and the **Code** and **Sounds** tabs edit the stage's scripts and sounds. The stage has no position, size, or direction, so the properties row is replaced by a note that the stage is selected.

## Finding sprites

With many sprites in a project, two addons help:

- **Search box in sprite pane** adds a filter box above the sprite list that matches sprite names.
- **Sprite File List View** turns the list into a file-explorer style view with folders, using `//` in sprite names to group them.

Both are editor-side arrangements; the project itself is unchanged.

## See also

- [Costumes and the paint editor](/editor/costumes)
- [Sounds and the sound editor](/editor/sounds)
- [The stage](/editor/stage)
- [Motion](/blocks/motion) and [Looks](/blocks/looks) blocks
