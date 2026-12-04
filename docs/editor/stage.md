---
title: The stage
sidebar_position: 3
---

The stage is where your project runs. Sprites move, draw, and respond to input on it. It sits on the right of the editor with its controls above it, the [sprite pane](/editor/sprites) below, and the [backpack](/editor/backpack) along the bottom of the window.

## The stage header

The row above the canvas holds the run controls and the layout buttons, from left to right:

| Control | What it does |
| --- | --- |
| **Green flag** | Starts the project, firing every "when green flag clicked" script. Its tooltip is **Go**. |
| **Pause / Play** | Freezes the project in place and resumes it. Optional — see **Show Pause Button**. |
| **Frame step** | Advances a paused project by exactly one frame. Only appears while the project is paused. |
| **Stop** | Halts every running script. |
| **Turbo Mode** | A badge that appears while turbo mode is on. |
| **FPS badge** | Shown when the frame rate is not 30, for example **60 FPS**. |
| **Interpolation badge** | Shown while interpolation is enabled. |
| **Stage size buttons** | Hide, small, large, and full. See below. |
| **Fullscreen** | Expands the stage to fill the screen and hides the editor. |

The green flag has two hidden modifiers. Shift-clicking it toggles turbo mode, and alt-clicking or right-clicking it switches between 30 and 60 frames per second. `Alt+X` pauses and resumes when the pause button is enabled.

The pause and frame-step buttons are off by default. **Show Pause Button** and **Show Frame Step Button** in the Stage section of [Settings](/editor/settings) add them.

## Stage size modes

The size buttons change how much of the window the stage takes. They change the editor layout only; the project's own dimensions and how it looks when shared are unaffected.

| Mode | Effect |
| --- | --- |
| **Hide** | Collapses the stage and the sprite pane, giving the whole window to the editing area. |
| **Small** | A compact stage with a reduced sprite pane; the frame-rate badge is hidden too. |
| **Large** | A fixed large size, shown when the window is wide enough for it. |
| **Full** | Grows the stage to fill the available space in the column. |
| **Fullscreen** | Fills the screen, leaving only the run controls and an exit button. |

In fullscreen and embedded players the stage-size buttons are absent; only the run controls, the fullscreen toggle, and, in embeds that enable it, a settings button remain.

## Coordinates

The stage uses a grid centred on `(0, 0)`. At the default 480×360 size, `x` runs from `-240` to `240` and `y` from `-180` to `180`. Changing the stage size moves the edges and leaves the origin in the middle.

## Custom stage size

**Custom Stage Size** in the Stage section of [Settings](/editor/settings) replaces 480×360 with a width and height of your own, from 0 to 1024 each. Sizes at or above 1000 trigger a warning: a very large stage costs performance, and the usual advice is to pick a smaller size with the same aspect ratio and let fullscreen scale it up. See [custom stage size](/advanced/custom-stage-size).

**Enable Stage Resize** adds a draggable divider between the editing area and the stage pane, so you can size the stage column by hand. Turning it on needs a refresh, and double-clicking the divider resets the width.

## Monitors

Variables and lists can show a monitor on the stage. Drag a monitor anywhere on the stage to place it. Right-clicking one offers:

| Item | Effect |
| --- | --- |
| **normal readout** | The default compact value display. |
| **large readout** | A bigger value, for showing a score from across the room. |
| **slider** | A draggable slider that changes the value live. |
| **change slider range** | Sets the slider's minimum and maximum. |
| **import** / **export** | Loads or saves a list monitor's contents as a file. |
| **hide** | Removes the monitor from the stage. |

Monitors are saved with the project, so their position and style travel with it. Lists show one item per line.

## Ask and answer

The `ask and wait` block shows a prompt at the bottom of the stage with a text field. The project pauses on that script until the answer arrives, and the answer is available to `answer` and to the answer monitor. Only one question can be open at a time.

## Interacting with the stage

While the project runs you can drag sprites that are set draggable, click buttons drawn with costumes, and send key and mouse events. Clicking and dragging on empty stage space sends mouse-down and mouse-up events at those coordinates, which is how many drawing and physics projects read input.

## Settings that affect the stage

| Setting | Effect |
| --- | --- |
| **Custom Stage Size** | Replaces the 480×360 stage with your own width and height. |
| **Enable Stage Resize** | Lets you drag the stage panel wider or narrower. |
| **Square Stage Corners** | Removes the rounded corners from the stage. |
| **Show Pause Button** | Adds the pause/play control. |
| **Show Frame Step Button** | Adds the step-one-frame control, active while paused. |
| **High Quality Pen** | Renders pen at full resolution with less coordinate rounding. |
| **Interpolation** | Smooths motion between frames. |
| **Remove Fencing** | Lets sprites leave the stage and keeps touching detection working offscreen. |

The full list lives in [Settings](/editor/settings); the advanced runtime options each have their own page, such as [custom FPS](/advanced/custom-fps) and [high quality pen](/advanced/high-quality-pen).

## See also

- [Sprites](/editor/sprites)
- [The editor interface](/editor/interface)
- [Custom stage size](/advanced/custom-stage-size) and [fullscreen embedding](/advanced/embedding)
- [Settings](/editor/settings)
