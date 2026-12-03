---
title: 架構
sidebar_position: 2
---

# 架構

Bilup 看起來是一個應用，實際是兩棵 React 樹加一個執行時。scratch-gui 裡的一次 webpack 建置產出編輯器、播放器、嵌入頁、外掛設定頁和社群網站。編輯器是 React 加 Redux；專案本身待在 scratch-vm 裡，由 GUI 驅動和鏡像。本頁是自上而下的地圖。後面的頁面會放大到元件、容器、狀態、主題和外掛。

## 建置產物和頁面入口

webpack 設定為每個頁面準備一個入口。每個入口對應自己的 HTML 檔案，所有入口共享同一張 chunk 圖。

| 入口 | HTML | 作用 |
| --- | --- | --- |
| `src/playground/editor.jsx` | `editor.html` | 編輯器 |
| `src/playground/community.jsx` | `index.html` | 網站根路徑的社群 SPA |
| `src/playground/player.jsx` | `player.html` | 專案播放器 |
| `src/playground/fullscreen.jsx` | `fullscreen.html` | 全螢幕播放器 |
| `src/playground/embed.jsx` | `embed.html` | 嵌入播放器 |
| `src/playground/addon-settings.jsx` | `addons.html` | 外掛設定頁，在 iframe 中載入 |

社群套件擁有 `index.html`，但 `/` 不會停在那裡。`src/playground/community.jsx` 在掛載前檢查路徑：`/` 和 `/index.html` 會被替換為 `/editor.html`，`/project`（沒有 id）會被替換為編輯器 URL，`/<id>/embed` 會被重新導向到嵌入播放器。其餘路徑渲染網站。

## 頁面外殼

`editor.jsx` 渲染 `src/playground/render-interface.jsx`。該檔案定義 `Interface`，它繪製頁面級外框（播放器首頁的選單列、專案輸入框、瀏覽器不受支援的彈窗），並從 `render-gui.jsx` 渲染編輯器 GUI。匯出的元件只組合一次：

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

`AppStateHOC` 就是建立 Redux store 的地方。隨後 `render-gui.jsx` 把編輯器預設值（`cloudHost`、`canUseCloud`、`enableCommunity`）提供給 GUI。

## GUI 和它的高階元件鏈

編輯器的根是 `src/containers/gui.jsx`。它定義類 `GUI`、讀取 `state.scratchGui.*` 的 `mapStateToProps`、包裝 action creator 的 `mapDispatchToProps`，以及一個已連接元件。這個已連接的 GUI 再被一層高階元件包起來：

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

每個高階元件負責一件橫切的事：本地化、崩潰邊界、套用主題、全螢幕尺寸調整、字型載入、取得和儲存專案、`postMessage` 載入、專案標題、雲端變數，以及兩個 VM 橋。`TWThemeManagerHOC` 來自 `src/containers/tw-theme-manager-hoc.jsx`，它刻意排在前面，好讓圖示在首次繪製前就換成正確顏色。

渲染出來的 `GUIComponent`（`src/components/gui/gui.jsx`）佈置選單列、程式碼/造型/音效標籤頁、積木工作區、舞臺、角色面板和所有彈窗。當 `isPlayerOnly` 被設定時，它只渲染舞臺，播放器和嵌入頁就是這樣複用編輯器的。

## GUI 如何與 VM 互動

VM 只有一個實例。它在 `src/reducers/vm.js` 首次被匯入時建立：

```js
const defaultVM = new VM();
defaultVM.setCompatibilityMode(true);
defaultVM.runtime.cloudOptions.limit = MAXIMUM_CLOUD_VARIABLES;
defaultVM.attachStorage(storage);
```

這個實例是 `vm` 切片的初始值，可以透過 `state.scratchGui.vm` 拿到。容器從不自己建構 VM，它們讀取這個引用。

這條邊界有三部分：

- **`vmManagerHOC`**（`src/lib/components/vm-manager-hoc.jsx`）掛上音訊引擎（`scratch-audio`），設定 `window.vm`，套用語言地區，並呼叫 `vm.start()`。
- **舞臺容器**（`src/containers/stage.jsx`）按目前舞臺尺寸建立 `scratch-render` 渲染器，然後呼叫 `vm.attachRenderer`、`setVideoProvider(new VideoProvider())` 和 `attachV2BitmapAdapter`。如果 VM 已經有渲染器，它就複用。
- **`vmListenerHOC`**（`src/lib/components/vm-listener-hoc.jsx`）訂閱 VM 事件（`PROJECT_CHANGED`、`TARGETS_UPDATE`、`MONITORS_UPDATE`、`PROJECT_RUN_START`、編譯器事件等），並派發 Redux action。

在 VM 內部，`engine/runtime.js` 擁有目標和執行緒，`engine/sequencer.js` 推進它們，`compiler/compile.js` 把指令碼變成 JavaScript。編譯預設開啟（`runtime.compilerOptions.enabled`）；在設定裡關掉就回退到解譯器。這個模型記錄在[執行緒](/api-reference/threads)中。

```
UI event -> container -> Redux action or VM method
VM work  -> VM event  -> vmListenerHOC -> Redux action -> re-render
```

## Store

`AppStateHOC` 組合 `locales`、`scratchGui` 和 `scratchPaint`。它包住組合後的 reducer，讓 `AddonHooks.appStateReducer` 能看到每個 action，掛上 `src/reducers/gui.js` 裡的節流中介軟體，並把 store 暴露為 `window.ReduxStore`。`scratchGui` 樹來自 `src/reducers/gui.js` 中的 `combineReducers`；[狀態管理](/internals/state)列出了每個切片。

## 社群套件

網站不掛在編輯器的 Redux 樹裡。`src/playground/community.jsx` 建立自己的 `BrowserRouter`、`react-intl` provider 和 `UserProvider`（`src/community/UserContext.jsx`），然後渲染 `src/community/App.jsx`。路由涵蓋 `/explore`、`/project/:id`、`/users/:name`、`/mystuff`、`/wallet`、`/notifications`、`/news`、`/leaderboard`、`/credits` 和 `/admin`。API 呼叫經 `src/community/api.js` 發往 `https://api.bilup.org/api`，身分認證經 `src/lib/rotur/identity.js`。兩個應用共享模組，不共享狀態：主題和 Bilup Accounts 放在 `src/lib/` 裡，兩邊都能用。

## 另請參閱

- [元件](/internals/components)
- [容器](/internals/containers)
- [狀態管理](/internals/state)
- [主題](/internals/theming)
- [外掛系統](/internals/addons-system)
- [專案結構](/contributing/project-structure)
