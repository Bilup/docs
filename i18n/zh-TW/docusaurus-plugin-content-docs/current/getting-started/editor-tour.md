---
title: 編輯器導覽
sidebar_position: 4
---

# 編輯器導覽

這是 Bilup 編輯器的地圖。每個區域都連結到它的參考頁面。關於各區域如何組合在一起，見[編輯器介面](/editor/interface)。

視窗圍繞選單列、三個編輯分頁和右側的舞臺欄構成。

## 選單列

頂部橫條包含 **檔案（File）**、**編輯（Edit）**、**模式（Mode）**、**工具（Tools）** 和 **書籤（Bookmarks）** 選單，以及 **設定（Settings）** 按鈕和專案標題。**模式** 選單只在愚人節期間出現，提供普通模式和貓咪模式。右側是儲存狀態、協作線上狀態指示器，以及你的帳戶或登入提示。

- 選單及其項目：[選單列](/editor/menu-bar)
- 編輯器偏好設定：[設定](/editor/settings)

## 三個編輯分頁

編輯區左上方有三個分頁，用來切換面板顯示的內容：

- **程式（Code）**：[積木區](/editor/blocks-palette)和[工作區](/editor/workspace)。
- **造型（Costumes）**，選取舞臺時標為 **背景**：畫板編輯器。見[造型](/editor/costumes)。
- **音效（Sounds）**：音效編輯器。見[音效](/editor/sounds)。

切換分頁時，舞臺、角色面板和選單列都保持原位。

## 積木區

積木區按分類從上到下列出積木：**運動**、**外觀**、**音效**、**事件**、**控制**、**偵測**、**運算**、**字串**、**變數** 和 **自製積木**。擴充功能分類在載入後加入下方，例如 **Bilup 積木**、**外掛**，或者擴充功能庫中擴充功能的分類。

- 積木區及其搜尋：[積木區](/editor/blocks-palette)
- 每個分類做什麼：[積木概覽](/blocks/overview)
- 加入擴充功能積木：[擴充功能概覽](/extensions/overview)

## 工作區

中間區域用來拼裝程式。積木會吸附在一起，註解可以附著在積木上，右鍵選單提供複製和刪除。Bilup 加入了用於跳轉到積木和變數的查詢欄、用於儲存視角位置的工作區書籤，以及讓積木可以傳回值的自訂回報積木。

- 工作區本身：[工作區](/editor/workspace)
- 跳轉到任意積木或變數：[查詢欄](/editor/find-bar)
- 在大專案中儲存位置並跳轉：[書籤](/editor/bookmarks)
- 定義你自己的積木：[自訂積木](/editor/custom-blocks)

## 舞臺

舞臺在右側，上方是它的控制按鈕：

- **綠旗（green flag）** 啟動專案；**停止（stop）** 停下所有程式。
- **暫停（Pause）** 和 **單格（frame step）** 按鈕可以顯示在它們旁邊。兩者都在[設定](/editor/settings)中啟用，單格會在專案暫停時前進一格。
- 舞臺尺寸按鈕在隱藏、小、大和全螢幕版面之間切換，全螢幕按鈕播放專案時不帶編輯器。

- 舞臺及其控制：[舞臺](/editor/stage)
- 修改舞臺尺寸：[自訂舞臺大小](/advanced/custom-stage-size)
- 修改影格率：[自訂 FPS](/advanced/custom-fps)

## 角色面板

舞臺下方是角色清單，上面顯示所選角色的名稱、位置、大小、方向和可見性。面板右下角的圓形新增角色按鈕開啟角色庫、驚喜、繪製和上傳選項。

- 管理角色：[角色](/editor/sprites)

## 背包

背包是編輯器底部的一條可摺疊列。開啟它可以在專案之間拖曳角色、造型、音效和程式。它綁定到你的帳戶而不是單一專案，所以其中的內容在多次工作階段之間都能用。

- 在專案之間重複使用素材：[背包](/editor/backpack)

## 右下角控制項

右下角有兩組小控制項。在工作區裡，縮放控制項可以放大、縮小和重設視圖。在角色面板裡，新增角色按鈕開啟新增角色選單。兩者分別在[工作區](/editor/workspace)和[角色](/editor/sprites)中介紹。

## 工具選單

**工具（Tools）** 選單彙整了 Bilup 較大的工具：

- **Git**：版本控制，包括 git.bilup.org 上的倉庫。見[Git](/editor/git)。
- **終端機（Terminal）**：一個進階的實驗性終端機。
- **即時協作（Live Collaboration）**：主持或加入共享編輯房間。見[協作](/editor/collaboration)。
- **偵錯器（Debugger）** 和 **變數管理器（Variable Manager）**：檢查執行過程並批次編輯變數。見[偵錯器](/editor/debugger)和[變數管理器](/editor/variable-manager)。
- **專案資源管理器（Project Assets Manager）**、**簡單專案分析器（Simple Project Analyzer）**、**效能分析器（Performance Profiler）** 和 **待辦（ToDo）**：檢查素材、尋找專案問題、分析效能並維護工作清單。這些是外掛；見[外掛](/editor/addons)。
- **加入擴充功能（Add Extension）** 和 **管理擴充功能（Manage Extensions）**：載入、匯入和檢視擴充功能。見[擴充功能概覽](/extensions/overview)。

## 另見

- [編輯器介面](/editor/interface)
- [快速開始](/getting-started/quick-start)
- [主題](/editor/themes)和[快速鍵](/editor/shortcuts)
- [專案管理](/editor/project-management)
