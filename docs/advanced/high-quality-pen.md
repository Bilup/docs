---
title: High Quality Pen
sidebar_position: 9
---

# High Quality Pen

The pen layer is a texture that the renderer stretches over the stage. At its default quality it matches the stage's native 480x360, so a pen line drawn on a large or high-DPI stage is scaled up and looks soft. **High Quality Pen** raises the pen layer to the real pixel size of the canvas and stops the renderer rounding sprite positions to whole stage units.

## Where the setting is

Open **Settings → General → Featured** and find **High Quality Pen**. The help text reads: *"Allows pen projects to render at higher resolutions and disables some coordinate rounding in the editor. Not all projects benefit from this setting and it may impact performance."*

The default depends on the device. Bilup scores memory, CPU cores, connection type, and pixel ratio on startup. A device that scores **low** starts with High Quality Pen off; medium and high devices start with it on. In practice, phones and low-end laptops get the cheaper default and desktops get quality.

The URL switch is:

```
https://com.bilup.org/123456789?hqpen
```

When you change it, Bilup writes `hqpen` into the URL. **Store settings in project**, like the other Featured options, writes the value into the project.

## What changes

Two things happen when it is on.

**The pen layer resolution follows the canvas.** The renderer sets the pen skin's quality to `canvas.width / nativeStageWidth` instead of 1, so the pen texture is allocated at the size the stage is actually drawn. A diagonal line that used to show stair-stepping at a large stage size becomes smooth, and thin lines stay thin instead of blurring.

**Drawable positions are no longer rounded.** Normally the renderer rounds every sprite position to an integer Scratch unit, which is fine at 480x360 but visibly coarse when the stage is scaled up. With high quality on, the fractional position is kept. This affects what you see, not the value of the sprite's `x` and `y` variables.

A side effect is that the pen size clamp is relaxed. While `Remove Miscellaneous Limits` is off, pen size is normally held to 1–1200; with High Quality Pen on, the pen accepts 0 and any larger size, because the higher-resolution layer can use it sensibly.

## Cost

The pen texture is larger, so every pen stroke touches more pixels and the GPU has more to upload. The cost grows with the stage size and with the display's pixel ratio, and it is worst in fullscreen on a high-DPI screen where the canvas can be several thousand pixels wide.

Not every project looks better. Pixel art drawn with the pen often looks worse when it is smoothed, and a project that is already GPU-bound will lose frame rate for a change nobody notices. Compare both settings at the size you will actually ship at, not at the editor's small stage.

## When it matters most

High Quality Pen pairs with a [custom stage size](/advanced/custom-stage-size). At 480x360 the default pen layer is already one texel per stage unit, so the difference is mostly the rounding. At 1280x720 or in fullscreen the default layer is stretched several times over, and high quality is the difference between a crisp line and a blurry one.

It also affects the pen's `touching` behaviour indirectly: the pen silhouette is sampled from the higher-resolution buffer, so a thin line covers the pixels it visually covers rather than a rounded approximation.

## Verifying the result

Draw a long diagonal line with a pen size of 1 at a large stage size, then toggle the setting. With it off the line has visible steps and may look thicker than one unit; with it on it is a clean diagonal. Zoom the browser to 200% to make the difference obvious.

Then open **Tools → Debugger → Performance** and watch **Frames per second** while the project draws continuously. If the graph drops sharply with high quality on and the project is already near its budget, leave it off.

## See also

- [Custom Stage Size](/advanced/custom-stage-size)
- [Pen extension](/extensions/pen)
- [Remove Miscellaneous Limits](/advanced/remove-limits)
- [Editor settings](/editor/settings)
