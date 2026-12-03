---
title: Custom Stage Size
sidebar_position: 8
---

# Custom Stage Size

The stage is 480x360 by default. Bilup can replace that with any other size, from Settings or from the URL.

## Changing the size in Settings

Open **Settings → General → Danger Zone → Custom Stage Size** and enter a width and a height. The fields are marked 0 to 1024, but the editor clamps the result to 1–4096 on each side, so an entered 0 becomes 1. The value is applied when you commit the field, not while you type.

`640x360` gives a widescreen 16:9 stage. When either side is 1000 or more, the page shows:

> Using a custom stage size this large is not recommended! Instead, use a lower size with the same aspect ratio and let fullscreen mode upscale it to match the user's display.

That warning is worth taking seriously. Authoring at a smaller size and letting fullscreen scale up costs less to draw and looks the same on most displays.

**Enable Stage Resize**, under **Settings → Experimental**, adds drag handles to the stage panel so you can resize it directly. It needs a page refresh before the handles appear, and the help text says so.

## Changing the size from the URL

```
https://com.bilup.org/123456789?size=640x360
```

The `size` parameter is read once, when the page loads. The parser wants two numbers separated by any non-digit character, so `640x360` and `640,360` both work. It then clamps each side to 0–4096. The runtime clamps again to at least 1 pixel.

The URL therefore accepts the same 4096-pixel ceiling as the Settings fields, even though the fields display a 1024 hint. Keep in mind that a stage larger than the window is scaled down to fit, so a big number does not automatically mean more visible detail.

## What changes

The runtime stores the new width and height and tells the renderer. Several things follow from that:

- **Sprite coordinates do not move.** A sprite at `x: 200` stays at `x: 200`, so its distance to the right edge changes. Projects that place sprites by hard-coded coordinates end up in different relative positions.
- **Variable monitors move with the centre.** Existing monitors keep their position relative to the middle of the stage.
- **`touching` and the edge blocks use the new bounds.** The stage edge is wherever the new width and height put it.
- **Fullscreen uses the new aspect ratio.** A 16:9 stage fills a 16:9 screen without letterboxing.

A project can read the current size with the `stage width` and `stage height` reporter blocks (Bilup only). Scripts that position or scale things relative to those values adapt automatically; scripts with fixed numbers do not.

```text
go to x: ((stage width) / 2) y: (0)
```

## What usually breaks

Most Scratch projects assume 480x360. Backgrounds are drawn for 4:3, menus sit at fixed coordinates, and edge-detection scripts use ±240 and ±180. Changing the size makes those projects look wrong even though nothing errors.

The safest approach is to design for the new size from the start. Keeping the same aspect ratio helps with backgrounds: a 960x720 stage shows the same shape of area as 480x360, so art drawn for 4:3 still fits. It does not preserve sprite placement, because coordinates are not scaled. A sprite at x 200 sits five-sixths of the way from the centre to the right edge on a 480-wide stage, and a little over two-fifths of the way on a 960-wide one. Moving to 640x360 changes the aspect ratio as well, so it needs new art and new positions.

Stage size is also stored by **Store settings in project**, so a project can ship with its own dimensions. A player that ignores the stored options falls back to 480x360.

## Verifying the result

Drop a `stage width` and a `stage height` reporter on the stage and check the monitors. They show the live values, so you can confirm both the Settings path and the URL path without guessing from the picture. If the numbers are right but the stage looks stretched, the issue is the frame around the stage, not the stage size.

For a packaged project that should follow the window instead of a fixed size, see [Dynamic stage resize](/packager/dynamic-stage-resize).

## See also

- [High Quality Pen](/advanced/high-quality-pen)
- [Dynamic stage resize](/packager/dynamic-stage-resize)
- [URL Parameters](/advanced/url-parameters)
- [Editor settings](/editor/settings)
