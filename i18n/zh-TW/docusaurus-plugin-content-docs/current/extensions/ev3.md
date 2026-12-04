---
title: LEGO MINDSTORMS EV3
sidebar_position: 13
---

# LEGO MINDSTORMS EV3

**LEGO MINDSTORMS EV3**擴充功能驅動 LEGO MINDSTORMS EV3 主機上的馬達並讀取感測器。這個擴充功能與編輯器捆綁，保持與 Scratch 相同的 ID 和積木文字。

從**新增擴充功能**載入它並選擇 **LEGO MINDSTORMS EV3**。

## 要求

主機透過藍牙連線，由 Scratch Link 助手橋接。你需要：

- 一臺已開啟藍牙的電腦，以及支援藍牙的瀏覽器。
- 已安裝並正在執行的 **Scratch Link**。
- 已開機、已啟用藍牙、PIN 設為 **1234** 的 EV3 主機。

新增擴充功能會開啟連線對話方塊，訊息是*「Connecting. Make sure the pin on your EV3 is set to 1234.」* 如果藍牙已關閉或 Scratch Link 沒有執行，對話方塊會說明這一點，而不是去掃描。

## 埠

馬達用輸出埠 **A**、**B**、**C** 或 **D** 定址。感測器用輸入埠 **1**、**2**、**3** 或 **4** 定址。如果某個積木指定的埠上什麼都沒插，它什麼也不做；指令碼仍會繼續。

## 積木

| 積木 | 類型 | 作用 |
| --- | --- | --- |
| `motor [PORT] turn this way for [TIME] seconds` | 指令積木 | 讓馬達正轉 0–15 秒 |
| `motor [PORT] turn that way for [TIME] seconds` | 指令積木 | 讓它朝相反方向轉 |
| `motor [PORT] set power [POWER] %` | 指令積木 | 設定馬達功率，0–100 |
| `motor [PORT] position` | 回報積木 | 目前旋轉位置，0–360 |
| `when button [PORT] pressed` | 帽子積木 | 該輸入埠上的觸動感測器被按下時執行 |
| `button [PORT] pressed?` | 布林積木 | 那個觸動感測器被按下時為真 |
| `when distance < [DISTANCE]` | 帽子積木 | 距離感測器讀數低於某個值（0–100）時執行 |
| `when brightness < [DISTANCE]` | 帽子積木 | 光感測器讀數低於某個值（0–100）時執行 |
| `distance` | 回報積木 | 目前距離感測器讀數 |
| `brightness` | 回報積木 | 目前光感測器讀數 |
| `beep note [NOTE] for [TIME] secs` | 指令積木 | 在主機揚聲器上播放一個音調 |

距離和亮度積木沒有埠輸入：主機把這兩個感測器作為自身的讀數來回報，所以把對應的感測器插到主機上，然後直接使用這些積木。

## 提示

- 帶時長的馬達積木會等滿整個時長，即使沒接馬達，所以一串這樣的積木能保持可預測的節奏。
- 馬達功率會保持。設定一次功率，然後用帶時長的積木做動作；時間到它們會停住馬達。
- 旋轉位置在 360 處迴繞，所以長時間轉動不會給出累計計數。
- 距離和亮度讀數是 0–100，不是公分或勒克斯。在真實的桌子或房間上校準閾值。
- 用完從狀態按鈕中斷主機；否則它會一直與這個編輯器索引標籤保持配對。

## 安全使用

這個擴充功能向已配對的主機傳送馬達和感測器指令。它不讀取檔案或螢幕，指令只留在主機和瀏覽器之間。擴充功能庫把硬體擴充功能標記為需要網路連線；Scratch Link 本身必須先安裝。測試新指令碼時讓輪子離開桌面。

## 另請參閱

- [LEGO BOOST](/extensions/boost)
- [LEGO Education WeDo 2.0](/extensions/wedo2)
- [擴充功能概覽](/extensions/overview)
