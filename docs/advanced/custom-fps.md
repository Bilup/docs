---
title: Custom FPS
sidebar_position: 7
---

# Custom FPS

Frame rate is how many times per second the project steps its scripts. Scratch uses 30 FPS, and so does Bilup out of the box. A higher rate makes everything that happens per frame happen more often.

## Where the setting is

Open **Settings → General → Featured** and find **60 FPS (Custom FPS)**. Off means 30 FPS. On means 60 FPS. The help text links to **Click to use a framerate other than 30 or 60**, which opens a prompt for any value above zero.

The default is 30. When you change it, Bilup writes `fps` into the URL, so reloading the same link keeps the rate. **Store settings in project** writes it into the project so other people get the same rate when they open it.

You can also set it in the URL:

```
https://com.bilup.org/123456789?fps=60
https://com.bilup.org/123456789?fps=0
```

`fps=0` is accepted even though the prompt in Settings rejects zero, so the URL is the only way to choose it.

## What a higher frame rate breaks

A script that moves a fixed amount per frame moves faster when frames are shorter. `forever { move 1 step }` covers 30 steps per second at 30 FPS and 60 steps per second at 60 FPS. Gravity, timers counted in frames, animation speed, and anything else that assumes 30 steps per second behave the same way: they run twice as fast.

This is why the setting's own help text says most projects will not work properly at 60, and suggests [interpolation](/advanced/interpolation) instead when you only want smoother motion. Interpolation keeps the script rate at 30 and smooths the drawing in between; raising the FPS changes both.

To make a project frame-rate independent, measure elapsed time and scale movement by it. Bilup exposes the duration of the current step as `runtime.currentStepTime` in milliseconds, and the sensing `timer` reporter measures real time. The usual pattern is:

```text
set elapsed to ((timer) - (previous time))
change x by ((speed) * (elapsed))
set previous time to (timer)
```

That works at any rate, but it is a rewrite, not a setting.

## 0 FPS

`fps=0` means "follow the display". The runtime steps once per animation frame, and `currentStepTime` is updated from the measured screen refresh time. On a 60 Hz screen this behaves like 60 FPS most of the time; on a 144 Hz screen it runs faster still.

Because both the step and the draw are driven by `requestAnimationFrame`, nothing runs while the tab is hidden. Projects that rely on a timer or on cloud updates continuing in a background tab will pause. Fixed rates such as 30 and 60 use a timer for stepping, so they keep stepping in the background, although browsers throttle background timers.

Interpolation is skipped when the frame rate is 0. At that point the display already refreshes as often as the stage is drawn, so there is nothing to interpolate.

## Very high values

Above 250 FPS, Bilup stops relying on one timer callback per frame. A single timer callback catches up on however many steps fit in the elapsed time, capped at 25 steps, and drops the backlog if it falls too far behind. This avoids the browser clamping timers to about 4 ms and avoids an unbounded queue of pending steps.

Very high rates are for experiments. They cost CPU, they make per-frame scripts extremely fast, and most browsers cannot draw that often anyway.

## Checking the real rate

Open **Tools → Debugger**, go to the **Performance** tab, and look at **Frames per second**. The graph shows the rate the runtime is actually achieving, which is often below the configured value in a heavy project. Compare it with the same project at 30 FPS before you decide the higher rate is an improvement.

## See also

- [Interpolation](/advanced/interpolation)
- [Warp Timer](/advanced/warp-timer)
- [URL Parameters](/advanced/url-parameters)
- [Editor settings](/editor/settings)
