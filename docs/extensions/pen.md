---
title: Pen
sidebar_position: 6
---

# Pen

The **Pen** extension draws on a separate layer on top of the stage. Sprites can leave trails, stamp their costume, draw a triangle, or print text. It is bundled with the editor, works offline, and uses the same IDs and block text as the Scratch pen extension — with a few extra blocks that only Bilup has.

Load it from **Add Extension** and choose **Pen**.

:::note
When the Stage is selected, the pen category shows a *Stage selected: less pen blocks* label and hides the blocks that need a movable sprite. Select a sprite to see the full set.
:::

## Drawing blocks

| Block | What it does |
| --- | --- |
| `erase all` | Clears the whole pen layer, including stamps and printed text |
| `stamp` | Draws the sprite's current costume at its position and size |
| `pen down` / `pen up` | Starts or stops leaving a trail as the sprite moves |
| `set pen color to [COLOR]` | Sets the pen to an RGB colour from the picker |
| `change pen [COLOR_PARAM] by [VALUE]` | Adjusts colour, saturation, brightness or transparency |
| `set pen [COLOR_PARAM] to [VALUE]` | Sets one of those four components |
| `change pen size by [SIZE]` / `set pen size to [SIZE]` | Sets the line thickness |

The colour parameter menu offers **color** (hue), **saturation**, **brightness** and **transparency**, and accepts reporters. Transparency runs from 0 (opaque) to 100 (invisible).

## Bilup-only blocks

These blocks are in Bilup's build and are not part of Scratch. A project that uses them will not show the same blocks on scratch.mit.edu, so keep them out of projects that must open in Scratch.

### draw triangle between `[x0] [y0]`, `[x1] [y1]` and `[x2] [y2]`

Draws a triangle on the pen layer between three stage coordinates, using the current pen colour and size. Coordinates are stage coordinates, so `0 0` is the centre.

### Printing text

Seven blocks configure a font, and *print* draws with it:

| Block | Default |
| --- | --- |
| `set print font to [FONT]` | `Arial` (free text, not a dropdown) |
| `set print font size to [SIZE]` | 16 |
| `set print font color to [COLOR]` | colour picker |
| `set print font stroke color to [COLOR]` | colour picker |
| `set print font stroke width to [WIDTH]` | 0 |
| `set print font weight to [WEIGHT]` | normal, bold, or 100–900 |
| `set print font italic [OPTION]` | off or on |
| `print [TEXT] at x: [X] y: [Y]` | `Hello!` at 0, 0 |

Text is rasterised onto the pen layer, so it cannot be selected or edited afterwards, and *erase all* removes it along with everything else.

## Legacy blocks

Older `set pen shade to`, `change pen shade by`, `set pen color to [number]` and `change pen color by [number]` blocks still run, so projects made before Scratch 3 keep working. They are hidden from the palette. Use the four colour-parameter blocks in new projects.

## Safe use

- The pen layer is separate from sprites. Nothing drawn there is a sprite, so it cannot be clicked, sensed, or moved; only *erase all* clears it.
- Every pen operation is local and offline. No permission is requested.
- By default, pen size is clamped to 1–1200. **High Quality Pen** and **Remove Miscellaneous Limits** both lift the clamp and give sharper, larger lines; see [High Quality Pen](/advanced/high-quality-pen) and [Remove Limits](/advanced/remove-limits).
- Drawing every frame is expensive. Clear and redraw only when something changes, and avoid *stamp* in a tight loop with a large costume.

## See also

- [High Quality Pen](/advanced/high-quality-pen)
- [Looks blocks](/blocks/looks)
- [Extensions Overview](/extensions/overview)
