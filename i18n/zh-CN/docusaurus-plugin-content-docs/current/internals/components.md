---
title: 组件
sidebar_position: 3
---

# 组件

scratch-gui 把 React 代码分到两个职责不同的目录：`src/components/` 负责展示，`src/containers/` 负责接线。本页描述组件这一侧，以及两者的分工。容器那一侧在[容器](/internals/containers)中介绍。

## 容器/组件拆分

规则是：

- **组件**（`src/components/`）根据 props 渲染 UI。它不导入 store，也不导入 VM。
- **容器**（`src/containers/`）选取状态、绑定回调，并用这些 props 渲染对应的组件。

好处是同一个组件可以由编辑器里的 Redux 驱动，由播放器里的另一个容器驱动，或者在测试里用普通 props 驱动。它还在你添加 UI 时给出清晰答案：如果改动是视觉的，放进组件；如果需要状态或 VM，放进容器。

## 两个真实例子

舞台头部的控制按钮拆得很干净。

| 文件 | 作用 |
| --- | --- |
| `src/components/controls/controls.jsx` | 函数组件。接收 `onGreenFlagClick`、`onStopAllClick`、`active`、`turbo` 等 props。 |
| `src/containers/controls.jsx` | 类组件。实现点击处理函数，调用 `vm.greenFlag()` 和 `vm.stopAll()`，并连接组件。 |

组件以模块方式导入自己的样式，不做任何数据获取：

```js
import styles from './controls.css';
```

容器导入组件，并映射它需要的切片：

```js
const mapStateToProps = state => ({
    isStarted: state.scratchGui.vmStatus.started,
    projectRunning: state.scratchGui.vmStatus.running,
    framerate: state.scratchGui.tw.framerate,
    interpolation: state.scratchGui.tw.interpolation,
    turbo: state.scratchGui.vmStatus.turbo
});
```

舞台在更大的尺度上遵循同样的形状。`src/components/stage/stage.jsx` 导出 `StageComponent`，它绘制一个 `<canvas>` 并转发指针事件；它没有被连接。`src/containers/stage.jsx` 拥有 WebGL 渲染器。如果 VM 还没有渲染器，它就创建一个 `Renderer`，调用 `vm.attachRenderer`，并把画布传下去。重活和有状态的工作待在容器里。

## 拆分不严格的地方

这两个目录描述的是职责，不是构建时强制的硬规则。有两个例外值得注意：

- `src/components/menu-bar/menu-bar.jsx` 在 `components/` 里，却用 `compose(injectIntl, ..., connect(...))` 自己连接，因为它的菜单模型和编辑器状态绑得很紧。
- `src/components/gui/gui.jsx` 导入容器（`Blocks`、`CostumeTab`、`SoundTab`、`StageWrapper`、`TargetPane`、`Watermark`），并用 `useState` 这类 hook 保存本地布局状态。这些本地状态（面板尺寸、窄屏检测）不值得放进 Redux。

组件避免的是直接伸手去拿全局 store。当组件需要 Redux 里的值时，由容器提供。

## 一个组件的结构

一个组件通常是一个文件夹，里面有一个 `.jsx` 文件和一个配套的 CSS module，例如 `components/menu-bar/menu-bar.jsx` 和 `components/menu-bar/menu-bar.css`。JSX 导入样式表：

```js
import styles from './menu-bar.css';
```

css-loader 会把类名哈希并转成驼峰，所以 `styles.menuBarItem` 解析成一个唯一的生成名。这样就把样式限制在组件内。真正需要全局 CSS 时，见[主题](/internals/theming)里的说明。

用户可见的文本都走 react-intl：

```js
const messages = defineMessages({
    goTitle: {
        id: 'gui.controls.go',
        defaultMessage: 'Go',
        description: 'Green flag button title'
    }
});
```

组件还复用一些小基础件，例如 `src/components/box/box.jsx`，它渲染一个带 `className` 的 `div`，其余 props 原样传下去。

## 主组件树

`src/components/gui/gui.jsx` 是编辑器展示层的根。它组合了主要区域：

- 顶部横贯的 `MenuBar`。
- 一条 `react-tabs` 标签栏，含三个面板：`Blocks`、`CostumeTab` 和 `SoundTab`。
- 装舞台画布的 `StageWrapper`，以及角色和舞台列表 `TargetPane`。
- 积木面板底部，带搜索和添加扩展按钮，以及 `Watermark`。
- 弹窗和浮层，其中许多是懒加载容器：`TWSettingsModal`、`TWGitModal`、`TWDebugger`、`TWRestorePointManager`、扩展库、警告和卡片。大多数只在对应的 `...Visible` prop 为 true 时渲染。

当 `isPlayerOnly` 被设置时，同一个组件渲染 `StageWrapper` 而不是完整编辑器。播放器和嵌入页就是这样复用编辑器代码。

## 命名提示

许多编辑器功能带 `tw-` 前缀（继承自 TurboWarp）或 `mw-`/`bl-` 前缀（Bilup）。例如 `tw-settings-modal`、`mw-git-modal` 和 `bl-project-assets-manager`。前缀说明该功能是在原始 Scratch 组件之上加出来的，并不表示它行为不同。

## 另请参阅

- [容器](/internals/containers)
- [架构](/internals/architecture)
- [状态管理](/internals/state)
- [主题](/internals/theming)
