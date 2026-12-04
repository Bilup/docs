---
title: 狀態管理
sidebar_position: 5
---

# 狀態管理

編輯器把介面狀態放在一個 Redux store 裡。專案本身不在 store 裡：VM 擁有目標、積木和變數，store 保存介面需要的切片，加上 VM 引用。本頁列出 `src/reducers/` 中的真實 reducer，並說明 action creator、選擇器和中介軟體如何在它們周圍配合。

## Store 形狀

store 在 `src/lib/components/app-state-hoc.jsx` 中由三個 reducer 建立：

| 鍵 | Reducer | 保存 |
| --- | --- | --- |
| `scratchGui` | `src/reducers/gui.js` | 編輯器狀態樹 |
| `locales` | `src/reducers/locales.js` | `locale`、`messages`、`messagesByLocale`、`isRtl` |
| `scratchPaint` | `src/lib/tw-scratch-paint.js` | 繪畫編輯器自己的 reducer，從 scratch-paint 重新匯出 |

編輯器碰到的一切幾乎都在 `scratchGui` 下面。這個切片在 `src/reducers/gui.js` 中用 `combineReducers` 組裝，每個檔案一個子 reducer。讀取狀態就是 `state.scratchGui.<slice>`；繪畫狀態是例外。

## Reducer 清單

下面每一條都是真實組合進 `scratchGui` 的切片。

| 切片 | 檔案 | 保存什麼 |
| --- | --- | --- |
| `projectState` | `project-state.js` | `loadingState`、`projectId`、`projectData`、`error` |
| `projectTitle` | `project-title.js` | 專案名稱 |
| `projectChanged` | `project-changed.js` | 是否有未儲存的改動 |
| `vm` | `vm.js` | 唯一的 VM 實例 |
| `vmStatus` | `vm-status.js` | `running`、`started`、`turbo` |
| `tw` | `tw.js` | 執行時選項：影格率、插值、編譯器選項、雲端、尺寸 |
| `targets` | `targets.js` | `sprites`、`stage`、高亮的目標 |
| `hoveredTarget` | `hovered-target.js` | 拖放的懸停狀態 |
| `monitors` | `monitors.js` | 變數和清單監視器 |
| `monitorLayout` | `monitor-layout.js` | 監視器位置 |
| `mode` | `mode.js` | `isPlayerOnly`、`isFullScreen`、`isEmbedded`、`hasEverEnteredEditor` |
| `editorTab` | `editor-tab.js` | `activeTabIndex` |
| `stageSize` | `stage-size.js` | 小舞臺或大舞臺 |
| `customStageSize` | `custom-stage-size.js` | 自訂舞臺的寬和高 |
| `workspaceMetrics` | `workspace-metrics.js` | 每個目標的工作區滾動和縮放 |
| `toolbox` | `toolbox.js` | 生成的積木面板 XML |
| `modals` | `modals.js` | 哪個彈窗開著，每個彈窗一個布林值 |
| `menus` | `menus.js` | 哪個選單列下拉選單開著 |
| `cards` | `cards.js` | 教學卡片組 |
| `alerts` | `alerts.js` | 警告佇列 |
| `toast` | `toast.js` | 短暫提示訊息 |
| `connectionModal` | `connection-modal.js` | 硬體連線對話框 |
| `colorPicker` | `color-picker.js` | 取色器狀態 |
| `micIndicator` | `mic-indicator.js` | 麥克風音量 |
| `customProcedures` | `custom-procedures.js` | 自訂積木編輯器 |
| `blockDrag` | `block-drag.js` | 正在進行的積木拖曳 |
| `assetDrag` | `asset-drag.js` | 正在進行的造型或音效拖曳 |
| `restoreDeletion` | `restore-deletion.js` | 「還原已刪除」動作 |
| `timeTravel` | `time-travel.js` | 時間旅行年份（`NOW`、`2020` 以及那些玩笑變體） |
| `theme` | `theme.js` | `{theme}`，其中 `theme` 是一個 `Theme` 實例 |
| `mwProjectTheme` | `mw-project-theme.js` | 提示套用專案內嵌的主題 |
| `fontsLoaded` | `fonts-loaded.js` | 主題字型是否載入完成 |
| `timeout` | `timeout.js` | 共享的逾時輔助器 |
| `shortcuts` | `shortcuts.js` | 自訂鍵盤快速鍵 |
| `rotur` | `rotur.js` | Bilup Accounts 資料：`status`、`username`、`avatarUrl` |
| `collaboration` | `collaboration.js` | 房間、連線狀態、參與者 |

有兩種形狀容易搞錯。目前主題是 `state.scratchGui.theme.theme`，因為該切片把物件包在 `theme` 鍵裡。VM 是 `vm` 切片的初始值，只在 `vm.js` 中建立一次；它是引用，不是可序列化的資料。

## Action creator 和選擇器

每個 reducer 檔案遵循一個約定：定義 action 類型常數，定義 reducer，把 reducer 作為預設匯出，並匯出它的 action creator（有時還有選擇器和 `initialState`）。例如 `theme.js` 匯出 `setTheme`，`vm.js` 匯出 `setVM`，`modals.js` 為每個彈窗匯出一對，如 `openSettingsModal` / `closeSettingsModal`，外加一個通用的 `closeModal`。

選擇器是普通函式，接收一個切片值，而不是整個狀態。`src/reducers/project-state.js` 匯出 `getIsLoading`、`getIsError`、`getIsShowingProject` 等輔助函式，全部接收 `loadingState`。容器用 `state.scratchGui.projectState.loadingState` 呼叫它們。

容器直接匯入這些東西。`mapStateToProps` 讀取切片或呼叫選擇器，`mapDispatchToProps` 包裝 action creator，好讓元件收到普通回呼。見[容器](/internals/containers)。

## 初始狀態和渲染模式

`gui.js` 匯出 `guiInitialState` 以及一組轉換它的輔助函式：

- `initPlayer` 設定 `mode.isPlayerOnly`。
- `initFullScreen` 設定 `mode.isFullScreen`。
- `initEmbedded` 設定 `mode.isEmbedded` 和 `isPlayerOnly`。
- `initTelemetryModal` 和 `initTutorialCard` 在啟動時開啟指定彈窗或卡片組。

`AppStateHOC` 在建立 store 之前套用這些，所以同一批 reducer 支撐完整編輯器、播放器或嵌入頁，主要差別在 `mode`。

## 中介軟體

`gui.js` 匯出 `guiMiddleware`：

```js
const guiMiddleware = compose(applyMiddleware(throttle(300, {leading: true, trailing: true})));
```

它用 `redux-throttle` 合併快速重複的 action，避免高頻 VM 更新壓垮 React。`AppStateHOC` 還包住組合後的 reducer，讓外掛系統看到每個 action（`AddonHooks.appStateReducer`），並把 store 暴露為 `window.ReduxStore`，供除錯和外掛使用。

## 另請參閱

- [容器](/internals/containers)
- [架構](/internals/architecture)
- [主題](/internals/theming)
- [外掛系統](/internals/addons-system)
