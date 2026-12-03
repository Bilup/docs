---
title: Go Direct Force and Acceleration
sidebar_position: 16
---

# Go Direct Force and Acceleration

The **Go Direct Force and Acceleration** extension reads a Vernier Go Direct Force and Acceleration sensor: push and pull force, acceleration on three axes, spin, free fall and orientation. The extension is bundled with the editor and keeps the same IDs and block text as Scratch.

Load it from **Add Extension** and choose **Go Direct Force and Acceleration**.

## Requirements

The sensor connects over Bluetooth, bridged by the Scratch Link helper. You need:

- A computer with Bluetooth switched on and a browser that supports it.
- **Scratch Link** installed and running.
- A charged Go Direct sensor, switched on and in range.

Loading the extension opens the connection dialog, which lists nearby sensors. This device does not scan automatically: pick your sensor from the list and wait for **Connected**, or press **Refresh** if it is not shown. The category keeps a status button for reconnecting and disconnecting.

## Blocks

### Force

| Block | Type | What it does |
| --- | --- | --- |
| `when force sensor [PUSH_PULL]` | hat | Runs when the sensor is **pushed** or **pulled** |
| `force` | reporter | Current force reading |

### Orientation and tilt

| Block | Type | What it does |
| --- | --- | --- |
| `when tilted [TILT]` | hat | Runs when tilted **front**, **back**, **left**, **right** or **any** |
| `tilted [TILT]?` | boolean | True while tilted that way |
| `tilt angle [TILT]` | reporter | Angle for one direction |

### Motion

| Block | Type | What it does |
| --- | --- | --- |
| `when [GESTURE]` | hat | Runs on **shaken**, **started falling**, **turned face up** or **turned face down** |
| `falling?` | boolean | True while the sensor is in free fall |
| `spin speed [DIRECTION]` | reporter | Rotation speed around the **x**, **y** or **z** axis |
| `acceleration [DIRECTION]` | reporter | Acceleration along the **x**, **y** or **z** axis |

## Using the sensor

The sensor has a hook for pulling and a bumper for pushing, which is why force has a separate push/pull hat: the two directions are reported as events rather than as a signed value. The *force* reporter gives the current reading.

Spin speed and acceleration use the sensor's own axes. Lay the sensor flat and watch the reporters while you move it to learn which axis points where; the labels x, y and z follow the sensor's own axes, not the project's.

Free fall is detected while the sensor is falling freely. Dropping it over a soft surface is the usual way to test `falling?` and the *started falling* hat.

## Tips

- Gesture hats fire on the transition. A sensor left face down does not retrigger *turned face down* every frame.
- Force events are brief. If a push is missed, test with a slower press before changing the script.
- Keep the sensor still when you are not testing motion; a wobbling table produces continuous readings.
- Only one sensor connects at a time.
- Disconnect from the status button when you finish, or the sensor stays connected to that editor tab.

## Safe use

The extension only reads a paired sensor. It does not read files or the screen, and no readings are uploaded. Bluetooth pairing is handled by Scratch Link and the operating system. Do not drop the sensor onto a hard floor to test free fall; use a cushion or your hand.

## See also

- [micro:bit](/extensions/micro-bit)
- [LEGO BOOST](/extensions/boost)
- [Extensions Overview](/extensions/overview)
