---
title: 內部概覽
sidebar_position: 1
---

# 內部

本節說明 Bilup 編輯器是如何建置的：scratch-gui 的 React 和 Redux 架構、頂層元件如何組合、應用如何與虛擬機器互動、狀態如何管理、主題如何應用，以及外掛系統如何工作。

它是[貢獻](/contributing/overview)的配套內容。貢獻告訴你如何簽出、建置和修改程式碼。內部告訴你程式碼是如何組織的，好讓這些修改說得通。

這是面向開發者的材料。如果你只想使用編輯器，你不需要這些內容。

## 範圍

這裡幾乎所有內容都是關於 **scratch-gui** 的，因為介面、Redux store、主題引擎和外掛框架都在那裡。執行時和編譯器位於 scratch-vm 中，在 [API 參考](/api-reference/overview)裡單獨介紹。scratch-gui 與 VM 互動的邊界在[架構](/internals/architecture)中描述。

Bilup 是 TurboWarp 的分叉，TurboWarp 是 Scratch 的分叉。這裡的大量結構繼承自 Scratch 和 TurboWarp。各頁會指出 Bilup 自己加了哪些層：社群網站、Bilup Accounts、視窗系統、自訂主題和 Frosted Glass。

## 各套件負責什麼

| 套件 | 負責 |
| --- | --- |
| `scratch-gui` | 編輯器 UI、Redux store、外掛、主題、社群 SPA、建置入口 |
| `scratch-vm` | 執行時、目標、積木、執行緒、編譯器、擴充功能載入器 |
| `scratch-render` | WebGL 舞臺：角色、畫筆、碰撞查詢 |
| `scratch-blocks` | 積木工作區和積木面板（Blockly 分叉） |
| `scratch-paint` | 造型和背景編輯器，帶自己的 Redux reducer |
| `scratch-audio` | 音效播放和音訊效果 |

你可以單獨閱讀 `scratch-gui`。VM 和渲染器作為依賴從 GitHub 分支引入，所以改 UI 不需要簽出同級的其他儲存庫。改引擎行為則需要；見[專案結構](/contributing/project-structure)。

## 如何閱讀程式碼

從你在意的那個頁面的入口開始。`src/playground/editor.jsx` 是編輯器，`src/playground/community.jsx` 是網站，`src/playground/embed.jsx` 是嵌入播放器。每個入口都在一個已連接的根元件外面掛一棵由高階元件組成的小樹。

有兩條約定幾乎處處適用：

- `src/components/` 下的檔案根據 props 渲染 UI。`src/containers/` 下的檔案把這些元件連線到 Redux 和 VM。頂層 GUI 是主要例外：`src/components/gui/gui.jsx` 自己組合容器。
- 讀取狀態的形式是 `state.scratchGui.<slice>`。只有 `locales` 和 `scratchPaint` 在這個切片之外。

這兩條約定在[元件](/internals/components)和[容器](/internals/containers)中描述，並以真實檔案為例。

## 各頁

1. [架構](/internals/architecture) 講大局：React 加 Redux、兩套高階元件堆疊、通往 VM 的橋，以及單獨建置的社群套件。
2. [元件](/internals/components) 描述展示元件和容器/元件拆分。
3. [容器](/internals/containers) 解釋把元件連線到 Redux 的容器模式。
4. [狀態管理](/internals/state) 列出 `src/reducers/` 中的 reducer，以及選擇器、action creator 和中間件如何配合。
5. [主題](/internals/theming) 講 `Theme` 如何變成 CSS 自訂屬性、積木顏色如何應用，以及 Frosted Glass 如何接入同一條流水線。
6. [外掛系統](/internals/addons-system) 講外掛清單、設定儲存、執行時和視窗系統。

## 未涵蓋的內容

這些子系統的使用者可見行為屬於編輯器部分：[外掛](/editor/addons)、[主題](/editor/themes)、[設定](/editor/settings)、[Git](/editor/git) 和[即時協作](/editor/collaboration)。VM 的公開 API 記錄在 [API 參考](/api-reference/overview)中，包括[執行緒](/api-reference/threads)和 [VM API](/api-reference/vm-api)。

社群後端（`api/`）和 Bilup Accounts（`accounts-api/`）是 Go 服務，各自有 README。本節描述前端如何呼叫它們，不描述它們如何部署。

## 另請參閱

- [貢獻概覽](/contributing/overview)
- [專案結構](/contributing/project-structure)
- [API 參考](/api-reference/overview)
