---
title: Sensing blocks
sidebar_position: 7
---

Sensing blocks read the world around a script: collisions, the pointer and keyboard, the timer, the date, and the properties of other sprites. Most are reporters or booleans, so they plug into other blocks rather than standing alone. When the stage is selected, the sprite-only blocks (touching, distance, drag mode) are hidden.

## Collisions and distance

| Block | Notes |
| --- | --- |
| `touching (mouse-pointer)?` | Menu: `mouse-pointer`, `edge`, or any sprite. |
| `touching color (#color)?` | True when any pixel of this sprite overlaps that colour on screen. |
| `color (#color) is touching (#color)?` | Compares a colour on this sprite against a colour elsewhere on screen. |
| `distance to (mouse-pointer)` | Distance in pixels from this sprite to a target or the pointer. |

Collision checks use the costume's visible pixels, not its bounding box, so a hollow costume does not register a hit in its empty centre. Removing fencing lets these blocks detect off-stage positions too.

## Asking and answering

| Block | Notes |
| --- | --- |
| `ask (What's your name?) and wait` | Shows an input box and pauses this script until the answer arrives. |
| `answer` | The most recent answer, as text. |

Questions are queued: if two sprites ask at once, the second question waits until the first is answered. Stopping the project clears the queue.

## Pointer and keyboard

| Block | Notes |
| --- | --- |
| `key (space) pressed?` | True while the key is held. The menu includes letters, arrows, and `any`. |
| `mouse down?` | True while any mouse button is held. |
| `mouse x` / `mouse y` | Pointer position in stage coordinates. |
| `set drag mode (draggable)` | Menu: `draggable`, `not draggable`. Sprite only. |

`mouse down?` does not distinguish buttons. The Bilup Blocks extension adds a per-button version; see [Bilup extras](/blocks/bilup-extras).

## Stage, time, and sound

| Block | Notes |
| --- | --- |
| `stage width` / `stage height` | Stage size in pixels, 480 by 360 by default. Bilup only. |
| `loudness` | Microphone level from 0 to 100. Reports -1 when no microphone is available. |
| `timer` | Seconds since the timer was last reset or the project started. |
| `reset timer` | Sets the timer back to 0. |
| `current (year)` | Menu: `year`, `month`, `date`, `day of week`, `hour`, `minute`, `second`. |
| `days since 2000` | Days with a fractional part since 1 January 2000. |
| `online?` | True when the device reports a network connection. Bilup only. |
| `username` | The signed-in user's name, or an empty string when nobody is signed in. |

## Other sprites

| Block | Notes |
| --- | --- |
| `(x position) of (Stage)` | Reads a property of another sprite or the stage. Menu: `x position`, `y position`, `direction`, `costume #`, `costume name`, `size`, `volume`, `backdrop #`, `backdrop name`. |

The second menu also lists the target's variables, so `(score) of (Player)` works without making the variable global. Reading a property the target does not have returns 0.

## Examples

**Drag and drop.** `set drag mode (draggable)` on the sprite, then `wait until <not <touching (mouse-pointer)?>>` to detect the end of a drag before snapping to a grid.

**Stopwatch.** `reset timer` at the start, then `timer` inside a `forever` loop with `join (Time: ) (round (timer))` to display elapsed seconds.

**Follow the leader.** A follower sprite uses `(x position) of (Leader)` and `(y position) of (Leader)` in a `glide` block, so the leader's own script does not need to know the follower exists.

## See also

- [Events blocks](/blocks/events) for `when key pressed` and `when this sprite clicked`
- [Operators blocks](/blocks/operators) for comparing sensed values
- [Custom stage size](/advanced/custom-stage-size)
- [Bilup extras](/blocks/bilup-extras)
