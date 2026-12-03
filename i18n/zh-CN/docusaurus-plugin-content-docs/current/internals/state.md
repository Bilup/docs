---
title: 状态管理
sidebar_position: 5
---

# 状态管理

编辑器把界面状态放在一个 Redux store 里。项目本身不在 store 里：VM 拥有目标、积木和变量，store 保存界面需要的切片，加上 VM 引用。本页列出 `src/reducers/` 中的真实 reducer，并说明 action creator、选择器和中间件如何在它们周围配合。

## Store 形状

store 在 `src/lib/components/app-state-hoc.jsx` 中由三个 reducer 创建：

| 键 | Reducer | 保存 |
| --- | --- | --- |
| `scratchGui` | `src/reducers/gui.js` | 编辑器状态树 |
| `locales` | `src/reducers/locales.js` | `locale`、`messages`、`messagesByLocale`、`isRtl` |
| `scratchPaint` | `src/lib/tw-scratch-paint.js` | 绘画编辑器自己的 reducer，从 scratch-paint 重新导出 |

编辑器碰到的几乎一切都在 `scratchGui` 下面。这个切片在 `src/reducers/gui.js` 中用 `combineReducers` 组装，每个文件一个子 reducer。读取状态就是 `state.scratchGui.<slice>`；绘画状态是例外。

## Reducer 列表

下面每一条都是真实组合进 `scratchGui` 的切片。

| 切片 | 文件 | 保存什么 |
| --- | --- | --- |
| `projectState` | `project-state.js` | `loadingState`、`projectId`、`projectData`、`error` |
| `projectTitle` | `project-title.js` | 项目名称 |
| `projectChanged` | `project-changed.js` | 是否有未保存的改动 |
| `vm` | `vm.js` | 唯一的 VM 实例 |
| `vmStatus` | `vm-status.js` | `running`、`started`、`turbo` |
| `tw` | `tw.js` | 运行时选项：帧率、插值、编译器选项、云、尺寸 |
| `targets` | `targets.js` | `sprites`、`stage`、高亮的目标 |
| `hoveredTarget` | `hovered-target.js` | 拖放的悬停状态 |
| `monitors` | `monitors.js` | 变量和列表监视器 |
| `monitorLayout` | `monitor-layout.js` | 监视器位置 |
| `mode` | `mode.js` | `isPlayerOnly`、`isFullScreen`、`isEmbedded`、`hasEverEnteredEditor` |
| `editorTab` | `editor-tab.js` | `activeTabIndex` |
| `stageSize` | `stage-size.js` | 小舞台或大舞台 |
| `customStageSize` | `custom-stage-size.js` | 自定义舞台的宽和高 |
| `workspaceMetrics` | `workspace-metrics.js` | 每个目标的工作区滚动和缩放 |
| `toolbox` | `toolbox.js` | 生成的积木面板 XML |
| `modals` | `modals.js` | 哪个弹窗开着，每个弹窗一个布尔值 |
| `menus` | `menus.js` | 哪个菜单栏下拉菜单开着 |
| `cards` | `cards.js` | 教程卡片组 |
| `alerts` | `alerts.js` | 警告队列 |
| `toast` | `toast.js` | 短暂提示消息 |
| `connectionModal` | `connection-modal.js` | 硬件连接对话框 |
| `colorPicker` | `color-picker.js` | 取色器状态 |
| `micIndicator` | `mic-indicator.js` | 麦克风音量 |
| `customProcedures` | `custom-procedures.js` | 自定义积木编辑器 |
| `blockDrag` | `block-drag.js` | 正在进行的积木拖拽 |
| `assetDrag` | `asset-drag.js` | 正在进行的造型或声音拖拽 |
| `restoreDeletion` | `restore-deletion.js` | “恢复已删除”动作 |
| `timeTravel` | `time-travel.js` | 时间旅行年份（`NOW`、`2020` 以及那些玩笑变体） |
| `theme` | `theme.js` | `{theme}`，其中 `theme` 是一个 `Theme` 实例 |
| `mwProjectTheme` | `mw-project-theme.js` | 提示应用项目内嵌的主题 |
| `fontsLoaded` | `fonts-loaded.js` | 主题字体是否加载完成 |
| `timeout` | `timeout.js` | 共享的超时辅助器 |
| `shortcuts` | `shortcuts.js` | 自定义键盘快捷键 |
| `rotur` | `rotur.js` | Bilup Accounts 资料：`status`、`username`、`avatarUrl` |
| `collaboration` | `collaboration.js` | 房间、连接状态、参与者 |

有两种形状容易搞错。当前主题是 `state.scratchGui.theme.theme`，因为该切片把对象包在 `theme` 键里。VM 是 `vm` 切片的初始值，只在 `vm.js` 中创建一次；它是引用，不是可序列化的数据。

## Action creator 和选择器

每个 reducer 文件遵循一个约定：定义 action 类型常量，定义 reducer，把 reducer 作为默认导出，并导出它的 action creator（有时还有选择器和 `initialState`）。例如 `theme.js` 导出 `setTheme`，`vm.js` 导出 `setVM`，`modals.js` 为每个弹窗导出一对，如 `openSettingsModal` / `closeSettingsModal`，外加一个通用的 `closeModal`。

选择器是普通函数，接收一个切片值，而不是整个状态。`src/reducers/project-state.js` 导出 `getIsLoading`、`getIsError`、`getIsShowingProject` 等辅助函数，全部接收 `loadingState`。容器用 `state.scratchGui.projectState.loadingState` 调用它们。

容器直接导入这些东西。`mapStateToProps` 读取切片或调用选择器，`mapDispatchToProps` 包装 action creator，好让组件收到普通回调。见[容器](/internals/containers)。

## 初始状态和渲染模式

`gui.js` 导出 `guiInitialState` 以及一组转换它的辅助函数：

- `initPlayer` 设置 `mode.isPlayerOnly`。
- `initFullScreen` 设置 `mode.isFullScreen`。
- `initEmbedded` 设置 `mode.isEmbedded` 和 `isPlayerOnly`。
- `initTelemetryModal` 和 `initTutorialCard` 在启动时打开指定弹窗或卡片组。

`AppStateHOC` 在创建 store 之前应用这些，所以同一批 reducer 支撑完整编辑器、播放器或嵌入页，主要差别在 `mode`。

## 中间件

`gui.js` 导出 `guiMiddleware`：

```js
const guiMiddleware = compose(applyMiddleware(throttle(300, {leading: true, trailing: true})));
```

它用 `redux-throttle` 合并快速重复的 action，避免高频 VM 更新压垮 React。`AppStateHOC` 还包住组合后的 reducer，让插件系统看到每个 action（`AddonHooks.appStateReducer`），并把 store 暴露为 `window.ReduxStore`，供调试和插件使用。

## 另请参阅

- [容器](/internals/containers)
- [架构](/internals/architecture)
- [主题](/internals/theming)
- [插件系统](/internals/addons-system)
