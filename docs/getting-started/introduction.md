---
title: Introduction
sidebar_position: 1
---

# Introduction

Bilup is a Scratch modification built on TurboWarp, which itself is a fork of Scratch 3. Projects use the same blocks, sprites, costumes, sounds, and stage, and the same `.sb3` file format as Scratch. On top of that base, Bilup adds a compiler, editor tooling, and a community platform.

The editor and the community site are one application at [com.bilup.org](https://com.bilup.org/). You can open it and start building with no account and nothing to install. An account is only needed for the online side: publishing, following, and the rest of the community features.

## What Bilup adds

- **A compiler.** Blocks are translated to JavaScript, so most projects run faster than with the standard Scratch interpreter. See [Disable compiler](/advanced/disable-compiler) if you need to compare behavior.
- **Control over the runtime.** You can raise the frame rate above 30 FPS and replace the 480x360 stage with your own size. See [Custom FPS](/advanced/custom-fps) and [Custom stage size](/advanced/custom-stage-size).
- **Themes and addons.** Built-in light, dark, midnight, and high-contrast themes, fully custom themes, and a translucent **Frosted Glass** theme with its own settings page. Addons change how the editor and player behave. See [Themes](/editor/themes) and [Addons](/editor/addons).
- **Full Chinese localisation.** The editor interface and these documentation pages are available in Simplified Chinese (zh-CN) and Traditional Chinese (zh-TW), as well as English.
- **Live collaboration.** Several people can edit one project at the same time, with presence, cursors, and chat. It uses WebRTC with a signalling server; the default is a public server, and the connection settings include a **Peer host** field so a school or lab can point at its own. See [Live collaboration](/editor/collaboration).
- **Git version control.** Every project can carry its own repository, including history, branches, diffs, and remotes. Repositories can be hosted on [git.bilup.org](https://git.bilup.org/) through Bilup Accounts Git, or on any generic git remote. See [Git](/editor/git).
- **An extension gallery.** Built-in extensions such as Pen, Music, and Bilup Blocks, plus community extensions from [extensions.bilup.org](https://extensions.bilup.org/) that you can browse from inside the editor. See [Extensions overview](/extensions/overview).
- **A packager.** It turns one project into a standalone web page or desktop application. See the [Packager](/packager/overview).
- **A desktop app.** The same editor with native file handling, multiple windows, an offline library, a built-in packager, and automatic updates. See [Installation](/getting-started/installation).
- **Editor tools.** A debugger, [restore points](/editor/restore-points) and autosave, a variable manager, a find bar, and workspace bookmarks. The **Tools** menu also holds a **Performance Profiler**, a **Project Assets Manager**, a **Simple Project Analyzer**, and a **ToDo** list. These are addons; see [Addons](/editor/addons).
- **Bilup Nova.** Optional AI assistance: you connect your own API key from a supported provider, and use it to help edit blocks and generate simple backdrops and sprite appearances. The feature set is described on the [Bilup website](https://www.bilup.org/).

## Bilup Accounts

Bilup Accounts is the sign-in used across the site. Signing in enables **Save to Bilup** and publishing, following other users, notifications, the wallet with its daily rewards and cosmetics, and syncing your editor settings across devices. It is separate from a Scratch account. You do not need it to build, run, or save `.sb3` files locally. See [Project management](/editor/project-management).

## Who this is for

These docs serve three kinds of reader:

- If you are **coming from Scratch**, everything you know still applies. Start with [Migrating from Scratch](/getting-started/migrating-from-scratch) and the [Quick start](/getting-started/quick-start).
- If you are **coming from TurboWarp**, the editor will feel familiar; [Migrating from TurboWarp](/getting-started/migrating-from-turbowarp) covers what Bilup adds and what changes.
- If you are an **advanced user or developer**, Bilup exposes the runtime through JavaScript, custom extensions, and a documented API. See [JavaScript](/advanced/javascript), [Building extensions](/building-extensions/introduction), and the [API reference](/api-reference/overview).

## Next steps

- [Installation](/getting-started/installation): use Bilup on the web, as a desktop app, or through the packager.
- [Quick start](/getting-started/quick-start): build a first project.
- [Editor tour](/getting-started/editor-tour): learn where everything is.

## See also

- [Editor interface](/editor/interface)
- [Migrating from Scratch](/getting-started/migrating-from-scratch)
- [Migrating from TurboWarp](/getting-started/migrating-from-turbowarp)
