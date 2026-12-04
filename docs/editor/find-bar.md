---
title: The find bar
sidebar_position: 13
---

The find bar is a search box built into the editor. It searches the current sprite or stage for blocks, variables, custom blocks, costumes, and sounds, then scrolls the workspace to the result. It is faster than hunting through a large project by scrolling.

Bilup ships the find bar as a native part of the editor. The older [addon](/editor/addons) of the same name is still present, but the built-in bar is the one in the tab row.

## Opening it

Press `Ctrl+F` (`Cmd+F` on macOS) to focus the find bar, or click the search field. The bar sits in the tab row next to Code, Costumes, and Sounds. On a narrow window it collapses to a magnifier button that expands when clicked.

The bar appears on the Code, Costumes, and Sounds tabs. It is not available in the project player.

## What it searches

On the **Code** tab, the bar searches the blocks of the current sprite or stage:

- Hat blocks, including green flag, broadcast, and clone hats.
- Custom block definitions.
- Ordinary blocks, matched by their block text.
- Text inside block inputs, including shadow blocks. A value typed into a `say` or `set variable` input is found even though it is not a block of its own.
- Variables and lists, both global and local, with their scope shown.

On the **Costumes** and **Sounds** tabs, the bar searches the names of that sprite's costumes or sounds and jumps the list to your choice.

The search covers the editing target: the selected sprite, or the stage. To search another sprite, select it first. Each sprite keeps its own blocks and assets, so results do not cross into other sprites.

## Filters

Two buttons control matching:

| Button | Effect |
| --- | --- |
| **Aa** | Case-sensitive matching. Without it, case is ignored. |
| `.*` | Regular expression matching. The pattern is applied to the block text and its inputs. |

The filters apply to the current search immediately. Click the active button again to turn it off. Results update as you type; a very large sprite may take a moment to filter.

## Jumping to results

- **Arrow Up** and **Arrow Down** move through the result list.
- **Enter** goes to the selected result.
- **F3** and **Shift+F3** step forward and back through matches.
- **Escape** clears the search, then closes the dropdown.

Selecting a result scrolls the workspace so the block is in view and briefly highlights it.

When a block or variable appears in several places, the bar shows a small carousel with `current / total` and arrows. Use the arrows to cycle through each occurrence; the workspace follows each one.

## Reverse lookup

Shift-click or middle-click a block in the workspace to open the find bar focused on the thing that block refers to: its variable, custom block, or broadcast. This is a quick way to find every use of a definition without typing its name.

## See also

- [The block workspace](/editor/workspace)
- [Workspace bookmarks](/editor/bookmarks)
- [Keyboard shortcuts](/editor/shortcuts)
