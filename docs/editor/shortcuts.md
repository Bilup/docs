---
title: Keyboard shortcuts
sidebar_position: 15
---

Bilup has keyboard shortcuts for common editor actions, and you can rebind them. Shortcuts shown with `Ctrl` use `Ctrl` on Windows and Linux and `⌘` (Command) on macOS.

## Default shortcuts

### File

| Action | Shortcut |
| --- | --- |
| Save | `Ctrl+S` |
| Save as a copy | `Ctrl+Shift+S` |
| Load from computer | `Ctrl+O` |
| Package project | `Ctrl+P` |
| Restore points | `Ctrl+Shift+P` |

### Edit

| Action | Shortcut |
| --- | --- |
| Undo | `Ctrl+Z` |
| Redo | `Ctrl+Y` |
| Copy | `Ctrl+C` |
| Paste | `Ctrl+V` |
| Cut | `Ctrl+X` |

### View

| Action | Shortcut |
| --- | --- |
| Settings | `Ctrl+,` |
| Toggle fullscreen | `F11` |
| Toggle backpack | `Ctrl+Shift+B` |
| Toggle stage fullscreen | `Ctrl+Shift+F` |

### Project controls

| Action | Shortcut |
| --- | --- |
| Start project (green flag) | `Ctrl+Enter` |
| Stop all | `Ctrl+Shift+Enter` |

### Editor navigation

| Action | Shortcut |
| --- | --- |
| Spotlight search | `Ctrl+K` |
| Blocks tab | `Ctrl+1` |
| Costumes tab | `Ctrl+2` |
| Sounds tab | `Ctrl+3` |

### Library access

| Action | Shortcut |
| --- | --- |
| Sprite library | `Ctrl+Shift+A` |
| Costume library | `Ctrl+Shift+C` |
| Sound library | `Ctrl+Shift+M` |
| Extension library | `Ctrl+.` |
| Extension manager | `Ctrl+Shift+E` |

### Sprites and windows

| Action | Shortcut |
| --- | --- |
| Duplicate sprite | `Ctrl+Shift+D` |
| Delete sprite | `Ctrl+Shift+X` |
| Close window | `Ctrl+Shift+K` |
| Toggle window fullscreen | `Alt+W` |

### Collaboration

| Action | Shortcut |
| --- | --- |
| Collaboration chat | `/` |

## Shortcuts outside the manager

Some keys belong to individual features and are not rebindable in the shortcut manager:

| Action | Shortcut |
| --- | --- |
| Find bar | `Ctrl+F` |
| Add a workspace bookmark | `Ctrl+Alt+T` |
| Switch to bookmark 1–9 | `Ctrl+Alt+1` to `Ctrl+Alt+9` |
| Switch to bookmark 10 | `Ctrl+Alt+0` |
| Variable manager | `Ctrl+Shift+V` |
| Pause or resume the project | `Alt+X` (`Option+X` on macOS) |

The find bar has its own `F3` and `Shift+F3` result navigation. See [The find bar](/editor/find-bar) and [Workspace bookmarks](/editor/bookmarks).

## The shortcut manager

Open **Settings → Keyboard Shortcuts**. The page lists every rebindable shortcut under its category and has a **Search shortcuts** field. If nothing matches, it shows **No shortcuts found**.

To change a shortcut:

1. Click the shortcut's key field.
2. Press the new combination.
3. `Escape` cancels the capture.

If the combination is already used, the manager names the action that holds it and refuses the conflict. A changed shortcut gets a **Reset** control, and **Reset all to defaults** restores every binding once you have at least one custom shortcut.

Custom bindings are stored in the browser under `tw:shortcuts`. They are local to this browser profile; they are not stored in the project and do not sync through your account.

## See also

- [The menu bar](/editor/menu-bar)
- [Settings](/editor/settings)
- [The find bar](/editor/find-bar) and [workspace bookmarks](/editor/bookmarks)
