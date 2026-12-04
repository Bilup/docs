---
title: 架构
sidebar_position: 2
---

# 架构

Bilup 看起来是一个应用，实际是两棵 React 树加一个运行时。scratch-gui 里的一次 webpack 构建产出编辑器、播放器、嵌入页、插件设置页和社区站点。编辑器是 React 加 Redux；项目本身待在 scratch-vm 里，由 GUI 驱动和镜像。本页是自上而下的地图。后面的页面会放大到组件、容器、状态、主题和插件。

## 构建产物和页面入口

webpack 配置为每个页面准备一个入口。每个入口对应自己的 HTML 文件，所有入口共享同一张 chunk 图。

| 入口 | HTML | 作用 |
| --- | --- | --- |
| `src/playground/editor.jsx` | `editor.html` | 编辑器 |
| `src/playground/community.jsx` | `index.html` | 站点根路径的社区 SPA |
| `src/playground/player.jsx` | `player.html` | 项目播放器 |
| `src/playground/fullscreen.jsx` | `fullscreen.html` | 全屏播放器 |
| `src/playground/embed.jsx` | `embed.html` | 嵌入播放器 |
| `src/playground/addon-settings.jsx` | `addons.html` | 插件设置页，在 iframe 中加载 |

社区包拥有 `index.html`，但 `/` 不会停在那里。`src/playground/community.jsx` 在挂载前检查路径：`/` 和 `/index.html` 会被替换为 `/editor.html`，`/project`（没有 id）会被替换为编辑器 URL，`/<id>/embed` 会被重定向到嵌入播放器。其余路径渲染站点。

## 页面外壳

`editor.jsx` 渲染 `src/playground/render-interface.jsx`。该文件定义 `Interface`，它绘制页面级外框（播放器首页的菜单栏、项目输入框、浏览器不受支持的弹窗），并从 `render-gui.jsx` 渲染编辑器 GUI。导出的组件只组合一次：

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

`AppStateHOC` 就是创建 Redux store 的地方。随后 `render-gui.jsx` 把编辑器默认值（`cloudHost`、`canUseCloud`、`enableCommunity`）提供给 GUI。

## GUI 和它的高阶组件链

编辑器的根是 `src/containers/gui.jsx`。它定义类 `GUI`、读取 `state.scratchGui.*` 的 `mapStateToProps`、包装 action creator 的 `mapDispatchToProps`，以及一个已连接组件。这个已连接的 GUI 再被一层高阶组件包起来：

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

每个高阶组件负责一件横切的事：本地化、崩溃边界、应用主题、全屏尺寸调整、字体加载、拉取和保存项目、`postMessage` 加载、项目标题、云变量，以及两个 VM 桥。`TWThemeManagerHOC` 来自 `src/containers/tw-theme-manager-hoc.jsx`，它刻意排在前面，好让图标在首次绘制前就换成正确颜色。

渲染出来的 `GUIComponent`（`src/components/gui/gui.jsx`）布置菜单栏、代码/造型/声音标签页、积木工作区、舞台、角色面板和所有弹窗。当 `isPlayerOnly` 被设置时，它只渲染舞台，播放器和嵌入页就是这样复用编辑器的。

## GUI 如何与 VM 交互

VM 只有一个实例。它在 `src/reducers/vm.js` 首次被导入时创建：

```js
const defaultVM = new VM();
defaultVM.setCompatibilityMode(true);
defaultVM.runtime.cloudOptions.limit = MAXIMUM_CLOUD_VARIABLES;
defaultVM.attachStorage(storage);
```

这个实例是 `vm` 切片的初始值，可以通过 `state.scratchGui.vm` 拿到。容器从不自己构造 VM，它们读取这个引用。

这条边界有三部分：

- **`vmManagerHOC`**（`src/lib/components/vm-manager-hoc.jsx`）挂上音频引擎（`scratch-audio`），设置 `window.vm`，应用语言区域，并调用 `vm.start()`。
- **舞台容器**（`src/containers/stage.jsx`）按当前舞台尺寸创建 `scratch-render` 渲染器，然后调用 `vm.attachRenderer`、`setVideoProvider(new VideoProvider())` 和 `attachV2BitmapAdapter`。如果 VM 已经有渲染器，它就复用。
- **`vmListenerHOC`**（`src/lib/components/vm-listener-hoc.jsx`）订阅 VM 事件（`PROJECT_CHANGED`、`TARGETS_UPDATE`、`MONITORS_UPDATE`、`PROJECT_RUN_START`、编译器事件等），并派发 Redux action。

在 VM 内部，`engine/runtime.js` 拥有目标和线程，`engine/sequencer.js` 推进它们，`compiler/compile.js` 把脚本变成 JavaScript。编译默认开启（`runtime.compilerOptions.enabled`）；在设置里关掉就回退到解释器。这个模型记录在[线程](/api-reference/threads)中。

```
UI event -> container -> Redux action or VM method
VM work  -> VM event  -> vmListenerHOC -> Redux action -> re-render
```

## Store

`AppStateHOC` 组合 `locales`、`scratchGui` 和 `scratchPaint`。它包住组合后的 reducer，让 `AddonHooks.appStateReducer` 能看到每个 action，挂上 `src/reducers/gui.js` 里的节流中间件，并把 store 暴露为 `window.ReduxStore`。`scratchGui` 树来自 `src/reducers/gui.js` 中的 `combineReducers`；[状态管理](/internals/state)列出了每个切片。

## 社区包

站点不挂在编辑器的 Redux 树里。`src/playground/community.jsx` 创建自己的 `BrowserRouter`、`react-intl` provider 和 `UserProvider`（`src/community/UserContext.jsx`），然后渲染 `src/community/App.jsx`。路由覆盖 `/explore`、`/project/:id`、`/users/:name`、`/mystuff`、`/wallet`、`/notifications`、`/news`、`/leaderboard`、`/credits` 和 `/admin`。API 调用经 `src/community/api.js` 发往 `https://api.bilup.org/api`，身份认证经 `src/lib/rotur/identity.js`。两个应用共享模块，不共享状态：主题和 Bilup Accounts 放在 `src/lib/` 里，两边都能用。

## 另请参阅

- [组件](/internals/components)
- [容器](/internals/containers)
- [状态管理](/internals/state)
- [主题](/internals/theming)
- [插件系统](/internals/addons-system)
- [项目结构](/contributing/project-structure)
