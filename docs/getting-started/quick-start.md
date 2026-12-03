---
title: Quick start
sidebar_position: 3
---

# Quick start

This page builds a small working project from an empty editor. It assumes no prior Bilup experience and needs no account.

## Open the editor

Go to [com.bilup.org](https://com.bilup.org/) and open the editor, or go directly to [com.bilup.org/editor.html](https://com.bilup.org/editor.html). The editor starts on the **Code** tab for the selected sprite.

The window has three editing tabs at the top left:

- **Code** shows the block palette and the workspace.
- **Costumes** shows the paint editor for the selected sprite. When the stage is selected, this tab is labelled **Backdrops**.
- **Sounds** shows the sound editor.

## Add code

The [blocks palette](/editor/blocks-palette) is on the left, grouped by category. The [workspace](/editor/workspace) in the middle is where scripts are assembled.

1. From **Events**, drag a `when green flag clicked` block into the workspace. This hat block starts a script when the project runs.
2. From **Looks**, drag a `say [Hello!] for (2) seconds` block and snap it under the hat.
3. From **Motion**, drag a `move (10) steps` block underneath.
4. From **Control**, drag a `forever` block around the `move` block so the sprite keeps moving.

Blocks snap together when their notches line up. To remove a block, drag it back onto the palette.

## Run it

The [stage](/editor/stage) is on the right, with the run controls above it. Click the **green flag** to start the project; the sprite says hello and begins to move. Click the **stop** sign to halt every script.

Pause and frame-step buttons can also appear beside the green flag. They are controlled by **Show Pause Button** and **Show Frame Step Button** in [settings](/editor/settings).

If the sprite walks off the edge, add `if on edge, bounce` from **Motion** inside the `forever` loop.

## Change how it looks and sounds

Select the stage in the [sprite pane](/editor/sprites) and open the **Backdrops** tab to choose or draw a backdrop. Select a sprite and open **Costumes** to edit its appearance. The **Sounds** tab manages audio for either one.

See [Costumes](/editor/costumes) and [Sounds](/editor/sounds) for the editors, and [Sprites](/editor/sprites) for adding and arranging sprites, costumes, and backdrops.

## Save it

Two kinds of saving are available from the **File** menu:

- **Save to your computer** downloads an `.sb3` file. This works with no account. **Load from your computer** (`Ctrl+O`) opens one later. The file also opens in Scratch and TurboWarp as long as the project only uses features they support.
- **Save to Bilup** uploads the project to your Bilup Accounts account, so you can reach it from another device. It requires signing in, and uploading does not publish the project. Sharing happens later on the project page.

See [Project management](/editor/project-management) for the full save and share flow.

## Restore points and autosave

Bilup keeps local snapshots while you work, so a crash or an accidental change does not have to cost you the project.

- **File**, then **Restore points** (`Alt+R`) opens the restore point manager, where you can roll back to an earlier snapshot.
- **File**, then **Create restore point** makes one immediately, for example before a risky edit.
- When autosave is on, the File menu shows **Pause autosave** or **Resume autosave** with a countdown to the next save.

Restore points are stored in the browser and are separate from saving to a file or to your account. See [Restore points](/editor/restore-points).

## Where to go next

- [Editor tour](/getting-started/editor-tour) names every region of the interface.
- [Blocks overview](/blocks/overview) is the reference for each block category.
- [Extensions overview](/extensions/overview) adds blocks for pen, music, translation, hardware, and more.
- [Settings](/editor/settings) covers the compiler, frame rate, stage size, and the rest of the editor options.
