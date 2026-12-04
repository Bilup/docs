---
title: Blocks overview
sidebar_position: 1
---

Blocks are the pieces you snap together to build a project. Each block is one instruction, and a stack of blocks is a script. Bilup uses the Scratch block language, so a project you already know runs here unchanged, and a few extra blocks are added on top.

## Block shapes

The shape of a block tells you where it fits and what it does.

- **Hat blocks** have a rounded top. They start a script when something happens, such as `when green flag clicked`, and nothing can be placed above them.
- **Stack blocks** are rectangular with a notch on top and a bump underneath. They do one thing and pass control down, such as `move 10 steps`.
- **C blocks** wrap around other blocks, such as `repeat 10` or `if ... then`. The blocks inside run according to the C block's rule.
- **Reporter blocks** are rounded ovals that report a value, such as `x position` or `answer`. They plug into rounded slots.
- **Boolean blocks** are pointed hexagons that report true or false, such as `mouse down?`. They plug into hexagonal slots.
- **Cap blocks** have a flat bottom, so nothing can follow them. `delete this clone` is a cap.

## The palette and categories

The palette down the left side of the [workspace](/editor/workspace) groups blocks by category, and each category has a colour that its blocks inherit. The order below is the order the palette uses.

| Category | Colour | What it holds | Page |
| --- | --- | --- | --- |
| Motion | `#4C97FF` | Position, direction, gliding | [Motion](/blocks/motion) |
| Looks | `#9966FF` | Costumes, backdrops, size, effects, speech | [Looks](/blocks/looks) |
| Sound | `#CF63CF` | Playing sounds, volume, audio effects | [Sound](/blocks/sound) |
| Assets | `#6E7A8A` | The project's custom asset store | [Bilup extras](/blocks/bilup-extras) |
| Events | `#FFBF00` | Hats and broadcasts | [Events](/blocks/events) |
| Control | `#FFAB19` | Loops, conditionals, waiting, clones | [Control](/blocks/control) |
| Sensing | `#5CB1D6` | Mouse, keyboard, timer, other sprites | [Sensing](/blocks/sensing) |
| Operators | `#59C059` | Maths and logic | [Operators](/blocks/operators) |
| Strings | `#00A6A6` | Joining and cutting up text | [Operators](/blocks/operators) |
| Variables | `#FF8C1A` | Variables and lists | [Variables and lists](/blocks/variables) |
| My Blocks | `#FF6680` | Custom blocks you define | [My Blocks](/blocks/my-blocks) |
| Bilup | `#75C1C4` | The `tw` extension's blocks | [Bilup extras](/blocks/bilup-extras) |

List blocks use a slightly different orange, `#FF661A`, to separate them from single-value variables. The [blocks palette](/editor/blocks-palette) page covers the dots, search, and layout.

Some categories show a reduced set depending on what is selected. With the [stage](/editor/stage) selected, Motion is replaced by a "Stage selected: no motion blocks" label, and the sprite-only Looks and Sensing blocks (speech, size, layers, touching, drag mode) are hidden because the stage cannot use them.

## Core blocks and extension blocks

Everything in the table above is core: it ships with every project, needs no loading, and saves in a format Scratch understands. Core categories always appear in the same order.

[Extensions](/extensions/overview) are different. Loading one appends its category to the bottom of the palette, in the order you loaded them, with the extension's own colour. Pen, Music, Video Sensing, Text to Speech, Translate, and the hardware extensions all work this way. Extension blocks are saved as extension opcodes, so a project that uses them needs the same extension present when it runs.

Two entries in the palette are extensions that Bilup treats specially:

- **Bilup** (`tw`) is the Bilup Blocks extension. It is first in the extension list and is marked incompatible with Scratch, so a project using it will not run on scratch.mit.edu.
- **Patching** only appears after you add the [Patching extension](/extensions/patching). Its blocks run JavaScript and require the compiler.

## Compiler note

Bilup compiles scripts to JavaScript before running them. Core blocks, the extra blocks on this site, and most extension blocks have compiled implementations, so a project behaves the same compiled or interpreted. A few blocks fall back to the interpreter, and addons or the Patching extension can behave differently with the compiler off. If a script does not update while the project is stopped, the [Disable Compiler](/advanced/disable-compiler) setting is the usual cause.

## See also

- [The blocks palette](/editor/blocks-palette)
- [The workspace](/editor/workspace)
- [Bilup extras](/blocks/bilup-extras) for blocks that stock Scratch does not have
- [Extensions overview](/extensions/overview)
