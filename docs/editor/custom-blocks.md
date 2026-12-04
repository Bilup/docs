---
title: Custom blocks (My Blocks)
sidebar_position: 10
---

Custom blocks let you name a piece of script and reuse it as a single block. They live in the **My Blocks** category of the [blocks palette](/editor/blocks-palette) and behave like functions: define one once, then call it from anywhere in that sprite.

## Making a block

1. Open **My Blocks** and click **Make a Block**.
2. Type the block's text in the dialog, adding inputs and labels as you go.
3. Optionally tick **Run without screen refresh**.
4. Click **OK**.

The dialog offers these pieces:

| Button | Adds |
| --- | --- |
| **Add an input** (number or text) | A rounded slot that accepts any value and appears inside the definition as a reporter |
| **Add an input** (boolean) | A hexagonal slot for a true/false condition |
| **Add a label** | Fixed text between inputs, so the block reads like a sentence |

A colour picker in the same dialog sets the block's colour, which is how you group related custom blocks visually. A **Make this block global** checkbox, marked beta, stores the definition on the stage so it is project-wide instead of belonging to one sprite. Two blocks cannot share a name; the dialog refuses a duplicate with **A block with this name already exists**.

The result is a **define** hat block in the workspace plus a new block in the palette. Put the reused script under the hat. Each input you added appears on the hat as a reporter you can drop into that script, and each call passes its own values in.

## Editing and deleting

Right-click the define hat for **Edit**, which reopens the dialog, and for **Go to definition** from a call. Deleting the definition is done from its own right-click menu; if any script still calls the block, the editor refuses with **To delete a block definition, first remove all uses of the block**. Remove the calls first, then delete.

Custom blocks belong to the sprite that defines them. Duplicating or exporting the sprite carries them along, including their definitions and calls.

## Run without screen refresh

By default a custom block lets the stage redraw between steps, like any other script. **Run without screen refresh** makes the whole block run to completion inside one frame.

This is the standard way to make a fast helper — drawing, list processing, maths — finish instantly instead of one loop iteration per frame. It is also the easiest way to freeze a project: a long or endless loop inside such a block never yields, so nothing else gets a turn. The **Warp Timer** setting detects stuck loops and keeps the tab responsive, and it is on by default in the editor. See [warp timer](/advanced/warp-timer).

## Reporter and boolean custom blocks

Vanilla Scratch custom blocks are commands: they run, but they do not hand a value back. Bilup adds reporters and booleans on top, through the **Custom Reporters** entry in the extension library.

1. Open **Add Extension** and choose **Custom Reporters**. It is marked incompatible with Scratch, so the library warns first.
2. A `return {v}` block appears at the top of the **My Blocks** category.
3. Right-click a placed call of a custom block and choose **Change To Reporter**. Choose **Change To Statement** to turn it back into a command.
4. Drop the `return` block inside the definition and give it the value to hand back. The definition stops there and the caller receives the value.

The return block's own shape decides what the custom block becomes. Return a hexagonal condition and the custom block becomes a boolean; return an ordinary value and it becomes a reporter.

A reporter-shaped custom block can be dropped into any input, exactly like `x position`. Each call takes its shape from the definition, so turning a definition into a reporter changes how its calls look across the sprite.

These blocks are a Bilup extension of Scratch, so a project that uses them will not run unchanged on scratch.mit.edu. **Vanilla Compatible Blocks Only** in [Settings](/editor/settings) hides the `return` block when you want to stay compatible.

## Recursion

A definition can call itself. Each call gets its own copy of the argument reporters, so a recursive block can carry state down the recursion by passing values in. The usual cautions apply: a recursive definition without a stopping condition runs until something else stops it, and with **Run without screen refresh** ticked it will not yield while it does.

## When to use one

- A sequence you repeat in several scripts, such as "jump" or "draw health bar".
- A long calculation you want to name, so the calling script stays readable.
- A block you want to run in one frame for speed.
- A helper that returns a value, using the return block.

## See also

- [My Blocks reference](/blocks/my-blocks)
- [The block workspace](/editor/workspace)
- [Warp timer](/advanced/warp-timer)
- [Custom C blocks](/building-extensions/custom-c-blocks) for extension authors
