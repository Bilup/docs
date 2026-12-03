---
title: Containers
sidebar_position: 4
---

# The Container Pattern

Containers are the layer that connects presentation [Components](/internals/components) to the Redux store and to the virtual machine. A container selects the state a component needs, binds the action creators it should dispatch, and renders the component with those as props. This page describes the pattern and uses real containers as examples.

## Why containers exist

Presentation components take everything as props and know nothing about Redux. That keeps them reusable and testable, but something has to feed them the right props. That something is the container. It lives in `src/containers/`, one file per connected component, and it is where `react-redux`'s `connect` is used.

The split lets you change how state is stored without touching the component, and render the same component with different data (editor, player, tests) by wrapping it differently.

## A minimal container

`src/containers/turbo-mode.jsx` is a compact example. It reads turbo state from the store, exposes a toggle that calls into the VM, and hands both to its child:

```js
import {connect} from 'react-redux';

class TurboMode extends React.Component {
    toggleTurboMode () {
        this.props.vm.setTurboMode(!this.props.turboMode);
    }
    render () {
        const {children, vm, ...props} = this.props;
        return this.props.children(this.toggleTurboMode, props);
    }
}

const mapStateToProps = state => ({
    vm: state.scratchGui.vm,
    turboMode: state.scratchGui.vmStatus.turbo
});

export default connect(
    mapStateToProps,
    () => ({}) // omit dispatch prop
)(TurboMode);
```

The two ingredients:

- **`mapStateToProps`** selects slices of state. Editor state is read from `state.scratchGui.<slice>`. It runs on every store change, and the container re-renders when its selected props change.
- **`mapDispatchToProps`** (the second argument to `connect`) binds action creators to `dispatch`. When there is nothing to dispatch, it returns an empty object, as above.

Note that the VM is read from state like any other value. It is a stable object reference kept in the `vm` slice, so containers reach it with `state.scratchGui.vm` rather than importing a singleton.

## Selecting and dispatching in a larger container

`src/containers/controls.jsx` shows the usual division: the container implements the click handlers, calls the VM, and maps the runtime flags the component displays.

```js
handleGreenFlagClick (e) {
    e.preventDefault();
    if (!this.props.isStarted) {
        this.props.vm.start();
    }
    this.props.vm.greenFlag();
}
```

Its `mapStateToProps` reads `vmStatus` and `tw`, and its `render` passes plain callbacks to `ControlsComponent`. The component never sees `dispatch`.

The top-level container, `src/containers/gui.jsx`, derives many props from state, often flattening nested slices into booleans:

```js
const mapStateToProps = state => ({
    activeTabIndex: state.scratchGui.editorTab.activeTabIndex,
    blocksTabVisible: state.scratchGui.editorTab.activeTabIndex === BLOCKS_TAB_INDEX,
    costumeLibraryVisible: state.scratchGui.modals.costumeLibrary,
    isFullScreen: state.scratchGui.mode.isFullScreen || state.scratchGui.mode.isEmbedded,
    vm: state.scratchGui.vm
    // ...
});
```

Its `mapDispatchToProps` wraps imported action creators so the component receives plain callbacks:

```js
const mapDispatchToProps = dispatch => ({
    onSetStageSize: stageSize => dispatch(setStageSize(stageSize)),
    openSettingsModal: () => dispatch(openSettingsModal())
    // ...
});
```

The pattern is always the same: import the action creator from the reducer that owns the slice, wrap it, and pass a callback down.

## Selectors live with reducers

Rather than reading raw state shape everywhere, reducer files export selector functions so the derivation logic lives in one place. `gui.jsx` imports `getIsError` and `getIsShowingProject` from `src/reducers/project-state.js` and calls them with `state.scratchGui.projectState.loadingState`. Action creators are exported the same way, from the reducer that owns the slice. See [State Management](/internals/state) for the full list.

## Containers as higher-order components

Some containers are not simple `connect` wrappers. `src/containers/blocks.jsx` composes several wrappers around its class:

```js
export default injectIntl(errorBoundaryHOC('Blocks')(
    connect(
        mapStateToProps,
        mapDispatchToProps
    )(LoadScratchBlocksHOC(Blocks))
));
```

Each wrapper adds one behaviour: translations, an error boundary, lazy loading of the blocks library. The editor's top component is built the same way, with localization, theming, project fetching, and the VM bridges composed around the connected GUI. That composition is described in [Architecture](/internals/architecture).

`TurboMode` above is a related idea: a render-prop container that supplies a callback and state to whatever child function you give it, instead of rendering a fixed component.

## Practical rules

- Read the VM from `state.scratchGui.vm`; do not create a second instance.
- Keep derived values in `mapStateToProps`, not in component state, unless the value is purely local layout.
- Do not add a container for a component that only needs static props; import the component directly.
- Remember that `mapStateToProps` runs on every dispatch. The store already throttles high-frequency updates with `redux-throttle` (see [State Management](/internals/state)), so keep selectors cheap.

## See also

- [Components](/internals/components)
- [State Management](/internals/state)
- [Architecture](/internals/architecture)
