---
slug: /
title: Bilup Documentation
hide_table_of_contents: true
---

# Bilup Documentation

Bilup is a Scratch modification built on TurboWarp. It keeps the Scratch editor and adds a compiler that turns blocks into JavaScript, a large set of addons and themes, a project packager, a debugger, git version control, live collaboration, and a community site with accounts.

The editor and the community ship from one build. You can use Bilup entirely in the browser at [com.bilup.org](https://com.bilup.org/) with no account and no install; sign in with Bilup Accounts when you want to publish projects, follow other people, and sync settings across devices.

## Start here

- [Introduction](/getting-started/introduction) — what Bilup is and who it is for.
- [Installation](/getting-started/installation) — web, desktop app, or packaged build.
- [Quick start](/getting-started/quick-start) — build and run a first project.
- [Editor tour](/getting-started/editor-tour) — every region of the editor, with links to its reference page.

## Coming from Scratch or TurboWarp

- [Migrating from Scratch](/getting-started/migrating-from-scratch) — what stays the same and what is new.
- [Migrating from TurboWarp](/getting-started/migrating-from-turbowarp) — what Bilup adds on top of TurboWarp.

## Editor

The [editor reference](/editor/interface) covers the interface, the [menu bar](/editor/menu-bar), the [workspace](/editor/workspace), the [blocks palette](/editor/blocks-palette), [sprites](/editor/sprites), [costumes](/editor/costumes), [sounds](/editor/sounds), and the [stage](/editor/stage). The rest of the section covers features that are not in stock Scratch: [settings](/editor/settings), [themes](/editor/themes), [addons](/editor/addons), [custom blocks](/editor/custom-blocks), [git](/editor/git), [live collaboration](/editor/collaboration), the [debugger](/editor/debugger), [bookmarks](/editor/bookmarks), the [variable manager](/editor/variable-manager), and [packaging](/editor/packaging).

## Blocks

[Blocks overview](/blocks/overview) explains block shapes, the palette, and how categories map to pages. Each category has its own reference: [Motion](/blocks/motion), [Looks](/blocks/looks), [Sound](/blocks/sound), [Events](/blocks/events), [Control](/blocks/control), [Sensing](/blocks/sensing), [Operators](/blocks/operators), [Variables and lists](/blocks/variables), and [My Blocks](/blocks/my-blocks). Blocks that stock Scratch does not have are collected in [Bilup extras](/blocks/bilup-extras).

## Extensions

[Extensions overview](/extensions/overview) covers loading, sandboxing, and the built-in library. Individual pages cover [Pen](/extensions/pen), [Music](/extensions/music), [Video Sensing](/extensions/video-sensing), [Text to Speech](/extensions/text-to-speech), [Translate](/extensions/translate), the hardware extensions, [Bilup Blocks](/extensions/bilup-blocks), [Patching](/extensions/patching), and [custom extensions](/extensions/custom-extension).

## Advanced

[Advanced](/advanced/javascript) collects the settings and runtime options that change how a project runs: [custom FPS](/advanced/custom-fps), [interpolation](/advanced/interpolation), [high quality pen](/advanced/high-quality-pen), [custom stage size](/advanced/custom-stage-size), [infinite clones](/advanced/infinite-clones), [remove fencing](/advanced/remove-fencing), [remove limits](/advanced/remove-limits), the [warp timer](/advanced/warp-timer), and [disabling the compiler](/advanced/disable-compiler). It also covers [cloud variables](/advanced/cloud-variables), [embedding](/advanced/embedding), [URL parameters](/advanced/url-parameters), and [CORS](/advanced/cors).

## Packager

[Packager overview](/packager/overview) turns a project into a standalone HTML page, an Electron app, an NW.js app, or a WKWebView bundle, either from [packager.bilup.org](https://packager.bilup.org/) or from **File → Package project** in the editor.

## Building extensions

[Building extensions](/building-extensions/introduction) is the developer guide: block registration, inputs, hats, async blocks, sandboxed and unsandboxed extensions, and the compatibility and sharing rules.

## API and internals

The [API reference](/api-reference/overview) documents the VM, runtime, threads, and the extension, addon, and GUI APIs. [Internals](/internals/overview) explains the architecture, containers, state, and theming for people working on Bilup itself.

## Related sites

- [Bilup editor and community](https://com.bilup.org/)
- [Packager](https://packager.bilup.org/)
- [Desktop app](https://desktop.bilup.org/)
- [Extension gallery](https://extensions.bilup.org/)
- [Marketing site](https://www.bilup.org/)
- [Bilup on GitHub](https://github.com/Bilup)
- [These docs on GitHub](https://github.com/Bilup/docs)

Bilup is free and open source under GPL-3.0 for its own modifications, and is not affiliated with the Scratch Team or MIT. Questions can go to support@bilup.org.
