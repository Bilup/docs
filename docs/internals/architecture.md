---
title: Architecture
sidebar_position: 2
---

# Architecture

Bilup looks like one application but is two React trees and a runtime. A single webpack build in scratch-gui produces the editor, the player, the embed, the addon settings page, and the community site. The editor is React plus Redux; the project itself lives in scratch-vm, which the GUI drives and mirrors. This page is the top-down map. Later pages zoom into components, containers, state, themes, and addons.

## Build output and page entry points

The webpack configuration has one entry per page. Each entry gets its own HTML file, and all of them share the same chunk graph.

| Entry | HTML | Role |
| --- | --- | --- |
| `src/playground/editor.jsx` | `editor.html` | The editor |
| `src/playground/community.jsx` | `index.html` | Community SPA at the site root |
| `src/playground/player.jsx` | `player.html` | Project player |
| `src/playground/fullscreen.jsx` | `fullscreen.html` | Full-screen player |
| `src/playground/embed.jsx` | `embed.html` | Embed player |
| `src/playground/addon-settings.jsx` | `addons.html` | Addon settings, loaded in an iframe |

The community bundle owns `index.html`, but `/` does not stay there. `src/playground/community.jsx` checks the path before mounting: `/` and `/index.html` are replaced with `/editor.html`, `/project` (no id) is replaced with an editor URL, and `/<id>/embed` is redirected to the embed player. Everything else renders the site.

## The page wrapper

`editor.jsx` renders `src/playground/render-interface.jsx`. That file defines `Interface`, which draws page-level chrome (a menu bar on the player home page, the project input, the unsupported-browser modal) and renders the editor GUI from `render-gui.jsx`. The exported component is composed once:

```js
const WrappedInterface = compose(
    AppStateHOC,
    LocalizationHOC,
    ErrorBoundaryHOC('TW Interface'),
    TWProjectMetaFetcherHOC,
    TWStateManagerHOC,
    TWPackagerIntegrationHOC
)(ConnectedInterface);
```

`AppStateHOC` is where the Redux store is created. `render-gui.jsx` then supplies the editor defaults (`cloudHost`, `canUseCloud`, `enableCommunity`) to the GUI.

## The GUI and its HOC chain

The root of the editor is `src/containers/gui.jsx`. It defines a class `GUI`, a `mapStateToProps` that reads `state.scratchGui.*`, a `mapDispatchToProps` that wraps action creators, and a connected component. The connected GUI is then wrapped in a stack of higher-order components:

```js
const WrappedGui = compose(
    LocalizationHOC,
    ErrorBoundaryHOC('Top Level App'),
    TWThemeManagerHOC,
    TWFullScreenResizerHOC,
    FontLoaderHOC,
    ProjectFetcherHOC,
    SB3PostMessageHOC,
    TitledHOC,
    ProjectSaverHOC,
    vmListenerHOC,
    vmManagerHOC,
    SBFileUploaderHOC,
    cloudManagerHOC
)(ConnectedGUI);
```

Each HOC owns one cross-cutting job: localization, the crash boundary, applying the theme, full-screen resizing, font loading, fetching and saving projects, `postMessage` loading, the project title, cloud variables, and the two VM bridges. `TWThemeManagerHOC` comes from `src/containers/tw-theme-manager-hoc.jsx` and is deliberately early so icons recolor before they first paint.

The rendered `GUIComponent` (`src/components/gui/gui.jsx`) lays out the menu bar, the code/costumes/sounds tabs, the blocks workspace, the stage, the target pane, and every modal. When `isPlayerOnly` is set, it renders the stage alone, which is how the player and embed reuse the editor.

## How the GUI talks to the VM

There is one VM instance. It is created when `src/reducers/vm.js` is first imported:

```js
const defaultVM = new VM();
defaultVM.setCompatibilityMode(true);
defaultVM.runtime.cloudOptions.limit = MAXIMUM_CLOUD_VARIABLES;
defaultVM.attachStorage(storage);
```

That instance is the initial value of the `vm` slice and is reachable as `state.scratchGui.vm`. Containers never construct a VM; they read this reference.

The boundary has three parts:

- **`vmManagerHOC`** (`src/lib/components/vm-manager-hoc.jsx`) attaches the audio engine (`scratch-audio`), sets `window.vm`, applies the locale, and calls `vm.start()`.
- **The stage container** (`src/containers/stage.jsx`) creates the `scratch-render` renderer at the current stage size, then calls `vm.attachRenderer`, `setVideoProvider(new VideoProvider())`, and `attachV2BitmapAdapter`. If the VM already has a renderer, it reuses it.
- **`vmListenerHOC`** (`src/lib/components/vm-listener-hoc.jsx`) subscribes to VM events (`PROJECT_CHANGED`, `TARGETS_UPDATE`, `MONITORS_UPDATE`, `PROJECT_RUN_START`, compiler events, and others) and dispatches Redux actions.

Inside the VM, `engine/runtime.js` owns the targets and threads, `engine/sequencer.js` steps them, and `compiler/compile.js` turns scripts into JavaScript. Compilation is on by default (`runtime.compilerOptions.enabled`); turning it off in settings falls back to the interpreter. The model is documented in [Threads](/api-reference/threads).

```
UI event -> container -> Redux action or VM method
VM work  -> VM event  -> vmListenerHOC -> Redux action -> re-render
```

## The store

`AppStateHOC` combines `locales`, `scratchGui`, and `scratchPaint`. It wraps the combined reducer so `AddonHooks.appStateReducer` sees every action, attaches the throttling middleware from `src/reducers/gui.js`, and exposes the store as `window.ReduxStore`. The `scratchGui` tree comes from `combineReducers` in `src/reducers/gui.js`; [State Management](/internals/state) lists every slice.

## The community bundle

The site is not mounted inside the editor's Redux tree. `src/playground/community.jsx` creates its own `BrowserRouter`, `react-intl` provider, and `UserProvider` (`src/community/UserContext.jsx`), then renders `src/community/App.jsx`. Routes cover `/explore`, `/project/:id`, `/users/:name`, `/mystuff`, `/wallet`, `/notifications`, `/news`, `/leaderboard`, `/credits`, and `/admin`. API calls go through `src/community/api.js` to `https://api.bilup.org/api`, and identity goes through `src/lib/rotur/identity.js`. The two apps share modules, not state: themes and Bilup Accounts live in `src/lib/` so both can use them.

## See also

- [Components](/internals/components)
- [Containers](/internals/containers)
- [State Management](/internals/state)
- [Theming](/internals/theming)
- [The Addons System](/internals/addons-system)
- [Project Structure](/contributing/project-structure)
