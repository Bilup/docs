---
title: Face Sensing
sidebar_position: 8
---

# Face Sensing

The **Face Sensing** extension finds a face in the camera picture and reports where its parts are, so a sprite can sit on your head, follow your nose, or react when you tilt your head. It is not bundled with the editor: the library entry loads `https://extensions.turbowarp.org/lab/face-sensing.js` the first time you use it.

Load it from **Add Extension** and choose **Face Sensing**. The extension's URL is saved with the project, so it is downloaded again whenever the project is opened; the first load and every later load need an internet connection. Bilup trusts the gallery address, so it runs without a sandbox prompt.

## Camera and browser requirements

Face Sensing reads frames from the same camera pipeline as [Video Sensing](/extensions/video-sensing). The browser asks for camera permission the first time frames are needed, and the extension only receives frames while the video is not turned off. If you see no detection, turn the video on, allow the camera, and check that the preview is not empty.

The face detector is loaded with the extension and runs locally in the browser. In a browser that cannot run it, the category shows a red label, **Could not load face detection**, instead of the blocks. The picture is never uploaded.

## Blocks

| Block | Type | What it does |
| --- | --- | --- |
| `when a face is detected` | hat | Runs when a face appears |
| `when face tilts [DIRECTION]` | hat | Runs when the head tilts `left` or `right` |
| `when this sprite touches a [PART]` | hat | Runs when the sprite starts touching a face part |
| `a face is detected?` | boolean | True while a face is visible |
| `face tilt` | reporter | Direction of the head tilt |
| `face size` | reporter | Approximate size of the face |
| `go to [PART]` | command | Moves the sprite onto a face part |
| `point in direction of face tilt` | command | Turns the sprite to match the tilt |
| `set size to face size` | command | Resizes the sprite to the face |

The part menu contains **nose**, **mouth**, **left eye**, **right eye**, **between eyes**, **left ear**, **right ear** and **top of head**. Only one face is tracked, so with several people in view the detector follows one of them.

The extension keeps the block IDs and menu values used by Scratch's face sensing blocks, so a project built here still opens in Scratch.

## Tips

- Detection runs about 15 times a second. Hats fire on the change, so a steady face does not retrigger `when a face is detected` every frame.
- The hat blocks are edge-activated: they run once when the condition becomes true, not continuously.
- *Go to* a part is the quickest way to build hats, glasses or masks. Give the sprite a costume whose centre is where you want the part to sit.
- Detection needs reasonable light and a face roughly towards the camera. Sunglasses, masks and extreme angles reduce accuracy.
- If the sprite jumps between parts, the detector is briefly losing the face; average the position over a few frames with a variable.

## Safe use

The extension runs unsandboxed because it needs the VM and the renderer, but it only reads camera frames locally and adds blocks. Like any gallery extension it is third-party code; it is listed in the library because it is in the trusted gallery. Removing it with **Tools → Manage Extensions** unloads the detector and its blocks.

## See also

- [Video Sensing](/extensions/video-sensing)
- [Custom Extensions](/extensions/custom-extension)
- [Extensions Overview](/extensions/overview)
