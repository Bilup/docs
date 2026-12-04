---
title: My Blocks (custom blocks)
sidebar_position: 10
---

My Blocks lets you define your own blocks, also called custom blocks or procedures. A custom block bundles a script under one name so you can reuse it, which keeps long projects readable. Use **Make a Block** at the top of the category to create one, and see [custom blocks](/editor/custom-blocks) for the editor walkthrough.

## What the category contains

| Item | Notes |
| --- | --- |
| `define (my block)` | Hat that marks where the custom block's script begins. This is what runs when the block is called. |
| `(my block)` | The call block. Each custom block you make appears in the palette as a stack block. |
| Argument reporters | One per input you added. Number and text inputs give rounded reporters; boolean inputs give hexagonal ones. |
| `return (value)` | Ends the custom block and hands a value back to the caller. Bilup only. |

When you define a block you choose a name and add inputs, then optionally tick **Run without screen refresh** so the whole block runs in one frame, like [warp mode](/advanced/warp-timer). Right-click a define or call block to reach **Change To Reporter** / **Change To Stacked Block**, which switches the block between a stack block and a reporter that returns a value.

## Reporters and return

`return (value)` only produces a value when the custom block is shaped as a reporter. In that shape the call block itself becomes a rounded reporter, so it can be dropped into a slot such as `set (result) to (my block)`. The block stops as soon as `return` runs, so blocks placed after it in the definition never execute on that call.

Used inside a stack-shaped custom block, `return` simply stops the script. Used outside any custom block, it also just stops the script, so it is safe to leave in a definition you later convert back to a stack block.

## Runtime checks

Two special boolean names are recognised even when no matching argument exists:

| Reporter | Reports |
| --- | --- |
| `is compiled?` | True when the project is running through the compiler. |
| `is Bilup?` | Always true in Bilup. |

They let a project detect where it is running, for example to avoid code that only works compiled. Both appear at the top of the **Bilup** palette category, and the name is matched loosely, so the trailing question mark and letter case do not matter.

## Examples

**Reusable movement.** Define `jump (height)` with a `repeat` loop that changes y, tick **Run without screen refresh**, and every sprite that needs a jump calls the same block instead of copying the loop.

**A reporter custom block.** Define `distance (x) (y)`, convert it to a reporter, and end it with `return (sqrt of ((x * x) + (y * y)))`. The call block now plugs straight into `if <(distance (0) (0)) < (100)>`.

**Guard against the interpreter.** `if <is compiled?> then` around a script that depends on compiled timing keeps the project working when the [compiler is disabled](/advanced/disable-compiler).

## See also

- [Custom blocks](/editor/custom-blocks)
- [Control blocks](/blocks/control)
- [Bilup extras](/blocks/bilup-extras)
