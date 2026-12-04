---
title: Events blocks
sidebar_position: 5
---

Events blocks start scripts. Most of them are hats that sit at the top of a stack, and the rest send broadcasts that trigger hats anywhere in the project. A script only runs when one of these hats fires, so an event is the entry point for every stack you build.

## Hat blocks

| Block | Notes |
| --- | --- |
| `when green flag clicked` | Runs when the project starts. Clicking the flag again restarts the script from the top. |
| `when (space) key pressed` | Menu of letters, arrow keys, and `any`. |
| `when this sprite clicked` | Runs when the sprite is clicked. Not shown for the stage. |
| `when stage clicked` | Runs when the backdrop is clicked. Shown instead of the sprite version when the stage is selected. |
| `when backdrop switches to (backdrop1)` | Runs when the stage changes to that backdrop. |
| `when (timer) > (10)` | Menu: `timer`, `loudness`. Edge-triggered: fires when the value crosses the threshold, not continuously. |
| `when I receive (message1)` | Runs when a matching broadcast is sent. |

## Broadcasts

| Block | Shape | Notes |
| --- | --- | --- |
| `broadcast (message1)` | stack | Starts every matching `when I receive` script and continues without waiting. |
| `broadcast (message1) and wait` | stack | Starts the receivers and pauses until all of them finish. |

Messages come from a menu. Choosing **New message** in the menu adds a name to the project; the same list is shared by every sprite and the stage. Broadcast names are project-wide, so two sprites can communicate without either one knowing the other exists.

## Examples

**Start a level.** `when green flag clicked` sets variables, then `broadcast (Start)` and `broadcast (Spawn Enemies)`. Each receiving script stays short and lives on the sprite it controls.

**Cutscene timing.** `broadcast (Scene 1) and wait` followed by `switch backdrop to (Scene 2)` guarantees the first scene's scripts have finished before the backdrop changes.

**Key-driven menu.** `when (up arrow) key pressed` moves a selection marker up, and a separate `when (enter) key pressed` script acts on the current selection. Each key gets its own hat instead of one long conditional chain.

## See also

- [Control blocks](/blocks/control) for waiting and loops
- [Sensing blocks](/blocks/sensing) for the values behind `when ... >`
- [Looks blocks](/blocks/looks) for `switch backdrop to ... and wait`
