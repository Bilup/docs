---
title: Looks blocks
sidebar_position: 3
---

Looks blocks change what a sprite or the stage shows: costumes, backdrops, size, graphic effects, layers, and speech bubbles. With the stage selected, the sprite-only blocks (speech, show/hide, size, layers) disappear, because the stage has a single visible costume and no size of its own.

## Speech and thought

| Block | Notes |
| --- | --- |
| `say (Hello!)` | Shows a speech bubble until it is replaced or cleared. |
| `say (Hello!) for (2) seconds` | Shows the bubble, waits, then clears it. |
| `think (Hmm...)` | Shows a thought bubble until it is replaced or cleared. |
| `think (Hmm...) for (2) seconds` | Shows the thought bubble, waits, then clears it. |

Saying or thinking an empty value clears the bubble. A bubble is cut off at 330 characters.

## Costumes and backdrops

| Block | Notes |
| --- | --- |
| `switch costume to (costume1)` | Accepts a costume name or a number. The strings `next costume` and `previous costume` also work when typed in. |
| `next costume` | Advances one costume and wraps at the end. |
| `switch backdrop to (backdrop1)` | Stage only. The menu also offers `next backdrop`, `previous backdrop`, and `random backdrop`. |
| `switch backdrop to (backdrop1) and wait` | Switches, then waits for `when backdrop switches to` scripts to finish. |
| `next backdrop` | Advances the stage backdrop. |
| `costume (number)` / `costume (name)` | Reports the current costume of this sprite. |
| `backdrop (number)` / `backdrop (name)` | Reports the current backdrop of the stage. |
| `costumes` | Reports every costume name as a JSON array. Bilup only. |

## Size and effects

| Block | Notes |
| --- | --- |
| `change size by (10)` / `set size to (100) %` | Sprite only. |
| `size` | Reports the size as a percentage. |
| `change (color) effect by (25)` / `set (color) effect to (0)` | Menu: `color`, `fisheye`, `whirl`, `pixelate`, `mosaic`, `brightness`, `ghost`. |
| `clear graphic effects` | Resets every effect on the target. |

`ghost` is clamped to 0-100 and `brightness` to -100-100; the other effects have no clamp. Setting `ghost` to 100 makes the sprite fully transparent but still clickable and still able to touch other sprites.

## Layers

| Block | Notes |
| --- | --- |
| `go to (front) layer` | Menu: `front`, `back`. Sprite only. |
| `go (forward) (1) layers` | Menu: `forward`, `backward`. Moves relative to the current layer. |

## Examples

**Costume animation.** A `forever` loop containing `next costume` and `wait (0.1) seconds` cycles a walk cycle. At the default frame rate this is roughly ten frames per second.

**Fade out.** `set (ghost) effect to (50)`, then `change (ghost) effect by (5)` inside a `repeat (10)` loop with a short wait, ends with the sprite invisible. `clear graphic effects` brings it back.

**Scene change.** `switch backdrop to (Night) and wait` guarantees the backdrop is in place before the next block runs, so a `when backdrop switches to (Night)` script that positions sprites has finished by the time the script continues.

## See also

- [Costumes](/editor/costumes)
- [The stage](/editor/stage)
- [Events blocks](/blocks/events) for `when backdrop switches to`
- [Bilup extras](/blocks/bilup-extras)
