---
title: Remove Miscellaneous Limits
sidebar_position: 11
---

# Remove Miscellaneous Limits

**Remove Miscellaneous Limits** lifts a set of small Scratch caps that are not big enough to deserve their own setting. It is one switch for sound, pen, mouse precision, and music.

## Where the setting is

Open **Settings → General → Remove Limits** and tick **Remove Miscellaneous Limits**. The help text reads: *"Removes sound effect limits and pen size limits."*

The default is off, which means Scratch's limits are in force. Bilup reflects the change in the URL, and **Store settings in project** can write it into a project as part of the runtime options.

The URL switch is:

```
https://com.bilup.org/123456789?limitless
```

## What changes

| Area | With limits on (default) | With limits removed |
| --- | --- | --- |
| Pitch effect | -360 to 360 | -1000 to 1000 |
| Pan effect | -100 to 100 | -100 to 100 (unchanged) |
| Sound effect and volume blocks | Yield for one frame after each change | Apply immediately |
| Pen size | 1 to 1200 | 0 and up, no maximum |
| Mouse x and y | Rounded to whole numbers | Rounded to three decimal places |
| Music concurrency | Stops new sounds above 30 at once | No count-based stop |

The pitch ceiling is higher because the audio layer throws when the value grows large enough for its maths to produce `Infinity`; 1000 is the value Bilup uses to stay below that point. Pan deliberately stays at ±100, because there is no useful value beyond full left or full right.

## Why the yielding matters

In Scratch, a block that changes a sound effect or the volume pauses its script until the next frame. This is why `forever { change pitch effect by 1 }` animates instead of finishing instantly. It also caps how fast a loop can change sound.

With the limits removed, those blocks return without yielding. A loop that changes an effect now runs as fast as the rest of the script, which is usually what you want for a computed effect but changes the behaviour of projects that relied on the pause. A `forever` loop that changes pitch by 1 will run many times per frame, so the pitch can race to the new maximum almost immediately.

Inside a "run without screen refresh" block the difference is sharper: with the pause, each change waits for the next frame; without it, nothing slows the loop down.

## Pen size

Normally the pen clamps its size to 1–1200. Removing the limits allows 0 and any larger value. Pen size 0 draws nothing, and a very large size can cover the stage in one stamp, which is occasionally useful and often a performance problem.

The same relaxed clamp applies when [High Quality Pen](/advanced/high-quality-pen) is on, even if Remove Miscellaneous Limits is off, because the higher-resolution pen layer can use the extra range.

## Mouse precision

Scratch rounds mouse coordinates to integers. Removing the limits keeps three decimal places, so `mouse x` can report `12.345` instead of `12`. This matters when the stage is scaled up or shown fullscreen, where one stage unit covers several screen pixels and the integer rounding is visible as a snap.

It does not make the mouse smoother; it only stops the value being rounded before your script sees it. If you compare mouse coordinates for equality, expect more distinct values.

## Music concurrency

The music extension stops starting new notes and drums once 30 are already playing. Removing the limits drops that check, so a dense piece can have far more simultaneous voices. Whether the browser can actually mix them depends on the device; the limit exists to protect weaker machines from audio dropouts.

## Caveats

- **Runaway loops.** Any loop that changes a sound effect and expects the per-frame yield will now run much faster.
- **Audio dropouts.** More voices and extreme pitch values are more work for the audio engine.
- **Huge pens.** A pen size in the thousands can stall a low-end GPU.
- **It is not a compatibility switch.** Projects that depend on Scratch's exact clamping will behave differently, so test them before sharing.

## Verifying the values

Show the `mouse x` monitor and move the pointer slowly: with the setting off the value jumps in whole numbers, with it on you see decimals. For pitch, set the pitch effect to 1000 with the setting off and read it back; it clamps to 360. Turn the setting on and the same block reports 1000. For pen size, set it to 5000 and check the size through a script, since there is no monitor for pen size.

## See also

- [Remove Fencing](/advanced/remove-fencing)
- [Infinite Clones](/advanced/infinite-clones)
- [High Quality Pen](/advanced/high-quality-pen)
- [Editor settings](/editor/settings)
