---
title: Packaging a project
sidebar_position: 24
---

The **Bilup Packager** turns a project into a standalone build that runs without the editor. You can produce a single HTML file, a ZIP, or a native application for Windows, macOS, or Linux. The packaged output embeds the Bilup runtime and compiler, so it runs at full speed with the settings you choose.

The packager is a separate web app at [packager.bilup.org](https://packager.bilup.org/). The editor can hand it the current project directly.

## Opening the packager

Choose **File → Package project** (`Ctrl+P`). The editor opens the packager and transfers the current project through a `postMessage` handshake; no file is written first.

You can also open the packager on its own and load a project there.

## Getting a project in

The packager accepts:

- A Scratch project ID or project URL.
- An uploaded `.sb3`, `.sb2`, `.sb`, or `project.json`.
- The current project from the editor.

Unshared Scratch projects cannot be loaded by ID. Download the `.sb3` and upload it instead.

## Outputs

| Output | Use |
| --- | --- |
| **HTML file** | One self-contained file you can host, embed, or open offline. |
| **ZIP** | The HTML and its assets as separate files. |
| **Electron** | A desktop application using the Electron runtime. |
| **NW.js** | A desktop application using NW.js. |
| **WKWebView** | A macOS wrapper using WKWebView. |

On macOS, the NW.js and WKWebView outputs cannot use a custom application icon. The other environments can.

Large binaries, such as the Electron runtime, are downloaded on demand and cached locally, so the first build of a desktop target takes longer than later ones.

## Runtime options

The packager exposes the same runtime controls as the editor:

- Frame rate and [custom FPS](/advanced/custom-fps).
- [Interpolation](/advanced/interpolation).
- [High Quality Pen](/advanced/high-quality-pen).
- [Custom stage size](/advanced/custom-stage-size).
- [Warp timer](/advanced/warp-timer).
- Compiler on or off.
- Cloud variable server.

It adds packager-only options:

- **Dynamic stage resize**, so the stage follows the window or fullscreen size.
- **Special cloud behaviours** for cloud variables with reserved names.
- A custom loading screen.
- On-screen controls.
- Compression and code protection.
- Custom icon, application name, and version.

The exact controls depend on the chosen output. Desktop targets expose icon and version fields; a plain HTML build does not.

## Using the packager from code

The engine is published as `@bilup/packager`. The Node API loads a project and then calls a builder for the target environment:

```js
const Packager = require('@bilup/packager');

const loadedProject = await Packager.loadProject(buffer, (type, a, b) => {
    console.log(type, a, b);
});

const packager = new Packager.Packager();
packager.project = loadedProject;
packager.options.turbo = true;

const result = await packager.package();
// result.data is a Uint8Array, result.type is "text/html" or "application/zip".
```

The API is documented as beta and may change between releases. The desktop app and the web packager use the same engine.

## Packaging versus sharing

These are different distribution paths:

- **Sharing** publishes the project on the Bilup community site. People play it in the browser player and the project page provides the surrounding page, comments, and statistics.
- **Packaging** produces a file or application you distribute yourself. It does not depend on the Bilup site, and the Bilup player chrome is not included.

A project can be both shared and packaged.

## Licensing and commercial use {#licensing-and-commercial-use}

Bilup's modifications are GPL-3.0. You can sell a game you made with Bilup, including a packaged build. Scratch's trademark and asset rules still apply: do not use Scratch branding in a way that suggests endorsement, and do not redistribute Scratch assets as your own.

## See also

- [Packager overview](/packager/overview) for the full option list
- [Editor integration](/packager/editor-integration)
- [Embedding a packaged project](/packager/embedding)
- [Offline packager](/packager/offline) and [commercial use](/packager/commercial-use)
- [Project management](/editor/project-management)
