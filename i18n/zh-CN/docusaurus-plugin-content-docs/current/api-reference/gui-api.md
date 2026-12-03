---
title: GUI API
sidebar_position: 3
---

`scratch-gui` 是渲染 Bilup 编辑器和播放器（同时托管社区站点）的 React 应用。它的包入口
`scratch-gui/src/index.js` 导出在你自己的 React 应用里挂载编辑器或播放器所需的部件。

大多数嵌入场景你不需要它。如果你只想在页面上展示一个项目，用[打包器](/packager/overview)或
[嵌入 iframe](/advanced/embedding)。当你要围绕编辑器构建自己的 React 宿主时，才需要 GUI API。

## 包导出了什么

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

- `GUI`（默认导出）：顶层编辑器组件（`containers/gui.jsx`），已经连接 store，并包在顶层错误
  边界里。
- `AppStateHOC`：一个高阶组件，创建 Redux store，并把你的组件包进 `Provider` 和已连接的
  `IntlProvider`。它接受可选的第二个参数 `localesOnly`，只提供语言状态。它还会读取
  `isPlayerOnly`、`isFullScreen`、`isEmbedded` 和 `showTelemetryModal` 这些 prop 来构建初始
  状态。
- `setAppElement`：从 `react-modal` 再导出；用你应用的根元素调用它，让模态框能正确挂载以获得
  无障碍支持。
- `guiReducers`、`guiInitialState`、`guiMiddleware`：Redux reducer 映射表
  （`locales`、`scratchGui`、`scratchPaint`）、初始状态和中间件。如果你自己构建 store 而不依赖
  `AppStateHOC`，就用这些。
- `localesInitialState`、`initLocale`：语言状态，以及在一个状态对象上设置当前语言的助手。
- `initPlayer`、`initFullScreen`、`initEmbedded`：调整初始状态以仅播放器、全屏或嵌入模式启动的
  助手。
- `setPlayer(isPlayerOnly)`、`setFullScreen(isFullScreen)`：在运行期切换模式的 Redux action
  creator。
- `remixProject`：把项目置为改编状态的 Redux action creator。

## 最小编辑器

```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import GUI, {AppStateHOC, setAppElement} from 'scratch-gui';

const WrappedGUI = AppStateHOC(GUI);

const appTarget = document.getElementById('app');
setAppElement(appTarget);

ReactDOM.render(<WrappedGUI />, appTarget);
```

## 仅播放器

`AppStateHOC` 会把这些 prop 变成初始状态，并在挂载后它们变化时分发匹配的 action。这样以播放器
模式启动：

```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import GUI, {AppStateHOC} from 'scratch-gui';

const WrappedGUI = AppStateHOC(GUI);

ReactDOM.render(<WrappedGUI isPlayerOnly projectId="0" />, document.getElementById('app'));
```

`GUI` 还接受 `assetHost`、`cloudHost`、`projectHost`、`projectId`、`projectTitle`、
`isScratchDesktop`、`activeTabIndex`、`customShortcuts`，以及 `onVmInit`、`onProjectLoaded`、
`onUpdateProjectId`、`onStorageInit` 回调。

## 拿到 VM

编辑器的 VM 在 `scratch-gui/src/reducers/vm.js` 中创建一次，并以 `state.scratchGui.vm` 存进
Redux；你不传入。那个模块还挂载存储层、设置兼容模式，并应用 Bilup 的语言修复，使扩展积木被
翻译。

在运行中的构建里，VM 暴露在 `window.vm` 上，由 `src/lib/components/vm-manager-hoc.jsx` 在
管理器以一个未初始化的 VM 挂载时设置。Redux store 在 `window.ReduxStore` 上，由
`src/lib/components/app-state-hoc.jsx` 设置。从控制台使用它们的方法见[总览](/api-reference/overview)。

## 进阶

`AppStateHOC` 组合这些 provider，让树的其余部分可以假定它们存在；如果你跳过它，就必须自己
提供 Redux store（用 `guiReducers` / `guiMiddleware` 构建）、语言数据和模态框根节点。
`initEmbedded` / `initPlayer` / `initFullScreen` 助手只调整初始状态；挂载后切换模式用的是
`setPlayer` 和 `setFullScreen` action。

## 另见

- [VM API](/api-reference/vm-api)
- [内部原理：组件](/internals/components)和[容器](/internals/containers)
- [内部原理：状态](/internals/state)，Redux 布局
- [嵌入](/advanced/embedding)
