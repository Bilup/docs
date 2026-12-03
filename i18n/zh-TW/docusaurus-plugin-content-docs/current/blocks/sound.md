---
title: 音效積木
sidebar_position: 4
---

音效積木播放掛在角色或舞臺上的音效，並控制音量和音訊效果。在[音效標籤頁](/editor/sounds)裡新增和編輯音效。播放音符、鼓點和速度是另一組積木，位於 [Music 擴充功能](/extensions/music)。

## 積木

| 積木 | 形狀 | 說明 |
| --- | --- | --- |
| `play sound (Meow) until done` | 堆疊 | 等音效播完，下一塊積木才執行。 |
| `start sound (Meow)` | 堆疊 | 啟動音效並立即繼續。 |
| `stop all sounds` | 堆疊 | 停止專案裡每個角色和舞臺上的所有音效。 |
| `change (pitch) effect by (10)` | 堆疊 | 選單：`pitch`、`pan left/right`。 |
| `set (pitch) effect to (100)` | 堆疊 | 把效果設為絕對值。 |
| `clear sound effects` | 堆疊 | 把音調和左右平衡重設為 0。 |
| `change volume by (-10)` | 堆疊 | 調整這個目標的音量。 |
| `set volume to (100) %` | 堆疊 | 設定音量，限制在 0-100。 |
| `volume` | 報告 | 目前音量，以百分比表示。 |

音效選單按名字列出目標自己的音效；輸入編號則按它在清單中的位置播放。音調預設限制在 -360 到 360，左右平衡限制在 -100 到 100。開啟 **移除雜項限制（Remove Miscellaneous Limits）** 後，音調可以達到 -1000 到 1000。

音效效果屬於目標，所以分身開始時會複製父層的音調和左右平衡，之後各自獨立變化。專案停止時音量和效果會重設，按下停止標誌也會停掉所有還在播放的音效。

## 範例

**點選回饋。** 在 `when this sprite clicked` 指令碼開頭放 `play sound (Pop) until done`，在指令碼其餘部分執行前給出聽得見的確認。`start sound (Pop)` 做同樣的事但不等待，適合快速連點。

**音樂淡出。** `repeat (10)` 裡放 `change volume by (-10)` 和 `wait (0.1) seconds`，音量會一步步降下來；後面接 `stop all sounds` 乾淨收尾。

**左右掃過。** `set (pan left/right) effect to (-100)` 之後，在 `repeat (20)` 裡放 `change (pan left/right) effect by (10)` 和 `wait (0.05) seconds`，能讓循環播放的音效掃過立體聲聲場。

## 另請參閱

- [音效標籤頁](/editor/sounds)
- [Music 擴充功能](/extensions/music)
- [移除雜項限制](/advanced/remove-limits)，了解更大的效果範圍
