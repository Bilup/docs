---
title: Makey Makey
sidebar_position: 11
---

# Makey Makey

The **Makey Makey** extension adds hat blocks that react to keys, including sequences of arrow keys. A Makey Makey board (made by JoyLabz) plugs in over USB and behaves like a keyboard, so touching a banana wired to it sends an ordinary key press. The extension is bundled with the editor and keeps the same IDs and block text as Scratch.

Load it from **Add Extension** and choose **Makey Makey**.

## Blocks

### when `[KEY]` key pressed

```scratch
when [space] key pressed
```

A hat that runs when the selected key is pressed. The menu offers **space**, the four **arrow** keys, and the letters **w**, **a**, **s**, **d**, **f** and **g** — the keys a Makey Makey's front and back connectors are labelled with. The input accepts a reporter, so the key can be chosen at runtime.

### when `[SEQUENCE]` pressed in order

```scratch
when [left up right] pressed in order
```

A hat that runs when a sequence of arrow keys is pressed in the right order. The dropdown contains ready-made sequences such as left–up–right, up–down, and the up-up-down-down-left-right-left-right pattern, plus shorter reversed forms. The extension keeps a small rolling buffer of recent keys and compares the end of it with the sequence, so the keys must be pressed one after another without an unrelated key in between.

## Hardware

A Makey Makey needs no pairing and no driver. Plug it into USB, connect objects to its clips, and the board sends keystrokes. Because the board is just a keyboard, the blocks also fire when you press the same keys on a normal keyboard, which is useful for testing a project without the hardware.

No connection dialog appears for this extension, because there is no Bluetooth or Scratch Link step. It needs the browser window to have focus; a project in a background tab does not receive the keys.

## Tips

- Alligator clips on conductive objects (fruit, pencil graphite, foil, water) work best when the person also holds the earth clip.
- The front connectors send the arrow and space keys; the back connectors send w, a, s, d, f and g. Match the block's key to the header you plugged into.
- Dry objects stop conducting. If a key stops responding, check the clip contact before changing the project.
- Use *when [SEQUENCE] pressed in order* for hidden shortcuts, and single-key hats for the main controls.

## Safe use

The extension only listens for key presses. It does not read other input, does not need internet access, and does not open a device connection. Key presses are not stored beyond the short sequence buffer, and nothing is uploaded.

Keep the board away from mains-powered devices: a Makey Makey is designed for low-voltage classroom circuits, not for anything that plugs into a wall outlet.

## See also

- [Sensing blocks](/blocks/sensing)
- [Events blocks](/blocks/events)
- [Extensions Overview](/extensions/overview)
