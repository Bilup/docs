---
title: Sounds and the sound editor
sidebar_position: 6
---

Every sprite and the stage can hold **sounds**: audio clips you play with [Sound blocks](/blocks/sound). The **Sounds** tab lists them and opens the built-in sound editor, where you can record, cut, and process audio without leaving Bilup.

## The sound list

Sounds run down the left of the tab, each shown with a name and its length. Click one to select and edit it. Right-clicking gives **duplicate**, **export**, and **delete**; export saves the clip to your computer, and a deleted sound can be brought back with **Edit → Restore Sound** until the next deletion.

Scripts play sounds by name, so the name in a `play sound` block must match the name in the list.

## Adding a sound

| Option | Effect |
| --- | --- |
| **Choose a Sound** | Opens the built-in sound library, which has a search box and category tags. |
| **Upload Sound** | Loads files from your computer. Accepts `.wav`, `.mp3`, `.ogg`, `.flac`, `.aac`, and `.m4a`; you can pick several at once. |
| **Surprise** | Adds a random sound from the library. |
| **Record** | Records from the microphone into a new sound. |

The built-in library groups sounds by tags such as music, effects, loops, notes, percussion, voice, animals, and space, so you can preview a few options before committing.

## Recording

**Record** opens a recorder with a level meter. Grant microphone access, press record, and stop when you are done; you can listen back and trim before saving the result as a new sound.

Inside the sound editor there is a second recording button, **Record at the cursor**. It records into the sound you already have open at the playhead position, which is handy for adding a spoken line or a sound effect into an existing clip. While it records, the editor shows a recording hint and the clock follows the recording, not the clip.

## The sound editor

Selecting a sound shows its waveform with a time ruler. The controls along the top are:

| Control | Effect |
| --- | --- |
| **Play**, **Pause**, **Stop** | Playback. The clock shows the playhead position. |
| **Go to start** | Moves the playhead back to zero. |
| **Loop playback** | Repeats the clip while you adjust it. |
| **Snap** | Snaps selection edges to zero crossings, which avoids clicks at the cut. |
| **Marker tools** | Add a marker at the cursor, remove it, and jump to the previous or next marker. |
| **Zoom in**, **Zoom out**, **Show the whole sound** | Change the horizontal scale of the waveform. |
| **Start**, **End**, **Length** | Numeric fields for the current selection. |

Drag across the waveform to make a selection. The hint under the toolbar tells you what the next tool will affect: **Applies to the selection**, **Applies to the whole sound**, or **Goes in at the cursor**.

Stereo sounds show two lanes, labelled **L** and **R**, and a level meter with one bar per channel. The readout beside the waveform gives the sample rate in kHz and whether the clip is **Mono** or **Stereo**. A red **Too loud, will distort** warning appears when the audio would clip if saved at that level.

## Editing tools

The tools are grouped into tabs beside the waveform. Each opens its own controls when selected.

| Group | Tools |
| --- | --- |
| **Edit** | **Cut**, **Copy**, **Paste**, **Copy to New** (turns the selection into a separate sound), **Delete**, **Trim to selection**, **Undo**, **Redo** |
| **Volume** | **Gain** in decibels, **Normalize** to a target peak, **Fade in**, **Fade out** with a straight or smooth shape, **Mute** |
| **Time** | **Speed** (changes speed and pitch together), **Stretch** (changes length without pitch), **Pitch** in semitones, **Insert silence**, **Reverse** |
| **Effects** | **Echo** with delay and repeats, **Reverb**, **Robot**, **Muffle** (low-pass), **Thin out** (high-pass) |
| **Mix** | **Mix in a sound**, which layers another sound from the list on top at the cursor |

Effects apply to the selection when there is one and to the whole clip otherwise. Several tools carry a short explanation of what they do, and every setting can be nudged with the plus and minus buttons next to its value.

Undo and redo cover the editing session, so an effect you do not like can be backed out without reloading the sound.

## Limits and settings

Scratch caps sound effect values and pen size. **Remove Miscellaneous Limits** in the Remove Limits section of [Settings](/editor/settings) lifts those caps for the project, which matters if you drive the `set [pitch] effect` block far outside the usual range.

Very long clips cost memory and make the editor slower to open. The sound editor keeps working on the decoded audio in memory, so trimming a long import down before using it is worth the minute it takes.

## See also

- [Sound blocks](/blocks/sound)
- [Costumes and the paint editor](/editor/costumes)
- [The Music extension](/extensions/music) for instruments and drums
- [Settings](/editor/settings)
