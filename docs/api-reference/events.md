---
title: Events
sidebar_position: 8
---

`VirtualMachine` extends Node's `EventEmitter`. The editor and player listen to these events to
keep the UI in sync, and you can too:

```js
vm.on('PROJECT_CHANGED', () => {
    console.log('the project was edited');
});
```

The VM re-emits most of the runtime's events under the same name, so you usually listen on `vm`.
A few fire only on `vm.runtime`; those are marked below. This list is drawn from
`scratch-vm/src/virtual-machine.js` and `scratch-vm/src/engine/runtime.js`.

## Playback and running

| Event | Fires when |
| --- | --- |
| `PROJECT_START` | The green flag is pressed. |
| `PROJECT_RUN_START` | Threads begin running this frame (was idle, now active). |
| `PROJECT_RUN_STOP` | All threads have stopped (was active, now idle). |
| `PROJECT_CHANGED` | The project was edited in a way that affects serialization. |
| `PROJECT_LOADED` | A project finished loading. Fires on `vm.runtime`. |
| `TURBO_MODE_ON` / `TURBO_MODE_OFF` | Turbo mode was toggled. |
| `RUNTIME_STARTED` / `RUNTIME_STOPPED` | The frame loop started or stopped (`runtime.start()` / `runtime.quit()`). |
| `RUNTIME_DISPOSED` | The runtime was disposed. Fires on `vm.runtime`. |
| `BEFORE_EXECUTE` / `AFTER_EXECUTE` | Around every step of the sequencer. Fire on `vm.runtime`, once per frame. |

## Loading progress

| Event | Payload |
| --- | --- |
| `LOAD_PROGRESS` | `{stage, loaded, total}` where `stage` is one of `unzipping`, `parsing`, `checking`, `building`, `installing`. Emitted by the VM only. |
| `ASSET_PROGRESS` | `(finished, total, detail)` as project assets download. |
| `PLATFORM_MISMATCH` | `(platform, resolve)` when a loaded project was saved by a different runtime. Listeners must call `resolve()`; asset processing waits for them. Fires on `vm.runtime`. |

## Targets, blocks, and the workspace

| Event | Payload |
| --- | --- |
| `targetsUpdate` | `{targetList, editingTarget}`. `targetList` is the non-clone targets as JSON, computed lazily; `editingTarget` is the selected target's ID (or `null`). |
| `workspaceUpdate` | `{xml, headerXml, blocks}` for the editing target. `xml` is a getter that builds the full XML on demand; `blocks` holds `{blocks, scripts, comments}` for the raw model. |
| `MONITORS_UPDATE` | The current monitor (stage watcher) state. |
| `BLOCK_DRAG_UPDATE` / `BLOCK_DRAG_END` | A block is being dragged over the GUI / a drag finished. |
| `VISUAL_REPORT` | `{id, value}` to show as a bubble next to a clicked reporter. |
| `SCRIPT_GLOW_ON` / `SCRIPT_GLOW_OFF` | A script started or stopped glowing. |
| `BLOCK_GLOW_ON` / `BLOCK_GLOW_OFF` | A single block started or stopped glowing. |
| `TARGETS_UPDATE` | The target list needs refreshing. Fires on `vm.runtime`; the VM turns it into `targetsUpdate`. |
| `SPRITE_INFO_CHANGED` | `(target, changedProps)` after `postSpriteInfo`, with the subset of `x`, `y`, `direction`, `size`, `visible`, `rotationStyle` that changed. Fires on `vm.runtime`. |
| `BLOCKS_NEED_UPDATE` / `TOOLBOX_EXTENSIONS_NEED_UPDATE` | Blocks or the extension categories must be rebuilt. Fire on `vm.runtime`. |
| `PROJECT_STOP_ALL`, `STOP_FOR_TARGET` | The stop button was hit / one target was stopped. Fire on `vm.runtime`. |
| `targetWasCreated` / `targetWasRemoved` | `(newTarget, sourceTarget)` / `(target)`. Fire on `vm.runtime`. |

## Extensions

| Event | Fires when |
| --- | --- |
| `EXTENSION_ADDED` | An extension's block category was registered. Payload is the category info. |
| `EXTENSION_REMOVED` | An extension was removed (`{id}`). |
| `EXTENSIONS_REORDERED` | Extension order changed (`{ids}`). |
| `EXTENSION_FIELD_ADDED` | An extension registered a custom field type (`{name, implementation}`). |
| `BLOCKSINFO_UPDATE` | An extension's blocks were refreshed (for example after a locale change). |
| `PERIPHERAL_LIST_UPDATE`, `USER_PICKED_PERIPHERAL`, `PERIPHERAL_CONNECTED`, `PERIPHERAL_DISCONNECTED`, `PERIPHERAL_REQUEST_ERROR`, `PERIPHERAL_CONNECTION_LOST_ERROR`, `PERIPHERAL_SCAN_TIMEOUT` | Peripheral scanning and connection lifecycle. |

`TOOLBOX_EXTENSIONS_NEED_UPDATE` is how a reorder or a new category reaches the palette: the VM
answers it by calling `extensionManager.refreshBlocks()`.

## Settings that changed

These fire after the matching setter runs, so the UI can update:

| Event | Payload |
| --- | --- |
| `RUNTIME_OPTIONS_CHANGED` | The current runtime options. |
| `COMPILER_OPTIONS_CHANGED` | The current compiler options. |
| `FRAMERATE_CHANGED` | The new frame rate. |
| `INTERPOLATION_CHANGED` | Whether interpolation is on. |
| `STAGE_SIZE_CHANGED` | `(width, height)`. |
| `COMPILE_ERROR` | `(target, error)` when a script fails to compile. |
| `HAS_CLOUD_DATA_UPDATE` | Whether the project uses cloud variables. |
| `MIC_LISTENING` | Whether the microphone is active. |
| `LOCALE_CHANGED` | The new locale, after `vm.setLocale`. Emitted by the VM only. |

## Blocks that ask the host something

Some blocks need the host UI to respond. These fire on `vm.runtime` and use their own names
rather than `Runtime` constants:

- `SAY`: `(target, type, text)` when a sprite says or thinks something; `type` is `'say'` or
  `'think'`. The looks block package exposes the name as `Scratch3Looks.SAY_OR_THINK`, which is
  still the string `'SAY'` for compatibility.
- `QUESTION`: an `ask and wait` block is waiting for input, with the question text (or `null`
  when the question is cleared). The host collects an answer and emits `ANSWER` on the runtime,
  which is what unblocks the script.

## See also

- [VM API](/api-reference/vm-api)
- [Runtime API](/api-reference/runtime)
- [Threads](/api-reference/threads)
- [Block registration](/api-reference/block-registration)
