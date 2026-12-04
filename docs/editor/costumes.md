---
title: Costumes and the paint editor
sidebar_position: 5
---

Every sprite has one or more **costumes**: the images it shows on the [stage](/editor/stage). The stage itself has **backdrops**, which are the same thing under a different name. The **Costumes** tab (labelled **Backdrops** when the stage is selected) lists them and opens the built-in paint editor.

## The costume list

The list runs down the left of the tab. Each row shows a thumbnail, the costume's name, and its size on the stage. Click a row to select that costume and show it in the editor; the sprite's current costume is the one shown on the stage.

Right-clicking a row gives **duplicate**, **export**, and **delete**:

- **duplicate** makes a copy you can edit separately.
- **export** saves the image to your computer as `.svg` or `.png`.
- **delete** is unavailable when the sprite has only one costume, because every sprite needs at least one.

Drag costumes to reorder them. The order matters: `next costume` and `switch costume to [next]` step through the list in this order.

## Adding a costume

| Option | Effect |
| --- | --- |
| **Choose a Costume** | Opens the built-in library, which has a search box and category tags. On the stage the item reads **Choose a Backdrop**. |
| **Upload Costume** | Loads images from your computer. Accepts `.svg`, `.png`, `.bmp`, `.jpg`, `.jpeg`, `.jfif`, `.webp`, and `.gif`; you can pick several at once and each becomes a costume. |
| **Surprise** | Adds a random costume or backdrop from the library. |
| **Paint** | Creates a blank costume and opens the paint editor on it. |

You can also drag a costume in from the [backpack](/editor/backpack) or from another sprite's costume list.

An imported `.svg` stays a vector costume. An imported `.png`, `.jpg`, or other raster image becomes a bitmap costume.

## Bitmap and vector

Every costume is either vector or bitmap, and the toggle above the canvas (**Costume format**) shows which, with **Vector** and **Bitmap** options.

| Format | What it is | Best for |
| --- | --- | --- |
| **Vector** | Shapes made of paths, ovals, rectangles, and text | Art that needs to stay sharp at any size; the default for new and library costumes |
| **Bitmap** | A grid of pixels | Pixel art, screenshots, and photos |

Converting is one-way in practice. **Convert to Bitmap** flattens the shapes into pixels, and the editor warns that converting back will not restore editable vector shapes. **Convert to Vector** keeps a former bitmap as a pixel image inside a vector costume, so it does not become crisp.

## The tools

The tool strip beside the canvas changes with the costume format.

| Vector tools | What they do |
| --- | --- |
| **Select** | Move, scale, rotate, and group whole shapes |
| **Reshape** | Drag individual points and curve handles |
| **Brush** and **Line** | Freehand strokes and straight lines |
| **Eraser** | Remove parts of shapes |
| **Fill** | Flood an area with a colour or gradient |
| **Text** | Add editable text |
| **Oval**, **Rectangle**, **Rounded rectangle** | Draw filled or outlined shapes |
| **More shapes** | A shape picker with extra Shapes, Symbols, Objects, Speech bubbles, Blocks, and Custom entries |

| Bitmap tools | What they do |
| --- | --- |
| **Brush**, **Line** | Paint pixels by hand or in straight lines |
| **Eraser** | Erase pixels |
| **Fill** | Paint-bucket fill, with solid colours and gradients |
| **Text** | Raster text |
| **Oval**, **Rectangle** | Filled or outlined pixel shapes |
| **Select** | Move, scale, rotate, and flip a selection |

Fill and outline colour controls and the stroke width sit with the tools, and which of them appear depends on the active tool. With a selection active you also get group and ungroup, flip horizontally and vertically, centre the selection on the canvas, and copy, paste, and delete.

The **More shapes** picker is the quickest way to drop a heart, an arrow, a speech bubble, or a block-shaped outline into a vector costume without drawing it.

## The canvas

- The crosshair marks the **rotation centre**: the point the costume rotates around and the point placed at the sprite's `x` and `y`. Drag it to change how the sprite pivots, or use the centring control to put it back in the middle.
- The zoom controls at the bottom-right of the canvas zoom in and out, accept a zoom percentage, and include **Fit artwork** to show the whole costume.
- **Canvas theme** switches the backdrop behind the artwork between light and dark, which helps when drawing white or black shapes.
- **Undo** and **Redo** step through paint operations.

## Paint editor addons

| Addon | Effect |
| --- | --- |
| **Costume editor snapping** | Snaps objects to bounding boxes and to vector nodes while you drag |
| **Skewing in costume editor** | Hold Ctrl while scaling from a side to skew the shape; hold Alt while skewing to skew from the centre |
| **2D color picker** | Replaces the saturation and brightness sliders with a two-dimensional picker; hold Shift to change one axis only |

## See also

- [Sprites](/editor/sprites)
- [Sounds and the sound editor](/editor/sounds)
- [Looks blocks](/blocks/looks) for switching costumes at runtime
- [The backpack](/editor/backpack)
