---
title: Motion blocks
sidebar_position: 2
---

Motion blocks move and rotate sprites. They have no effect on the stage, so when the stage is selected the palette shows a "Stage selected: no motion blocks" label instead of the blocks. Coordinates follow Scratch: x runs left (negative) to right (positive), y runs bottom (negative) to top (positive), and 0,0 is the centre of the stage.

## Blocks

| Block | Shape | Notes |
| --- | --- | --- |
| `move (10) steps` | stack | Moves forward in the current direction. Negative values move backwards. |
| `turn right (15) degrees` | stack | Rotates clockwise. |
| `turn left (15) degrees` | stack | Rotates anticlockwise. |
| `go to (mouse-pointer)` | stack | Menu: `mouse-pointer`, `random position`, or any sprite. |
| `go to x: (0) y: (0)` | stack | Jumps to an exact position. |
| `glide (1) secs to (mouse-pointer)` | stack | Same menu as `go to`, but interpolates over the time. |
| `glide (1) secs to x: (0) y: (0)` | stack | Interpolates to a position. A duration of 0 jumps instantly. |
| `point in direction (90)` | stack | 90 is right, 0 is up, -90 is left, 180 is down. |
| `point towards (mouse-pointer)` | stack | Menu: `mouse-pointer`, `random direction`, or any sprite. |
| `point towards x: (0) y: (0)` | stack | Faces a coordinate instead of a target. Bilup only. |
| `point towards x: (0) y: (0) from x: (0) y: (0)` | stack | Faces from one coordinate towards another. Bilup only. |
| `change x by (10)` / `set x to (0)` | stack | Adjusts or sets the horizontal position. |
| `change y by (10)` / `set y to (0)` | stack | Adjusts or sets the vertical position. |
| `if on edge, bounce` | stack | Reverses direction when the sprite touches the stage edge. |
| `set rotation style (left-right)` | stack | Menu: `left-right`, `don't rotate`, `all around`. |
| `x position` / `y position` | reporter | Current coordinates. |
| `direction` | reporter | Current direction in degrees. |

`go to`, `glide to`, and `point towards` list every other sprite by name, so a sprite can follow a target without knowing its position.

## Examples

**Arrow-key movement.** Wrap four `if <key ... pressed?>` checks in a `forever` loop, each one running `change x by (5)` or `change y by (5)`. This moves on both axes without changing the sprite's direction.

**Smooth camera follow.** In a `forever` loop, `glide (0.2) secs to (Player)` keeps a camera sprite near a moving target while smoothing out sudden jumps.

**Aiming without a target.** `point towards x: (MouseX) y: (MouseY)` takes two sensing reporters, so a turret can aim at the pointer even though the pointer is not a sprite. The `from` variant aims one sprite at another sprite's coordinates without changing which sprite owns the script.

## See also

- [The stage](/editor/stage) for stage size and coordinates
- [Sprites](/editor/sprites)
- [Sensing blocks](/blocks/sensing) for reading another sprite's position
- [Bilup extras](/blocks/bilup-extras)
