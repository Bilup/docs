---
title: Sound blocks
sidebar_position: 4
---

Sound blocks play the sounds attached to a sprite or the stage, and control volume and audio effects. Add and edit sounds in the [Sounds tab](/editor/sounds). Playing musical notes, drums, and tempo is a separate set of blocks in the [Music extension](/extensions/music).

## Blocks

| Block | Shape | Notes |
| --- | --- | --- |
| `play sound (Meow) until done` | stack | Waits for the sound to finish before the next block runs. |
| `start sound (Meow)` | stack | Starts the sound and continues immediately. |
| `stop all sounds` | stack | Stops every sound in the project, on every sprite and the stage. |
| `change (pitch) effect by (10)` | stack | Menu: `pitch`, `pan left/right`. |
| `set (pitch) effect to (100)` | stack | Sets an effect to an absolute value. |
| `clear sound effects` | stack | Resets pitch and pan to 0. |
| `change volume by (-10)` | stack | Adjusts this target's volume. |
| `set volume to (100) %` | stack | Sets volume, clamped to 0-100. |
| `volume` | reporter | Current volume as a percentage. |

The sound menu lists the target's own sounds by name; typing a number instead plays that sound by position in the list. Pitch is clamped to -360 to 360 by default and pan to -100 to 100. With **Remove Miscellaneous Limits** turned on, pitch can reach -1000 to 1000.

Sound effects belong to the target, so a clone starts with a copy of its parent's pitch and pan, then changes them independently. Volume and effects are reset when the project stops, and pressing the stop sign also stops every sound that is still playing.

## Examples

**Click feedback.** `play sound (Pop) until done` at the top of a `when this sprite clicked` script gives audible confirmation before the rest of the script runs. `start sound (Pop)` does the same without the wait, which suits rapid clicks.

**Fade out music.** `repeat (10)` with `change volume by (-10)` and `wait (0.1) seconds` inside lowers the volume in steps; follow it with `stop all sounds` to end cleanly.

**Left-to-right sweep.** `set (pan left/right) effect to (-100)` followed by `repeat (20)` containing `change (pan left/right) effect by (10)` and `wait (0.05) seconds` moves a looping sound across the stereo field.

## See also

- [The Sounds tab](/editor/sounds)
- [Music extension](/extensions/music)
- [Remove limits](/advanced/remove-limits) for the wider effect range
