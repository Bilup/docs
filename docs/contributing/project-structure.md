---
title: Project Structure
sidebar_position: 2
---

# Project Structure

Bilup is a multi-repository workspace. Each package is its own Git checkout, placed as a sibling in one parent directory so it can be linked. The parent directory is not a repository itself, and there is no workspace manifest.

```
bilup/
├── scratch-gui/       # editor + community site (one webpack build)
├── scratch-vm/        # runtime, blocks, compiler
├── scratch-render/    # WebGL stage renderer
├── scratch-paint/     # costume and backdrop editor
├── scratch-blocks/    # block workspace (Blockly fork)
├── extensions/        # extension gallery
├── packager/          # standalone project packager
├── desktop/           # Electron desktop app
├── desktop-extras/    # PeerJS signalling CLI for LAN collaboration
├── website/           # marketing site
├── api/               # community backend (Go)
├── accounts-api/      # Bilup Accounts backend (Go)
└── docs/              # this documentation site
```

## The packages

- **scratch-gui** implements the interface, the Redux store, the addons, the theme engine, and the community site. It is where most work happens. A single webpack build produces every page.
- **scratch-vm** runs projects. It holds the block definitions (`src/blocks/`), the extensions (`src/extensions/`), the runtime (`src/engine/`), and the compiler (`src/compiler/`).
- **scratch-render** draws the stage: sprites, pen, text bubbles, and collision queries. Overlays such as variable monitors are drawn by scratch-gui, not scratch-render.
- **scratch-blocks** is the block palette and workspace. Edits under its `core/` directory require a Closure recompile; see [Building and Running](/contributing/building-running).
- **scratch-paint** is the costume and backdrop editor. It has its own reducer, mounted as `scratchPaint`.
- **desktop** wraps the editor in Electron, adds native file handling, and bundles the library and extensions for offline use.

Sound playback comes from `scratch-audio`, which is a dependency rather than a sibling checkout here. The same is true of `scratch-parser` and `@bilup/scratch-storage`.

## Inside scratch-gui

```
scratch-gui/src/
├── components/    # presentation React components (foo/foo.jsx + foo.css)
├── containers/    # Redux-connected wrappers around components
├── reducers/      # Redux reducers, one file per slice
├── lib/           # service layer, HOCs, themes, persistence
├── addons/        # addon framework, settings store, window system
├── community/     # the community single-page app
├── playground/    # webpack entry points
├── css/           # global styles
├── generated/     # generated files
├── examples/      # example integrations
└── index.js       # public exports for the library build
```

- `components/` holds UI. Each component is usually a folder with a `.jsx` and a matching CSS module.
- `containers/` connects components to Redux and the VM. See [The Container Pattern](/internals/containers).
- `reducers/` is the Redux state. See [State Management](/internals/state).
- `lib/` holds the higher-order components (`lib/components/`), the theme engine (`lib/themes/`), project persistence (`lib/persistence/`), collaboration (`lib/collaboration/`), git (`lib/git/`), and the Bilup layers `lib/community/` and `lib/rotur/`.
- `addons/` is the addon framework. See [The Addons System](/internals/addons-system).

## Build entry points

The webpack configuration defines one entry per page. Each produces an HTML file in `build/`:

| Entry | Output | Purpose |
| --- | --- | --- |
| `src/playground/editor.jsx` | `editor.html` | Editor |
| `src/playground/community.jsx` | `index.html` | Community site at the root |
| `src/playground/player.jsx` | `player.html` | Player |
| `src/playground/fullscreen.jsx` | `fullscreen.html` | Full-screen player |
| `src/playground/embed.jsx` | `embed.html` | Embed player |
| `src/playground/addon-settings.jsx` | `addons.html` | Addon settings in an iframe |

A production build also emits `dist/scratch-gui.js`, a UMD library built from `src/index.js`. That entry exports the default `GUI`, `AppStateHOC`, the reducers, and the mode helpers, for embedding the editor in another app.

Routing is part of the build contract. The dev server rewrites `/` and `/editor` to `editor.html` and `/embed` to `embed.html`. In production the community bundle handles `/` by redirecting to `/editor.html`. The `functions/` directory holds Cloudflare Pages Functions used for routing and middleware on the deployed site.

## How packages link

During development the engine packages can come from npm-style GitHub dependencies or from local checkouts. `scratch-gui` points at branches such as `github:Bilup/scratch-vm#develop-builds`, so a fresh install works without siblings.

To use local copies, run the link script from `scratch-gui`:

```bash
pnpm run link
```

The script itself runs:

```bash
npm link scratch-vm scratch-blocks scratch-render scratch-paint
```

That means npm must also be available in a pnpm checkout. The packages must be siblings with exactly those directory names. If a later install resets the links, run the script again.

## The Bilup-only services

Two backends are not Scratch or TurboWarp code:

- **api** is the community backend: accounts, projects, comments, notifications, settings sync. It stores data as flat JSON, uses Cloudflare R2 for project blobs, and uses Gitea at `git.bilup.org` for repositories, forks, and pull requests. The frontend calls it at `https://api.bilup.org/api`.
- **accounts-api** is Bilup Accounts at `accounts.bilup.org`, based on Rotur: profiles, avatars, tokens, permissions, daily rewards, cosmetics, and gifts. Social calls go to `https://api.accounts.bilup.org`.

You do not need either running to work on the editor. They matter when you work on the community site or account features. Their own READMEs document setup.

## See also

- [Building and Running](/contributing/building-running)
- [Internals Overview](/internals/overview)
- [Deploying](/contributing/deploying)
