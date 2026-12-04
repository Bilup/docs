---
title: micro:bit
sidebar_position: 12
---

# micro:bit

The **micro:bit** extension connects a project to a BBC micro:bit: its two buttons, motion sensor, 5×5 LED display and three input pins. The extension is bundled with the editor and keeps the same IDs and block text as Scratch.

Load it from **Add Extension** and choose **micro:bit**.

## Requirements

The board talks to the editor over Bluetooth, bridged by the Scratch Link helper. You need:

- A computer with Bluetooth switched on and a browser that supports it.
- **Scratch Link** installed and running. Without it the connection dialog says *"Make sure you have Scratch Link installed and running"*.
- A micro:bit with communication firmware new enough for the connection. If it is too old, the dialog offers to update it.

## Connecting

Loading the extension opens the connection dialog. Bilup scans for nearby boards; pick yours from the list and wait for **Connected**. The extension is marked as requiring an internet connection in the library, and the category keeps a status button so you can see the connection state, reconnect, or disconnect later.

If the board does not appear, the dialog offers **Update my Device**. That flow asks you to connect the micro:bit with a USB cable and press **Do Update**, then flashes the communication firmware over USB. If the firmware is older than WebUSB support, the dialog instead links to the firmware guide on microbit.org.

## Blocks

| Block | Type | What it does |
| --- | --- | --- |
| `when [BTN] button pressed` | hat | Runs when button A, B or any button is pressed |
| `[BTN] button pressed?` | boolean | True while the button is held |
| `when [GESTURE]` | hat | Runs on **moved**, **shaken** or **jumped** |
| `display [MATRIX]` | command | Lights a pattern on the 5×5 display; click the block to edit the LEDs |
| `display text [TEXT]` | command | Scrolls text across the display |
| `clear display` | command | Turns every LED off |
| `when tilted [DIRECTION]` | hat | Runs when tilted **front**, **back**, **left**, **right** or **any** |
| `tilted [DIRECTION]?` | boolean | True while tilted in that direction |
| `tilt angle [DIRECTION]` | reporter | Reports the angle for a direction |
| `when pin [PIN] connected` | hat | Runs when pin 0, 1 or 2 is connected to ground |

The pin block is the one to use for home-made switches: wire a button or a piece of foil between a pin and GND, and the hat fires when the circuit closes.

## Tips

- The display is small and the board only knows plain letters, so accented characters and unusual symbols may be dropped from *display text*.
- Gestures are detected on the board, so shaking the cable instead of the board does nothing.
- One board connects at a time. Disconnect before handing the computer to someone else, otherwise their project may take over the connection.

## Safe use

The extension is a thin bridge to a paired device. It does not read files or the screen, and the data it exchanges stays between the board and the browser. Bluetooth pairing is handled by Scratch Link and the operating system; Bilup never sees your system Bluetooth settings.

## See also

- [Sensing blocks](/blocks/sensing)
- [Extensions Overview](/extensions/overview)
- [LEGO BOOST](/extensions/boost)
