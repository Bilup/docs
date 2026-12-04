---
title: Variables and lists
sidebar_position: 9
---

The Variables category holds two kinds of storage: variables, which each hold one value, and lists, which hold many values in order. The palette category is labelled **Variables**; internally the blocks are `data_` opcodes. Create storage with **Make a Variable** and **Make a List** at the top of the category, or edit it in bulk in the [variable manager](/editor/variable-manager).

A variable or list is either **for all sprites** (global, shared by every sprite and the stage) or **for this sprite only** (local to one sprite, and copied into each of its clones). Cloud variables are always global.

## Variables

| Block | Shape | Notes |
| --- | --- | --- |
| `(variable)` | reporter | Current value. Tick its checkbox in the palette to show a monitor on the stage. |
| `set (variable) to (0)` | stack | Stores a value. |
| `change (variable) by (1)` | stack | Adds a number, treating the current value as a number. |
| `show variable (variable)` | stack | Shows the stage monitor. |
| `hide variable (variable)` | stack | Hides the stage monitor. |

## Lists

| Block | Shape | Notes |
| --- | --- | --- |
| `(list)` | reporter | All items joined into one string: with a space between items, or with nothing between them when every item is a single character. |
| `add (thing) to (list)` | stack | Appends an item. |
| `delete (1) of (list)` | stack | Removes an item by position. The menu also offers `last` and `all`. |
| `delete all of (list)` | stack | Empties the list. |
| `insert (thing) at (1) of (list)` | stack | Inserts before a position, shifting later items down. |
| `replace item (1) of (list) with (thing)` | stack | Overwrites one item. |
| `item (1) of (list)` | reporter | Reads one item. Out-of-range positions give an empty string. |
| `item # of (thing) in (list)` | reporter | Position of the first match, or 0. |
| `length of (list)` | reporter | Number of items. |
| `(list) contains (thing)?` | boolean | True when the item is present. |
| `show list (list)` / `hide list (list)` | stack | Shows or hides the list monitor. |

Lists are 1-indexed. Matching is loose by default: `123` and `"123"` count as the same item. **Case Sensitive Lists** in [settings](/editor/settings) makes `contains` and `item # of` compare exact text instead.

## Examples

**Score and high score.** `change (score) by (10)` in a collision script, then `if <(score) > (high score)> then set (high score) to (score)`. Both variables are global, so a game-over sprite can read them.

**Queue of enemies.** `add (enemy type) to (queue)` fills a list; `item (1) of (queue)` reads the next one and `delete (1) of (queue)` removes it. This gives first-in, first-out order without extra variables.

**Shuffled deck.** Fill a list with card names, then `repeat (length of (cards))` using `pick random (1) to (length of (cards))` to swap items. Reading with `item (i) of (cards)` inside a `for each` loop deals them in the new order.

**Cloud counter.** A cloud variable updates on the server whenever it is set, so `change (global score) by (1)` is visible to every player connected to the same cloud server. See [cloud variables](/advanced/cloud-variables).

## See also

- [The variable manager](/editor/variable-manager)
- [Cloud variables](/advanced/cloud-variables)
- [Operators blocks](/blocks/operators) for working with values
- [Bilup extras](/blocks/bilup-extras)
