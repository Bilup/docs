---
title: GUI API
sidebar_position: 3
---

`scratch-gui` is the React application that renders the Bilup editor and player (and also
serves the community site). Its package entry point, `scratch-gui/src/index.js`, exports the
pieces you need to mount the editor or a player in your own React app.

For most embedding you do not need this. If you only want to show a project on a page, use the
[packager](/packager/overview) or an [embed iframe](/advanced/embedding). Reach for the GUI API
when you are building your own React host around the editor.

## What the package exports

```js
import GUI, {
    AppStateHOC,
    setAppElement,
    guiReducers,
    guiInitialState,
    guiMiddleware,
    initEmbedded,
    initPlayer,
    initFullScreen,
    initLocale,
    localesInitialState,
    remixProject,
    setFullScreen,
    setPlayer
} from 'scratch-gui';
```

- `GUI` (default export): the top-level editor component (`containers/gui.jsx`), already
  connected to the store and wrapped in the top-level error boundary.
- `AppStateHOC`: a higher-order component that creates the Redux store and wraps your component
  in `Provider` and the connected `IntlProvider`. It takes an optional second argument,
  `localesOnly`, that provides locale state alone. It also reads the `isPlayerOnly`,
  `isFullScreen`, `isEmbedded` and `showTelemetryModal` props to build the initial state.
- `setAppElement`: re-exported from `react-modal`; call it with your app's root element so modals
  attach correctly for accessibility.
- `guiReducers`, `guiInitialState`, `guiMiddleware`: the Redux reducer map (`locales`,
  `scratchGui`, `scratchPaint`), the initial state, and the middleware. Use these if you build
  the store yourself instead of relying on `AppStateHOC`.
- `localesInitialState`, `initLocale`: locale state and a helper to set the active locale on a
  state object.
- `initPlayer`, `initFullScreen`, `initEmbedded`: helpers that adjust an initial state to start
  in player-only, full-screen, or embedded mode.
- `setPlayer(isPlayerOnly)`, `setFullScreen(isFullScreen)`: Redux action creators to switch modes
  at runtime.
- `remixProject`: Redux action creator that puts the project into a remixed state.

## Minimal editor

```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import GUI, {AppStateHOC, setAppElement} from 'scratch-gui';

const WrappedGUI = AppStateHOC(GUI);

const appTarget = document.getElementById('app');
setAppElement(appTarget);

ReactDOM.render(<WrappedGUI />, appTarget);
```

## Player only

`AppStateHOC` turns those props into initial state, and dispatches the matching action when they
change after mount. Start in player mode like this:

```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import GUI, {AppStateHOC} from 'scratch-gui';

const WrappedGUI = AppStateHOC(GUI);

ReactDOM.render(<WrappedGUI isPlayerOnly projectId="0" />, document.getElementById('app'));
```

`GUI` also takes `assetHost`, `cloudHost`, `projectHost`, `projectId`, `projectTitle`,
`isScratchDesktop`, `activeTabIndex`, `customShortcuts`, and the `onVmInit`, `onProjectLoaded`,
`onUpdateProjectId`, `onStorageInit` callbacks.

## Getting at the VM

The editor's VM is created once in `scratch-gui/src/reducers/vm.js` and stored in Redux as
`state.scratchGui.vm`; you do not pass one in. That module also attaches the storage layer, sets
compatibility mode, and applies Bilup's locale fix so extension blocks are translated.

In a running build the VM is exposed on `window.vm`, set by
`src/lib/components/vm-manager-hoc.jsx` when the manager mounts with an uninitialised VM. The
Redux store is on `window.ReduxStore`, set by `src/lib/components/app-state-hoc.jsx`. See the
[overview](/api-reference/overview) for using those from the console.

## Advanced

`AppStateHOC` composes the providers so the rest of the tree can assume they exist; if you skip
it you must supply the Redux store (built from `guiReducers` / `guiMiddleware`), the locale data,
and a modal root yourself. The `initEmbedded` / `initPlayer` / `initFullScreen` helpers only
adjust the initial state; switching modes after mount uses the `setPlayer` and `setFullScreen`
actions.

## See also

- [VM API](/api-reference/vm-api)
- [Internals: components](/internals/components) and [containers](/internals/containers)
- [Internals: state](/internals/state) for the Redux layout
- [Embedding](/advanced/embedding)
