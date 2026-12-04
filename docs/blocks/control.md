---
title: Control blocks
sidebar_position: 6
---

Control blocks decide when and how often other blocks run. Most of them are C blocks that wrap a stack, and the rest stop scripts or work with clones. Control blocks are where most of a project's structure lives, so it pays to know which ones wait and which ones do not.

## Waiting

| Block | Notes |
| --- | --- |
| `wait (1) seconds` | Pauses the script. A value of 0 or less still yields one frame. |
| `wait until <condition>` | Pauses until the boolean becomes true, checking once per frame. |

## Loops

| Block | Notes |
| --- | --- |
| `repeat (10)` | Runs the wrapped stack a fixed number of times, rounded to a whole number. |
| `forever` | Runs the wrapped stack endlessly. It is a cap block, so nothing can follow it. |
| `repeat until <condition>` | Runs the wrapped stack until the boolean becomes true. Checks before each pass, so it can run zero times. |
| `for each (i) in (10)` | Sets the chosen variable to 1, 2, 3, and so on, running the stack once per value. The variable is created if it does not exist. |

Every loop yields at the end of each pass, so the stage redraws and other scripts keep running. Use **Run without screen refresh** on a [custom block](/blocks/my-blocks) when you need a loop to finish in one frame.

## Conditionals

| Block | Notes |
| --- | --- |
| `if <condition> then` | Runs the wrapped stack only when the boolean is true. |
| `if <condition> then ... else` | Runs the first branch when true, the second when false. |

## Switch and case

| Block | Notes |
| --- | --- |
| `switch (value)` | Opens a switch construct. Compares the value against each `case`. Bilup only. |
| `case (value)` | Runs its stack when the value matches and no earlier case has matched. Bilup only. |
| `case (value)` (fall-through) | A variant that continues into the next case instead of stopping. Bilup only. |
| `default` | Runs when no case matched. Bilup only. |
| `break` | Leaves the enclosing loop or switch immediately. Bilup only. |

The switch and case blocks, and the extra Strings blocks, are hidden when **Vanilla Compatible Blocks Only** is turned on in [settings](/editor/settings).

## Stopping

| Block | Notes |
| --- | --- |
| `stop (all)` | Stops every script in the project. Menu: `all`, `this script`, `other scripts in sprite` (or `other scripts in stage`). |

## Clones

| Block | Notes |
| --- | --- |
| `when I start as a clone` | Hat. Runs once in each clone when it is created. |
| `create clone of (myself)` | Makes a copy of the sprite. Menu: `myself` or any sprite. |
| `delete this clone` | Removes the clone running the script. Cap block. |

A clone starts with the parent's costume, position, size, effects, variables, and local lists at the moment of cloning. The original sprite is not a clone, so `delete this clone` does nothing there. Scratch caps a project at 300 clones unless [Infinite Clones](/advanced/infinite-clones) is on.

## Examples

**Timed sequence.** `repeat (3)` with `say (Ready) for (1) seconds` inside counts down three times, then the script continues. `wait (1) seconds` between steps gives each message its own frame.

**Spawner.** `repeat (10)` containing `create clone of (myself)` and `wait (0.2) seconds` staggers ten clones; each clone's `when I start as a clone` script gives it a random position and then `delete this clone` after it finishes.

**Menu by value.** `switch (choice)` with `case (1)`, `case (2)`, and `default` replaces a chain of nested `if` blocks and is easier to extend.

## See also

- [Bilup extras](/blocks/bilup-extras) for the compatibility-only control blocks
- [Warp timer](/advanced/warp-timer) for how loops yield
- [My Blocks](/blocks/my-blocks) for custom blocks and `return`
- [Events blocks](/blocks/events)
