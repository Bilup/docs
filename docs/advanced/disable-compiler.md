---
title: Disable Compiler
sidebar_position: 15
---

# Disable Compiler

Bilup compiles scripts to JavaScript before running them. The compiler is the main reason a project runs faster in Bilup than in Scratch. **Disable Compiler** turns that off and falls back to interpreting blocks one at a time.

## Where the setting is

Open **Settings → General → Remove Limits** and find **Disable Compiler**. The checkbox is inverted relative to the feature: ticking it disables the compiler. The default is unticked, so the compiler is on. The help text reads: *"Disables the Bilup compiler. You may want to enable this while editing projects so that scripts update immediately. Otherwise, you should never enable this."*

The setting applies to the current page and is not saved into the project. **Store settings in project** deliberately excludes it, along with the Warp Timer, so a project cannot ship with the compiler disabled.

The URL equivalent is:

```
https://com.bilup.org/123456789?nocompile
```

## What changes

With the compiler off:

- The project runs through the interpreter. Loops, custom blocks, and operator-heavy scripts become noticeably slower.
- Edits take effect immediately. With the compiler on, a running script can keep its compiled form after you edit it; with it off, a change is picked up by the next step.
- Patching blocks stop working. The `js (...)` blocks from the [Patching extension](/extensions/patching) are placeholders that throw `Patching blocks require the compiler`; the compiler is what replaces them with your code.

That first point is not a small difference. A project that animates smoothly with the compiler on can become visibly choppy without it, and a warp-mode loop that finishes quickly may take much longer.

## When it is useful

There are two honest reasons to disable it.

**Narrowing down a compiler bug.** If a script behaves one way in Scratch and another way in Bilup, disabling the compiler tells you whether the compiler is responsible. If the behaviour matches Scratch with the compiler off, the bug is in the compiler; if it still differs, look at the runtime or the project.

**Editing a script that is already running.** Some people prefer the immediate feedback while building. Turn the compiler off while editing, then turn it back on before measuring performance or sharing the project. Remember that this setting lives in the browser, so it does not follow the project to another device.

## Disabling one script instead of all of them

A block comment can opt a single script out of compilation. Add a comment to the script's top block and make its first line start with `tw`, followed by the flag `nocompile`:

```text
tw nocompile
```

Bilup reads the first `tw`-prefixed line of the comment, so `tw nocompile` on its own line is enough. The script is then interpreted while the rest of the project stays compiled. This is useful for isolating one suspicious script without paying the cost everywhere.

The same comment syntax has a `stuck` flag that turns on the [Warp Timer](/advanced/warp-timer) for that script.

## Caveats

- **Do not ship with it off.** There is no performance benefit and the project will feel slow on weaker machines.
- **It does not make a project more compatible.** The runtime still differs from Scratch in other ways; the compiler is only one layer.
- **It is not a debugging tool by itself.** Use the [debugger](/editor/debugger) to step threads and inspect variables; disabling the compiler only changes how scripts execute.

## Verifying the difference

Open **Tools → Debugger → Performance**, note the **Frames per second** graph with the compiler on, then toggle **Disable Compiler** and run the same project again. The drop is usually obvious without measuring. To check the Patching behaviour, load a project with a `js (...)` block and toggle the setting; the block throws as soon as the compiler is off.

## See also

- [JavaScript and the Compiler](/advanced/javascript)
- [Patching extension](/extensions/patching)
- [Warp Timer](/advanced/warp-timer)
- [Editor settings](/editor/settings)
