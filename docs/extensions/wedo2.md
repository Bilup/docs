---
title: LEGO Education WeDo 2.0
sidebar_position: 15
---

# LEGO Education WeDo 2.0

The **LEGO Education WeDo 2.0** extension controls a WeDo 2.0 Smart Hub: its motor output, light, speaker, and its distance and tilt sensors. The extension is bundled with the editor and keeps the same IDs and block text as Scratch.

Load it from **Add Extension** and choose **LEGO Education WeDo 2.0**.

## Requirements

The hub connects over Bluetooth, bridged by the Scratch Link helper. You need:

- A computer with Bluetooth switched on and a browser that supports it.
- **Scratch Link** installed and running.
- A WeDo 2.0 Smart Hub with charged batteries and its motor and sensors attached.

Loading the extension opens the connection dialog. WeDo 2.0 scans automatically: switch the hub on and it appears in the dialog when found. If it does not, the dialog offers **Try again** and **Update my Device**.

## Motors

The motor menu has four choices: **motor** (the default output), **motor A**, **motor B** and **all motors**. The hub has two outputs, so single-port blocks are for one attachment and *all motors* drives both.

| Block | What it does |
| --- | --- |
| `turn [MOTOR] on for [TIME] seconds` | Runs for 0–15 seconds |
| `turn [MOTOR] on` | Starts and leaves it running |
| `turn [MOTOR] off` | Stops it |
| `set [MOTOR] power to [POWER]` | Sets the drive power, 0–100 |
| `set [MOTOR] direction to [DIRECTION]` | **this way**, **that way** or **reverse** |

## Light, sound and sensors

| Block | Type | What it does |
| --- | --- | --- |
| `set light color to [HUE]` | command | Sets the hub LED colour, 0–360 |
| `play note [NOTE] for [TIME] seconds` | command | Plays a tone on the hub |
| `when distance [OP] [REFERENCE]` | hat | Runs when the distance reading is `<` or `>` a value |
| `distance` | reporter | Current distance sensor reading |
| `when tilted [DIRECTION]` | hat | Runs when tilted **up**, **down**, **left**, **right** or **any** |
| `tilted [DIRECTION]?` | boolean | True while tilted that way |
| `tilt angle [DIRECTION]` | reporter | Tilt angle for one direction |

Distance is reported in the sensor's own units, not centimetres. Pick a threshold by watching the *distance* reporter while you move an object in front of the sensor.

## Tips

- Power and direction persist, so set them once at the start of a script and then use the on/off and timed blocks.
- The timed motor block waits for its full duration even when no motor is attached, which keeps timing predictable.
- Distance and tilt come from the motion sensor plugged into an input port, so move or tilt the sensor itself, not the hub.
- Motors stop when the project stops. Long-running models should not rely on a motor staying on after the tab is closed.
- Disconnect from the status button when you finish; otherwise the hub stays connected to that editor tab.

## Safe use

The extension only sends motor, light and sound commands and reads the hub's sensors. It does not read files or the screen. Bluetooth pairing is handled by Scratch Link and the operating system. Keep the model clear of the table edge before running a driving script.

## See also

- [LEGO BOOST](/extensions/boost)
- [LEGO MINDSTORMS EV3](/extensions/ev3)
- [Extensions Overview](/extensions/overview)
