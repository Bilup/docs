---
title: Embedding
sidebar_position: 2
slug: /packager/embedding
---

# Embedding a packaged project

:::info
This page covers embedding the output of the [Bilup Packager](/packager/overview). To embed a
shared project without packaging it, see [Embedding](/advanced/embedding) instead.
:::

A packaged HTML build is a self-contained file. Host it anywhere you can serve files and put it in
an `<iframe>`:

```html
<iframe
  src="project.html"
  width="480"
  height="360"
  frameborder="0"
  scrolling="no"
  allow="autoplay; fullscreen; gamepad"
  allowfullscreen
></iframe>
```

The `src` depends on the environment you chose:

- `html`: the single generated `.html` file.
- `zip`: the `index.html` inside the zip, uploaded together with its assets. The packager's own
  help text recommends the zip only for publishing to a website; for chat or email, use plain
  HTML.
- `zip-one-asset`: the same `index.html`, with the project packed into one blob.

## Sizing

The packaged player scales the stage to fit the iframe while keeping the project's aspect ratio
(`resizeMode: 'preserve-ratio'`). If the iframe is too small, the stage shrinks; if the iframe's
aspect ratio differs, you get letterboxing in the background colour.

If you enabled on-screen controls (`controls.greenFlag`, `controls.stopAll`,
`controls.fullscreen`, `controls.pause`), the control bar is laid out above the stage and its height
is subtracted from the available area. Add that height to the iframe so the stage is not scaled
down. The bar is a single row of 2rem buttons.

For a stage that follows the iframe instead of scaling, use
[dynamic stage resize](/packager/dynamic-stage-resize) and size the iframe as you like. In that
mode the iframe dimensions become the stage dimensions, including very small ones, so guard against
degenerate sizes in the project.

## Serving and security

- Plain HTML works from `file://` and from any HTTP host.
- Zip output loads its assets and `script.js` as separate files, so serve the whole extracted
  folder and keep the relative paths intact.
- A packaged project runs unsandboxed relative to your page: it is a normal document in an iframe,
  not a sandboxed widget. If you do not control the project, host it on a separate origin.
- `allowfullscreen` is needed if you enabled the fullscreen control. `allow="autoplay"` avoids
  surprise when `autoplay` is on: browsers may still block sound until the user interacts.
- Cloud variables connect to the configured `cloudVariables.cloudHost`. Set `projectId` if you want
  builds to share a sync namespace with a published project.

Because the build is your file, embedding does not depend on the project being shared on Scratch,
unlike the [hosted embed player](/advanced/embedding).

## What not to do

Do not set `sandbox` without `allow-scripts` and `allow-same-origin` unless you have tested it: the
player stores data in `localStorage` and needs to run scripts. Do not rely on the iframe to isolate
a project you do not trust — package only code you have reviewed.

## See also

- [Packager overview](/packager/overview)
- [Embedding shared projects](/advanced/embedding)
- [Offline](/packager/offline)
