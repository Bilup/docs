---
title: micro:bit
sidebar_position: 12
---

# micro:bit

**micro:bit**擴充功能把專案連線到 BBC micro:bit：它的兩個按鈕、運動感測器、5×5 LED 顯示屏和三個輸入引腳。這個擴充功能與編輯器捆綁，保持與 Scratch 相同的 ID 和積木文字。

從**新增擴充功能**載入它並選擇 **micro:bit**。

## 要求

板子透過藍牙與編輯器通訊，由 Scratch Link 助手橋接。你需要：

- 一臺已開啟藍牙的電腦，以及支援藍牙的瀏覽器。
- 已安裝並正在執行的 **Scratch Link**。沒有它，連線對話方塊會說*「Make sure you have Scratch Link installed and running」*。
- 一塊通訊韌體足夠新的 micro:bit。如果太舊，對話方塊會提供更新。

## 連線

載入擴充功能會開啟連線對話方塊。Bilup 掃描附近的板子；從清單中挑你的那臺，然後等**已連線**。這個擴充功能在擴充功能庫中被標記為需要網路連線，分類裡保留一個狀態按鈕，讓你看到連線狀態、重新連線或之後中斷。

如果板子沒有出現，對話方塊提供**更新我的裝置**。這個流程會讓你用 USB 線連線 micro:bit，按**執行更新**，然後透過 USB 刷入通訊韌體。如果韌體早於 WebUSB 支援，對話方塊則改為連結到 microbit.org 上的韌體指南。

## 積木

| 積木 | 類型 | 作用 |
| --- | --- | --- |
| `when [BTN] button pressed` | 帽子積木 | 按鈕 A、B 或任一按鈕被按下時執行 |
| `[BTN] button pressed?` | 布林積木 | 按鈕被按住時為真 |
| `when [GESTURE]` | 帽子積木 | 在 **moved**、**shaken** 或 **jumped** 時執行 |
| `display [MATRIX]` | 指令積木 | 在 5×5 顯示屏上點亮一個圖案；點選積木編輯 LED |
| `display text [TEXT]` | 指令積木 | 在顯示屏上滾動文本 |
| `clear display` | 指令積木 | 關閉每個 LED |
| `when tilted [DIRECTION]` | 帽子積木 | 朝 **front**、**back**、**left**、**right** 或 **any** 傾斜時執行 |
| `tilted [DIRECTION]?` | 布林積木 | 朝那個方向傾斜時為真 |
| `tilt angle [DIRECTION]` | 回報積木 | 回報某個方向的角度 |
| `when pin [PIN] connected` | 帽子積木 | 引腳 0、1 或 2 與地連通時執行 |

引腳積木是做自製開關時要用的那個：在某個引腳和 GND 之間接一個按鈕或一片鋁箔，電路閉合時帽子積木就會觸發。

## 提示

- 顯示屏很小，板子也只認得普通字母，所以 *display text* 可能會丟掉帶重音的字母和不常見的符號。
- 手勢在板子上偵測，所以搖線纜而不是搖板子不會有效果。
- 一次只能連線一塊板子。把電腦交給別人之前先中斷，否則他們的專案可能會佔用連線。

## 安全使用

這個擴充功能是通往已配對裝置的細橋。它不讀取檔案或螢幕，交換的資料只留在板子和瀏覽器之間。藍牙配對由 Scratch Link 和作業系統處理；Bilup 永遠看不到你系統的藍牙設定。

## 另請參閱

- [偵測積木](/blocks/sensing)
- [擴充功能概覽](/extensions/overview)
- [LEGO BOOST](/extensions/boost)
