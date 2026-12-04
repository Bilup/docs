---
title: Migrating from TurboWarp
sidebar_position: 6
---

# Migrating from TurboWarp

Bilup is built on TurboWarp, so the editor will feel familiar. The compiler, the addon system, custom frame rates, custom stage sizes, interpolation, high-quality pen, and the packager all carry over. Projects are the same `.sb3` format, so a TurboWarp project opens through **File**, then **Load from your computer** without conversion.

What differs is the platform around the editor: accounts, community, git hosting, and collaboration.

## At a glance

| Area | TurboWarp | Bilup |
| --- | --- | --- |
| Editor | Browser and desktop | One build with the community site |
| Compiler and addons | Yes | Yes, the same addon set and compiler |
| Community and accounts | No built-in community | Bilup Accounts, publishing, following, comments, wallet, notifications |
| Version control | Not built in | Git in the editor, with repositories on git.bilup.org |
| Live collaboration | Not built in | Rooms with presence, cursors, and chat |
| Extensions | Extension library and custom URLs | The same, plus the Bilup Extension Gallery |
| Chinese localisation | Editor translations | Editor, docs, and desktop in Simplified and Traditional Chinese |
| Desktop app | Yes | Yes, with Bilup-specific extras |

## Community and accounts

The editor and the community site ship from one build, so browsing projects, opening the editor, and publishing all happen on [com.bilup.org](https://com.bilup.org/). Sign in with Bilup Accounts to save a project to your account with **Save to Bilup**, publish it, follow other users, receive notifications, and use the wallet with its daily rewards and cosmetics. Your editor settings sync across devices while you are signed in.

You still need no account to build, run, package, or save locally. See [Project management](/editor/project-management).

## Git on git.bilup.org

Bilup puts a git repository inside the project file. The **Tools** menu opens version control with Changes, History, Branches, Diff, Remote, Bilup Accounts Git, and Readme views. A generic remote works with any git host. **Bilup Accounts Git** hosts repositories on [git.bilup.org](https://git.bilup.org/), so you can create, push, and clone public or private repositories with your Bilup Accounts sign-in instead of a separate token. See [Git](/editor/git).

## Live collaboration

Create or join a room from **Tools**, then **Live Collaboration**. The host relays edits, and participants see each other's presence, cursors, and chat. Private rooms queue join requests for the host to approve, and the host can kick participants. Collaboration is alpha; keep restore points or a copy.

The connection settings include a **Peer host** field, which lets a school or lab run its own signalling server instead of using the public default. See [Collaboration](/editor/collaboration).

## Extensions

Built-in extensions and custom extension URLs remain. On top of them, Bilup runs an extension gallery at [extensions.bilup.org](https://extensions.bilup.org/), reachable from the Bilup Extension Gallery entry in the editor's extension library. Gallery extensions are community-contributed and unsandboxed; the editor warns you before loading them. See [Extensions overview](/extensions/overview).

## Chinese localisation

Bilup provides full Simplified Chinese (zh-CN) and Traditional Chinese (zh-TW) translations of the editor, and these docs are published in both languages as well as English. You can change the interface language in [settings](/editor/settings).

## Bilup tools and settings

The **Tools** menu adds a debugger, variable manager, project assets manager, simple project analyzer, performance profiler, ToDo list, and terminal alongside git and collaboration. Settings has pages for Version Control, Variable Manager, and Cloud Service, and the appearance options include the Frosted Glass theme. See [Addons](/editor/addons), [Themes](/editor/themes), and [Settings](/editor/settings).

## Desktop extras

The Bilup desktop app (version 2.1.2) bundles the library and extensions for offline use and adds native `.sb3`, `.sb2`, and `.sb` handling, multiple windows, a built-in packager, crash reporting, and an update checker. It is available from [desktop.bilup.org](https://desktop.bilup.org/). See [Installation](/getting-started/installation).

## What to know before switching

- **Links may still point at turbowarp.org.** Older TurboWarp docs, addon pages, and credits use `turbowarp.org` addresses. Bilup's editor and docs are on `bilup.org`; use [com.bilup.org](https://com.bilup.org/) and [docs.bilup.org](https://docs.bilup.org/).
- **Choose your cloud server.** The default is `wss://clouddata.turbowarp.org`, the same server TurboWarp uses. You can change it in Cloud Service settings or with the `cloud_host` parameter. See [Cloud variables](/advanced/cloud-variables).
- **Accounts are separate.** Bilup Accounts is its own sign-in; neither a Scratch account nor any TurboWarp profile carries over.
- **Projects move both ways within the shared feature set.** A TurboWarp `.sb3` opens in Bilup. Going back, keep to blocks and extensions that both editors support; the community, Bilup Accounts, git hosting, and live collaboration have no TurboWarp equivalent.

## What stays the same

- The blocks, the compiler, and runtime behavior. See [Blocks overview](/blocks/overview).
- [Custom FPS](/advanced/custom-fps), [custom stage size](/advanced/custom-stage-size), [high quality pen](/advanced/high-quality-pen), [interpolation](/advanced/interpolation), and [remove limits](/advanced/remove-limits).
- The [Packager](/packager/overview) and [URL parameters](/advanced/url-parameters), [embedding](/advanced/embedding), and [cloud variables](/advanced/cloud-variables).

## See also

- [Introduction](/getting-started/introduction)
- [Editor tour](/getting-started/editor-tour)
- [Migrating from Scratch](/getting-started/migrating-from-scratch)
