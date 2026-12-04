---
title: The extension file
sidebar_position: 3
---

# The extension file

Open `extensions/your-name/timekit.js` and write this:

```js
// Name: Time Kit
// ID: timekit
// Description: Reports the current date and time in the formats a project needs.
// By: Your Name <https://scratch.mit.edu/users/yourname>
// License: MPL-2.0

(function (Scratch) {
  'use strict';

  if (!Scratch.extensions.unsandboxed) {
    throw new Error('Time Kit must run unsandboxed');
  }

  class TimeKit {
    getInfo() {
      return {
        id: 'timekit',
        name: 'Time Kit',
        color1: '#2E7D8F',
        blocks: [
          {
            opcode: 'currentTime',
            blockType: Scratch.BlockType.REPORTER,
            text: 'current time'
          }
        ]
      };
    }

    currentTime() {
      return new Date().toLocaleTimeString();
    }
  }

  Scratch.extensions.register(new TimeKit());
})(Scratch);
```

Save the file, reload the editor, and a **Time Kit** category appears at the bottom of the block palette. Drag the block into a script, for example into a `say` block, and click the green flag.

## The header

The first lines are read by the build scripts, so they follow a fixed format:

```js
// Name: Time Kit
// ID: timekit
// Description: Reports the current date and time in the formats a project needs.
// By: Your Name <https://scratch.mit.edu/users/yourname>
// License: MPL-2.0
```

| Field | Required | Rule |
| --- | --- | --- |
| `Name` | Yes | Shown in the gallery and the library; keep it close to the `name` from `getInfo()` |
| `ID` | Yes | Lowercase, and exactly the `id` returned by `getInfo()` |
| `Description` | Yes | Shown in the gallery; end with `.`, `!` or `?` |
| `By` | No | Credits you; may be repeated |
| `Original` | No | Credits the author of the work yours is based on; may be repeated |
| `License` | Yes | A valid SPDX identifier, case sensitive |

Three details are easy to get wrong:

- Only line comments work. A `/* */` block is ignored.
- The header must come before any code, and parsing stops at the first line that does not start with `//`. A blank line or the IIFE above it ends the header, so do not put anything in between.
- `By` and `Original` take `Name` or `Name <link>`, and the link must point at a Scratch profile. Validation rejects any other host.

`MPL-2.0` is the licence recommended for new extensions. The full list of accepted and rejected licences is in [Submitting Extensions](/extensions/push-rules#licence).

## The wrapper

```js
(function (Scratch) {
  'use strict';
  // ...
})(Scratch);
```

Gallery extensions run in the same page as the editor, alongside every other extension. The immediately-invoked function expression keeps your variables private, so two extensions that both declare `vm` or `helper` do not collide. Lint requires it: every declaration has to be inside the wrapper.

`Scratch` is the object Bilup hands to extensions. It carries the classes, the enums and, on unsandboxed extensions, the VM.

## The unsandboxed guard

```js
if (!Scratch.extensions.unsandboxed) {
  throw new Error('Time Kit must run unsandboxed');
}
```

The gallery serves extensions from a trusted address, so they run unsandboxed there. If someone loads the same file from an untrusted address, it runs in an [iframe sandbox](/building-extensions/sandbox) instead. Failing immediately is better than half-working: the message in the console says exactly what is wrong.

## getInfo()

```js
getInfo() {
  return {
    id: 'timekit',
    name: 'Time Kit',
    color1: '#2E7D8F',
    blocks: [
      {
        opcode: 'currentTime',
        blockType: Scratch.BlockType.REPORTER,
        text: 'current time'
      }
    ]
  };
}
```

Bilup calls `getInfo()` once, after registration, to learn what the extension contains.

| Field | Type | Description |
| :-: | :-: | :-- |
| `id` | string | Unique among loaded extensions. Letters and digits only, and it becomes part of every block's internal opcode, so **never change it** once projects use the extension |
| `name` | string | The name in the palette. Defaults to `id` |
| `color1`, `color2`, `color3` | string | The category's colours, as hex values. Optional, but a custom colour makes the category easy to recognise |
| `blocks` | array | The blocks of the extension |

Each block sets `opcode`, `blockType`, `text`, and later `arguments`. The `opcode` is the name of the method that runs, so `opcode: 'currentTime'` calls `this.currentTime()`. The values of `Scratch.BlockType` and the other block options are listed in the [Scratch object API](/building-extensions/apis/scratch-api).

If `timekit` is already taken by another loaded extension, pick a longer ID such as `yournametimekit` and use it in both places: the header and `getInfo()` must always agree.

## The block function

```js
currentTime() {
  return new Date().toLocaleTimeString();
}
```

Reporter blocks return a string or a number, boolean blocks return `true` or `false`, and command blocks return nothing. Never return `null`, `undefined`, an array or an object: those are not valid block values and cause strange behaviour in scripts.

## Registering

```js
Scratch.extensions.register(new TimeKit());
```

Without this call nothing appears in the palette. Call it once per extension object, from inside the wrapper. If the extension throws before this line, the error is reported in the console and the category never loads.

## Common problems

| What you see | Usual cause |
| --- | --- |
| No category, console shows a syntax error | A typo in the file; the console names the line |
| No category, no error | `register()` was never called, or it is outside the wrapper |
| The block disappears from a project | The `id` changed, or two extensions use the same one |
| The source looks outdated | The URL does not point at the file you edited, or the server is not running |
| A 404 in the console | The path in the URL and the path on disk differ |

## Next steps

The block works, but it has no inputs. Next, [add arguments and menus](/extensions/writing-extensions/inputs-and-menus).
