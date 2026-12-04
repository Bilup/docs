---
title: Runtime API
sidebar_position: 5.5
---

`Runtime` (`scratch-vm/src/engine/runtime.js`) is the engine that actually runs a project. The
[`VirtualMachine`](/api-reference/vm-api) owns one and exposes it as `vm.runtime`; extensions get
it as `Scratch.vm.runtime`. It holds every target, steps the [threads](/api-reference/threads),
routes input through IO devices, and emits the [events](/api-reference/events) the editor listens
to.

`Runtime` extends Node's `EventEmitter` (the `events` module), so `runtime.on(name, handler)`
and `runtime.emit(...)` work directly. The VM re-emits most runtime events under the same name,
so UI code usually listens on `vm`; extensions and internal code that want the raw stream listen
on `runtime`.

This page covers the runtime surface an extension or the `window.vm` console can safely reach.
Anything prefixed with `_` is internal and not covered here.

## Targets

A "target" is a sprite or the stage (a `RenderedTarget`). The runtime keeps them in execution
order.

- `runtime.targets`: the array of all targets, including clones, in layer/execution order.
  Assigning to it invalidates the lookup caches.
- `runtime.executableTargets`: the same targets in the order scripts execute.
- `runtime.getTargetForStage()`: the stage target, or `undefined` if there is none.
- `runtime.getSpriteTargetByName(name)`: the first original (non-clone) sprite with that name.
- `runtime.getTargetById(id)`: a target by its ID, through a cache.
- `runtime.getTargetByDrawableId(drawableID)`: the target owning a given renderer drawable.
- `runtime.getEditingTarget()`: the target currently selected in the editor, or `undefined`.
- `runtime.setEditingTarget(target)`: what the VM calls from `setEditingTarget`, so
  target-scoped extension work starts before the workspace rebuilds.
- `runtime.addTarget(target)` / `runtime.disposeTarget(target)` / `runtime.stopForTarget(target)`:
  low-level target management.

```js
// In the editor console:
window.vm.runtime.getTargetForStage();
window.vm.runtime.getSpriteTargetByName('Sprite1');
```

## Clones

- `runtime.clonesAvailable()`: whether another clone may be created (`false` once the count hits
  `runtimeOptions.maxClones`, 300 by default).
- `runtime.changeCloneCounter(delta)`: adjust the live clone count. The clone and delete-this-clone
  blocks call this; you rarely need it directly.

Clones are ordinary targets in `runtime.targets`; `stopAll()` disposes every non-original one.

## IO devices

`runtime.ioDevices` groups the virtual input devices. Blocks read them; the host feeds them
through [`vm.postIOData(device, data)`](/api-reference/vm-api).

| Device | Source | Notable reads |
| --- | --- | --- |
| `keyboard` | `io/keyboard.js` | `getKeyIsDown(key)`, `getLastKeyPressed()`, `hasUsedKey(key)` |
| `mouse` | `io/mouse.js` | `getScratchX()`, `getScratchY()`, `getIsDown()`, `getButtonIsDown(button)` |
| `mouseWheel` | `io/mouseWheel.js` | turns wheel movement into up/down arrow key hats |
| `clock` | `io/clock.js` | `projectTimer()`, `resetProjectTimer()`, `pause()`, `resume()` |
| `cloud` | `io/cloud.js` | cloud-variable requests |
| `userData` | `io/userData.js` | `getUsername()` |
| `video` | `io/video.js` | camera frames for the video-sensing extension |

## The project timer

The Scratch `timer` block reads `runtime.ioDevices.clock`:

- `runtime.ioDevices.clock.projectTimer()`: seconds since the timer was last reset.
- `runtime.ioDevices.clock.resetProjectTimer()`: reset it to zero. `greenFlag()` does this
  automatically.

## Green flag and stopping

- `runtime.greenFlag()`: stop everything, reset the project timer, tell every target that the
  flag was pressed, and fire `event_whenflagclicked` hats. Emits `PROJECT_START` after stopping.
  This is what `vm.greenFlag()` calls.
- `runtime.stopAll()`: emit `PROJECT_STOP_ALL`, dispose all clones, stop the active thread, empty
  the thread list and thread map, and release threads to the pool. This is what the stop button
  and `vm.stopAll()` do.

## Starting threads (hats)

- `runtime.startHats(requestedHatOpcode, optMatchFields, optTarget)`: start a thread for every
  script whose top block is a hat with `requestedHatOpcode`. `optMatchFields` filters by field
  value (values are uppercased in place before comparison, so broadcasts and key presses only
  fire the right scripts); `optTarget` limits it to one target. Returns the array of new threads,
  or `undefined` when the opcode is not a known hat. It honors the hat's `restartExistingThreads`
  metadata: `true` restarts a matching running thread, `false` skips starting if one is already
  running. Newly started threads get one step before normal sequencing so edge-activated hats see
  their edge in the same frame. This is how extensions with `HAT`/`EVENT` blocks make their hats
  fire. See [Block registration](/api-reference/block-registration).
- `runtime.allScriptsDo(fn, optTarget)` / `runtime.allScriptsByOpcodeDo(opcode, fn, optTarget)`:
  iterate over every top-level script (optionally filtered by top-block opcode). `startHats` is
  built on the second one.
- `runtime.toggleScript(topBlockId, opts)`: start, or stop if already running, a script from its
  top block, as clicking it in the editor does. `opts.target` picks the target and
  `opts.stackClick` marks a click rather than a hat.
- `runtime.addMonitorScript(topBlockId, optTarget)`: queue a script that updates a monitor.

There is no `startHatsWithParams` method in this engine; pass field matchers through
`startHats`'s `optMatchFields` instead.

## Events

`Runtime` emits a large set of events; the ones extensions and hosts use most:

| Event | Fires when |
| --- | --- |
| `PROJECT_START` | The green flag was pressed. |
| `PROJECT_STOP_ALL` | The stop button was hit (or `stopAll()` ran). |
| `PROJECT_RUN_START` | Threads went from idle to active this tick. |
| `PROJECT_RUN_STOP` | The last non-monitor thread finished this tick. |
| `PROJECT_LOADED` | A project finished loading. |
| `PROJECT_CHANGED` | The project was edited in a serialization-affecting way. |
| `TURBO_MODE_ON` / `TURBO_MODE_OFF` | Turbo mode toggled. |
| `BEFORE_EXECUTE` / `AFTER_EXECUTE` | Around each step of the sequencer. |

`PROJECT_RUN_START` / `PROJECT_RUN_STOP` are edge-triggered off the non-monitor thread count, so
they fire once per idle/active transition, not once per thread. See the full list in
[Events](/api-reference/events).

## Monitors

Monitors are the value watchers shown on the stage. The runtime holds their state and the editor
renders it from the `MONITORS_UPDATE` event.

- `runtime.requestAddMonitor(monitorRecord)`: add a monitor (updates in place if the ID exists).
- `runtime.requestUpdateMonitor(delta)`: patch an existing monitor by ID; returns whether it
  existed.
- `runtime.requestRemoveMonitor(id)`: remove one.
- `runtime.requestShowMonitor(id)` / `runtime.requestHideMonitor(id)`: set visibility; each
  returns whether the monitor existed.
- `runtime.getMonitorState()`: the current monitor state map.

## Visual report

- `runtime.visualReport(target, blockId, value)`: show a value bubble next to a clicked reporter
  block. Only reports when `target` is the editing target; emits `VISUAL_REPORT` with
  `{id, value}` where the value is stringified. Called for you when a reporter is clicked in the
  workspace. A two-argument form `(blockId, value)` is still accepted for the legacy compiler
  API.

## Redraw

- `runtime.requestRedraw()`: mark that the screen must repaint before the sequencer runs more
  work this frame. A block that changes something visible calls this; the sequencer stops stepping
  for the frame once a redraw is requested (unless turbo mode is on). See
  [Threads: the sequencer](/api-reference/threads#the-sequencer).

## Turbo and compiler flags

These are read by the engine and set through the VM's setters (which also emit change events):

- `runtime.turboMode`: `true` when loops run without yielding to redraw. Set via
  [`vm.setTurboMode`](/api-reference/vm-api).
- `runtime.runtimeOptions`: `{maxClones, miscLimits, fencing, caseSensitiveLists,
  unsafeOptimisations}`. Set via `vm.setRuntimeOptions`; `fencing` is also pushed to the renderer
  as `offscreenTouching`.
- `runtime.compilerOptions`: `{enabled, warpTimer}`. Set via `vm.setCompilerOptions`. `enabled` is
  the on/off switch for the [JavaScript compiler](/api-reference/threads#compiled-threads);
  `warpTimer` makes warp loops honor the warp timeout outside the editor.
- `runtime.extendableOperators`: whether the operator block inputs accept reporters. Set via
  `vm.setExtendableOperators`.
- `runtime.setFramerate(fps)`: target frame rate. `0` means "follow the screen refresh rate";
  negative values are clamped to 1.
- `runtime.setCompatibilityMode(on)`: kept for compatibility; it just calls `setFramerate(30)`
  when on and `setFramerate(60)` when off.
- `runtime.setInEditor(on)`: a no-op in this engine, kept because the GUI and packager call it.
- `runtime.convertToPackagedRuntime()`: switch to packaged mode. It must run before
  `attachStorage`, and throws afterwards.

## Frame loop, profiling and addon blocks

- `runtime.start()` / `runtime.quit()`: start and stop the frame loop, emitting `RUNTIME_STARTED`
  and `RUNTIME_STOPPED`. `runtime.stop()` is a deprecated alias for `quit()`.
- `runtime.enableProfiling(onFrame)` / `runtime.disableProfiling()`: collect step timings for the
  Performance Profiler.
- `runtime.handleExtensionButtonPress(buttonData)`: dispatch a button click from an extension
  category, looked up in `runtime.extensionButtons`.
- `runtime.addonBlocks`: blocks registered by addons, as `procedureCode` to descriptor.
  `runtime.addAddonBlock(options)` and `runtime.getAddonBlock(procedureCode)` are the accessors;
  addons use them through the [Addon API](/api-reference/addon-api).

## See also

- [Threads](/api-reference/threads) for the thread and sequencer model these methods drive
- [VM API](/api-reference/vm-api) for the public setters that back the flags above
- [Events](/api-reference/events) for the complete event list
- [Internals: architecture](/internals/architecture)
- [Building Extensions](/building-extensions/introduction)
