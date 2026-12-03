---
title: The blocks palette
sidebar_position: 8
---

The blocks palette is the column down the left of the **Code** tab. It holds every block you can use, grouped into categories, and it is where blocks come from when you build a script. Drag a block out of the palette into the [workspace](/editor/workspace) to add it.

## Categories and their colours

Each category has a colour, and its blocks inherit it. The order below is the order the palette uses.

| Category | Colour | Notes |
| --- | --- | --- |
| Motion | `#4C97FF` | |
| Looks | `#9966FF` | |
| Sound | `#CF63CF` | |
| Assets | `#6E7A8A` | Bilup only. Hidden in vanilla mode. |
| Events | `#FFBF00` | |
| Control | `#FFAB19` | |
| Sensing | `#5CB1D6` | |
| Operators | `#59C059` | |
| Strings | `#00A6A6` | Bilup only, partly hidden in vanilla mode. |
| Patching | `#9966FF` | Appears only after you add the Patching extension. |
| Variables | `#FF8C1A` | List blocks are a slightly different orange, `#FF661A`. |
| My Blocks | `#FF6680` | |
| Bilup Blocks | `#75C1C4` | The `tw` extension. First extension category when loaded. |
| Extension categories | Per extension | Added below in the order they were loaded. |

A strip of coloured dots down the far-left edge is a table of contents: click a dot to jump straight to that category.

## The Bilup-only categories

Four categories have no equivalent in vanilla Scratch:

- **Assets** holds blocks for the project's custom asset store (`assets_load`, `assets_get`, `assets_set`, `assets_delete`, and friends), plus a **Manage assets** button. It disappears when **Vanilla Compatible Blocks Only** is on.
- **Strings** collects the text blocks: `join`, `letter of`, `length`, `contains`, and on the Bilup side `letters of`, `index of`, `replace`, `repeat`, `change case`, `trim`, and `newline`. Vanilla mode keeps the shared ones and hides the rest.
- **Patching** injects JavaScript into compiled projects, as a reporter, a boolean, or a command. It is marked incompatible with Scratch and only exists once the extension is added.
- **Bilup Blocks** is the `tw` extension, shown in the palette under the category name **Bilup**. It opens with two reporters, **is compiled?** and **is Bilup?**, followed by the rest of the category's blocks.

**Variables** also holds the **Make a Variable** and **Make a List** buttons (see [variables and lists](/editor/variables)), and **My Blocks** holds **Make a Block** for [custom blocks](/editor/custom-blocks).

## Extension categories

**Add Extension** in the bottom-left corner of the palette opens the [extension library](/extensions/overview). Adding an extension appends its category to the bottom of the palette. Extensions that need hardware also add a status button for connecting to the device, and camera-based extensions ask for permission the first time they run.

The library also offers **Custom Extension**, **Custom Extension Gallery**, and the `gallery` entry, which opens the Bilup Extension Gallery from inside the editor. Gallery extensions are contributed by the community and are loaded unsandboxed, so the library shows a warning before loading one. The gallery catalogue lists the current extensions at [extensions.bilup.org](https://extensions.bilup.org/).

Extensions marked incompatible with Scratch, including Bilup Blocks and Patching, show a prompt before loading and will not run on scratch.mit.edu.

## Searching the palette

The magnifier button at the bottom of the palette opens the [find bar](/editor/find-bar) over the workspace. Type part of a block name there and the bar lists matching blocks across every category, along with variables, lists, and custom blocks. `Ctrl+F` opens it directly, `F3` and `Shift+F3` step through the results.

The find bar also has a case-sensitive toggle, a regular-expression mode, and a **Search all sprites** option for projects with many sprites.

## Changing how the palette behaves

Several [addons](/editor/addons) change the palette:

| Addon | Effect |
| --- | --- |
| Auto-hiding block palette | Hides the palette until you hover over it, with a lock to keep it open and a category-click mode. |
| Two-column category menu | Splits the category list into two columns at the top of the palette, Scratch 2.0 style. |
| Block palette category icons | Draws an icon inside each category's coloured circle. |
| Block Pinning | Pin frequently used blocks to the top of the toolbox. |

You can also drag the right edge of the palette to change its width. While the auto-hiding addon is on, it controls the palette instead.

## Settings that change the palette

| Setting | Effect |
| --- | --- |
| **Vanilla Compatible Blocks Only** | Hides blocks vanilla Scratch cannot run: the `return` block, the switch/case blocks, the extra Strings blocks, and the whole Assets category. Extendable operators stay, because they save in a vanilla-compatible way. |
| **Unclip Block Palette** | While the palette is hovered, blocks wider than the palette overflow past its edge instead of being cut off. |
| **Hide Extension Button** | Removes the Add Extension button. |
| **Hide Extendable Operator Arrows** | Hides the arrows that add or remove inputs on `+`, `and`, `or`, and `join`. Right-clicking the block still works. |
| **Block Lazy Loading** | Renders blocks near the viewport only, which keeps big projects responsive. |

## See also

- [Blocks overview](/blocks/overview)
- [The block workspace](/editor/workspace)
- [Custom blocks](/editor/custom-blocks) and [variables and lists](/editor/variables)
- [Extensions overview](/extensions/overview) and [Bilup Blocks](/extensions/bilup-blocks)
