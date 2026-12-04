---
title: 設定
sidebar_position: 16
---

[選單列](/editor/menu-bar)中的**設定（Settings）**按鈕開啟設定視窗。它控制編輯器的外觀、執行時行為和工具。

側邊欄有一個搜尋框，頁面分為**一般（General）**、**外觀（Appearance）**、**工具（Tools）**和**進階（Advanced）**組。桌面應用程式增加一個**桌面（Desktop）**組。大多數列有一個帶說明的 **?** 按鈕。

## 尋找設定

在**搜尋設定（Search settings）**中輸入以篩選頁面列表。搜尋匹配頁面名稱和額外關鍵字，所以 `fps` 會找到一般。如果沒有任何匹配，側邊欄顯示**沒有匹配的設定（No settings match）**。按 `Enter` 開啟第一個結果。

## 一般

### 精選

| 設定 | 作用 |
| --- | --- |
| **60 FPS（自訂 FPS，Custom FPS）** | 每秒執行指令碼 60 次而不是 30 次。大多數專案在 60 FPS 下不能正確執行。說明文字連結到一個用於其他幀率的欄位。 |
| **插值（Interpolation）** | 平滑角色運動。對 3D、光線追蹤、畫筆密集或緩慢的專案應避免使用。 |
| **高質量畫筆（High Quality Pen）** | 提高畫筆解析度並減少座標取整。 |
| **防卡死計時器（Warp Timer）** | 偵測卡住的迴圈並保持標籤頁回應。它只在編輯器中預設開啟。 |

### 移除限制

| 設定 | 作用 |
| --- | --- |
| **無限分身（Infinite Clones）** | 移除 300 個分身的限制。 |
| **移除圍欄（Remove Fencing）** | 讓角色可以離開舞臺、自由調整大小，並在螢幕外也能偵測觸碰。 |
| **移除雜項限制（Remove Miscellaneous Limits）** | 移除音效和畫筆大小的限制。 |
| **停用編譯器（Disable Compiler）** | 開啟它會讓指令碼在編輯時立即更新。通常保持關閉。 |
| **停用雲端變數（Disable Cloud Variables）** | 保留雲端變數，但在關閉之前阻止它們連線。 |

### 雲端服務

**雲端變數伺服器（Cloud Variable Server）** 設定雲端變數的伺服器。URL 必須以 `ws://` 或 `wss://` 開頭。

### 危險區

| 設定 | 作用 |
| --- | --- |
| **自訂舞臺大小（Custom Stage Size）** | 替換 480×360。每邊接受 0 到 1024；640×360 給出寬螢幕舞臺。 |
| **在專案中儲存設定（Store settings in project）** | 在專案載入時套用所選的設定。防卡死計時器和停用編譯器不會被儲存。 |
| **在專案中儲存主題（Store theme in project）** | 同時把當前主題儲存在專案中。 |

## 編輯器（Editor）

| 分區 | 設定 |
| --- | --- |
| **舞臺（Stage）** | **顯示暫停按鈕（Show Pause Button）**、**顯示單步幀按鈕（Show Frame Step Button）**、**方形舞臺邊角（Square Stage Corners）**。`Alt+X`（macOS 上是 `Option+X`）也可以暫停。 |
| **積木區（Block Palette）** | **隱藏擴充功能按鈕（Hide Extension Button）**、**隱藏可擴充操作符箭頭（Hide Extendable Operator Arrows）**、**解除積木區裁切（Unclip Block Palette）**、**僅原版相容積木（Vanilla Compatible Blocks Only）**。 |
| **介面（Interface）** | **隱藏刪除按鈕（Hide Delete Button）**、**隱藏背包（Hide Backpack）**。 |

## 外觀

| 頁面 | 它控制什麼 |
| --- | --- |
| **主題（Theme）** | Light、Dark 或 Midnight，強調色，以及選單列顏色。請參閱[主題](/editor/themes)。 |
| **自訂主題（Custom themes）** | 儲存的外觀和漸層主題，帶有匯入和匯出。 |
| **樣式（Styles）** | **標籤頁樣式（Tab Style）**（MistWarp、TurboWarp、ScratchBox）、**標籤頁外觀（Tab Looks）**（Default、Icon Only、Text Only）、**視窗樣式（Window Style）**（MistWarp、macOS、Windows 10）。 |
| **選單列（Menu Bar）** | **佈局（Layout）** 設定左對齊或居中對齊以及左/右區域。**選單項目（Menu Items）** 切換選單標籤、積木、造型和音效數量、複雜度評分以及媒體錄製器。 |
| **積木（Blocks）** | 積木顏色：Original、High Contrast 或 Dark（Beta），加上貓咪帽積木（Cat Hat Blocks）以及到積木顏色外掛設定的連結。 |
| **桌布（Wallpaper）** | 背景圖片、不透明度、暗度和格線。 |
| **字型（Fonts）** | 編輯器字型，包括 Google Fonts 和最近使用的字型。 |
| **毛玻璃（Frosted Glass）** | 半透明主題及其設定。 |
| **編輯器（Editor）** | 上面的舞臺、積木區和介面開關。 |
| **載入畫面（Loading Screen）** | 積木動畫、標題、進度條、詳情、GitHub 連結和引言。 |

## 工具

| 頁面 | 選項 |
| --- | --- |
| **自動儲存（Autosave）** | **啟用自動儲存（Enable autosave）**（預設關閉）、間隔 1–60 分鐘（預設 5）、通知，以及**僅自動儲存已更改的專案（Only autosave changed projects）**。 |
| **偵錯器（Debugger）** | **高亮執行中的積木（Highlight running blocks）**、**綠旗時清除日誌（Clear logs on green flag）**、**記錄綠旗點擊（Log green flag clicks）**、**記錄分身建立（Log clone creation）**、**記錄超出分身限制（Log when the clone limit is exceeded）**、**記錄廣播（Log broadcasts）**和**動畫圖表（Animated graphs）**。請參閱[偵錯器](/editor/debugger)。 |
| **版本控制（Version Control）** | **作者名稱（Author name）**、**作者電子郵件（Author email）**和**預設分支名稱（Default branch name）**（預設 `main`）。請參閱[Git 版本控制](/editor/git)。 |
| **變數管理器（Variable Manager）** | 預設檢視（全部、變數、清單、雲端）、即時更新、更新間隔和顯示限制。 |

## 實驗性（Experimental）

- **真實圖層索引（Real Layer Indexes）** 儲存圖層順序，而不把圖層限制為可繪製對象的數量。
- **區分大小寫的清單（Case Sensitive Lists）** 把 `a` 和 `A` 視為不同，這可以加快清單密集的專案。
- **啟用舞臺縮放（Enable Stage Resize）** 讓你拖動舞臺面板來調整其大小。
- **視窗動畫（Window Animation）** 為視窗新增淡入和縮放動畫。
- **積木延遲載入（Block Lazy Loading）** 只渲染可見工作區附近的積木。
- **儲存時嵌入 Git 倉庫（Embed Git Repository on Save）** 把 Fractch 樹和 `.git` 打包進 `.sb3`。要一個普通檔案就保持關閉。

## 語言和桌面

**語言（Language）** 更改介面語言。**鍵盤快速鍵（Keyboard Shortcuts）** 開啟[快速鍵管理器](/editor/shortcuts)。桌面應用程式的**桌面**頁面增加了更新通知、麥克風和攝影機裝置選擇、背景行為等。

## 設定、主題和專案

大多數設定儲存在瀏覽器中。**在專案中儲存設定** 改為把它們寫進專案，讓別人得到相同的執行時選項。外掛設定是分開的，位於[外掛](/editor/addons)頁面上。

## 另請參閱

- [主題](/editor/themes)和[外掛](/editor/addons)
- [選單列](/editor/menu-bar)
- [自訂 FPS](/advanced/custom-fps)、[自訂舞臺大小](/advanced/custom-stage-size)和[移除限制](/advanced/remove-limits)
