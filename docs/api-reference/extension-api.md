---
title: Extension API
sidebar_position: 4
---

An extension adds a category of blocks to the palette. This page is the reference for the
author-facing runtime API: the global `Scratch` object, the `BlockType` and `ArgumentType`
enums, and the registration entry point. For a step-by-step guide, start with
[Building Extensions](/building-extensions/introduction).

An extension is a class with a `getInfo()` method that describes its blocks, plus one method per
block. It registers itself with `Scratch.extensions.register`.

```js
class MyExtension {
    getInfo () {
        return {
            id: 'myextension',
            name: 'My Extension',
            color1: '#ff4c4c',
            blocks: [
                {
                    opcode: 'addTwo',
                    blockType: Scratch.BlockType.REPORTER,
                    text: 'add [A] and [B]',
                    arguments: {
                        A: {type: Scratch.ArgumentType.NUMBER, defaultValue: 1},
                        B: {type: Scratch.ArgumentType.NUMBER, defaultValue: 2}
                    }
                }
            ]
        };
    }
    addTwo (args) {
        return Scratch.Cast.toNumber(args.A) + Scratch.Cast.toNumber(args.B);
    }
}
Scratch.extensions.register(new MyExtension());
```

## The `Scratch` object

An extension always sees `Scratch` as a global: in the sandboxed worker, or in the page for an
unsandboxed extension. Its always-present members come from
`scratch-vm/src/extension-support/tw-extension-api-common.js`:

- `Scratch.ArgumentType`, `Scratch.BlockType`, `Scratch.BlockShape`, `Scratch.TargetType`: the
  enums below.
- `Scratch.Cast`: the [type coercion helpers](/api-reference/utilities) blocks use to normalize
  their inputs. Use these instead of raw `Number(...)`/`String(...)`.
- `Scratch.external`: loaders for extension resources. `importModule(url)` dynamically imports
  an ES module, `fetch(url)` returns a checked `Response`, `dataURL(url)`, `blob(url)`, and
  `evalAndReturn(url, expression)` fetch a script and return the value of one expression from
  it. The URL must be absolute and start with `http:`, `https:`, `data:` or `blob:`.

Unsandboxed extensions get more, added per extension when the script runs
(`tw-unsandboxed-extension-runner.js`):

- `Scratch.extensions.register(extensionObject)`: register your extension. `Scratch.extensions.unsandboxed`
  is `true` in this environment.
- `Scratch.vm`: the live [`VirtualMachine`](/api-reference/vm-api).
- `Scratch.renderer`: the attached renderer.
- `Scratch.translate`: `format-message` helper for localized strings; it re-reads the VM locale
  when the editor changes language.
- Permission checks (each returns a `Promise<boolean>`): `Scratch.canFetch(url)`,
  `Scratch.canOpenWindow(url)`, `Scratch.canRedirect(url)`, `Scratch.canDownload(url, name)`,
  `Scratch.canEmbed(url)`, `Scratch.canRecordAudio()`, `Scratch.canRecordVideo()`,
  `Scratch.canReadClipboard()`, `Scratch.canNotify()`, `Scratch.canGeolocate()`. `data:` and
  `blob:` URLs are always allowed to fetch; `javascript:` URLs are always refused.
- Guarded actions (each checks the matching permission first, then acts):
  `Scratch.fetch(url, options)`, `Scratch.download(url, file)`, `Scratch.openWindow(url, features)`,
  `Scratch.redirect(url)`.

Always route network and window access through these helpers. They ask the VM's security manager,
which is how the user stays in control of what an extension may reach. See
[Sandboxed vs unsandboxed](/building-extensions/unsandboxed).

A script may register more than one extension. The loader collects every object passed to
`register`, waits briefly after the last one so asynchronous registrations are not lost, and
gives up after 30 seconds. Legacy ScratchX scripts can call
`ScratchExtensions.register(name, descriptor, extensionObject)`; that is a thin alias for
`Scratch.extensions.register(extensionObject)`.

### What the sandbox takes away

Inside a sandboxed worker (`extension-worker.js`) the same names exist with fixed answers:
`Scratch.canFetch` resolves `true` and `Scratch.fetch` calls `fetch` directly, every other
permission check resolves `false`, `Scratch.download`, `Scratch.openWindow` and
`Scratch.redirect` reject, and there is no `Scratch.vm` or `Scratch.renderer`. Choose an
unsandboxed load if your extension needs those. See
[Sandboxed vs unsandboxed](/building-extensions/unsandboxed).

## `getInfo()` fields

| Field | Meaning |
| --- | --- |
| `id` | Required, alphanumeric. It prefixes every block opcode. |
| `name` | Category name; defaults to `id`. |
| `blocks` | The block descriptors. |
| `menus` | Named dropdowns used by arguments. A menu is either an items array, `{items, acceptReporters}`, or `{items: 'methodName'}` to compute items when the menu opens. |
| `color1`/`color2`/`color3` | Category colors; omitted colors use the default extension palette. |
| `blockIconURI`/`menuIconURI` | Icons for blocks and the category. |
| `showStatusButton` | Adds the connect/disconnect status button (hardware extensions). |
| `docsURI` | Adds an "Open Documentation" button to the category. |
| `customFieldTypes` | Custom field types, with `output`, `outputShape` and `implementation`. |

## BlockType

From `extension-support/block-type.js`:

| Value | Meaning |
| --- | --- |
| `BlockType.COMMAND` (`'command'`) | Stack block that runs an action. |
| `BlockType.REPORTER` (`'reporter'`) | Returns a number or string. |
| `BlockType.BOOLEAN` (`'Boolean'`) | Hexagonal reporter returning true/false. |
| `BlockType.HAT` (`'hat'`) | Starts a stack when its condition becomes true. |
| `BlockType.EVENT` (`'event'`) | Hat with no implementation; runs when the matching event is fired. |
| `BlockType.CONDITIONAL` (`'conditional'`) | C-block; may run a branch, then continues. |
| `BlockType.LOOP` (`'loop'`) | C-block; re-evaluates after each branch run. |
| `BlockType.BUTTON` (`'button'`) | A palette button, not a runnable block. |
| `BlockType.LABEL` (`'label'`) | A text label in the palette, not a block. |
| `BlockType.XML` (`'xml'`) | Arbitrary scratch-blocks XML. |

## ArgumentType

From `extension-support/argument-type.js`. The type controls which input editor the argument
shows:

| Value | Input shown |
| --- | --- |
| `ArgumentType.NUMBER` (`'number'`) | Number field. |
| `ArgumentType.STRING` (`'string'`) | Text field. |
| `ArgumentType.BOOLEAN` (`'Boolean'`) | Hexagonal boolean slot (no default value). |
| `ArgumentType.ANGLE` (`'angle'`) | Number field with an angle picker. |
| `ArgumentType.COLOR` (`'color'`) | Color picker. |
| `ArgumentType.MATRIX` (`'matrix'`) | 5x5 matrix field. |
| `ArgumentType.NOTE` (`'note'`) | Piano note picker. |
| `ArgumentType.IMAGE` (`'image'`) | Inline image in the block label (not a real input). |
| `ArgumentType.COSTUME` (`'costume'`) | Dropdown of the current target's costumes. |
| `ArgumentType.SOUND` (`'sound'`) | Dropdown of the current target's sounds. |

In `getInfo`, each argument entry takes `type`, an optional `defaultValue`, and an optional `menu`
(the name of a menu defined in the extension's `menus`).

## TargetType and BlockShape

From `extension-support/target-type.js`: `TargetType.SPRITE` (`'sprite'`) and `TargetType.STAGE`
(`'stage'`). Used by filter fields such as a block's `filter` array.

From `extension-support/tw-block-shape.js`: `BlockShape.HEXAGONAL`, `BlockShape.ROUND` and
`BlockShape.SQUARE`, the numeric output shapes scratch-blocks uses. Custom field types accept one
of them as `outputShape`.

## Block methods

Each block's `opcode` maps to a method on the extension instance, unless the descriptor names a
different method with `func`. It receives `(args, util)`:

- `args`: an object keyed by argument name, holding the current input values (coerce with
  `Scratch.Cast`).
- `util`: block utilities. `util.target` is the running target, `util.thread` the thread,
  `util.runtime` the runtime. Control-flow helpers are `util.yield()`, `util.yieldTick()`,
  `util.startBranch(n, isLoop)` for C-blocks, `util.startProcedure(code)`,
  `util.startHats(opcode, fields, target)`, `util.stopThisScript()`,
  `util.stopOtherTargetThreads()`, and `util.stopAll()`. Loop state lives in
  `util.stackFrame`, and `util.ioQuery(device, func, args)` reads an I/O device. See
  [Threads](/api-reference/threads) and [Custom C blocks](/building-extensions/custom-c-blocks).

A reporter returns its value. A command returns nothing. Returning a `Promise` makes the block
asynchronous; the thread waits in `STATUS_PROMISE_WAIT` until it settles. See
[Asynchronicity](/building-extensions/async).

Set `isDynamic: true` when the block's real descriptor depends on its mutation; the method then
receives that descriptor as a third argument. See
[Advanced block customization](/building-extensions/advanced-block-customization).

## See also

- [Building Extensions: hello world](/building-extensions/hello-world)
- [Block registration](/api-reference/block-registration) for how `getInfo` becomes real blocks
- [Utilities](/api-reference/utilities) for `Cast` and friends
- [Scratch API for extensions](/building-extensions/apis/scratch-api)
