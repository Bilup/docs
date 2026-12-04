---
title: The block workspace
sidebar_position: 7
---

The workspace is the large canvas in the **Code** tab where you assemble scripts by snapping blocks together. It sits beside the [blocks palette](/editor/blocks-palette) and shows the scripts of the selected sprite or the stage, so switching sprites switches which scripts you see.

## Getting blocks onto the canvas

Drag a block out of the palette and drop it on the canvas to create a loose block. From there:

- **Drag** a stack by its top block to move the whole stack. Grab a block lower down to pull it, and everything under it, away from the stack above.
- **Snap** blocks together by dropping one near a matching connection. A shadow shows where it will land.
- **Delete** a block by dragging it back to the palette or by right-clicking and choosing **Delete Block**.
- **Copy and paste** with `Ctrl+C` and `Ctrl+V`. A pasted stack keeps its internal connections.

## The two right-click menus

Right-clicking a block and right-clicking empty canvas give different menus.

| Where | Items |
| --- | --- |
| On a block | **Duplicate**, **Add Comment**, **Delete Block** (or **Delete N Blocks** for a stack), **Add to backpack** when the [backpack](/editor/backpack) is available, **Help**, and for custom block calls **Edit** and **Go to definition** |
| On the canvas | **Undo**, **Redo**, **Clean up Blocks**, **Collapse All**, **Expand All**, **Add Comment**, **Add Frame** |

**Clean up Blocks** arranges every script into tidy columns. The developer tools addon replaces it with **Clean up Blocks +**, which also tidies comments and offers to delete unused local variables and lists. **Collapse All** and **Expand All** fold or unfold whole scripts.

## Comments

Comments are sticky notes that can be attached to a block or left floating. Drag one by its header to move it, drag its corner to resize it, and click the triangle to collapse it to a single line. Double-click to edit the text, and right-click for **Remove Comment**. Comments are saved with the project.

Two addons make comments more useful: **Editor comment previews** shows a comment's contents when you hover a collapsed comment or the block it is attached to, and the **Comment Markdown Editor** renders Markdown formatting inside comments.

## Frames

**Add Frame** on the canvas menu creates a labelled box for scripts. A frame can be renamed, collapsed, expanded, and deleted from its right-click menu. Frames are a Bilup addition for organising large projects; they do not change how the project runs.

## Zoom and pan

The workspace can be zoomed and scrolled:

- The zoom controls at the bottom-right of the canvas zoom in, zoom out, and reset the zoom.
- `Ctrl` and the mouse wheel zooms around the pointer. A plain wheel scrolls.
- Dragging empty canvas moves the view.

The **Customizable code area zoom** addon sets the minimum, maximum, speed, and starting zoom, and can auto-hide the controls. The zoom and scroll position are remembered per project.

## Undo and redo

The workspace keeps an undo history for block changes. **Edit → Undo** (`Ctrl+Z`) and **Edit → Redo** (`Ctrl+Y`) walk through it, and the canvas right-click menu offers the same two items. Undo covers adding, deleting, moving, and editing blocks, including changes made by **Clean up Blocks**.

## Finding scripts

- The [find bar](/editor/find-bar) searches block text, variable names, list names, and custom block names, and can search all sprites at once. `Ctrl+F` opens it.
- [Workspace bookmarks](/editor/bookmarks) save a view — sprite, zoom, and scroll position — so you can jump back with one click or with `Ctrl+Alt+1` to `Ctrl+Alt+0`.
- The **Jump to custom block definition** addon jumps from a call to its definition when you middle-click the block or shift-click it.

## The Fractch view

**Edit → Switch to Fractch** replaces the blocks canvas with a text view of the project, organised as files, with syntax highlighting, a search box, and a comparison against the last git commit. Changes are applied back to the project when you leave the view, and the panel reports whether the project updated cleanly or has errors.

Fractch is experimental. It edits the same project data the blocks do, so a malformed edit can break scripts; keep a [restore point](/editor/restore-points) or a backup before a large text edit. Switch back with **Edit → Switch to blocks**.

## Large projects and lazy rendering

Bilup does not draw every block up front. Blocks near the viewport are rendered, plus a margin around it; scripts further away become placeholders and are drawn again when you scroll back. This is the **Block Lazy Loading** setting in [Settings](/editor/settings), and it keeps switching sprites and opening big projects fast.

Tools that count or search blocks read them from the project data rather than from what is drawn, so they stay accurate for scripts you have not scrolled to.

## Addons that change the canvas

| Addon | Effect |
| --- | --- |
| Customizable code area zoom | Custom zoom limits, speed, start size, and auto-hide for the controls |
| Duplicate script with Alt key | Alt-drag a script to duplicate it; add Ctrl to duplicate only one block |
| Block Pinning | Keep favourite blocks at the top of the palette |
| Do not automatically space overlapping scripts | Stops scripts from shifting each other when you drop a block |
| Block transparency | Separate transparency for orphaned scripts and for blocks being dragged |

## See also

- [The blocks palette](/editor/blocks-palette)
- [Find bar](/editor/find-bar) and [workspace bookmarks](/editor/bookmarks)
- [Custom blocks](/editor/custom-blocks)
- [Keyboard shortcuts](/editor/shortcuts)
