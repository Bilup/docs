---
title: Warp Timer
sidebar_position: 12
---

# Warp Timer

A "run without screen refresh" block runs its whole body before the project draws again. That is the point: it makes loops fast. It also means a loop that never ends inside one of those blocks never gives control back, and the tab freezes. **Warp Timer** makes the compiled script check how long it has been running and yield before that happens.

## Where the setting is

Open **Settings → General → Featured** and find **Warp Timer**. The help text reads: *"Makes scripts check if they are stuck in a long or infinite loop and run at a low framerate instead of getting stuck until the loop finishes. This fixes most crashes but has a significant performance impact, so it's only enabled by default in the editor."*

It is on by default in the editor and off in the player and in embeds. The setting is not saved into the project, even with **Store settings in project**, so a project cannot force it on for its viewers. To turn it on for a player, use the URL:

```
https://com.bilup.org/123456789?stuck
```

`warp_timer` is accepted as an alias for `stuck`.

## How it works

The compiler inserts a check into loops that can run without yielding. Every 100 checks it reads the elapsed time for the current step; if the step has been running for more than 500 ms, the loop yields. Control returns to the browser, the project draws a frame, and the script resumes on the next step.

The result is not a smooth project. A truly infinite loop yields once per step, so the project runs at a few frames per second instead of 60, but the tab stays responsive and the stop button still works. That is the trade: a project that is stuck becomes slow instead of frozen.

The 500 ms threshold is the same one the interpreter uses for warp-mode scripts. With the compiler off, the runtime already limits how long a warp script may run, and the Warp Timer has nothing extra to do.

## The cost

The check runs inside loops that can run without yielding, which is why the help text calls the impact significant. A project full of tight loops pays for a timer read every 100 iterations. For most projects the cost is small in absolute terms, but it is measurable in loop-heavy code, and it is the reason the setting is not left on for players by default.

A finished project only pays that cost while it runs in the editor, or when someone passes `?stuck`. Leaving the parameter off gives players full speed.

## Per-script control

A block comment can enable the Warp Timer for one script without turning it on globally. Add a comment to the script's top block whose first line starts with `tw`:

```text
tw stuck
```

Bilup reads the first `tw`-prefixed line and applies the `stuck` flag to that script. This is useful when one known-risky script needs protection but the rest of the project should keep full speed. The same comment syntax accepts `nocompile` to exclude a script from the compiler; see [Disable Compiler](/advanced/disable-compiler).

## What it does not fix

- **It does not stop the loop.** The script keeps running, just slowly. A loop that never terminates still never terminates; it only stops blocking the page.
- **It does not catch recursion or blocking waits.** A script stuck on a `wait` is not using CPU and is not a warp problem.
- **It does not catch interpreter code.** With the compiler disabled the runtime's own warp limit applies instead.
- **It is not a substitute for a stop condition.** Fix the loop if you can.

## Verifying it

Make a script with `forever` inside a "run without screen refresh" custom block, or a `repeat until` with a condition that never becomes true, and run it. With the Warp Timer off the tab stops responding and the stage stops updating. With it on the project keeps drawing a few frames per second and you can still click the stop sign.

The difference is easiest to see with the **Frames per second** graph in **Tools → Debugger → Performance**: it drops to a low value rather than to zero.

## See also

- [Disable Compiler](/advanced/disable-compiler)
- [Custom FPS](/advanced/custom-fps)
- [URL Parameters](/advanced/url-parameters)
- [Editor settings](/editor/settings)
