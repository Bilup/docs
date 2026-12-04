---
title: Extensions Overview
sidebar_position: 1
---

# Extensions Overview

Extensions add blocks that are not part of the core categories. A loaded extension appears as its own category at the bottom of the block palette. Some extensions only add blocks; others talk to a camera, to Bluetooth hardware, or to a server on the internet.

## Adding an extension

There are three ways to open the extension library:

- Click **Add Extension**, the plus button below the block palette.
- Press **Ctrl+.** (the shortcut is listed as *Open Extension Library* in [Keyboard shortcuts](/editor/shortcuts)).
- Use **Tools → Add Extension** in the [menu bar](/editor/menu-bar).

The library opens with the built-in extensions, a divider, then the Bilup Extension Gallery card and the extensions from that gallery. Use the search box and the tag list on the left to filter. A check mark marks an extension you have already loaded; clicking it again switches to its category instead of reloading it.

If you hide the button with the **Hide Extension Button** setting, the keyboard shortcut and the Tools menu still work.

Extensions are stored in the project, not in your browser. The saved project records the extension IDs and, for extensions loaded from a URL, the URLs. Anyone who opens the project gets the same categories, as long as the extension is still available.

## Built-in, gallery and custom

| Kind | Where it comes from | Sandbox |
| --- | --- | --- |
| Built-in | Bundled in the editor; loads offline | Runs as trusted code |
| Gallery | Listed live from [extensions.bilup.org](https://extensions.bilup.org/); downloads the `.js` on first use | Unsandboxed, because the gallery is a trusted source |
| Custom | A URL, a `.js` file, or pasted source that you supply | You choose, with restrictions; see [Custom Extensions](/extensions/custom-extension) |

The **Bilup Extension Gallery** card in the library opens the gallery website, where you can browse, search and read each extension's page. The same gallery is also browsable from inside the editor, so you do not have to leave the project. The **Custom Extension Gallery** entry is different: it adds a whole gallery by pointing at its JSON index, for example a school's own collection.

## The built-in list

| Library entry | ID | Notes |
| --- | --- | --- |
| [Bilup Blocks](/extensions/bilup-blocks) | `tw` | Two utility blocks; incompatible with Scratch |
| [Patching](/extensions/patching) | `patching` | Runs JavaScript; incompatible with Scratch |
| [Custom Extension](/extensions/custom-extension) | `custom_extension` | Loads an extension from URL, file or source |
| Custom Extension Gallery | `custom_extension_gallery` | Adds a gallery by URL or local JSON file |
| [Music](/extensions/music) | `music` | Instruments, drums, tempo |
| [Pen](/extensions/pen) | `pen` | Drawing, stamping, text printing |
| [Video Sensing](/extensions/video-sensing) | `videoSensing` | Webcam motion |
| [Face Sensing](/extensions/face-sensing) | `faceSensing` | Downloads from the gallery; webcam face tracking |
| [Text to Speech](/extensions/text-to-speech) | `text2speech` | Internet required |
| [Translate](/extensions/translate) | `translate` | Internet required |
| [Makey Makey](/extensions/makey-makey) | `makeymakey` | Keyboard-style input |
| [micro:bit](/extensions/micro-bit) | `microbit` | Bluetooth and Scratch Link |
| [LEGO MINDSTORMS EV3](/extensions/ev3) | `ev3` | Bluetooth and Scratch Link |
| [LEGO BOOST](/extensions/boost) | `boost` | Bluetooth and Scratch Link |
| [LEGO Education WeDo 2.0](/extensions/wedo2) | `wedo2` | Bluetooth and Scratch Link |
| [Go Direct Force and Acceleration](/extensions/force-and-acceleration) | `gdxfor` | Bluetooth and Scratch Link |

## Permissions and hardware

Hardware extensions open a connection dialog when you load them, and keep a status button in their category so you can reconnect or disconnect later. They need three things: a compatible browser, Bluetooth switched on, and the Scratch Link helper installed and running. If Scratch Link is missing or Bluetooth is off, the dialog says so instead of scanning. WeDo 2.0 and BOOST scan automatically; the other devices ask you to pick from a list.

Camera extensions ask your browser for camera permission. The browser remembers the answer per site, so a blocked camera keeps failing until you change the site permission. Video Sensing turns the camera on when a script turns the video on, and Face Sensing uses the same camera pipeline.

Text to Speech and Translate call an online service on every use. They load without a network connection, but produce no speech or translation while offline.

## Compatibility with Scratch

Bilup Blocks, Patching, gallery extensions and custom extensions are marked as incompatible with Scratch. Before one of them is enabled, Bilup asks you to confirm, because a project that uses it cannot be uploaded to the Scratch website.

Everything else in the built-in list uses the same extension ID, block opcodes and argument names as Scratch, so projects using them still open in Scratch. If you need that guarantee, also avoid the Bilup-only pen blocks described on the [Pen](/extensions/pen) page.

## Writing your own

Extensions are JavaScript. Start with [Introduction to custom extensions](/building-extensions/introduction), then read [Sandboxed](/building-extensions/sandbox) and [Unsandboxed](/building-extensions/unsandboxed) before choosing how yours should load. For a single worked example that goes from an empty file to a merged pull request, follow [Writing an extension for the gallery](/extensions/writing-extensions/overview). To publish one in the gallery, follow [Submitting Extensions](/extensions/push-rules).
