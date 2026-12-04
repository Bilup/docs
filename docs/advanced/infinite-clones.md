---
title: Infinite Clones
sidebar_position: 13
---

# Infinite Clones

Scratch stops a project at 300 live clones. **Infinite Clones** removes that limit, so a project can keep cloning for as long as it has memory.

## Where the setting is

Open **Settings → General → Remove Limits** and tick **Infinite Clones**. The help text is one line: *"Disables Scratch's 300 clone limit."*

The default maximum is 300, which is the same number Scratch uses. Turning the setting on sets the internal `maxClones` runtime option to `Infinity`; turning it off puts it back to 300. Bilup reflects the change in the URL, and **Store settings in project** writes the value into the project.

There is also a URL parameter, which is useful when you want a specific cap rather than no cap:

```
https://com.bilup.org/123456789?clones=1000
https://com.bilup.org/123456789?clones=0
```

`clones` must parse as a number of 0 or more. A negative number or a non-number shows an alert and leaves the limit unchanged. `clones=0` is valid and means no clone can be created.

## What the limit actually controls

Whenever a `create clone` block runs, the runtime checks the number of live clones against the current maximum. If the count is at or above it, the block does nothing: no clone is created and no error is shown. Deleting a clone frees a slot for the next one.

Three things follow:

- **The limit is global,** not per sprite. All clones in the project share the same counter, including clones of other sprites.
- **"Live" means not deleted.** A clone that has run `delete this clone` no longer counts.
- **The stage is not a clone.** The original sprites are targets, not clones, and do not count toward the 300.

With the setting on, the check always passes and creation depends only on the browser's memory and speed.

## Why removing it can break a project

Some projects use the limit as a feature. A common pattern is a loop that creates clones until the runtime refuses, treating the refusal as "the screen is full". That project has no other stop condition, so with the limit removed the loop keeps creating clones until the tab slows to a crawl or runs out of memory.

Other projects check the number of clones indirectly, for example by counting a list of clone IDs and assuming it can never exceed 300. Those counts become wrong but do not usually crash.

The safe pattern is to keep an explicit maximum of your own, either with `clones=N` or with a variable that stops the loop.

## Cost

A clone is a full target with its own scripts, variables, costume state, and drawable. It is not free. Each idle clone costs memory, and each clone with a `forever` loop adds work to every frame, so the practical ceiling is whatever the device can hold.

The performance cost shows up in two places:

- **Clones** in the debugger's **Memory** tab, which shows the live clone count and turns amber above 250 and red at 300.
- **Clones** and **Frames per second** graphs in the debugger's **Performance** tab.

If the frame rate falls as the clone count rises, the limit is not your problem; the work per clone is.

## Verifying the setting

Create a script that clones in a loop and displays the clone count, then run it with the setting off and on. With the setting off the count stops at 300. With it on the count keeps going and the Memory tab shows the same number.

You can confirm the cap from the URL too: with `clones=50`, the same project should stop at 50 regardless of the checkbox.

## Interaction with other limits

Infinite Clones is separate from [Remove Miscellaneous Limits](/advanced/remove-limits), which covers sound and pen ranges, and from [Remove Fencing](/advanced/remove-fencing), which controls whether clones can leave the stage. Removing fencing is often what you want alongside a large clone count, because clones that pile up at the edge stay visible; without it they can move offscreen and stop being drawn.

## See also

- [Remove Miscellaneous Limits](/advanced/remove-limits)
- [Remove Fencing](/advanced/remove-fencing)
- [Debugger](/editor/debugger)
- [URL Parameters](/advanced/url-parameters)
