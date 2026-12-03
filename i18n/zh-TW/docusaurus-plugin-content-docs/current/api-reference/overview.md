---
title: API 參考總覽
sidebar_position: 1
---

Bilup 由一組 JavaScript 套件構成：`scratch-vm`（執行專案的引擎）、`scratch-render`（WebGL
渲染器）、`scratch-blocks`（積木編輯器）、`scratch-paint`（造型編輯器）、`scratch-audio`（音效
播放）和 `scratch-gui`（把它們串起來、同時託管社群網站的 React 應用程式）。本節記錄
`scratch-vm` 和 `scratch-gui` 的程式設計介面。

它面向進階使用者、擴充功能作者，以及把 Bilup 嵌入自己頁面的人。如果你只想做專案，這些你都不
需要。如果你想用腳本控制正在執行的專案、寫擴充功能，或自己驅動執行環境，從這裡開始。

## 存取執行中的實例

編輯器或播放器開啟時，scratch-gui 會在 `window` 上放兩個物件，供除錯和寫腳本使用：

- `window.vm` 是活的 [`VirtualMachine`](/api-reference/vm-api) 實例。它在 VM 管理器以一個未
  初始化的 VM 掛載時設定（見 `src/lib/components/vm-manager-hoc.jsx`）。
- `window.ReduxStore` 是應用程式的 Redux store（見 `src/lib/components/app-state-hoc.jsx`），
  用來檢視 GUI 狀態很方便。

在編輯器上開啟瀏覽器主控台試試：

```js
// The VM that runs the current project
window.vm

// Start the project, as if the green flag was clicked
window.vm.greenFlag();

// The renderer, if one is attached
window.vm.renderer

// The engine runtime (targets, threads, blocks, IO devices)
window.vm.runtime

// The Redux state of the editor
window.ReduxStore.getState().scratchGui
```

這些全域物件是為互動式使用而存在的。它們不是穩定的、有版本號的 API，不同建置之間可能變化。
擴充功能應該改用[擴充功能 API](/api-reference/extension-api)，它顯式傳入 `Scratch.vm`。

## 分層

- [VM API](/api-reference/vm-api)：公開的 `VirtualMachine` 類別。載入和儲存專案、控制播放、
  管理角色/造型/音效，並讀取狀態。嵌入者打交道的就是它。
- [GUI API](/api-reference/gui-api)：scratch-gui 匯出的 React 進入點，讓你在自己的應用程式裡
  渲染編輯器或播放器。
- [擴充功能 API](/api-reference/extension-api)：擴充功能作者撰寫時所針對的 `Scratch` 物件
  （`BlockType`、`ArgumentType`、`Scratch.extensions.register`，以及沙箱權限助手）。
- [積木註冊](/api-reference/block-registration)：opcode 和帽子積木如何接入執行環境。
- [執行緒](/api-reference/threads)：真正執行腳本的執行緒和排程器模型。
- [執行環境 API](/api-reference/runtime)：持有目標、IO 裝置、監視器並啟動執行緒的引擎
  （`vm.runtime`）。
- [外掛 API](/api-reference/addon-api)：外掛使用者腳本收到的 `addon` 物件。這個只屬於 Bilup
  的編輯器建置。
- [事件](/api-reference/events)：VM 發出的事件。
- [實用工具](/api-reference/utilities)：`Cast`、`Color` 和 `MathUtil` 這類輔助模組。

## 嵌入

如果你想把一個 Bilup 專案放到自己的頁面上，通常不必直接對著 VM 開發；你可以用
[打包器](/packager/overview)或[嵌入 iframe](/advanced/embedding)。只有當你需要這些工具給不了
的控制時，才直接對著 VM/GUI 開發。

## 另見

- [建置擴充功能](/building-extensions/introduction)
- [內部原理：架構](/internals/architecture)
- [專案中的 JavaScript](/advanced/javascript)
