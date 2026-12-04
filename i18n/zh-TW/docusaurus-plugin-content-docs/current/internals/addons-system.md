---
title: 外掛系統
sidebar_position: 7
---

# 外掛系統

外掛是修改編輯器的小功能：額外的工具、積木面板調整、外觀變化。Bilup 的框架經由 TurboWarp 來自 Scratch Addons，改造成在建置裡執行。本頁描述清單、設定儲存、執行時和視窗系統。面向使用者的一側在[外掛](/editor/addons)中。

程式碼位於 `src/addons/`。

## 外掛從哪裡來

內建外掛在 `src/addons/addons/` 裡，每個外掛一個資料夾，目前有 98 個資料夾。周圍的大部分目錄由 `src/addons/pull.js` 生成：

| 目錄 | 內容 |
| --- | --- |
| `addons/` | 外掛模組，已拉取並打補丁 |
| `addons-l10n/` | 執行時翻譯 |
| `addons-l10n-settings/` | 設定頁翻譯 |
| `libraries/` | 外掛使用的共享庫 |
| `generated/` | 清單、執行時條目、翻譯映射 |

`src/addons/addons.js` 在執行時不使用。它是 `pull.js` 生成那些目錄時讀取的表。功能請求請上游提給 Scratch Addons；移植的 bug 在這裡報。

## 清單

每個外掛有一個來自上游的 `addon.json`。`pull.js` 把它正規化，並把 `_manifest_entry.js` 寫進外掛資料夾。執行時透過 `generated/addon-manifests` 匯入這些條目。

一份清單包含：

- `name` 和 `description`，作為翻譯鍵。
- `tags`，過濾為 `recommended`、`theme`、`beta` 和 `danger`，新拉取的外掛會額外加 `new`。
- `credits`，其中不安全的連結和內部 id 會被去掉。
- `settings`，一個設定物件陣列。每項有 `id`、`type`、預設值，以及可選的 `if` 條件。
- `userscripts` 和 `userstyles`，每項有 `url`、`matches` 清單和可選的 `if`。
- `enabledByDefault`、`unsupported`，以及 `clipboardWrite` 這類權限旗標。

`pull.js` 會刪掉移植版本不用的欄位，比如 `versionAdded`、`latestUpdate`、`libraries` 和 `dynamicEnable`（所有外掛都可以動態啟用）。

## 設定儲存

每個外掛的啟用旗標和設定值都存在一個 `SettingsStore`（`src/addons/settings-store.js`）裡，作為單例使用：

```js
import SettingsStore from './settings-store';

const settingStore = new SettingsStore();
const urlParameters = new URLSearchParams(location.search);
if (urlParameters.has('addons')) {
    settingStore.parseUrlParameter(urlParameters.get('addons'));
} else {
    settingStore.readLocalStorage();
}

export default settingStore;
```

儲存把資料持久化到 `localStorage` 的 `tw:addons` 下。格式版本是 5，`migrateSettings()` 會升級舊的存檔（例如把 `editor-devtools` 拆成 `find-bar` 和 `middle-click-popup`）。`?addons=` URL 參數會覆蓋已存的設定，但不儲存。

`SettingsStore` 繼承一個事件目標的墊片，所以應用其餘部分可以訂閱它。它的主要方法：

| 分組 | 方法 |
| --- | --- |
| 讀取和持久化 | `readLocalStorage()`、`saveToLocalStorage()` |
| 查詢 | `getAddonEnabled(id)`、`getAddonSetting(id, settingId)`、`getAddonManifest(id)`、`getDefaultSettings(id)` |
| 修改 | `setAddonEnabled(id, enabled)`、`setAddonSetting(id, settingId, value)` |
| 重置 | `resetAddon(id, resetEverything)` |
| 遷移設定 | `export({theme})`、`import(data)`、`parseUrlParameter(value)` |
| 條件 | `evaluateCondition(addonId, condition)` |

一次改動會發出帶外掛 id 的 `addon-changed` 事件。執行時從事件詳情裡讀取 `dynamicEnable` 和 `dynamicDisable`，以便不重新整理就執行或停止外掛。`src/addons/settings/` 裡的設定介面是這個儲存之上的視圖：控制項呼叫 `setAddonSetting`，儲存負責持久化並通知。

## 執行時

`src/addons/entry.js` 是入口。它動態匯入 `./api`，後者載入清單、翻譯和生成的執行時條目。對每個啟用的外掛，它建立一個 `AddonRunner`，載入外掛的資源，並執行每個 `if` 條件通過的 userscript。

每個 userscript 收到一個公開 API 物件：

```js
{
    global,
    console,
    addon: {
        tab,      // DOM helpers and traps for editor tabs
        settings, // get(), set(), events for this addon's settings
        self      // addon id, resource URLs, disabled state
    },
    msg,          // translated string lookup
    safeMsg       // same, with HTML escaped
}
```

執行器還會建立一張樣式表，在外掛被停用時隱藏帶 `addons-display-none-<id>` 類別的元素，並把 `addon.self.disabled` 接上去。啟動時，`boot()` 先從 IndexedDB 還原自訂外掛，再重新讀取本地儲存，然後執行所有啟用的外掛。

## 視窗系統

會開啟面板的外掛（例如除錯器和變數管理器）使用 `src/addons/window-system/`。`window-manager.js` 匯出一個 `WindowManager` 物件：

```js
const WindowManager = {
    createWindow (options = {}) {},
    getWindow (id) {},
    getAllWindows () {},
    closeWindow (id) {},
    closeAllWindows () {},
    bringToFront (id) {}
};
```

它也暴露為 `window.wm`。`createWindow` 回傳兩種實作之一：

- `AddonWindow` 是頁面內可拖曳、可調整大小的視窗。這是常規情況。
- `NativeAddonWindow` 在環境支援、且視窗 id 不在頁面內允許清單裡時，開啟一個真正的系統視窗。

視窗動畫是一個已儲存的偏好（`mw:window-animation`），可以透過 `WindowManager.getAnimationsEnabled()` 和 `setAnimationsEnabled()` 讀取和設定。`window.jsx` 是 React 包裝：它在掛載時建立視窗，用 portal 把內容放進去，並在卸載時關閉。

## 值得注意的外掛

這 98 個資料夾包括：

| 領域 | 外掛 id |
| --- | --- |
| 搜尋和工具 | `find-bar`、`editor-devtools`、`debugger`、`variable-manager`、`performance-profiler`、`simple-project-analyzer`、`todo` |
| 積木面板和工作區 | `block-palette-icons`、`block-pins`、`folders`、`custom-zoom`、`workspace-tabs`、`editor-theme3` |
| 繪畫編輯器 | `paint-snap`、`paint-skew`、`2d-color-picker`、`bitmap-copy`、`onion-skinning` |
| 媒體和輸入 | `mediarecorder`、`gamepad`、`mute-project`、`clones` |
| 外觀 | `tab-styles`、`window-theme`、`editor-compact`、`zebra-striping` |
| 季節限定 | `cat-blocks` |

有些編輯器工具是核心程式碼，不是外掛：專案資源管理器（`src/containers/bl-project-assets-manager.jsx`）和書籤選單是編輯器建置的一部分，儘管它們選單裡的位置靠近外掛功能。

## 另請參閱

- [外掛](/editor/addons)
- [主題](/internals/theming)
- [狀態管理](/internals/state)
- [架構](/internals/architecture)
