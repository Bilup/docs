---
title: Block registration
sidebar_position: 5
---

Blocks reach the palette in two ways: the built-in categories are registered as internal block
packages when the runtime starts, and extensions register their blocks through the same pipeline
that turns a `getInfo()` descriptor into real scratch-blocks. This page describes how that
happens in `scratch-vm/src/engine/runtime.js`.

## Built-in block packages

The core categories (motion, looks, sound, events, control, sensing, operators, variables, and
custom blocks) are plain classes in `scratch-vm/src/blocks/scratch3_*.js`. On construction, the
runtime calls `_registerBlockPackages()`, which instantiates each package and collects four
things from it:

- `getPrimitives()`: a map of opcode to implementation function. These are stored in
  `runtime._primitives`, keyed by opcode (for example `motion_movesteps`), and are what the
  interpreter calls.
- `getHats()`: metadata for hat blocks, stored in `runtime._hats`. A hat entry has
  `edgeActivated` and `restartExistingThreads`; edge-activated opcodes are also cached in
  `runtime._edgeActivatedHats`.
- `getMonitored()`: which reporters can be shown as stage monitors, merged into
  `runtime.monitorBlockInfo`.
- The package object itself, passed to `compilerRegisterExtension(name, object)`, which attaches
  it to the runtime as `ext_<name>` so compiled code can reach it.

An opcode is the category name and block name joined by an underscore, like
`looks_sayforsecs`. The palette's block shape, label, and inputs come from the
scratch-blocks definitions in the `scratch-blocks` package; the VM side only provides the opcode
and its behavior.

## Extension blocks

Extensions do not edit those files. They describe their blocks in `getInfo()` and register with
`Scratch.extensions.register` (see the [Extension API](/api-reference/extension-api)). The
extension manager then:

1. Validates the descriptor in `_prepareExtensionInfo`: the `id` must be alphanumeric, `name`
   defaults to the `id`, and every block gets defaults (`blockType: command`, `terminal: false`,
   `blockAllThreads: false`, `arguments: {}`, `text` defaulting to the opcode). A short-form
   menu (`items` as a bare array) is normalized, and a menu whose `items` is a string is bound to
   a method on the extension object so it can be computed when the menu opens. A bare `'---'`
   entry is kept as a separator.
2. Calls the runtime's `_registerExtensionPrimitives(extensionInfo)`, which builds a category
   descriptor from the extension's `id`, `name`, status button, icon URIs, and colors
   (`color1`/`color2`/`color3`, falling back to the default extension colors), then pushes it
   onto `runtime._blockInfo`.
3. Fills the category with `_fillExtensionCategory`: menus and custom field types first, then a
   documentation button when the extension declares `docsURI`, then every block through
   `_convertForScratchBlocks` (which dispatches to the label, button, XML and separator
   converters, and otherwise builds the scratch-blocks JSON and XML with
   `_convertBlockForScratchBlocks`).
4. Registers the result: each converted block's `func` goes into `runtime._primitives` under
   `<extensionId>_<opcode>`, hats go into `runtime._hats` with `edgeActivated` from
   `isEdgeActivated` and `restartExistingThreads` from `shouldRestartExistingThreads`, and
   `conditional`/`loop` blocks go into `runtime._flowing`.
5. Emits `EXTENSION_FIELD_ADDED` for each custom field type and `EXTENSION_ADDED` with the
   finished category, so the GUI can add it to the palette.

Reloading an extension's blocks calls `_refreshExtensionPrimitives`, which rebuilds the category
and emits `BLOCKSINFO_UPDATE`. Reordering calls `_setExtensionOrder` and emits
`EXTENSIONS_REORDERED`. Removing one calls `_unregisterExtensionPrimitives`, which drops the
category and deletes every `_primitives`, `_hats` and `_flowing` entry with the extension's
prefix, then emits `EXTENSION_REMOVED`. See [Events](/api-reference/events).

## A block descriptor

Each entry in the `blocks` array of `getInfo()` looks like this:

```js
{
    opcode: 'doThing',
    blockType: Scratch.BlockType.COMMAND,
    text: 'do thing with [INPUT]',
    arguments: {
        INPUT: {
            type: Scratch.ArgumentType.STRING,
            defaultValue: 'hello'
        }
    }
}
```

The runtime namespaces the opcode with the extension ID, so `doThing` on extension `myext`
becomes the opcode `myext_doThing`, and the extension instance's `doThing` method is called when
the block runs. Placeholders in `text` (like `[INPUT]`) are matched to keys in `arguments`.

Optional block fields the runtime understands:

| Field | Effect |
| --- | --- |
| `func` | Method name, when it differs from `opcode`. |
| `isDynamic` | Read `args.mutation.blockInfo` for the real descriptor on every run. |
| `blockIconURI` | Per-block icon, falling back to the category's. |
| `color1`/`color2`/`color3` | Per-block colors. |
| `isEdgeActivated`, `shouldRestartExistingThreads` | Hat behavior. |
| `hideFromPalette`, `filter` | Keep the block out of the palette, or limit it to `TargetType.SPRITE` / `TargetType.STAGE` (`getBlocksXML` applies both). |
| `terminal`, `blockAllThreads` | Passed through with the block info. |

Button, label and XML blocks are described the same way in `blocks`, with
`BlockType.BUTTON`, `BlockType.LABEL` and `BlockType.XML`; `'---'` draws a separator.

## Compiled blocks

The interpreter path uses the block methods directly. For extensions that want their blocks to
run through Bilup's JavaScript compiler, `vm.exports.compiler.register(extensionId, blocks)`
registers a descriptor per opcode with a `type` and a `compile` function. The accepted types are
`vm.exports.compiler.types`: `any`, `number`, `numberOrNaN`, `string`, `boolean`, `command`.
Registering invalidates the compiler caches. See
[Compiled extensions](/building-extensions/compiled/overview).

## See also

- [Extension API](/api-reference/extension-api)
- [Threads](/api-reference/threads) for how registered blocks execute
- [Events](/api-reference/events)
- [Building custom C blocks](/building-extensions/custom-c-blocks)
