---
title: LEGO BOOST
sidebar_position: 14
---

# LEGO BOOST

**LEGO BOOST**擴充功能控制 LEGO BOOST 移動集線器：它的馬達、顏色感測器、傾斜感測器和內建燈。這個擴充功能與編輯器捆綁，保持與 Scratch 相同的 ID 和積木文字。

從**新增擴充功能**載入它並選擇 **LEGO BOOST**。

## 要求

集線器透過藍牙連線，由 Scratch Link 助手橋接。你需要：

- 一臺已開啟藍牙的電腦，以及支援藍牙的瀏覽器。
- 已安裝並正在執行的 **Scratch Link**。
- 一個已充電、並接好馬達、顏色感測器和傾斜感測器的 BOOST 移動集線器。

載入擴充功能會開啟連線對話方塊。BOOST 會自動掃描：開啟集線器、按它的按鈕，找到後它就會出現在對話方塊裡。如果沒有偵測到集線器，對話方塊提供**重試**和**更新我的裝置**。

## 馬達

馬達積木使用一個馬達選單，包含 **A**、**B**、**C**、**D**，外加兩個組合選項：**AB**（兩個驅動馬達一起）和 **ABCD**（所有埠）。位置回報積木只接受單一埠。

| 積木 | 作用 |
| --- | --- |
| `turn motor [MOTOR] for [TIME] seconds` | 讓馬達執行一段時長 |
| `turn motor [MOTOR] for [ROTATIONS] rotations` | 讓馬達轉指定的圈數 |
| `turn motor [MOTOR] on` | 啟動馬達並讓它一直轉 |
| `turn motor [MOTOR] off` | 停住馬達 |
| `set motor [MOTOR] speed to [POWER] %` | 設定速度，0–100 |
| `set motor [MOTOR] direction [DIRECTION]` | **this way**、**that way** 或 **reverse** |
| `motor [MOTOR] position` | 單一馬達的旋轉位置 |

## 感測器與燈光

| 積木 | 類型 | 作用 |
| --- | --- | --- |
| `when [COLOR] brick seen` | 帽子積木 | 顏色感測器看到某色積木時執行 |
| `seeing [COLOR] brick?` | 布林積木 | 那個顏色在視野中時為真 |
| `when tilted [DIRECTION]` | 帽子積木 | 集線器朝 **up**、**down**、**left**、**right** 或 **any** 傾斜時執行 |
| `tilt angle [DIRECTION]` | 回報積木 | 某個方向的傾斜角 |
| `set light color to [HUE]` | 指令積木 | 設定集線器燈的顏色，0–360 |

顏色選單包含 **red**、**blue**、**green**、**yellow**、**white**、**black** 和 **any color**。光線條件會影響感測器：陰影裡的彩色積木可能讀成黑色，明亮的反光可能讀成白色。

## 提示

- 方向會一直保持到你改變它；*turn motor on* 積木使用的是最後設定的方向和速度。
- 在地毯或斜坡上，按圈數的積木比按時長的積木更可重複，因為它在固定的圈數後停下。
- 驅動用 **AB**，手臂和附件用單一埠。
- 集線器的燈由色相控制。設定色相改變的是顏色，不是亮度。
- 用完從狀態按鈕中斷，否則集線器會一直連著那個編輯器索引標籤。

## 安全使用

這個擴充功能只與已配對的集線器交換指令和感測器讀數。它不讀取檔案或螢幕。藍牙配對由 Scratch Link 和作業系統處理。執行驅動指令碼前，把模型放在地板或桌面上，並留出移動空間。

## 另請參閱

- [LEGO Education WeDo 2.0](/extensions/wedo2)
- [LEGO MINDSTORMS EV3](/extensions/ev3)
- [擴充功能概覽](/extensions/overview)
