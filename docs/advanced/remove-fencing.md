---
title: Remove Fencing
sidebar_position: 14
---

# Remove Fencing

Fencing is the rule that keeps sprites within reach of the stage. It clamps a sprite's position so that part of it stays visible, caps its size relative to the stage, and limits `touching` checks to the stage rectangle. **Remove Fencing** turns all three off.

## Where the setting is

Open **Settings → General → Remove Limits** and tick **Remove Fencing**. The help text reads: *"Allows sprites to move offscreen, become as large or as small as they want, and makes touching blocks work offscreen."*

Fencing is on by default. Bilup writes `offscreen` into the URL when it is removed, and **Store settings in project** writes the runtime options into the project.

The URL switch is:

```
https://com.bilup.org/123456789?offscreen
```

## What changes

Without fencing:

- **Position is not clamped.** `set x to 1000` puts the sprite at x 1000, even if that is far outside the stage. The `x` and `y` monitors show the real values, and the sprite is simply not visible until it comes back.
- **Size is not clamped.** While fencing is on, a sprite's size is held between a minimum of about 5 pixels and a maximum of 1.5 times the stage in each direction. With fencing off the minimum is 0 and the maximum is unlimited, so `set size to 100000` is accepted.
- **Touching works outside the stage.** The renderer's `offscreenTouching` flag is enabled, and touching queries no longer clamp their rectangle to the stage bounds. Two sprites that are both offscreen can still detect each other.

These are exactly the three clamps in the runtime and renderer: `runtimeOptions.fencing` decides whether `setXY` asks the renderer for a fenced position, whether the size clamp uses stage-relative limits, and whether touching bounds are clamped.

## What still uses the stage

Removing fencing does not remove the concept of the stage. `if on edge, bounce` still uses the stage rectangle, `go to random position` still picks a point within the stage, and the `edge` sensing option still refers to the stage edges. Only the automatic clamping and the size and touching limits change.

That distinction matters: a sprite can now sit outside the stage and still bounce off an edge it is nowhere near, because the bounce block computes against the stage bounds rather than the sprite's position.

## Why it can break a project

Projects often rely on fencing as an invisible safety net. A sprite that drifts too far is pulled back; a sprite that grows too large is capped. With fencing off:

- A drifting sprite can disappear and never return, because nothing pulls it back.
- A runaway `change size by` loop can reach absurd sizes and make the renderer work very hard.
- A script that waits for `touching edge` may wait forever if the sprite is outside the stage.

Projects that use large offscreen clone grids, scrolling worlds, or sprites that intentionally hide beyond the edge benefit from the setting. Projects that assume Scratch's clamps may need their own bounds checks.

## Performance

Removing fencing can help slightly, because `setXY` no longer asks the renderer for a clamped position on every move. The saving is small and is usually outweighed by whatever the project does with the new freedom. Removing fencing also makes touching checks more expensive when many sprites are offscreen, because there is a larger area to test.

## Verifying the setting

Set a sprite's position with a script rather than dragging it, so the monitor shows the value the runtime stored. `set x to 1000` with fencing on clamps the value; with fencing off the `x` monitor reads 1000. Then `set size to 100000` and check the size monitor: with fencing on it stops at the stage-relative maximum, with fencing off it accepts the value.

For touching, place two sprites at x 400 and x 500, both offscreen, and have one check `touching` the other. With fencing on the check cannot see outside the stage; with it off it can.

## See also

- [Remove Miscellaneous Limits](/advanced/remove-limits)
- [Infinite Clones](/advanced/infinite-clones)
- [URL Parameters](/advanced/url-parameters)
- [Editor settings](/editor/settings)
