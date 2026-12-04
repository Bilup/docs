---
title: Workspace bookmarks
sidebar_position: 14
---

A workspace bookmark records a place in the block [workspace](/editor/workspace): the sprite, the zoom level, and the scroll position. Click it later to return to that view instead of scrolling through a large project.

Bookmarks belong to the project. Bilup stores them in a comment on the stage, so they travel inside the `.sb3` and come back when the project is opened again.

## The Bookmarks menu

Open the **Bookmarks** menu in the [menu bar](/editor/menu-bar). It contains:

- A **Search bookmarks...** field.
- **Add Current Position**.
- The bookmark list, grouped by category.
- **Export**, **Import**, and **Clear all** at the bottom.

Each bookmark row shows its name and saved date. The pencil button renames it; the trash button deletes it.

## Adding and switching

**Add Current Position** saves the current sprite, zoom, and scroll offset. Bilup asks for a name, then for a category. The default category is **General**; type a new name to create a category or use an existing one. A project can hold up to 20 bookmarks.

To switch, click a bookmark. The editor selects the saved sprite and restores the zoom and scroll position. The first ten bookmarks also have keyboard shortcuts:

| Shortcut | Action |
| --- | --- |
| `Ctrl+Alt+T` | Add a bookmark at the current position. |
| `Ctrl+Alt+1` to `Ctrl+Alt+9` | Switch to the first through ninth bookmark. |
| `Ctrl+Alt+0` | Switch to the tenth bookmark. |

The shortcuts are ignored while you are typing in a text field.

A bookmark stores a view, not a copy of the script. If you edit or delete the blocks at that position, the bookmark stays in the list and still returns to the same sprite, zoom, and scroll offset. It does not restore earlier code.

## Categories

Categories keep a long list manageable. Category headers appear in the menu and can be collapsed or expanded. A collapsed category stays collapsed for the project.

The category prompt lists existing categories so you can reuse a name, but you can also type a new one. Empty categories are kept in the project data.

## Search

Type in **Search bookmarks...** to filter by bookmark name or category. If nothing matches, the menu shows **No matching bookmarks**. Clearing the field restores the full list.

## Export, import, and storage

**Export** downloads the bookmark list, its categories, and the collapsed state as a JSON file. **Import** reads a file back and merges it:

- Two bookmarks are considered duplicates when they have the same name and the same saved view.
- Duplicate entries are skipped rather than added twice.
- Categories from the file are added to the project.

**Clear all** removes every bookmark after confirmation.

Because bookmarks are stored in the project, they are shared with anyone who opens the `.sb3`, including the category structure. If you do not want to share your navigation layout, clear the bookmarks before saving or exporting a copy.

## See also

- [The block workspace](/editor/workspace)
- [The find bar](/editor/find-bar)
- [The menu bar](/editor/menu-bar)
- [Keyboard shortcuts](/editor/shortcuts)
