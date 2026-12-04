---
title: LEGO BOOST
sidebar_position: 14
---

# LEGO BOOST

The **LEGO BOOST** extension controls a LEGO BOOST Move Hub: its motors, colour sensor, tilt sensor and built-in light. The extension is bundled with the editor and keeps the same IDs and block text as Scratch.

Load it from **Add Extension** and choose **LEGO BOOST**.

## Requirements

The hub connects over Bluetooth, bridged by the Scratch Link helper. You need:

- A computer with Bluetooth switched on and a browser that supports it.
- **Scratch Link** installed and running.
- A charged BOOST Move Hub with its motors, colour sensor and tilt sensor attached.

Loading the extension opens the connection dialog. BOOST scans automatically: switch the hub on, press its button, and it appears in the dialog when it is found. If the hub is not detected, the dialog offers **Try again** and **Update my Device**.

## Motors

Motor blocks use a motor menu with **A**, **B**, **C**, **D**, plus two combined choices: **AB** (both drive motors together) and **ABCD** (every port). The position reporter only accepts a single port.

| Block | What it does |
| --- | --- |
| `turn motor [MOTOR] for [TIME] seconds` | Runs a motor for a duration |
| `turn motor [MOTOR] for [ROTATIONS] rotations` | Runs a motor for a number of turns |
| `turn motor [MOTOR] on` | Starts a motor and leaves it running |
| `turn motor [MOTOR] off` | Stops a motor |
| `set motor [MOTOR] speed to [POWER] %` | Sets the speed, 0–100 |
| `set motor [MOTOR] direction [DIRECTION]` | **this way**, **that way** or **reverse** |
| `motor [MOTOR] position` | Rotation position of one motor |

## Sensors and light

| Block | Type | What it does |
| --- | --- | --- |
| `when [COLOR] brick seen` | hat | Runs when the colour sensor sees a coloured brick |
| `seeing [COLOR] brick?` | boolean | True while that colour is in view |
| `when tilted [DIRECTION]` | hat | Runs when the hub tilts **up**, **down**, **left**, **right** or **any** |
| `tilt angle [DIRECTION]` | reporter | Tilt angle for one direction |
| `set light color to [HUE]` | command | Sets the colour of the hub light, 0–360 |

The colour menu contains **red**, **blue**, **green**, **yellow**, **white**, **black** and **any color**. Lighting conditions affect the sensor: a coloured brick in shadow may read as black, and a bright reflection may read as white.

## Tips

- Direction persists until you change it; a *turn motor on* block uses the direction and speed last set.
- The rotation-based block is more repeatable than the timed block on carpet or a slope, because it stops after a fixed number of turns.
- Use **AB** for driving and single ports for arms and attachments.
- The hub light is controlled by hue. Setting a hue changes the colour, not the brightness.
- Disconnect from the status button when you finish, or the hub stays connected to that editor tab.

## Safe use

The extension only exchanges commands and sensor readings with a paired hub. It does not read files or the screen. Bluetooth pairing is handled by Scratch Link and the operating system. Keep the model on the floor or a table with room to move before running a driving script.

## See also

- [LEGO Education WeDo 2.0](/extensions/wedo2)
- [LEGO MINDSTORMS EV3](/extensions/ev3)
- [Extensions Overview](/extensions/overview)
