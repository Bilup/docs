---
title: Dynamic Stage Resize
sidebar_position: 4
slug: /packager/dynamic-stage-resize
---

# Dynamic stage resize

:::info
This is a [Bilup Packager](/packager/overview) option.
:::

Dynamic stage resize makes the stage match the area it is displayed in instead of scaling a fixed
stage. Set `packager.options.resizeMode` (or the **Stage** radio group) to `dynamic-resize` to turn
it on.

The other two modes behave differently:

| `resizeMode` | Behaviour |
| --- | --- |
| `preserve-ratio` (default) | The stage keeps its authored size and is scaled to fit, with letterboxing |
| `stretch` | The stage fills the area without changing its internal size (experimental) |
| `dynamic-resize` | The stage's width and height are changed to the available area |

## How it works

The player measures the space left after the loading screen and the on-screen control bar, then
calls `vm.setStageSize(width, height)` with the result. Each resize event repeats the measurement.
Both dimensions are clamped to at least 1, so a collapsed window produces a 1x1 stage rather than
an error.

Because the size really changes, scripts that assume 480x360 break. Everything positioned for a
fixed stage — pen drawings, scrolling engines, HUDs, collision bounds — has to read the stage size
at runtime.

## Making a project compatible

1. Get the project working with a [custom stage size](/advanced/custom-stage-size) first. Dynamic
   resize is only a moving version of the same problem.
2. Move stage-size detection into a loop that runs every frame, and recompute positions from the
   current values each frame. This is not elegant, but it is reliable and fast enough.
3. Clamp your own minimums. A 1x1 stage is valid, and divisions by width or height will produce
   nonsense.
4. Test by resizing the browser window and by entering and leaving fullscreen, not just at one
   size.

`vm.setStageSize` is the same method the editor uses for custom stage size, so a project that
handles the editor's custom size handles dynamic resize as soon as its layout loop is in place.

## When to use it

Use dynamic resize when the project is meant to fill the screen at its native resolution — a
fullscreen game, a visualiser, an animation. Do not use it for a project that depends on exact
pixel coordinates; use the default `preserve-ratio` and let the player scale instead.

Dynamic resize is experimental in the packager UI, and the label says so. Check the result on the
target environment: a desktop build in fullscreen can produce dimensions much larger than a
browser window.

## See also

- [Custom stage size](/advanced/custom-stage-size)
- [Packager overview](/packager/overview)
- [Embedding](/packager/embedding)
