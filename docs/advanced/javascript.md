---
title: JavaScript and the Compiler
sidebar_position: 2
---

# JavaScript and the Compiler

JavaScript appears in Bilup in three places: the **compiler**, which turns blocks into JavaScript automatically; the **Patching extension**, which runs snippets you write inside a project; and **extensions**, which add blocks written in JavaScript. This page covers the first two and the globals behind them.

## The compiler

Bilup compiles each script the first time it runs, then keeps the compiled form. This is why the same project runs much faster than in Scratch. The compiler is on by default, and a brief pause when a script first fires is the compile happening once.

You rarely need to think about it. Two cases are worth knowing:

- **Debugging a difference from Scratch.** Turn the compiler off to see whether it is responsible. See [Disable Compiler](/advanced/disable-compiler).
- **Reading the output.** The generated code has no formatting, no comments, and names like `b0`. It is useful for checking what a block does, not for learning JavaScript.

To log it, run this in the console before the scripts you care about start:

```js
vm.enableDebug();
```

Each compiled script is logged as it compiles. Stop with `vm.disableDebug()`; scripts compiled earlier are not logged again until they recompile.

## Running JavaScript from a project

The [Patching extension](/extensions/patching) adds three blocks, all spelled `js (...)`:

| Block | Type | Use |
| --- | --- | --- |
| `js (1 * 3)` | Reporter | Evaluates an expression and reports it. |
| `js (1 === 1)` | Boolean | Evaluates an expression as a condition. |
| `js (console.log("hello"))` | Command | Runs statements for their side effects. |

Load it from **Add Extension → Patching**. The code is placed into the compiled script, so the compiler must be on; with it off the blocks throw `Patching blocks require the compiler`.

The code runs in the scope of the compiled script, where these names exist:

| Name | What it is |
| --- | --- |
| `target` | The sprite or stage running the script. |
| `runtime` | The runtime: stage size, targets, global state. |
| `stage` | The stage target. |
| `thread` | The current thread (advanced). |

So a reporter containing `target.x` reports the sprite's x position, and a command containing `console.log(runtime.stageWidth)` prints the stage width. The command form accepts several statements separated by semicolons; the reporter and boolean forms expect one expression and do not allow `return`.

## The console

Every page that runs a project sets `window.vm`, so `vm` works in the browser console. Open the developer tools (`F12` in most browsers, or the browser's menu), choose **Console**, and try:

```js
vm.greenFlag();
vm.stopAll();
vm.setFramerate(60);
vm.setTurboMode(true);
vm.runtime.stageWidth;
vm.runtime.targets.map(t => t.getName());
```

In the desktop app, open **View → Toggle Developer Tools**.

`vm` is live: a change takes effect immediately, and there is no undo.

## What is actually global

| Global | When it exists | What it is |
| --- | --- | --- |
| `vm` / `window.vm` | Once the VM is attached | The running `VirtualMachine`. |
| `Scratch` | After an unsandboxed extension loads | The extension API object. |
| `Scratch.vm` | With `Scratch` | The same VM. |
| `Scratch.renderer` | With `Scratch` | The `RenderWebGL` instance. |
| `Scratch.renderer.canvas` | With `Scratch` | The WebGL canvas. |
| `Scratch.gui` | With `Scratch` | `getBlockly()`, `getBlocklyEagerly()`, `wm`, `git`. |
| `Scratch.translate` | With `Scratch` | Translation helper. |
| `ScratchBlocks` | When the editor workspace loads | The Blockly instance. |

Two names people expect do **not** exist: `Scratch.canvas` (use `Scratch.renderer.canvas`) and `Scratch.addons` (addons have no global API object).

`Scratch` is assigned only while an unsandboxed extension loads, and stays afterwards. If you have not loaded one, use `vm`.

## Security

There is no sandbox around JavaScript on the editor page.

Patching code, an unsandboxed extension, and a console snippet all run in the same page as the editor. That page has your Bilup session, settings in local storage, the project, and network access with your cookies. Any of them can read or change all of it.

Bilup warns before running project JavaScript. A project with patching blocks shows **This project contains JavaScript patching blocks.** followed by: *"JavaScript patching runs with full access to Bilup. It could steal your login session, take over your account, read or change projects and settings, or run other malicious code. Only continue if you trust this project's author."*

- Treat a `js (...)` block, an extension URL, and a console snippet as the same thing: code you are choosing to run.
- Do not paste snippets from strangers. "Paste this to unlock X" is a common attack.
- `Scratch.canFetch`, `Scratch.canOpenWindow`, and the other `can*` helpers ask the security manager for consent. They are not a sandbox; code that ignores them is not stopped.

An extension is easier to audit than a pile of `js (...)` blocks because its code lives in one file. Either way, it runs with full access.

## Packaging

The [Packager](/packager/overview) bundles the compiled runtime with a project, so compiler-dependent code keeps working outside the editor. It is not a security boundary: the same JavaScript runs in the packaged page.

## See also

- [Patching extension](/extensions/patching)
- [Disable Compiler](/advanced/disable-compiler)
- [Unsandboxed extensions](/building-extensions/unsandboxed)
- [Building Extensions](/building-extensions/introduction)
