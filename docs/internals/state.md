---
title: State Management
sidebar_position: 5
---

# State Management

The editor keeps its interface state in one Redux store. The project itself is not in the store: the VM owns targets, blocks, and variables, and the store holds the slices the interface needs plus the VM reference. This page lists the real reducers in `src/reducers/` and explains how action creators, selectors, and middleware fit around them.

## Store shape

The store is created in `src/lib/components/app-state-hoc.jsx` from three reducers:

| Key | Reducer | Holds |
| --- | --- | --- |
| `scratchGui` | `src/reducers/gui.js` | The editor state tree |
| `locales` | `src/reducers/locales.js` | `locale`, `messages`, `messagesByLocale`, `isRtl` |
| `scratchPaint` | `src/lib/tw-scratch-paint.js` | The paint editor's own reducer, re-exported from scratch-paint |

Almost everything the editor touches is under `scratchGui`. That slice is assembled with `combineReducers` in `src/reducers/gui.js`, one child reducer per file. Reading state means `state.scratchGui.<slice>`; the paint state is the exception.

## The reducers

Every entry below is a real slice combined into `scratchGui`.

| Slice | File | What it holds |
| --- | --- | --- |
| `projectState` | `project-state.js` | `loadingState`, `projectId`, `projectData`, `error` |
| `projectTitle` | `project-title.js` | The project name |
| `projectChanged` | `project-changed.js` | Whether there are unsaved changes |
| `vm` | `vm.js` | The single VM instance |
| `vmStatus` | `vm-status.js` | `running`, `started`, `turbo` |
| `tw` | `tw.js` | Runtime options: framerate, interpolation, compiler options, cloud, dimensions |
| `targets` | `targets.js` | `sprites`, `stage`, highlighted target |
| `hoveredTarget` | `hovered-target.js` | Hover state for drag and drop |
| `monitors` | `monitors.js` | Variable and list monitors |
| `monitorLayout` | `monitor-layout.js` | Monitor positions |
| `mode` | `mode.js` | `isPlayerOnly`, `isFullScreen`, `isEmbedded`, `hasEverEnteredEditor` |
| `editorTab` | `editor-tab.js` | `activeTabIndex` |
| `stageSize` | `stage-size.js` | Small or large stage |
| `customStageSize` | `custom-stage-size.js` | Width and height of a custom stage |
| `workspaceMetrics` | `workspace-metrics.js` | Workspace scroll and zoom per target |
| `toolbox` | `toolbox.js` | Generated palette XML |
| `modals` | `modals.js` | Which modal is open, one boolean per modal |
| `menus` | `menus.js` | Which menu-bar dropdown is open |
| `cards` | `cards.js` | Tutorial card deck |
| `alerts` | `alerts.js` | Alert queue |
| `toast` | `toast.js` | Transient toast messages |
| `connectionModal` | `connection-modal.js` | Hardware connection dialog |
| `colorPicker` | `color-picker.js` | Eyedropper state |
| `micIndicator` | `mic-indicator.js` | Microphone level |
| `customProcedures` | `custom-procedures.js` | The custom block editor |
| `blockDrag` | `block-drag.js` | A block drag in progress |
| `assetDrag` | `asset-drag.js` | A costume or sound drag in progress |
| `restoreDeletion` | `restore-deletion.js` | The "restore deleted" action |
| `timeTravel` | `time-travel.js` | The time-travel year (`NOW`, `2020`, and the joke variants) |
| `theme` | `theme.js` | `{theme}`, where `theme` is a `Theme` instance |
| `mwProjectTheme` | `mw-project-theme.js` | Prompt for a theme embedded in a project |
| `fontsLoaded` | `fonts-loaded.js` | Whether theme fonts finished loading |
| `timeout` | `timeout.js` | Shared timeout helper |
| `shortcuts` | `shortcuts.js` | Custom keyboard shortcuts |
| `rotur` | `rotur.js` | Bilup Accounts profile: `status`, `username`, `avatarUrl` |
| `collaboration` | `collaboration.js` | Room, connection state, participants |

Two shapes are easy to get wrong. The current theme is `state.scratchGui.theme.theme` because the slice wraps the object in a `theme` key. The VM is the initial value of the `vm` slice, created once in `vm.js`; it is a reference, not serializable data.

## Action creators and selectors

Each reducer file follows one convention: define action-type constants, define the reducer, export the reducer as default, and export its action creators (and sometimes selectors and `initialState`). For example `theme.js` exports `setTheme`, `vm.js` exports `setVM`, and `modals.js` exports one pair per modal such as `openSettingsModal` / `closeSettingsModal` plus a generic `closeModal`.

Selectors are plain functions that take a slice value, not the whole state. `src/reducers/project-state.js` exports `getIsLoading`, `getIsError`, `getIsShowingProject`, and similar helpers, all taking `loadingState`. Containers call them with `state.scratchGui.projectState.loadingState`.

Containers import these directly. `mapStateToProps` reads slices or calls a selector, and `mapDispatchToProps` wraps an action creator so the component receives a plain callback. See [Containers](/internals/containers).

## Initial state and render modes

`gui.js` exports `guiInitialState` plus helpers that transform it:

- `initPlayer` sets `mode.isPlayerOnly`.
- `initFullScreen` sets `mode.isFullScreen`.
- `initEmbedded` sets `mode.isEmbedded` and `isPlayerOnly`.
- `initTelemetryModal` and `initTutorialCard` open a specific modal or card deck at boot.

`AppStateHOC` applies these before creating the store, so the same reducers back the full editor, the player, or an embed, differing mainly in `mode`.

## Middleware

`gui.js` exports `guiMiddleware`:

```js
const guiMiddleware = compose(applyMiddleware(throttle(300, {leading: true, trailing: true})));
```

It uses `redux-throttle` to coalesce rapidly repeated actions, which keeps high-frequency VM updates from overwhelming React. `AppStateHOC` also wraps the combined reducer so the addon system sees every action (`AddonHooks.appStateReducer`), and exposes the store as `window.ReduxStore` for debugging and addons.

## See also

- [Containers](/internals/containers)
- [Architecture](/internals/architecture)
- [Theming](/internals/theming)
- [The Addons System](/internals/addons-system)
