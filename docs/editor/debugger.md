---
title: The debugger
sidebar_position: 19
---

The debugger is a tool window for watching a running project. It collects log messages from your scripts, pauses execution, steps one frame at a time, shows the running threads and their stacks, and charts performance and memory.

## Opening it

Choose **Tools → Debugger**. The window opens as a floating panel. It also opens automatically when a `breakpoint` block runs, pausing the project at that point.

The debugger registers four blocks in the **Addons** block category:

| Block | Effect |
| --- | --- |
| `log %s` | Adds a log entry with the value. |
| `warn %s` | Adds a warning entry. |
| `error %s` | Adds an error entry. |
| `breakpoint` | Pauses the project. |

Each log block records the sprite and block that produced it, so you can jump back to the source.

## Pausing and stepping

When the project is paused, the toolbar shows **Paused** with two buttons:

- **Resume** continues execution.
- **Step** advances the project by exactly one frame.

Pausing is also available from the stage. Turn on **Show Pause Button** on the **Editor** page of [Settings](/editor/settings) to add a pause/play button between the green flag and stop buttons. The shortcut is `Alt+X` (`Option+X` on macOS). **Show Frame Step Button** adds a one-frame step button while the project is paused.

Compiled threads cannot be stepped. The Threads tab labels them and explains that they have no stack information.

## Logs

The **Logs** tab is the default view. Each row shows:

- The time.
- A severity icon: log, warning, or error.
- A preview of the input block, when the entry came from a log block.
- The message text.
- A link to the sprite and block.

Clicking the link switches to that sprite, opens the Code tab, and scrolls the block into view.

The filter bar has a search box, three severity toggles (log, warn, error), and a sprite dropdown. **Export** downloads the current log as `logs.txt`; **Clear** empties it.

Optional log entries can be enabled in the debugger settings: green flag clicks, broadcasts, clone creation, and failed clone creation when the 300-clone limit is reached. **Clear logs on green flag** empties the log each time the project starts.

## Threads

The **Threads** tab lists every running thread as a tree. Each thread has a header with the sprite name and a thread number, followed by its call stack. The block currently executing is highlighted, and the highlighter glows around running blocks in the workspace when **Highlight running blocks** is enabled.

Threads started by another thread appear nested under the block that started them, which makes it easier to follow clone and custom-block activity. Each stack row links back to its block.

## Performance

The **Performance** tab charts two values while the project runs:

- **Frames per second**, against the target frame rate.
- **Clones**, the live clone count.

The charts update as the project runs and pause with the project. **Animated graphs** in the debugger settings smooths the lines; turning it off can help on slower machines.

## Memory

The **Memory** tab reports counts for clones, variables, variable characters, lists, and list items. The clone card changes colour as the count approaches the 300 limit, and the list-items card warns when lists grow large.

Two charts track **Variable data size** and **List items** over time. Below them, a table lists every variable and list in the project with its sprite or stage scope and its current value. Lists show their length and the first few items. This table is the place to inspect variable values while the project is paused.

**Clear charts** resets the graph history without touching the project.

## Settings

The debugger options live on the **Debugger** page of the [settings window](/editor/settings):

| Setting | Effect |
| --- | --- |
| **Highlight running blocks** | Draws a glow around executing blocks. |
| **Clear logs on green flag** | Empties the log on each green flag click. |
| **Log green flag clicks** | Adds an entry when the green flag is clicked. |
| **Log clone creation** | Adds an entry when a sprite creates a clone. |
| **Log when the clone limit is exceeded** | Warns when a clone cannot be created. |
| **Log broadcasts** | Adds an entry when a broadcast is received. |
| **Animated graphs (may affect performance)** | Smooths the performance and memory charts. |

The pause and frame-step buttons are configured on the **Editor** page, under **Stage**, not on the Debugger page.

## See also

- [The variable manager](/editor/variable-manager)
- [The block workspace](/editor/workspace)
- [Settings](/editor/settings)
- [Performance Profiler](/editor/addons)
