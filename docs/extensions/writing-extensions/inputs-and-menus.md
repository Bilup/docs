---
title: Arguments and menus
sidebar_position: 4
---

# Arguments and menus

Time Kit currently has one block and no inputs. Replace the file with this version, which has three blocks, two of them with dropdowns:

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

  const pad = (value) => String(value).padStart(2, '0');

  class TimeKit {
    getInfo() {
      return {
        id: 'timekit',
        name: 'Time Kit',
        color1: '#2E7D8F',
        color2: '#256573',
        color3: '#1D4C57',
        blocks: [
          {
            opcode: 'currentUnit',
            blockType: Scratch.BlockType.REPORTER,
            text: 'current [UNIT]',
            arguments: {
              UNIT: {
                type: Scratch.ArgumentType.STRING,
                menu: 'UNIT_MENU',
                defaultValue: 'hour'
              }
            }
          },
          {
            opcode: 'currentTime',
            blockType: Scratch.BlockType.REPORTER,
            text: 'current time as [FORMAT]',
            arguments: {
              FORMAT: {
                type: Scratch.ArgumentType.STRING,
                menu: 'FORMAT_MENU',
                defaultValue: '24'
              }
            }
          },
          {
            opcode: 'isPeriod',
            blockType: Scratch.BlockType.BOOLEAN,
            text: 'is it [PERIOD]?',
            arguments: {
              PERIOD: {
                type: Scratch.ArgumentType.STRING,
                menu: 'PERIOD_MENU',
                defaultValue: 'morning'
              }
            }
          }
        ],
        menus: {
          UNIT_MENU: {
            acceptReporters: true,
            items: ['year', 'month', 'day', 'hour', 'minute', 'second']
          },
          FORMAT_MENU: {
            acceptReporters: true,
            items: [
              { text: '24-hour', value: '24' },
              { text: '12-hour', value: '12' }
            ]
          },
          PERIOD_MENU: {
            acceptReporters: true,
            items: ['morning', 'afternoon', 'evening', 'night']
          }
        }
      };
    }

    currentUnit(args) {
      const now = new Date();
      switch (Scratch.Cast.toString(args.UNIT)) {
        case 'year':
          return now.getFullYear();
        case 'month':
          return now.getMonth() + 1;
        case 'day':
          return now.getDate();
        case 'hour':
          return now.getHours();
        case 'minute':
          return now.getMinutes();
        case 'second':
          return now.getSeconds();
        default:
          return 0;
      }
    }

    currentTime(args) {
      const now = new Date();
      const minutes = pad(now.getMinutes());
      const seconds = pad(now.getSeconds());
      if (Scratch.Cast.toString(args.FORMAT) === '12') {
        const hours = now.getHours();
        const suffix = hours < 12 ? 'AM' : 'PM';
        const hour12 = hours % 12 === 0 ? 12 : hours % 12;
        return `${hour12}:${minutes}:${seconds} ${suffix}`;
      }
      return `${pad(now.getHours())}:${minutes}:${seconds}`;
    }

    isPeriod(args) {
      const hour = new Date().getHours();
      switch (Scratch.Cast.toString(args.PERIOD)) {
        case 'morning':
          return hour >= 5 && hour < 12;
        case 'afternoon':
          return hour >= 12 && hour < 18;
        case 'evening':
          return hour >= 18 && hour < 22;
        case 'night':
          return hour >= 22 || hour < 5;
        default:
          return false;
      }
    }
  }

  Scratch.extensions.register(new TimeKit());
})(Scratch);
```

Reload the editor. The category now shows three blocks, and the two dropdowns open when you click them.

## Declaring arguments

Each block gets an `arguments` object. Every key is one argument, and the matching entry in `text` marks where it goes:

```js
text: 'current [UNIT]',
arguments: {
  UNIT: { type: Scratch.ArgumentType.STRING, menu: 'UNIT_MENU', defaultValue: 'hour' }
}
```

- `type` is a hint for the editor. `Scratch.ArgumentType.STRING` accepts any text, `NUMBER` is meant for numbers, and so on. It is never a guarantee about what your code receives.
- `defaultValue` is what a fresh copy of the block starts with.
- `menu` turns the input into a dropdown, defined in the `menus` object.

Every argument must appear in `text` exactly once. The order in the label and the order in the object do not have to match.

When the block runs, your method receives an object with one property per argument, conventionally called `args`. The names of the keys are part of the saved project, so decide them now: renaming `UNIT` later breaks existing projects. See [Maintaining compatibility](/building-extensions/compatibility).

## Menus

A menu is an object with the choices and one important flag:

```js
FORMAT_MENU: {
  acceptReporters: true,
  items: [
    { text: '24-hour', value: '24' },
    { text: '12-hour', value: '12' }
  ]
}
```

- `acceptReporters: true` makes the dropdown an input: a reporter block can be dropped into it, so a project can compute the format instead of picking a fixed one.
- `items` is either a list of strings, or a list of `{text, value}` objects when the label shown in the dropdown differs from the value your code receives. Here the labels are readable, while the values stay short and stable.
- The order of `items` is the order in the dropdown.

A menu with `acceptReporters: false` is a field: only the listed strings can ever be selected. Fields are the exception, not the rule; [event hat blocks](/building-extensions/hats) are the usual reason to use one.

## Reading the values

A menu value can arrive as a string, a number or a boolean, because someone may have dropped a reporter into the input. Compare through `Scratch.Cast.toString()` so the block behaves the same either way:

```js
switch (Scratch.Cast.toString(args.UNIT)) {
  case 'hour':
    return now.getHours();
  // ...
}
```

The same applies to ordinary inputs: convert before you do arithmetic or string work. `Scratch.Cast.toNumber()`, `Scratch.Cast.toString()` and `Scratch.Cast.toBoolean()` are listed in [Assorted APIs](/building-extensions/assorted-apis).

## Try it

- Drag a `join` reporter into each dropdown. The blocks still work; they only fall back to `0` or `false` when the dropped reporter returns something unknown.
- Put `is it [night]?` into `if ... then` and check it near a boundary by temporarily editing the hour ranges.
- Open a saved project again and confirm the three blocks are still there with the same options.

## Next steps

The blocks work in English only. Next, [make them translatable](/extensions/writing-extensions/translations).
