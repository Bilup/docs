---
title: Patching
sidebar_position: 3
---

# Patching

**Patching** puts raw JavaScript inside blocks. When the project is compiled, the code in the block is spliced into the compiled script and runs there. The extension is bundled with the editor under the id `patching`.

Load it from **Add Extension** and choose **Patching**.

:::warning
Patching is marked incompatible with Scratch. Projects that use it cannot be uploaded to the Scratch website.
:::

## Blocks

All three blocks have the same shape and differ only in what they do with the result.

### js `[code]` — reporter

```scratch
(js [1 * 3])
```

Evaluates the code as an expression and reports the value. The default is `1 * 3`, which reports `3`.

### js `[code]` — boolean

```scratch
<js [1 === 1]>
```

Evaluates the code as an expression and uses the result as a true/false value. The default is `1 === 1`.

### js `[code]` — command

```scratch
js [console.log("hello")]
```

Runs the code as a statement, for side effects. The default logs `hello` to the browser console.

Use one expression in the reporter and boolean forms. The command form accepts statements, so several statements separated by semicolons work there.

## It needs the compiler

The blocks only work in compiled output. Each one is shipped with a function that always throws `Patching blocks require the compiler`, and the compiler replaces the block with your code. With the compiler disabled there is nothing to replace it, so the block fails at runtime.

The compiler is on by default. If a project's patching blocks suddenly throw that message, check that compilation has not been turned off in settings; see [Disable Compiler](/advanced/disable-compiler) and [JavaScript and the Compiler](/advanced/javascript).

## Security

:::warning
Patching runs whatever JavaScript you put in the block with the same access as the rest of the page.
:::

- The code can read and change anything the project can, including the VM, project data, and network requests.
- A syntax error or a thrown exception breaks the compiled thread it was inserted into, not just that block.
- A project you open that contains patching blocks triggers a separate warning: *"This project contains JavaScript patching blocks."* The dialog explains that the code runs with full access to Bilup and could steal your login session or take over your account. Only continue for a project you wrote or have inspected.

Treat a patching block like code pasted into the browser console. If you would not paste a string there, do not put it in a block.

## Safe use

Patching is meant for quick experiments and small one-liners: logging a value, reading a global, or calling a browser API while you debug. It is not a good place to build project logic, because the code is invisible to the block editor, cannot be translated, and is not checked by anything.

If you need structured JavaScript that participates in compiled projects, with block definitions and proper inputs, use a [compiled extension](/building-extensions/compiled/overview) instead. The [legacy patching approach](/building-extensions/compiled/patching) page describes how compiler-backed JavaScript is normally written.

## See also

- [JavaScript and the Compiler](/advanced/javascript)
- [Disable Compiler](/advanced/disable-compiler)
- [Bilup Blocks](/extensions/bilup-blocks)
- [Custom Extensions](/extensions/custom-extension)
