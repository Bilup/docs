---
title: Interpolation
sidebar_position: 10
---

# Interpolation

At 30 FPS the stage is redrawn 30 times per second, so a sprite that moves 10 steps per frame visibly jumps. Interpolation draws sprites at in-between positions on every display refresh, between one script step and the next. Scripts still run at their normal rate, so timing and speed do not change.

## Where the setting is

Open **Settings → General → Featured** and tick **Interpolation**. The default is off. The help text reads: *"Makes projects appear smoother by interpolating sprite motion. Interpolation should not be used on 3D projects, raytracers, pen projects, and laggy projects as interpolation will make them run slower without making them appear smoother."*

The URL switch is:

```
https://com.bilup.org/123456789?interpolate
```

Bilup writes `interpolate` into the URL when it is on, and **Store settings in project** can write it into the project.

## What is interpolated

Interpolation is applied by the renderer, not by the scripts. Between steps it blends:

- **Position** — x and y, but only while the movement is small enough. The limit is a tolerance derived from the sprite's bounds, between 50 and 240 stage units. A larger jump is treated as intentional and drawn at the destination, so teleports and `go to x: y:` do not smear across the stage.
- **Direction** — rotation is blended along the shorter arc, except when both angles are exact multiples of 90°, where blending would make a square sprite wobble.
- **Size** — the horizontal and vertical scale, as long as the sign does not change and the change is under 100 percentage points. Flipping a sprite is not interpolated.
- **Ghost effect** — small opacity changes fade smoothly; large changes are applied at once.

Costume changes are not interpolated. When the costume changes, direction and size are skipped for that frame so the new costume is not distorted.

Pen is not interpolated at all. The pen layer is drawn by the scripts, so pen lines appear at the step positions while sprites glide between them. That mismatch is why pen-heavy projects usually look worse with interpolation on.

## What it does not change

Interpolation is purely visual. The sprite's `x`, `y`, `direction`, and `size` variables have the step values, and `touching`, `distance to`, and collision checks use the step values. If a script checks whether a sprite is touching something, it gets the answer for where the sprite logically is, not where it appears to be.

It does not change the script rate, so a project that moves 30 steps per second still moves 30 steps per second. That is the main difference from [raising the frame rate](/advanced/custom-fps), which changes both.

Interpolation is disabled when the frame rate is 0, because at that point the stage is already drawn every display refresh and there is nothing left to fill in.

## When it hurts

The setting's own warning lists the cases, and they share a cause: interpolation adds drawing work without making anything smoother.

- **3D projects** draw the scene themselves each frame and usually change the whole picture at once. Blending sprite transforms does nothing for them.
- **Raytracers** are the same, at a much higher cost per frame.
- **Pen projects** do not interpolate the pen, so the result is sprites sliding over lines that jump.
- **Projects that are already laggy** spend their frame budget on scripts; drawing more often makes the frame rate worse, not better.

There is also a correctness cost in projects that compare drawn positions, such as scrolling engines that reposition many sprites at once. Each sprite is blended independently, so a group that should stay aligned can separate for a fraction of a frame.

## Verifying the result

Open a project with a sprite moving `forever { move 5 steps if on edge, bounce }` and toggle the setting. The path should look continuous with interpolation on and stepped with it off. Then open **Tools → Debugger → Performance** and compare **Frames per second**; if the graph falls with interpolation on, the project is already drawing-limited and the setting is not helping.

To confirm it is visual only, show the sprite's `x` monitor while interpolation is on. The monitor updates in steps even though the sprite moves smoothly.

## See also

- [Custom FPS](/advanced/custom-fps)
- [High Quality Pen](/advanced/high-quality-pen)
- [URL Parameters](/advanced/url-parameters)
- [Editor settings](/editor/settings)
