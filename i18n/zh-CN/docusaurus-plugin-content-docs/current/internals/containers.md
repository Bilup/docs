---
title: 容器
sidebar_position: 4
---

# 容器模式

容器是把展示[组件](/internals/components)连接到 Redux store 和虚拟机的层。容器选取组件需要的状态，绑定它该派发的 action creator，并把这些作为 props 渲染给组件。本页描述这个模式，并用真实容器做例子。

## 容器为什么存在

展示组件把一切当作 props 接收，对 Redux 一无所知。这让它们可复用、可测试，但总得有东西喂给它们正确的 props。那个东西就是容器。它待在 `src/containers/` 里，每个已连接组件一个文件，`react-redux` 的 `connect` 就在这里使用。

这个拆分让你不改组件就能改变状态的存储方式，也能通过不同的包装，用不同数据（编辑器、播放器、测试）渲染同一个组件。

## 一个最小容器

`src/containers/turbo-mode.jsx` 是个紧凑的例子。它从 store 读取 turbo 状态，暴露一个调用 VM 的切换函数，并把两者交给它的子节点：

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

两个要素：

- **`mapStateToProps`** 选取状态切片。编辑器状态的读取形式是 `state.scratchGui.<slice>`。它在每次 store 变化时运行，容器在选中的 props 变化时重新渲染。
- **`mapDispatchToProps`**（`connect` 的第二个参数）把 action creator 绑定到 `dispatch`。没有东西要派发时，它返回空对象，如上所示。

注意 VM 和其他值一样是从状态里读出来的。它是保存在 `vm` 切片里的稳定对象引用，所以容器用 `state.scratchGui.vm` 拿到它，而不是导入单例。

## 在更大的容器里选取和派发

`src/containers/controls.jsx` 展示了常见的分工：容器实现点击处理函数、调用 VM，并映射组件要显示的运行时标志。

```js
handleGreenFlagClick (e) {
    e.preventDefault();
    if (!this.props.isStarted) {
        this.props.vm.start();
    }
    this.props.vm.greenFlag();
}
```

它的 `mapStateToProps` 读取 `vmStatus` 和 `tw`，`render` 把普通回调传给 `ControlsComponent`。组件永远看不到 `dispatch`。

顶层容器 `src/containers/gui.jsx` 从状态派生出许多 props，常把嵌套切片压成布尔值：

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

它的 `mapDispatchToProps` 包装导入的 action creator，好让组件收到普通回调：

```js
const mapDispatchToProps = dispatch => ({
    onSetStageSize: stageSize => dispatch(setStageSize(stageSize)),
    openSettingsModal: () => dispatch(openSettingsModal())
    // ...
});
```

模式总是一样的：从拥有该切片的 reducer 里导入 action creator，包装它，把回调传下去。

## 选择器和 reducer 放在一起

与其到处读取原始状态形状，reducer 文件导出选择器函数，好让派生逻辑只待在一个地方。`gui.jsx` 从 `src/reducers/project-state.js` 导入 `getIsError` 和 `getIsShowingProject`，并用 `state.scratchGui.projectState.loadingState` 调用它们。action creator 也以同样方式从拥有该切片的 reducer 导出。完整列表见[状态管理](/internals/state)。

## 容器作为高阶组件

有些容器不是简单的 `connect` 包装。`src/containers/blocks.jsx` 在自己的类外面组合了几个包装：

```js
export default injectIntl(errorBoundaryHOC('Blocks')(
    connect(
        mapStateToProps,
        mapDispatchToProps
    )(LoadScratchBlocksHOC(Blocks))
));
```

每个包装加一种行为：翻译、错误边界、积木库的懒加载。编辑器的顶层组件也是这样构建的，本地化、主题、项目拉取和 VM 桥都组合在已连接 GUI 外面。这一组合在[架构](/internals/architecture)中描述。

上面的 `TurboMode` 是一个相关思路：渲染 prop 容器，把回调和状态提供给你给的任意子函数，而不是渲染一个固定组件。

## 实用规则

- 从 `state.scratchGui.vm` 读取 VM；不要创建第二个实例。
- 派生值放在 `mapStateToProps` 里，不要放在组件状态里，除非那个值纯粹是本地布局。
- 组件只需要静态 props 时，不要为它加容器；直接导入组件。
- 记住 `mapStateToProps` 在每次派发时都会运行。store 已经用 `redux-throttle` 对高频更新做了节流（见[状态管理](/internals/state)），所以让选择器保持轻量。

## 另请参阅

- [组件](/internals/components)
- [状态管理](/internals/state)
- [架构](/internals/architecture)
