---
title: 快速開始
sidebar_position: 3
---

# 快速開始

本頁從空白編輯器開始，建置一個小而完整的專案。它假定你沒有 Bilup 使用經驗，也不需要帳戶。

## 開啟編輯器

前往 [com.bilup.org](https://com.bilup.org/) 並開啟編輯器，或者直接造訪 [com.bilup.org/editor.html](https://com.bilup.org/editor.html)。編輯器會在目前所選角色的 **程式（Code）** 分頁開啟。

視窗左上方有三個編輯分頁：

- **程式（Code）** 顯示積木區和**工作區**。
- **造型（Costumes）** 顯示所選角色的畫板編輯器。選取舞臺時，這個分頁會標為 **背景（Backdrops）**。
- **音效（Sounds）** 顯示音效編輯器。

## 加入程式碼

[積木區](/editor/blocks-palette)在左側，按分類分組。中間的[工作區](/editor/workspace)用來拼裝程式。

1. 在 **事件** 中，把 `when green flag clicked` 積木拖進工作區。這個帽子積木會在專案執行時啟動程式。
2. 在 **外觀** 中，把 `say [Hello!] for (2) seconds` 積木拖過來，扣在帽子積木下面。
3. 在 **運動** 中，把 `move (10) steps` 積木拖到它下面。
4. 在 **控制** 中，把 `forever` 積木拖到 `move` 積木外面，讓角色一直移動。

積木的凹槽對齊後就會吸在一起。要移除積木，把它拖回積木區。

## 執行它

[舞臺](/editor/stage)在右側，上方是執行控制按鈕。點擊 **綠旗（green flag）** 啟動專案；角色會打招呼並開始移動。點擊 **停止（stop）** 標誌可以停下所有程式。

**暫停** 和 **單格** 按鈕也可能出現在綠旗旁邊。它們由[設定](/editor/settings)裡的 **顯示暫停按鈕（Show Pause Button）** 和 **顯示單格按鈕（Show Frame Step Button）** 控制。

如果角色走出邊緣，就加入 **運動** 中的 `if on edge, bounce`，放在 `forever` 迴圈裡面。

## 改變外觀和音效

在[角色面板](/editor/sprites)中選取舞臺並開啟 **背景（Backdrops）** 分頁，選擇或繪製一個背景。選取一個角色並開啟 **造型（Costumes）** 編輯它的外觀。**音效（Sounds）** 分頁管理兩者的音訊。

編輯器見[造型](/editor/costumes)和[音效](/editor/sounds)，加入和整理角色、造型與背景見[角色](/editor/sprites)。

## 儲存它

**檔案（File）** 選單提供兩種儲存方式：

- **儲存到你的電腦（Save to your computer）** 會下載一個 `.sb3` 檔案。這不需要帳戶。**從你的電腦載入（Load from your computer）**（`Ctrl+O`）以後可以開啟它。只要專案只用了它們支援的功能，這個檔案在 Scratch 和 TurboWarp 裡也能開啟。
- **儲存到 Bilup（Save to Bilup）** 把專案上傳到你的 Bilup Accounts 帳戶，這樣你可以在另一台裝置上取用。它需要登入，而且上傳不會發佈專案。分享稍後在專案頁面上進行。

完整的儲存與分享流程見[專案管理](/editor/project-management)。

## 還原點和自動儲存

Bilup 會在你工作時保留本地快照，所以當機或誤改不必讓你失去專案。

- **檔案**，然後 **還原點（Restore points）**（`Alt+R`）開啟還原點管理器，你可以回復到更早的快照。
- **檔案**，然後 **建立還原點（Create restore point）** 會立刻建立一個，例如在一次有風險的修改之前。
- 自動儲存開啟時，檔案選單會顯示 **暫停自動儲存（Pause autosave）** 或 **恢復自動儲存（Resume autosave）**，並帶有距下次儲存的倒數。

還原點儲存在瀏覽器裡，與儲存到檔案或帳戶是分開的。見[還原點](/editor/restore-points)。

## 接下來去哪裡

- [編輯器導覽](/getting-started/editor-tour)標出介面的每個區域。
- [積木概覽](/blocks/overview)是每個積木分類的參考。
- [擴充功能概覽](/extensions/overview)為畫筆、音樂、翻譯、硬體等加入積木。
- [設定](/editor/settings)介紹編譯器、影格率、舞臺大小以及其他編輯器選項。
