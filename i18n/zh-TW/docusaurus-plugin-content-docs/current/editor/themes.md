---
title: 主題
sidebar_position: 18
---

Bilup 主題改變介面、積木顏色、強調色、選單列、字型和工作區背景。你在[設定視窗](/editor/settings)的**外觀（Appearance）**組中管理它們，並且可以把整個外觀儲存為自訂主題。

## 介面主題

開啟**設定（Settings）→ 主題（Theme）**。該頁面顯示三個介面主題：

| 主題 | 外觀 |
| --- | --- |
| **Light** | 淺色面板和淺色工作區。 |
| **Dark** | 深色面板和深色工作區。 |
| **Midnight** | 用於低光環境的更深變體。 |

選擇一個卡片會立即套用主題。同一頁面還有**選單列顏色（Menu bar colors）**：**為選單列使用強調色（Use the accent color for the menu bar）**，以及設為自動、淺色或深色的**選單列文字（Menu bar text）**。

High Contrast 不是此列表中的介面主題。它是**積木（Blocks）**頁面上的一個積木顏色選項。

## 強調色

**主題**頁面在**強調色（Accent）**下列出強調色。目前調色盤是一個**顏色（Colors）**組：

紅色、橙色、黃色、綠色、淺藍色、藍色、紫色、茄子色和粉紅色。

強調色為按鈕、標籤頁和高亮著色。要在選單列上使用它，請開啟**為選單列使用強調色**。

## 積木顏色

開啟**設定 → 積木**。該頁面提供三種積木調色盤：

| 調色盤 | 描述 |
| --- | --- |
| **Original** | 標準的 Scratch 顏色。 |
| **High Contrast** | 更強的顏色和輪廓，便於閱讀。 |
| **Dark（Beta）** | 更深的積木顏色，旨在配合深色介面。 |

在調色盤卡片下方，**在外掛設定中自訂（Customize in Addon Settings）** 開啟積木顏色外掛，你可以設定各個分類的顏色。同一頁面還有**貓咪帽積木（Cat Hat Blocks）**，它在帽子積木上畫出貓耳朵和一張臉，以及**貓眼跟隨滑鼠游標（Cat eyes follow mouse cursor）**。兩者都在積木重新載入後生效。

## 毛玻璃

**設定 → 毛玻璃（Frosted Glass）** 是半透明主題的獨立頁面。開啟**啟用毛玻璃（Enable Frosted Glass）**，然後選擇一個預設：

- **Light**
- **Standard**
- **Rich**

你可以調整**模糊強度（Blur Intensity）**、**不透明度（Opacity）**、**明暗差異（Dark/Light Difference）**、**飽和度（Saturation）**和**邊緣高光（Edge Highlight）**。**低功耗模式（Low Power Mode）** 在大型視窗上使用實心玻璃色調而不是 GPU 模糊；選單和彈出視窗保持毛玻璃效果。

**套用於（Apply To）** 選擇哪些表面獲得該效果：**視窗（Window）**、**警示（Alerts）**、**通知（Notification）**、**快顯（Toast）**、**選單列選單（Menu Bar Menus）**、**右鍵選單（Context Menu）**和**彈出層 / 面板（Popover / Panels）**。

該頁面會讀取早期毛玻璃版本儲存的設定，所以現有的模糊、不透明度和明暗選擇會沿用。

## 自訂主題（Custom themes）

**設定 → 自訂主題** 儲存一個完整外觀的庫。你可以：

- **儲存目前外觀（Save current look）** — 在一個名稱下儲存你的強調色、淺色或深色模式、積木顏色、桌布和字型。
- **新增漸層（New gradient）** — 開啟漸層主題建置器。
- **匯入（Import）** — 從 JSON 檔案載入主題。
- **全部匯出（Export all）** — 在一個檔案中下載每個主題。

每個儲存的主題都可以被套用、編輯、下載或刪除。庫最多容納 50 個主題，當檔案包含作者時，匯入的主題會顯示作者。主題儲存在瀏覽器中，所以匯出它們以備份或遷移。

### 漸層建置器

漸層主題為強調色和選單列使用漸層：

- **顏色（Colors）** 是條上的色標。拖動一個色標來移動它，點擊它來改變其顏色，並新增或移除色標。
- **方向（Direction）** 設定漸層角度。
- **預設（Presets）** 從 Sunset、Ocean、Forest、Purple rain、Fire、Aurora、Space 或 Cherry 開始。
- **強調色（Accent color）** 是用於按鈕、標籤頁和高亮的純色。
- **試用（Try it on）** 在你編輯時到處套用該主題；關掉它回到之前的外觀。

給主題一個名稱，然後**儲存主題（Save theme）**或**儲存變更（Save changes）**。

## 字型

**設定 → 字型** 顯示所選字型和一個**最近使用（Recently used）**列表。**新增字型（Add Font）** 開啟字型管理器。Bilup 按名稱偵測 Google Fonts 並在需要時載入它們；其他字族作為系統字型使用。移除所選字型以回到預設。

## 桌布（Wallpaper）

**設定 → 桌布** 在工作區後面設定一個背景圖片。貼上一個**圖片 URL（Image URL）**或使用**上傳圖片（Upload Image）**，然後調整**不透明度（Opacity）**、**暗度（Darkness）**和**顯示格線（Show Grid）**。該頁面保留最近使用圖片的歷史；選擇一個來重用它，或選擇**無（None）**移除桌布。

## 選單列和視窗樣式

另外兩個頁面塑造編輯器周圍的框架：

- **選單列** 控制**佈局（Layout）**（左對齊或居中對齊，帶有單獨的左側選單和右上區域）和**選單項目（Menu Items）**（選單標籤、積木數量、造型數量、音效數量、複雜度評分和媒體錄製器）。
- **樣式（Styles）** 控制**標籤頁樣式（Tab Style）**（MistWarp、TurboWarp、ScratchBox）、**標籤頁外觀（Tab Looks）**（Default、Icon Only、Text Only）和**視窗樣式（Window Style）**（MistWarp、macOS、Windows 10）。桌面應用程式不能使用自訂視窗樣式。

## 在專案中儲存主題

專案可以攜帶自己的主題。在[設定](/editor/settings)中，開啟**一般（General）**，在**危險區（Danger Zone）**下勾選**在專案中儲存主題（Store theme in project）**，然後點擊**在專案中儲存設定（Store settings in project）**。當前主題隨專案儲存。

當有人在編輯器中開啟那個專案時，一個對話框詢問是套用專案主題還是保留當前主題，並帶有**不再詢問（Do not ask again）**選項。在社群專案頁面上，儲存的主題會套用到播放器，並有一個通知提供**使用我的主題（Use my theme）**。

## 另請參閱

- [設定](/editor/settings)
- [外掛](/editor/addons)
- [介面](/editor/interface)
