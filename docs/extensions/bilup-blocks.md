---
title: Bilup Blocks
sidebar_position: 2
---

# Bilup Blocks

**Bilup Blocks** (internal id `tw`) is a small extension with two sensing blocks that vanilla Scratch does not have. It is bundled with the editor, so it loads instantly and works offline.

Load it from **Add Extension** and choose **Bilup Blocks**. The category header shows the extension name, **Bilup**.

:::warning
Bilup Blocks is marked incompatible with Scratch. A project that uses it cannot be uploaded to the Scratch website, and the blocks do not exist in Scratch.
:::

## Blocks

### last key pressed

```scratch
(last key pressed)
```

A reporter that returns the most recent key pressed, as a key name: `space`, `a`, `up arrow`, and so on. It reports the key itself rather than a boolean, so you can build menus, text entry, or rebindable controls without checking every key one at a time.

If you need to know whether a key is held right now, use the standard sensing block `key [ ] pressed?` instead. *last key pressed* is about the event, not the current state.

### `[button]` mouse button down?

```scratch
<[0] mouse button down?>
```

A boolean that reports whether a particular mouse button is held. The dropdown offers three choices:

| Dropdown item | Value | Usually |
| --- | --- | --- |
| (0) primary | `0` | Left button |
| (1) middle | `1` | Scroll wheel click |
| (2) secondary | `2` | Right button |

The input accepts a reporter as well as the dropdown, so the button number can be computed while the project runs. This is how you tell right and middle clicks apart, which the standard `mouse down?` block cannot do.

## Using it safely

- Both blocks read the same keyboard and mouse state as the built-in sensing blocks. Nothing is sent over the network, and no permission prompt appears.
- Because the blocks are saved with the extension ID `tw`, a project that uses them keeps working in the editor, in the desktop app, and in a packaged project.
- Remove the extension with **Tools → Manage Extensions** if you added it by accident. Blocks that used it stop working until you add it again; see [Custom Extensions](/extensions/custom-extension#removing-an-extension) for the removal steps.
- Keep a copy of the project before you replace these blocks with Scratch-compatible alternatives, because the replacement changes the scripts.

## When to use it

*last key pressed* is convenient for name entry and for "press any key" screens. The mouse button block is useful for context menus, right-click actions, and middle-click panning. If the project must run on scratch.mit.edu, do not use either one.

## See also

- [Sensing blocks](/blocks/sensing)
- [Extensions Overview](/extensions/overview)
- [Patching](/extensions/patching)
