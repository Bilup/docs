---
title: Components
sidebar_position: 3
---

# Components

scratch-gui splits its React code into two directories with different jobs: `src/components/` for presentation and `src/containers/` for wiring. This page describes the component side and the split between the two. The container side is covered in [Containers](/internals/containers).

## The container/component split

The rule is:

- A **component** (`src/components/`) renders UI from props. It does not import the store or the VM.
- A **container** (`src/containers/`) selects state, binds callbacks, and renders the matching component with those props.

The payoff is that a component can be driven by Redux in the editor, by a different container in the player, or by plain props in a test. It also gives you a clear answer when you add UI: if the change is visual, it goes in a component; if it needs state or the VM, it goes in a container.

## Two real examples

The controls in the stage header are split cleanly.

| File | Role |
| --- | --- |
| `src/components/controls/controls.jsx` | Function component. Receives `onGreenFlagClick`, `onStopAllClick`, `active`, `turbo`, and similar props. |
| `src/containers/controls.jsx` | Class component. Implements the click handlers, calls `vm.greenFlag()` and `vm.stopAll()`, and connects the component. |

The component imports its styles as a module and does no data fetching:

```js
import styles from './controls.css';
```

The container imports the component and maps the slices it needs:

```js
const mapStateToProps = state => ({
    isStarted: state.scratchGui.vmStatus.started,
    projectRunning: state.scratchGui.vmStatus.running,
    framerate: state.scratchGui.tw.framerate,
    interpolation: state.scratchGui.tw.interpolation,
    turbo: state.scratchGui.vmStatus.turbo
});
```

The stage follows the same shape at a larger scale. `src/components/stage/stage.jsx` exports `StageComponent`, which draws a `<canvas>` and forwards pointer events; it is not connected. `src/containers/stage.jsx` owns the WebGL renderer. It creates a `Renderer` if the VM does not already have one, calls `vm.attachRenderer`, and passes the canvas down. The heavy, stateful work sits in the container.

## Where the split is not strict

The directories describe responsibility, not a hard rule enforced by the build. Two exceptions matter:

- `src/components/menu-bar/menu-bar.jsx` is in `components/` but connects itself with `compose(injectIntl, ..., connect(...))`, because its menu model is tightly coupled to editor state.
- `src/components/gui/gui.jsx` imports containers (`Blocks`, `CostumeTab`, `SoundTab`, `StageWrapper`, `TargetPane`, `Watermark`) and holds local layout state with hooks such as `useState`. That local state (panel sizes, narrow-screen detection) is not worth putting in Redux.

What components avoid is reaching into the global store directly. When a component needs a value from Redux, a container supplies it.

## Anatomy of a component

A component is usually a folder with a `.jsx` file and a matching CSS module, for example `components/menu-bar/menu-bar.jsx` and `components/menu-bar/menu-bar.css`. The JSX imports the stylesheet:

```js
import styles from './menu-bar.css';
```

css-loader hashes and camelCases the class names, so `styles.menuBarItem` resolves to a unique generated name. This scopes styles to the component. For genuinely global CSS, see the notes in [Theming](/internals/theming).

User-visible text goes through react-intl:

```js
const messages = defineMessages({
    goTitle: {
        id: 'gui.controls.go',
        defaultMessage: 'Go',
        description: 'Green flag button title'
    }
});
```

Components also reuse small primitives such as `src/components/box/box.jsx`, which renders a `div` with `className` and passes the rest through.

## The main component tree

`src/components/gui/gui.jsx` is the root of the editor's presentation. It composes the major regions:

- `MenuBar` across the top.
- A `react-tabs` strip with three panels: `Blocks`, `CostumeTab`, and `SoundTab`.
- `StageWrapper`, which holds the stage canvas, and `TargetPane`, the sprite and stage list.
- The block palette footer with the search and add-extension buttons, and the `Watermark`.
- Modals and overlays, many of them lazy-loaded containers: `TWSettingsModal`, `TWGitModal`, `TWDebugger`, `TWRestorePointManager`, extension libraries, alerts, and cards. Most render only when their `...Visible` prop is true.

When `isPlayerOnly` is set, the same component renders the `StageWrapper` instead of the full editor. That is how the player and embed reuse the editor code.

## Naming hints

Many editor features are prefixed `tw-` (inherited from TurboWarp) or `mw-`/`bl-` (Bilup). For example `tw-settings-modal`, `mw-git-modal`, and `bl-project-assets-manager`. The prefix tells you the feature was added on top of the original Scratch components, not that it behaves differently.

## See also

- [Containers](/internals/containers)
- [Architecture](/internals/architecture)
- [State Management](/internals/state)
- [Theming](/internals/theming)
