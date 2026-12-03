---
title: Bilup extras
sidebar_position: 11
---

Bilup is built on TurboWarp, which is built on Scratch; both added blocks that stock Scratch lacks. This page collects them by category. Extension blocks such as Pen or Music live under [Extensions](/extensions/overview).

## How these blocks appear in the palette

- Most sit in the palette by default, in the same category as their Scratch neighbours.
- **Vanilla Compatible Blocks Only** in [settings](/editor/settings) removes the **Assets** and **Bilup** categories and hides the blocks marked *Bilup only* below.
- Some exist only in the runtime; see [Compatibility blocks](#compatibility-blocks).

## Bilup Blocks (`tw`)

The **Bilup** palette category, extension id `tw`, marked incompatible with Scratch.

| Block | Shape | Notes |
| --- | --- | --- |
| `last key pressed` | reporter | Name of the most recent key, such as `space` or `a`. |
| `(0) mouse button down?` | boolean | Menu: `(0) primary`, `(1) middle`, `(2) secondary`. Accepts a reporter. |

## Motion

| Block | Notes |
| --- | --- |
| `point towards x: (0) y: (0)` | Faces a coordinate instead of a menu target. Bilup only. |
| `point towards x: (0) y: (0) from x: (0) y: (0)` | Faces from one coordinate towards another. Bilup only. |

## Looks

| Block | Notes |
| --- | --- |
| `costumes` | Reports every costume name as a JSON array string. Bilup only. |

## Control

| Block | Notes |
| --- | --- |
| `for each (i) in (10)` | Runs the stack once per value, setting the variable to 1, 2, 3, and so on. |
| `switch (value)` | Starts a switch construct. Bilup only. |
| `case (value)` | Runs when the value matches and no earlier case matched. Bilup only. |
| `case (value)` (fall-through) | Continues into the next case instead of stopping. Bilup only. |
| `default` | Runs when no case matched. Bilup only. |
| `break` | Leaves the nearest loop or switch. Bilup only. |

### Compatibility blocks {#compatibility-blocks}

Kept for projects imported from Scratch 2. They are not in the palette.

| Block | Behaviour |
| --- | --- |
| `while <condition>` | Repeats its stack while the boolean stays true. |
| `all at once` | Runs its stack like `if <true>`; it does not remove screen refresh. |
| `counter` | Reports the shared counter value. |
| `increment counter` | Adds one to the counter. |
| `clear counter` | Sets the counter back to 0. |

## Operators and Strings

| Block | Notes |
| --- | --- |
| `letters (1) to (3) of (apple)` | Substring between two positions. Bilup only. |
| `index of (a) in (apple)` | Position of the first match, or 0. Case-insensitive. Bilup only. |
| `replace (a) in (apple) with (b)` | Replaces every match. Case-insensitive. Bilup only. |
| `repeat (ab) (3) times` | Repeats text. Bilup only. |
| `convert (apple) to (UPPERCASE)` | Menu: `lowercase`, `UPPERCASE`. Bilup only. |
| `trim (  apple  )` | Removes leading and trailing whitespace. Bilup only. |
| `newline` | Reports a line-break character. Bilup only. |
| `min` / `max` | Smallest or largest input, extendable past two inputs. Bilup only. |
| `clamp (50) between (0) and (100)` | Limits a value to a range. Bilup only. |
| `pi` | Reports 3.14159... |

## Sensing

| Block | Notes |
| --- | --- |
| `online?` | True when the device reports a network connection (`navigator.onLine`). |
| `stage width` / `stage height` | Stage size in pixels, following [custom stage size](/advanced/custom-stage-size). Bilup only. |

## Variables and lists

The runtime implements a `data_listjson` opcode that reports a list as a JSON array, but the editor defines no block for it, so you cannot use it in a project built in Bilup.

## My Blocks

| Block | Notes |
| --- | --- |
| `return (value)` | Ends a custom block and hands the value back to the caller. Bilup only. |
| `is compiled?` | True when the compiler is running the project. |
| `is Bilup?` | Always true in Bilup. |

`is compiled?` and `is Bilup?` are argument reporters rather than separate palette blocks; both sit at the top of the Bilup category.

## Assets

The **Assets** category (`#6E7A8A`) works with the project's custom asset store and adds a **Manage assets** button. Hidden in vanilla mode.

- `load asset (name) as (costume)`, `unload asset (name)`, `unload all assets`
- `(text) of asset (name)`, `byte (1) of asset (name)`, `asset (name) (exists)?`
- `set asset (name) to (Hello!) as (text)`, `delete asset (name)`, `all asset names`, `assets in folder (folder)`

The property menu offers `text`, `data URI`, `base64`, `URL`, `size`, `format`, and `folder`; the write block accepts `text`, `base64`, or a `URL`.

## Examples

**Right-click menu.** `if <(2) mouse button down?> then` inside `when this sprite clicked` opens a context menu, which `mouse down?` alone cannot detect.

**Key display.** `join (Last key: ) (last key pressed)` inside a `forever` loop shows which key the player touched most recently, without checking each key separately.

## See also

- [Blocks overview](/blocks/overview)
- [Bilup Blocks extension](/extensions/bilup-blocks)
- [Extensions overview](/extensions/overview)
- [Disable compiler](/advanced/disable-compiler)
