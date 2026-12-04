---
title: 從 Scratch 遷移
sidebar_position: 5
---

# 從 Scratch 遷移

Bilup 是在 Scratch 之上加了更多東西。積木、角色模型、畫板編輯器和舞臺都按你熟悉的方式運作，所以搬一個專案過來，基本上就是開啟它，然後看看有什麼新東西。

## 把專案搬過來

Bilup 使用與 Scratch 相同的 `.sb3` 專案格式。

1. 在 Scratch 中，用 **檔案**，然後 **儲存到你的電腦** 把專案下載為 `.sb3` 檔案。
2. 在 Bilup 中，用 **檔案**，然後 **從你的電腦載入**（`Ctrl+O`）選擇那個檔案。

角色、造型、音效、變數、清單和程式都會帶過來。你可以從 Bilup 儲存回 `.sb3`，再在 Scratch 中開啟，前提是專案沒有用到 Scratch 缺少的功能。

## 哪些完全不變

- 積木分類和標準積木的行為。見[積木概覽](/blocks/overview)。
- 角色、背景、造型和音效，包括 Scratch 標準庫。
- 畫板編輯器和音效編輯器。見[造型](/editor/costumes)和[音效](/editor/sounds)。
- 專案格式：`.sb3` 仍然是一個裝著 `project.json` 和素材的 zip。
- 滑鼠、鍵盤和舞臺座標，所以現有的遊戲玩法一樣。

## 哪些會變

| 方面 | 在 Bilup 中 |
| --- | --- |
| 速度 | 程式會被編譯成 JavaScript，所以大多數專案執行得更快。依賴解譯器精確時序的專案可能表現略有不同。見[停用編譯器](/advanced/disable-compiler)。 |
| 影格率 | 預設 30 FPS，可選 60 FPS，還有自訂影格率欄位。見[自訂 FPS](/advanced/custom-fps)。 |
| 舞臺大小 | 預設 480x360，可替換為自訂大小。見[自訂舞臺大小](/advanced/custom-stage-size)。 |
| 積木 | 標準分類裡有額外積木，還有畫筆、音樂、影片與人臉偵測、文字、翻譯、硬體等擴充功能。見[擴充功能概覽](/extensions/overview)。 |
| 介面 | 主題、外掛、查詢欄、書籤和變數管理器。見[主題](/editor/themes)和[外掛](/editor/addons)。 |
| 工作流程 | 還原點、自動儲存、Git 和即時協作。見[還原點](/editor/restore-points)、[Git](/editor/git)和[協作](/editor/collaboration)。 |

## 哪些內容無法在 scratch.mit.edu 上執行

Bilup 可以開啟和儲存 Scratch 專案，但反過來只對停留在 Scratch 功能範圍內的專案成立。如果專案用到以下內容，就無法在 scratch.mit.edu 上正確執行：

- **Bilup 積木或補丁。** 這兩個擴充功能都是內建的，並標記為與 Scratch 不相容。使用它們積木的專案無法在 scratch.mit.edu 上執行。見 [Bilup 積木](/extensions/bilup-blocks)和[補丁](/extensions/patching)。
- **自訂回報積木。** Bilup 允許自訂積木用 **return** 積木傳回值。Scratch 的自訂積木只是命令，所以 return 積木和圍繞它的回報積木定義都沒有對應物。見[自訂積木](/editor/custom-blocks)。
- **自訂舞臺尺寸或自訂影格率。** Scratch 使用固定的 480x360 舞臺和 30 FPS；為其他尺寸或影格率調整過的專案，看起來或玩起來會不一樣。
- **Scratch 沒有的任何其他積木**，包括擴充功能庫裡的社群擴充功能，以及 [Bilup 額外積木](/blocks/bilup-extras)中列出的額外運算和控制積木。
- **另一台伺服器上的雲端變數。** Scratch 把雲端變數連接到它自己的雲端服務；Bilup 使用不同的伺服器。見[雲端變數](/advanced/cloud-variables)。

如果專案還必須能在 Scratch 上執行，就只用標準積木和 Scratch 自帶的擴充功能，並在分享前先在那邊測試。

## 帳戶與分享

Scratch 帳戶和 Bilup Accounts 是分開的。用 Bilup Accounts 登入才能發佈到 Bilup 社群、追蹤他人和留言。建置、執行專案或把專案儲存到你的電腦都不需要帳戶。見[專案管理](/editor/project-management)。

## 關於雲端變數的說明

Bilup 支援雲端變數，但它們沒有連接到 Scratch 的雲端。使用過 Scratch 雲端變數的專案仍然可以開啟；已儲存的雲端資料不會隨之而來，變數會從空值開始。見[雲端變數](/advanced/cloud-variables)。

## 另見

- [快速開始](/getting-started/quick-start)
- [編輯器導覽](/getting-started/editor-tour)
- [從 TurboWarp 遷移](/getting-started/migrating-from-turbowarp)
