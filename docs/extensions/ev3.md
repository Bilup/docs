---
title: LEGO MINDSTORMS EV3
sidebar_position: 13
---

# LEGO MINDSTORMS EV3

The **LEGO MINDSTORMS EV3** extension drives motors and reads sensors on a LEGO MINDSTORMS EV3 brick. The extension is bundled with the editor and keeps the same IDs and block text as Scratch.

Load it from **Add Extension** and choose **LEGO MINDSTORMS EV3**.

## Requirements

The brick connects over Bluetooth, bridged by the Scratch Link helper. You need:

- A computer with Bluetooth switched on and a browser that supports it.
- **Scratch Link** installed and running.
- The EV3 brick powered on, with Bluetooth enabled and its PIN set to **1234**.

Adding the extension opens the connection dialog with the message *"Connecting. Make sure the pin on your EV3 is set to 1234."* If Bluetooth is off or Scratch Link is not running, the dialog explains that instead of scanning.

## Ports

Motors are addressed by output port **A**, **B**, **C** or **D**. Sensors are addressed by input port **1**, **2**, **3** or **4**. A block that names a port with nothing plugged into it does nothing; the script still continues.

## Blocks

| Block | Type | What it does |
| --- | --- | --- |
| `motor [PORT] turn this way for [TIME] seconds` | command | Drives the motor forwards for 0–15 seconds |
| `motor [PORT] turn that way for [TIME] seconds` | command | Drives it in the opposite direction |
| `motor [PORT] set power [POWER] %` | command | Sets the motor power, 0–100 |
| `motor [PORT] position` | reporter | Current rotation position, 0–360 |
| `when button [PORT] pressed` | hat | Runs when a touch sensor on that input port is pressed |
| `button [PORT] pressed?` | boolean | True while that touch sensor is pressed |
| `when distance < [DISTANCE]` | hat | Runs when the distance sensor reads below a value, 0–100 |
| `when brightness < [DISTANCE]` | hat | Runs when the light sensor reads below a value, 0–100 |
| `distance` | reporter | Current distance sensor reading |
| `brightness` | reporter | Current light sensor reading |
| `beep note [NOTE] for [TIME] secs` | command | Plays a tone on the brick's speaker |

The distance and brightness blocks have no port input: the brick reports those two sensors as its own readings, so plug the matching sensor into the brick and use the blocks as they are.

## Tips

- The timed motor blocks wait for their full duration, even if no motor is connected, so a chain of them keeps a predictable rhythm.
- Motor power persists. Set the power once, then use the timed blocks for moves; they stop the motor when the time is up.
- Rotation position wraps at 360, so a long turn does not give a cumulative count.
- Distance and brightness readings are 0–100, not centimetres or lux. Calibrate thresholds on the actual table or room.
- Disconnect the brick from the status button when you finish; otherwise it stays paired to the editor tab.

## Safe use

The extension sends motor and sensor commands to a paired brick. It does not read files or the screen, and the commands stay between the brick and the browser. The library marks the hardware extensions as requiring an internet connection; Scratch Link itself must be installed first. Keep wheels off the table while testing a new script.

## See also

- [LEGO BOOST](/extensions/boost)
- [LEGO Education WeDo 2.0](/extensions/wedo2)
- [Extensions Overview](/extensions/overview)
