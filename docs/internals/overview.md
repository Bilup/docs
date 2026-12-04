---
title: Internals Overview
sidebar_position: 1
---

# Internals

This section explains how the Bilup editor is built: the React and Redux architecture of scratch-gui, how the top-level component is composed, how the app talks to the virtual machine, how state is managed, how themes are applied, and how the addon system works.

It is the companion to [Contributing](/contributing/overview). Contributing tells you how to check out, build, and change the code. Internals tells you how the code is put together so those changes make sense.

This is developer-facing material. If you only want to use the editor, you do not need any of it.

## Scope

Almost everything here is about **scratch-gui**, because that is where the interface, the Redux store, the theme engine, and the addon framework live. The runtime and compiler live in scratch-vm and are covered separately in the [API Reference](/api-reference/overview). Where scratch-gui talks to the VM, that boundary is described in [Architecture](/internals/architecture).

Bilup is a fork of TurboWarp, which is a fork of Scratch. Much of the structure here is inherited from Scratch and TurboWarp. The pages say where Bilup adds its own layers: the community site, Bilup Accounts, the window system, custom themes, and Frosted Glass.

## What each package owns

| Package | Owns |
| --- | --- |
| `scratch-gui` | Editor UI, Redux store, addons, themes, community SPA, build entry points |
| `scratch-vm` | Runtime, targets, blocks, threads, compiler, extension loader |
| `scratch-render` | WebGL stage: sprites, pen, collision queries |
| `scratch-blocks` | Block workspace and palette (a Blockly fork) |
| `scratch-paint` | Costume and backdrop editor, with its own Redux reducer |
| `scratch-audio` | Sound playback and audio effects |

You can read `scratch-gui` on its own. The VM and renderer arrive as dependencies from GitHub branches, so a UI change does not require the sibling checkouts. Changing engine behaviour does; see [Project Structure](/contributing/project-structure).

## How to read the code

Start at the entry point for the page you care about. `src/playground/editor.jsx` is the editor, `src/playground/community.jsx` is the site, and `src/playground/embed.jsx` is the embed player. Each one mounts a small tree of higher-order components around a connected root.

Two conventions apply almost everywhere:

- Files under `src/components/` render UI from props. Files under `src/containers/` connect those components to Redux and to the VM. The top-level GUI is the main exception: `src/components/gui/gui.jsx` composes containers itself.
- State is read as `state.scratchGui.<slice>`. Only `locales` and `scratchPaint` sit outside that slice.

Both conventions are described in [Components](/internals/components) and [Containers](/internals/containers), with real files as examples.

## The pages

1. [Architecture](/internals/architecture) covers the big picture: React plus Redux, the two HOC stacks, the bridge to the VM, and the separately built community bundle.
2. [Components](/internals/components) describes the presentation components and the container/component split.
3. [Containers](/internals/containers) explains the container pattern that connects components to Redux.
4. [State Management](/internals/state) lists the reducers in `src/reducers/` and how selectors, action creators, and middleware fit together.
5. [Theming](/internals/theming) covers how a `Theme` becomes CSS custom properties, how block colours are applied, and how Frosted Glass hooks into the same pipeline.
6. [The Addons System](/internals/addons-system) covers the addon manifest, the settings store, the runtime, and the window system.

## What is not covered

The user-facing behaviour of these subsystems belongs in the editor section: [Addons](/editor/addons), [Themes](/editor/themes), [Settings](/editor/settings), [Git](/editor/git), and [Live Collaboration](/editor/collaboration). The VM's public API is documented in the [API Reference](/api-reference/overview), including [Threads](/api-reference/threads) and the [VM API](/api-reference/vm-api).

The community backend (`api/`) and Bilup Accounts (`accounts-api/`) are Go services with their own READMEs. This section describes how the frontend calls them, not how they are deployed.

## See also

- [Contributing Overview](/contributing/overview)
- [Project Structure](/contributing/project-structure)
- [API Reference](/api-reference/overview)
