---
title: 擴充功能概覽
sidebar_position: 1
---

# 擴充功能概覽

擴充功能新增不屬於核心分類的積木。載入後，擴充功能作為自己的分類出現在積木區底部。有些擴充功能只新增積木；另一些會連線攝影機、藍牙硬體或網際網路上的伺服器。

## 新增擴充功能

開啟擴充功能庫有三種方式：

- 點選**新增擴充功能**，即積木區下方的加號按鈕。
- 按 **Ctrl+.**（此快速鍵在[鍵盤快速鍵](/editor/shortcuts)中列為*開啟擴充功能庫*）。
- 使用[選單列](/editor/menu-bar)中的**工具 → 新增擴充功能**。

擴充功能庫開啟時先顯示內建擴充功能，然後是一條分隔線，接著是 Bilup 擴充功能庫卡片和來自該庫的擴充功能。用搜尋框和左側的標籤清單篩選。打勾表示你已經載入的擴充功能；再次點選它會切換到該分類，而不是重新載入。

如果你用**隱藏擴充功能按鈕**設定隱藏了這個按鈕，鍵盤快速鍵和工具選單仍然可用。

擴充功能儲存在專案中，而不是你的瀏覽器裡。儲存的專案會記錄擴充功能 ID，對於從 URL 載入的擴充功能還會記錄這些 URL。只要擴充功能仍然可用，任何開啟這個專案的人都會得到相同的分類。

## 內建、擴充功能庫與自訂

| 類型 | 來源 | 沙箱 |
| --- | --- | --- |
| 內建 | 與編輯器捆綁；可離線載入 | 作為受信任程式碼執行 |
| 擴充功能庫 | 從 [extensions.bilup.org](https://extensions.bilup.org/) 即時列出；首次使用時下載 `.js` | 非沙箱，因為擴充功能庫是受信任來源 |
| 自訂 | 你提供的 URL、`.js` 檔案或貼上的原始碼 | 由你選擇，但有限制；見[自訂擴充功能](/extensions/custom-extension) |

擴充功能庫中的 **Bilup 擴充功能庫**（Bilup Gallery）卡片會開啟擴充功能庫網站，你可以在那裡瀏覽、搜尋並閱讀每個擴充功能的頁面。同一個擴充功能庫也能在編輯器內瀏覽，所以你不必離開專案。**自訂擴充功能庫**（Custom Gallery）項目則不同：它透過指向一個 JSON 索引來新增整個擴充功能庫，例如某個學校自己的收藏。

## 內建清單

| 擴充功能庫項目 | ID | 說明 |
| --- | --- | --- |
| [Bilup 積木](/extensions/bilup-blocks) | `tw` | 兩個工具積木；與 Scratch 不相容 |
| [補丁](/extensions/patching) | `patching` | 執行 JavaScript；與 Scratch 不相容 |
| [自訂擴充功能](/extensions/custom-extension) | `custom_extension` | 從 URL、檔案或原始碼載入擴充功能 |
| 自訂擴充功能庫 | `custom_extension_gallery` | 透過 URL 或本地 JSON 檔案新增一個擴充功能庫 |
| [音樂](/extensions/music) | `music` | 樂器、鼓、速度 |
| [畫筆](/extensions/pen) | `pen` | 繪製、蓋圖章、列印文本 |
| [影片偵測](/extensions/video-sensing) | `videoSensing` | 攝影機運動 |
| [人臉感知](/extensions/face-sensing) | `faceSensing` | 從擴充功能庫下載；攝影機人臉追蹤 |
| [文字朗讀](/extensions/text-to-speech) | `text2speech` | 需要網際網路 |
| [翻譯](/extensions/translate) | `translate` | 需要網際網路 |
| [Makey Makey](/extensions/makey-makey) | `makeymakey` | 鍵盤式輸入 |
| [micro:bit](/extensions/micro-bit) | `microbit` | 藍牙和 Scratch Link |
| [LEGO MINDSTORMS EV3](/extensions/ev3) | `ev3` | 藍牙和 Scratch Link |
| [LEGO BOOST](/extensions/boost) | `boost` | 藍牙和 Scratch Link |
| [LEGO Education WeDo 2.0](/extensions/wedo2) | `wedo2` | 藍牙和 Scratch Link |
| [Go Direct 力和加速度](/extensions/force-and-acceleration) | `gdxfor` | 藍牙和 Scratch Link |

## 許可權與硬體

硬體擴充功能在你載入時會開啟連線對話方塊，並在自己的分類裡保留一個狀態按鈕，方便你以後重新連線或中斷。它們需要三樣東西：相容的瀏覽器、已開啟的藍牙、以及已安裝並正在執行的 Scratch Link 助手。如果缺少 Scratch Link 或藍牙已關閉，對話方塊會直接說明，而不是去掃描。WeDo 2.0 和 BOOST 會自動掃描；其他裝置需要你從清單中選擇。

攝影機擴充功能會向你的瀏覽器請求攝影機許可權。瀏覽器按站點記住答案，所以被封鎖的攝影機會一直失敗，直到你修改該站點的許可權。影片偵測在指令碼開啟影片時開啟攝影機，人臉感知使用同一條攝影機管線。

文字朗讀和翻譯每次使用都會呼叫線上服務。它們無需網路連線即可載入，但離線時不產生語音或翻譯。

## 與 Scratch 的相容性

Bilup 積木、補丁、擴充功能庫中的擴充功能和自訂擴充功能被標記為與 Scratch 不相容。在啟用其中任何一個之前，Bilup 會讓你確認，因為使用它的專案無法上傳到 Scratch 網站。

內建清單中的其他所有擴充功能都使用與 Scratch 相同的擴充功能 ID、積木 opcode 和引數名，所以使用它們的專案仍能在 Scratch 中開啟。如果你需要這個保證，也請避開[畫筆](/extensions/pen)頁面上介紹的 Bilup 專有畫筆積木。

## 編寫你自己的擴充功能

擴充功能用 JavaScript 編寫。先從[自訂擴充功能簡介](/building-extensions/introduction)開始，再讀[沙箱](/building-extensions/sandbox)和[非沙箱](/building-extensions/unsandboxed)，然後決定你的擴充功能該怎麼載入。想跟著一個從空檔案做到合併拉取請求的完整例子走一遍，請看[為擴充功能庫編寫擴充功能](/extensions/writing-extensions/overview)。要在擴充功能庫中發佈擴充功能，請遵循[提交擴充功能](/extensions/push-rules)。
