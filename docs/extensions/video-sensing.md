---
title: Video Sensing
sidebar_position: 7
---

# Video Sensing

The **Video Sensing** extension shows your camera picture on the stage and measures how much it changes, so a sprite can react to a hand waving or to someone walking past. It is bundled with the editor and uses the same IDs and block text as the Scratch version.

Load it from **Add Extension** and choose **Video Sensing**.

## Camera access

The browser asks for camera permission the first time a script turns the video on. Until you allow it, the extension produces no picture and reports no motion. The answer is remembered per site, so if you block it by accident, allow the camera again in the site settings in your browser's address bar.

If no camera is present, or another application is using it, the preview stays empty. The blocks still run; they simply report nothing useful.

## Blocks

| Block | Type | What it does |
| --- | --- | --- |
| `when video motion > [REFERENCE]` | hat | Runs the script when motion rises above the threshold (default 10) |
| `video [ATTRIBUTE] on [SUBJECT]` | reporter | Reports motion or direction for the sprite or the stage |
| `turn video [VIDEO_STATE]` | command | Turns the preview `on`, `off`, or `on flipped` |
| `set video transparency to [TRANSPARENCY]` | command | Sets how transparent the preview is (default 50) |

The attribute menu offers **motion** (how much the picture changed) and **direction** (which way the motion went). The subject menu offers **sprite** and **stage**. Per-sprite motion is measured around that sprite's position and costume; stage motion covers the whole frame, which is usually what you want for "is anything moving" checks.

### The preview

*Turn video on* overlays the camera picture on the stage, mirrored like a selfie camera. *On flipped* shows it unmirrored, which is useful when you point the camera at a page or an object rather than at a person. *Off* hides the preview and stops camera frames, so motion also stops being measured.

Use *set video transparency* to make the overlay subtle: 0 is fully visible, 100 is invisible. Hiding the video is stronger than making it transparent — a transparent preview still updates and still senses motion.

## Tips

- Motion values are relative, not absolute. Calibrate the threshold in the room where the project will run; a busy background produces constant motion.
- Motion is measured between frames, so a still scene reads near zero. Tap the desk rather than leaning slowly.
- The preview is not part of the saved project; it only exists while the project runs.
- Remove the extension with **Tools → Manage Extensions**. The camera is released when video is turned off or the project stops.

## Safe use

The camera stream stays inside the page: Video Sensing does not upload frames anywhere, and it does not record video or audio. If a project you open asks for the camera, you can refuse and the rest of the project still runs. For face tracking built on the same camera pipeline, see [Face Sensing](/extensions/face-sensing).

## See also

- [Face Sensing](/extensions/face-sensing)
- [Sensing blocks](/blocks/sensing)
- [Extensions Overview](/extensions/overview)
