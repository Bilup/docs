---
title: GUI API
sidebar_position: 3
---

`scratch-gui` 是渲染 Bilup 編輯器和播放器（同時託管社群網站）的 React 應用程式。它的套件入口
`scratch-gui/src/index.js` 匯出在你自己的 React 應用程式裡掛載編輯器或播放器所需的部件。

大多數嵌入場景你不需要它。如果你只想在頁面上展示一個專案，用[打包器](/packager/overview)或
[嵌入 iframe](/advanced/embedding)。當你要圍繞編輯器建置自己的 React 宿主時，才需要 GUI API。

## 套件匯出了什麼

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

- `GUI`（預設匯出）：頂層編輯器元件（`containers/gui.jsx`），已經連接 store，並包在頂層錯誤
  邊界裡。
- `AppStateHOC`：一個高階元件，建立 Redux store，並把你的元件包進 `Provider` 和已連接的
  `IntlProvider`。它接受可選的第二個參數 `localesOnly`，只提供語言狀態。它還會讀取
  `isPlayerOnly`、`isFullScreen`、`isEmbedded` 和 `showTelemetryModal` 這些 prop 來建置初始
  狀態。
- `setAppElement`：從 `react-modal` 再匯出；用你應用程式的根元素呼叫它，讓模態框能正確掛載以
  獲得無障礙支援。
- `guiReducers`、`guiInitialState`、`guiMiddleware`：Redux reducer 對映表
  （`locales`、`scratchGui`、`scratchPaint`）、初始狀態和中間件。如果你自己建置 store 而不依賴
  `AppStateHOC`，就用這些。
- `localesInitialState`、`initLocale`：語言狀態，以及在一個狀態物件上設定目前語言的助手。
- `initPlayer`、`initFullScreen`、`initEmbedded`：調整初始狀態以僅播放器、全螢幕或嵌入模式啟動
  的助手。
- `setPlayer(isPlayerOnly)`、`setFullScreen(isFullScreen)`：在執行期切換模式的 Redux action
  creator。
- `remixProject`：把專案置為改編狀態的 Redux action creator。

## 最小編輯器

```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import GUI, {AppStateHOC, setAppElement} from 'scratch-gui';

const WrappedGUI = AppStateHOC(GUI);

const appTarget = document.getElementById('app');
setAppElement(appTarget);

ReactDOM.render(<WrappedGUI />, appTarget);
```

## 僅播放器

`AppStateHOC` 會把這些 prop 變成初始狀態，並在掛載後它們變化時分發匹配的 action。這樣以播放器
模式啟動：

```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import GUI, {AppStateHOC} from 'scratch-gui';

const WrappedGUI = AppStateHOC(GUI);

ReactDOM.render(<WrappedGUI isPlayerOnly projectId="0" />, document.getElementById('app'));
```

`GUI` 還接受 `assetHost`、`cloudHost`、`projectHost`、`projectId`、`projectTitle`、
`isScratchDesktop`、`activeTabIndex`、`customShortcuts`，以及 `onVmInit`、`onProjectLoaded`、
`onUpdateProjectId`、`onStorageInit` 回呼。

## 拿到 VM

編輯器的 VM 在 `scratch-gui/src/reducers/vm.js` 中建立一次，並以 `state.scratchGui.vm` 存進
Redux；你不傳入。那個模組還掛載儲存層、設定相容模式，並套用 Bilup 的語言修正，使擴充功能
積木被翻譯。

在執行中的建置裡，VM 暴露在 `window.vm` 上，由 `src/lib/components/vm-manager-hoc.jsx` 在
管理器以一個未初始化的 VM 掛載時設定。Redux store 在 `window.ReduxStore` 上，由
`src/lib/components/app-state-hoc.jsx` 設定。從主控台使用它們的方法見
[總覽](/api-reference/overview)。

## 進階

`AppStateHOC` 組合這些 provider，讓樹的其餘部分可以假定它們存在；如果你跳過它，就必須自己
提供 Redux store（用 `guiReducers` / `guiMiddleware` 建置）、語言資料和模態框根節點。
`initEmbedded` / `initPlayer` / `initFullScreen` 助手只調整初始狀態；掛載後切換模式用的是
`setPlayer` 和 `setFullScreen` action。

## 另見

- [VM API](/api-reference/vm-api)
- [內部原理：元件](/internals/components)和[容器](/internals/containers)
- [內部原理：狀態](/internals/state)，Redux 佈局
- [嵌入](/advanced/embedding)
