---
title: LEGO Education WeDo 2.0
sidebar_position: 15
---

# LEGO Education WeDo 2.0

**LEGO Education WeDo 2.0**擴充功能控制 WeDo 2.0 智慧集線器：它的馬達輸出、燈、揚聲器，以及距離和傾斜感測器。這個擴充功能與編輯器捆綁，保持與 Scratch 相同的 ID 和積木文字。

從**新增擴充功能**載入它並選擇 **LEGO Education WeDo 2.0**。

## 要求

集線器透過藍牙連線，由 Scratch Link 助手橋接。你需要：

- 一臺已開啟藍牙的電腦，以及支援藍牙的瀏覽器。
- 已安裝並正在執行的 **Scratch Link**。
- 一個電池已充電、並接好馬達和感測器的 WeDo 2.0 智慧集線器。

載入擴充功能會開啟連線對話方塊。WeDo 2.0 會自動掃描：開啟集線器，找到後它就會出現在對話方塊裡。如果沒有，對話方塊提供**重試**和**更新我的裝置**。

## 馬達

馬達選單有四個選項：**motor**（預設輸出）、**motor A**、**motor B** 和 **all motors**。集線器有兩個輸出，所以單埠積木用於一個附件，*all motors* 同時驅動兩個。

| 積木 | 作用 |
| --- | --- |
| `turn [MOTOR] on for [TIME] seconds` | 執行 0–15 秒 |
| `turn [MOTOR] on` | 啟動並讓它一直轉 |
| `turn [MOTOR] off` | 停住它 |
| `set [MOTOR] power to [POWER]` | 設定驅動功率，0–100 |
| `set [MOTOR] direction to [DIRECTION]` | **this way**、**that way** 或 **reverse** |

## 燈、音效與感測器

| 積木 | 類型 | 作用 |
| --- | --- | --- |
| `set light color to [HUE]` | 指令積木 | 設定集線器 LED 的顏色，0–360 |
| `play note [NOTE] for [TIME] seconds` | 指令積木 | 在集線器上播放一個音調 |
| `when distance [OP] [REFERENCE]` | 帽子積木 | 距離讀數 `<` 或 `>` 某個值時執行 |
| `distance` | 回報積木 | 目前距離感測器讀數 |
| `when tilted [DIRECTION]` | 帽子積木 | 朝 **up**、**down**、**left**、**right** 或 **any** 傾斜時執行 |
| `tilted [DIRECTION]?` | 布林積木 | 朝那個方向傾斜時為真 |
| `tilt angle [DIRECTION]` | 回報積木 | 某個方向的傾斜角 |

距離用感測器自己的單位回報，不是公分。在感測器前面移動物體，同時觀察 *distance* 回報積木，以此挑一個閾值。

## 提示

- 功率和方向會保持，所以在指令碼開頭設定一次，然後使用開/關和帶時長的積木。
- 帶時長的馬達積木會等滿整個時長，即使沒接馬達，這讓計時可預測。
- 距離和傾斜來自插在輸入埠上的運動感測器，所以移動或傾斜感測器本身，而不是集線器。
- 專案停止時馬達會停。長時間執行的模型不該指望索引標籤關閉後馬達還轉。
- 用完從狀態按鈕中斷，否則集線器會一直連著那個編輯器索引標籤。

## 安全使用

這個擴充功能只傳送馬達、燈和音效指令，並讀取集線器的感測器。它不讀取檔案或螢幕。藍牙配對由 Scratch Link 和作業系統處理。執行驅動指令碼前，讓模型遠離桌邊。

## 另請參閱

- [LEGO BOOST](/extensions/boost)
- [LEGO MINDSTORMS EV3](/extensions/ev3)
- [擴充功能概覽](/extensions/overview)
