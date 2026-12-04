---
title: 元件
sidebar_position: 3
---

# 元件

scratch-gui 把 React 程式碼分到兩個職責不同的目錄：`src/components/` 負責展示，`src/containers/` 負責接線。本頁描述元件這一側，以及兩者的分工。容器那一側在[容器](/internals/containers)中介紹。

## 容器/元件拆分

規則是：

- **元件**（`src/components/`）根據 props 渲染 UI。它不匯入 store，也不匯入 VM。
- **容器**（`src/containers/`）選取狀態、綁定回呼，並用這些 props 渲染對應的元件。

好處是同一個元件可以由編輯器裡的 Redux 驅動，由播放器裡的另一個容器驅動，或者在測試裡用普通 props 驅動。它還在你新增 UI 時給出清晰答案：如果改動是視覺的，放進元件；如果需要狀態或 VM，放進容器。

## 兩個真實例子

舞臺頭部的控制按鈕拆得很乾淨。

| 檔案 | 作用 |
| --- | --- |
| `src/components/controls/controls.jsx` | 函式元件。接收 `onGreenFlagClick`、`onStopAllClick`、`active`、`turbo` 等 props。 |
| `src/containers/controls.jsx` | 類別元件。實作點擊處理函式，呼叫 `vm.greenFlag()` 和 `vm.stopAll()`，並連線元件。 |

元件以模組方式匯入自己的樣式，不做任何資料取得：

```js
import styles from './controls.css';
```

容器匯入元件，並映射它需要的切片：

```js
const mapStateToProps = state => ({
    isStarted: state.scratchGui.vmStatus.started,
    projectRunning: state.scratchGui.vmStatus.running,
    framerate: state.scratchGui.tw.framerate,
    interpolation: state.scratchGui.tw.interpolation,
    turbo: state.scratchGui.vmStatus.turbo
});
```

舞臺在更大的尺度上遵循同樣的形狀。`src/components/stage/stage.jsx` 匯出 `StageComponent`，它繪製一個 `<canvas>` 並轉發指標事件；它沒有被連線。`src/containers/stage.jsx` 擁有 WebGL 渲染器。如果 VM 還沒有渲染器，它就建立一個 `Renderer`，呼叫 `vm.attachRenderer`，並把畫布傳下去。重活和有狀態的工作待在容器裡。

## 拆分不嚴格的地方

這兩個目錄描述的是職責，不是建置時強制的硬規則。有兩個例外值得注意：

- `src/components/menu-bar/menu-bar.jsx` 在 `components/` 裡，卻用 `compose(injectIntl, ..., connect(...))` 自己連線，因為它的選單模型和編輯器狀態綁得很緊。
- `src/components/gui/gui.jsx` 匯入容器（`Blocks`、`CostumeTab`、`SoundTab`、`StageWrapper`、`TargetPane`、`Watermark`），並用 `useState` 這類 hook 保存本地佈局狀態。這些本地狀態（面板尺寸、窄螢幕偵測）不值得放進 Redux。

元件避免的是直接伸手去拿全域 store。當元件需要 Redux 裡的值時，由容器提供。

## 一個元件的結構

一個元件通常是一個資料夾，裡面有一個 `.jsx` 檔案和一個配套的 CSS module，例如 `components/menu-bar/menu-bar.jsx` 和 `components/menu-bar/menu-bar.css`。JSX 匯入樣式表：

```js
import styles from './menu-bar.css';
```

css-loader 會把類別名雜湊並轉成駝峰，所以 `styles.menuBarItem` 解析成一個唯一的生成名。這樣就把樣式限制在元件內。真正需要全域 CSS 時，見[主題](/internals/theming)裡的說明。

使用者可見的文本都走 react-intl：

```js
const messages = defineMessages({
    goTitle: {
        id: 'gui.controls.go',
        defaultMessage: 'Go',
        description: 'Green flag button title'
    }
});
```

元件還複用一些小基礎件，例如 `src/components/box/box.jsx`，它渲染一個帶 `className` 的 `div`，其餘 props 原樣傳下去。

## 主元件樹

`src/components/gui/gui.jsx` 是編輯器展示層的根。它組合了主要區域：

- 頂部橫貫的 `MenuBar`。
- 一條 `react-tabs` 標籤列，含三個面板：`Blocks`、`CostumeTab` 和 `SoundTab`。
- 裝舞臺畫布的 `StageWrapper`，以及角色和舞臺清單 `TargetPane`。
- 積木面板底部，帶搜尋和新增擴充功能按鈕，以及 `Watermark`。
- 彈窗和浮層，其中許多是懶載入容器：`TWSettingsModal`、`TWGitModal`、`TWDebugger`、`TWRestorePointManager`、擴充功能庫、警告和卡片。大多數只在對應的 `...Visible` prop 為 true 時渲染。

當 `isPlayerOnly` 被設定時，同一個元件渲染 `StageWrapper` 而不是完整編輯器。播放器和嵌入頁就是這樣複用編輯器程式碼。

## 命名提示

許多編輯器功能帶 `tw-` 前綴（繼承自 TurboWarp）或 `mw-`/`bl-` 前綴（Bilup）。例如 `tw-settings-modal`、`mw-git-modal` 和 `bl-project-assets-manager`。前綴說明該功能是在原始 Scratch 元件之上加出來的，並不表示它行為不同。

## 另請參閱

- [容器](/internals/containers)
- [架構](/internals/architecture)
- [狀態管理](/internals/state)
- [主題](/internals/theming)
