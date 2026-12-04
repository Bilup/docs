---
title: Overview
sidebar_position: 1
---

# Bilup Packager

The Bilup Packager converts one project into a distributable build. It is a project compiler, not
a player: it reads an `.sb3` (or `.sb2`, `.sb`, `project.json`), analyses it, and writes a new file
that contains the project plus the Bilup runtime.

It exists in four places, all backed by the same `@bilup/packager` package:

| Host | Location |
| --- | --- |
| Web app | [packager.bilup.org](https://packager.bilup.org/) |
| Editor window | **File → Package project** (`Ctrl+P`), see [editor integration](/packager/editor-integration) |
| Desktop app | The same menu item in Bilup Desktop, which bundles the packager |
| Node.js | `require('@bilup/packager')` |

## Inputs

The packager takes one project at a time:

- a Scratch project ID or project URL;
- an uploaded `.sb3`, `.sb2`, `.sb`, or `project.json`;
- the project currently open in the editor, transferred over `postMessage`.

A `project.json` has no assets attached. The packager downloads the assets it references before
packaging, so the first load of such a project takes longer. Unshared Scratch projects cannot be
fetched by ID; download the `.sb3` and upload it instead
([details](/advanced/unshared-projects)).

## Output environments

The environment is the `target` option. Zip-based targets return `application/zip`; `html` returns
`text/html`.

| Group | `target` | Notes |
| --- | --- | --- |
| Plain HTML | `html` | Single file, works from `file://` and from any host |
| Zip | `zip` | `index.html`, `script.js`, and project assets as separate files |
| Zip, one asset | `zip-one-asset` | Project and assets packed into a single blob; not recommended |
| Electron | `electron-win32`, `electron-win64`, `electron-win-arm`, `electron-mac`, `electron-linux64`, `electron-linux-arm32`, `electron-linux-arm64` | Download-based desktop build |
| NW.js | `nwjs-win32`, `nwjs-win64`, `nwjs-mac`, `nwjs-linux-x64` | Download-based desktop build |
| WKWebView | `webview-mac` | macOS only |

Desktop targets are not compiled locally. The packager downloads the matching Electron or NW.js
binary, validates it with a SHA-256 checksum, and caches it. In the browser the cache is an
IndexedDB database named `p4-large-assets`; under Node.js it is the folder
`node_modules/@bilup/packager/.packager-cache`. The first build for a given target is therefore slow
and later builds are fast.

One known limitation: macOS builds in the NW.js and WKWebView environments cannot set a custom
application icon and always use the default one.

## Options {#options}

Options are grouped in the packager UI and mirror the editor's runtime settings, so a build can
match what you tested. The engine's defaults live in `DEFAULT_OPTIONS` in
`src/packager/packager.js`.

### Shared with the editor

| Option key | Effect |
| --- | --- |
| `turbo` | Turbo mode: loops do not yield to redraw |
| `framerate` | Target frame rate, `30` by default |
| `interpolation` | Frame interpolation |
| `highQualityPen` | Higher pen resolution, less coordinate rounding |
| `maxClones` | Clone limit, `300` by default |
| `fencing` | Keep sprites inside the stage |
| `miscLimits` | Sound-effect and pen-size limits |
| `stageWidth`, `stageHeight` | Stage size, `480` x `360` by default |
| `compiler.enabled` | Use the JavaScript compiler |
| `compiler.warpTimer` | Warp timer for stuck loops |
| `cloudVariables.mode`, `cloudVariables.cloudHost` | Cloud variable transport and server |

### Packager-only

| Option key | Effect |
| --- | --- |
| `target` | Output environment |
| `resizeMode` | `preserve-ratio`, `stretch`, or `dynamic-resize` ([details](/packager/dynamic-stage-resize)) |
| `autoplay` | Start immediately instead of waiting for a click |
| `loadingScreen.progressBar`, `.text`, `.image`, `.imageMode` | Custom loading screen |
| `controls.greenFlag`, `.stopAll`, `.fullscreen`, `.pause` | On-screen controls, each `{enabled}` |
| `appearance.background`, `.foreground`, `.accent` | Player colours |
| `app.icon`, `app.packageName`, `app.version`, `app.windowTitle` | Application metadata for desktop targets |
| `app.windowMode`, `app.escapeBehavior`, `app.windowControls` | Initial window behaviour |
| `cloudVariables.specialCloudBehaviors` | Reserved cloud variable names ([details](/packager/special-cloud-behaviors)) |
| `cloudVariables.unsafeCloudBehaviors` | Adds `eval` and other unsafe behaviours |
| `obfuscateJS`, `precompileScripts`, `removeProjectData`, `antiTamper` | Code protection; the UI groups them into Off / Low / Medium / High |
| `encryptProjectData` | XOR-encrypt the embedded project data |
| `extensions`, `bakeExtensions` | Custom extension URLs and whether to embed them |
| `chunks.gamepad`, `chunks.pointerlock` | Extra browser features for the player |
| `cursor.type`, `cursor.custom`, `cursor.center` | Cursor handling |
| `projectId` | ID used for cloud sync and local cloud storage |
| `username` | Username reported by the sensing block; `#` becomes a random digit |
| `closeWhenStopped` | Close the window when every script stops |
| `stripElectron` | Remove unused files from Electron builds |
| `maxTextureDimension` | Raise the maximum vector costume resolution |

Protection is layered and partial. The packager's own help text is explicit: obfuscation hides
logic from casual reading, and encryption stops casual inspection because the key travels in the
same file. High protection removes block logic from the output but requires the compiler and an
`.sb3` input.

## Node.js API

The package is published as `@bilup/packager` and is still beta. Pin an exact version:

```bash
npm install --save-exact @bilup/packager
```

The module is Node-only; it is not built for browsers. Load a project once, then create a packager
per build. A `Packager` instance is single-use.

```js
const fs = require('fs');
const Packager = require('@bilup/packager');

// Load the project. Accepts Buffer, Uint8Array, or ArrayBuffer.
const projectData = fs.readFileSync('project.sb3');
const loadedProject = await Packager.loadProject(projectData, (type, a, b) => {
    // type is a stage name such as "assets" or "compress"
    console.log(type, a, b);
});

const packager = new Packager.Packager();
packager.project = loadedProject;

// Change only the options you need; never replace the whole object.
packager.options.target = 'electron-win64';
packager.options.app.icon = new Packager.Image('image/png', fs.readFileSync('icon.png'));
packager.options.app.packageName = 'my-project';

const result = await packager.package();
// result.filename: suggested file name, not sanitised
// result.type:     "text/html" or "application/zip"
// result.data:     Uint8Array
fs.writeFileSync(result.filename, result.data);
```

Progress for zip creation and large downloads is reported through a small
`addEventListener`-shaped shim, not a real `EventTarget`:

```js
packager.addEventListener('zip-progress', ({detail}) => console.log(detail.progress));
packager.addEventListener('large-asset-fetch', ({detail}) => console.log(detail.asset));
```

`packager.abort()` stops a build. `Packager.usesUnsafeOptions(options)` tells you whether the
current options would trigger the unsafe warning. Because the API is beta, read the changelog
before upgrading; the module is released alongside Bilup Desktop about once a month.

## See also

- [Editor integration](/packager/editor-integration)
- [Embedding](/packager/embedding)
- [Offline](/packager/offline)
- [Commercial use](/packager/commercial-use)
- [Packaging a project](/editor/packaging)
