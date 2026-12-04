---
title: 選單列
sidebar_position: 2
---

選單列橫跨編輯器頂部。它包含下拉式選單（**檔案（File）**、**編輯（Edit）**、**工具（Tools）**、**書籤（Bookmarks）**）、**設定（Settings）** 按鈕、專案標題，以及右側的協作線上狀態和你的帳戶。最左側的 Bilup 標誌連結回首頁。

當視窗較窄時，選單會摺疊到一個 **更多（More）** 按鈕後面。本頁列出每個選單和項目。

## 檔案

| 項目 | 它做什麼 |
| --- | --- |
| **新建（New）** | 開始一個空專案，如果目前專案有未儲存的更改會要求你確認。 |
| **新視窗（New window）** | 開啟第二個編輯器視窗。僅桌面應用。 |
| **立即儲存（Save now）** | 儲存到專案目前所在的位置。`Ctrl+S`。 |
| **另存為副本（Save as a copy）** | 儲存一個新的獨立副本。`Ctrl+Shift+S`。 |
| **重混（Remix）** | 基於目前專案開始一個新專案。 |
| **重混到 Bilup（Remix to Bilup）** | 把重混上傳到你的 [Bilup 帳戶](/editor/project-management)帳戶。登入時顯示。 |
| **檢視專案頁面（See project page）** | 一旦該專案在社群網站上存在，開啟它的頁面。 |
| **從你的電腦載入（Load from your computer）** | 從磁碟開啟專案檔案。`Ctrl+O`。 |
| **儲存到你的電腦（Save to your computer）** | 把專案下載為檔案。 |
| **打包專案（Package project）** | 在[打包器](/editor/packaging)中開啟目前專案。`Ctrl+P`。 |
| **提交到 Git…（Commit to Git…）**、**推送到 &#123;remote&#125;（Push to &#123;remote&#125;）**、**從 &#123;remote&#125; 拉取（Pull from &#123;remote&#125;）** | 僅當專案有帶更改或遠端的 [git 倉庫](/editor/git) 時可見。 |
| **還原點（Restore points）** | 開啟[還原點](/editor/restore-points)管理器。`Ctrl+Shift+P`。 |
| **建立還原點（Create restore point）** | 立即建立一個手動還原點。 |
| **暫停自動儲存（Pause autosave）** / **恢復自動儲存（Resume autosave）** | 開啟或關閉自動儲存，並顯示到下次自動儲存的即時倒數計時。 |

## 編輯

| 項目 | 它做什麼 |
| --- | --- |
| **還原角色 / 音效 / 造型（Restore Sprite / Sound / Costume）** | 恢復你最後刪除的東西。標籤會指明項目。沒有可還原內容時停用。 |
| **復原（Undo）** | 還原上一次更改。`Ctrl+Z`。 |
| **重做（Redo）** | 重新套用它。`Ctrl+Y`。 |
| **切換到積木（Switch to blocks）** / **切換到 Fractch（Switch to Fractch）** | 在積木和基於文字的 Fractch 檢視之間翻轉程式碼區域（見下文）。 |
| **外掛（Addons）** | 開啟[外掛設定](/editor/addons)。 |
| **更改使用者名稱（Change Username）** | 設定報告給專案和[雲端變數](/advanced/cloud-variables)的使用者名稱。 |
| **開啟 / 關閉 Turbo 模式（Turn on / Turn off Turbo Mode）** | 切換 turbo 模式。 |
| **開啟 / 關閉自訂 FPS 模式（Turn on / Turn off custom FPS Mode）** | 在每秒 30 影格和 60 影格之間切換。參見[自訂 FPS](/advanced/custom-fps)。 |
| **啟用 / 停用雲端變數（Enable / Disable Cloud Variables）** | 為本次會話切換雲端變數。當它們不可用時，該項目顯示 **雲端變數不可用（Cloud Variables are not Available）** 並被停用。 |
| **說明（Help）** | 開啟編輯器內說明視窗。 |

在桌面應用上，還有一個項目開啟桌面設定。

## 模式

**模式（Mode）** 選單只在編輯器的愚人節期間出現。它提供 **一般模式（Normal mode）** 和 **Caturday 模式（Caturday mode）**（貓形積木），作用中的那一個旁邊有勾選標記。它改變積木的外觀，而不是專案的行為。

## 工具

| 項目 | 它做什麼 |
| --- | --- |
| **Git** | 開啟[版本控制](/editor/git)視窗。 |
| **終端機（Terminal）** | 在專案的虛擬檔案系統上開啟一個 shell 視窗。 |
| **即時協作（Live Collaboration）** | 開啟[協作](/editor/collaboration)對話框。 |
| **偵錯器（Debugger）** | 切換[偵錯器](/editor/debugger)。 |
| **變數管理器（Variable Manager）** | 切換[變數管理器](/editor/variable-manager)。 |
| **專案資源管理器（Project Assets Manager）** | 以資料夾樹瀏覽專案的造型、音效、字型、擴充功能和舞臺資源，帶搜尋、格線和列表檢視，以及下載或刪除所選內容。 |
| **簡單專案分析器（Simple Project Analyzer）** | 開啟一個統計視窗，包含積木計數、評分式指標和角色細分。 |
| **效能分析器（Performance Profiler）** | 啟動或停止 30 秒的熱點積木、記憶體成長、被封鎖執行緒和分身分析。 |
| **待辦（ToDo）** | 切換專案待辦清單。 |
| **新增擴充功能（Add Extension）** | 開啟[擴充功能庫](/extensions/overview)。`Ctrl+.` |
| **管理擴充功能（Manage Extensions）** | 列出專案中載入的擴充功能。`Ctrl+Shift+E`。 |

這裡的多數項目來自內建外掛；停用某個外掛會從選單中移除其項目。

**終端機** 在專案樹上給你一個命令提示字元，帶有 `git` 子集，例如 `status`、`add`、`commit` 和 `log`；複製、拉取、推送和合併仍留在 Git 視窗中。錯誤操作會直接編輯儲存的專案檔案，所以把它當作進階功能。

## 書籤

**書籤** 選單管理[工作區書籤](/editor/bookmarks)：儲存的積木工作區檢視。它有一個搜尋框、**新增目前位置（Add Current Position）**、按分類分組的書籤列表，以及 **匯出（Export）**、**匯入（Import）** 和 **全部清除（Clear all）**。書籤儲存在專案內。

`Ctrl+Alt+T` 新增書籤；`Ctrl+Alt+1` 到 `Ctrl+Alt+9` 以及 `Ctrl+Alt+0` 切換到前十個。

## 設定

**設定** 按鈕（`Ctrl+,`）開啟[設定視窗](/editor/settings)，它有一個搜尋欄位、分區標籤頁，每個分區一頁：編輯器、介面、舞臺、積木區、樣式、選單列、自動儲存、偵錯器、版本控制、變數管理器、雲端服務、實驗性、移除限制和危險區域。如果沒有匹配，列表顯示 **沒有匹配的設定（No settings match）**。

## 右側

最右側是協作線上狀態指示器和你的帳戶控制項；一旦你登入 Bilup 帳戶，該區域會新增 **我的東西（My Stuff）** 和通知，登出時不顯示任何內容。中間在你擁有的專案上顯示專案標題、瀏覽次數，以及專案允許時的 **分享（Share）** 和 **重混（Remix）**。

你不需要帳戶即可編輯、載入專案或把專案儲存到你的電腦；帳戶增加了儲存到 Bilup、分享和設定同步。儲存沒有工具列按鈕：儲存狀態存在於 **檔案** 選單中，**立即儲存** 和自動儲存倒數計時會告訴你接下來會發生什麼。

## 另請參閱

- [編輯器介面](/editor/interface)
- [鍵盤快速鍵](/editor/shortcuts)
- [設定](/editor/settings)
- [專案管理](/editor/project-management)
