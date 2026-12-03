---
title: Operators blocks
sidebar_position: 8
---

Operators blocks do maths, compare values, and combine logic. They are all reporters or booleans, so they plug into the slots of other blocks rather than standing on their own. Text handling lives in the separate **Strings** category (teal, `#00A6A6`), whose blocks are listed below as well.

## Maths

| Block | Notes |
| --- | --- |
| `( ) + ( )`, `-`, `*`, `/` | Basic arithmetic. Click the block's arrow to add inputs; up to 20 are allowed. |
| `min` / `max` | Returns the smallest or largest input. Extendable, so it takes two or more inputs. |
| `clamp (50) between (0) and (100)` | Limits a value to a range. Bilup only. |
| `pick random (1) to (10)` | Random value in the range. Whole-number inputs give a whole-number result. |
| `( ) mod ( )` | Remainder using floored division, so the result takes the sign of the divisor. Extendable. |
| `round ( )` | Rounds to the nearest whole number. |
| `(abs) of ( )` | Menu: `abs`, `floor`, `ceiling`, `sqrt`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `ln`, `log`, `e ^`, `10 ^`. Trigonometry works in degrees. |
| `pi` | Reports 3.14159... |

Division never throws an error: dividing by zero gives `Infinity` or `NaN`.

## Comparison and logic

| Block | Notes |
| --- | --- |
| `( ) < ( )`, `( ) = ( )`, `( ) > ( )` | Compare two values. Text comparison is case-insensitive; numeric strings compare as numbers. |
| `( ) and ( )`, `( ) or ( )` | Combine booleans. Both are extendable to more than two inputs. |
| `not ( )` | Inverts a boolean. |

## Strings

| Block | Notes |
| --- | --- |
| `join (apple) (banana)` | Concatenates values. Extendable to more than two inputs. |
| `letter (1) of (apple)` | One character by position. Out-of-range positions give an empty string. |
| `length of (apple)` | Number of characters. |
| `(apple) contains (a)?` | True when the second value appears in the first. Case-insensitive. |
| `letters (2) to (4) of (Hello world!)` | Substring between two positions, inclusive. Bilup only. |
| `index of (a) in (apple)` | Position of the first match, or 0. Case-insensitive. Bilup only. |
| `replace (world) in (Hello world!) with (fellow Scratchers)` | Replaces every match. Case-insensitive. Bilup only. |
| `repeat (apple) (3) times` | Repeats text a number of times. Bilup only. |
| `convert (apple) to (UPPERCASE)` | Menu: `lowercase`, `UPPERCASE`. Bilup only. |
| `trim (  apple  )` | Removes leading and trailing whitespace. Bilup only. |
| `newline` | Reports a line-break character, for building multi-line text. Bilup only. |

The Bilup-only Strings blocks are hidden when **Vanilla Compatible Blocks Only** is on. `join`, `letter of`, `length`, and `contains` stay, because Scratch has equivalents.

## Examples

**Bounded health.** `set (health) to (clamp ((health) - (damage)) between (0) and (100))` keeps a value in range in one block instead of two nested `if` checks.

**Formatted score.** `join (Score: ) (score)` builds a label for a `say` block. Add a third input to the `join` and the text grows without a second block.

**Distance from the centre.** `(sqrt) of (((x position) * (x position)) + ((y position) * (y position)))` gives the straight-line distance to 0,0, which is useful for radial menus and proximity effects.

**Word check.** `if <(answer) contains (yes)> then` accepts `yes`, `Yes`, and `YES` because `contains` ignores case.

## See also

- [Variables and lists](/blocks/variables)
- [Sensing blocks](/blocks/sensing)
- [Bilup extras](/blocks/bilup-extras)
