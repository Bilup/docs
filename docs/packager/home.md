---
title: Bilup Packager
slug: /packager/
hide_table_of_contents: true
---

# Bilup Packager

The Bilup Packager turns a Scratch or Bilup project into a file you can ship: one HTML file, a
zip for a website, or a desktop application for Windows, macOS, or Linux. The output bundles the
Bilup runtime, so it runs without the editor and without the Bilup website.

The engine is the `@bilup/packager` package. It runs in the browser at
[packager.bilup.org](https://packager.bilup.org/), inside a window in the Bilup editor, inside
Bilup Desktop, and as a Node.js module.

## Ways to open it

| Where | How |
| --- | --- |
| Web | Open [packager.bilup.org](https://packager.bilup.org/) and load a project. |
| Editor | Choose **File → Package project** (`Ctrl+P`). The current project is sent straight over. |
| Desktop app | The same menu item in Bilup Desktop, using the bundled copy of the packager. |
| Node.js | `require('@bilup/packager')` and drive the engine yourself. |

## What it accepts

- A Scratch project ID or project URL.
- An uploaded `.sb3`, `.sb2`, `.sb`, or `project.json`.
- The project currently open in the editor.

## What it produces

| Environment | `target` value | Output |
| --- | --- | --- |
| Plain HTML | `html` | One self-contained `.html` file |
| Zip | `zip` | A zip containing `index.html`, `script.js`, and assets |
| Zip, single asset | `zip-one-asset` | A zip with the project packed as one blob |
| Electron | `electron-win32`, `electron-win64`, `electron-win-arm`, `electron-mac`, `electron-linux64`, `electron-linux-arm32`, `electron-linux-arm64` | A zip containing a runnable desktop application |
| NW.js | `nwjs-win32`, `nwjs-win64`, `nwjs-mac`, `nwjs-linux-x64` | A zip containing a runnable desktop application |
| WKWebView | `webview-mac` | A macOS application bundle |

## Getting started

- [Overview](/packager/overview): inputs, options, and the Node.js API in one place.
- [Editor integration](/packager/editor-integration): what **Package project** sends.
- [Embedding](/packager/embedding): put the HTML output on your own page.
- [Dynamic stage resize](/packager/dynamic-stage-resize) and
  [special cloud behaviors](/packager/special-cloud-behaviors): two packager-only runtime features.
- [Offline](/packager/offline): packaging without a working connection to `com.bilup.org`.
- [Commercial use](/packager/commercial-use): licensing when you sell a build.

The packager shares its runtime options with the editor, so a project that behaves one way in the
editor behaves the same way in the build as long as the options match. See the
[option tables](/packager/overview#options) for the exact mapping.
