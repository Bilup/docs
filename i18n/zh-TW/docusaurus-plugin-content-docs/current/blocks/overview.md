---
title: 積木概覽
sidebar_position: 1
---

積木是你拼在一起搭建專案的零件。每塊積木是一條指令，一疊積木就是一個指令碼。Bilup 使用 Scratch 的積木語言，所以你熟悉的專案在這裡能原樣執行，另外還額外加了幾塊積木。

## 積木形狀

積木的形狀告訴你它放在哪裡、做什麼。

- **帽子積木**頂部是圓的。當某件事發生時，它們啟動指令碼，比如 `when green flag clicked`，它們上方不能放任何東西。
- **堆疊積木**是矩形的，上方有凹口，下方有凸起。它們做一件事並把控制權往下傳，比如 `move 10 steps`。
- **C 形積木**包裹其他積木，比如 `repeat 10` 或 `if ... then`。裡面的積木按 C 形積木的規則執行。
- **報告積木**是圓角橢圓，報告一個值，比如 `x position` 或 `answer`。它們插進圓角的插槽。
- **布林積木**是帶尖角的六邊形，報告真或假，比如 `mouse down?`。它們插進六邊形的插槽。
- **終止積木**底部是平的，所以後面接不了任何東西。`delete this clone` 就是一塊終止積木。

## 積木區與分類

[工作區](/editor/workspace)左側的積木區按分類組織積木，每個分類有一種顏色，該分類的積木都繼承這個顏色。下面的順序就是積木區使用的順序。

| 分類 | 顏色 | 包含內容 | 頁面 |
| --- | --- | --- | --- |
| 運動 | `#4C97FF` | 位置、方向、滑行 | [運動積木](/blocks/motion) |
| 外觀 | `#9966FF` | 造型、背景、大小、效果、說話 | [外觀積木](/blocks/looks) |
| 音效 | `#CF63CF` | 播放音效、音量、音訊效果 | [音效積木](/blocks/sound) |
| 素材 | `#6E7A8A` | 專案自訂的素材庫 | [Bilup 額外積木](/blocks/bilup-extras) |
| 事件 | `#FFBF00` | 帽子積木與廣播 | [事件積木](/blocks/events) |
| 控制 | `#FFAB19` | 迴圈、條件、等待、分身 | [控制積木](/blocks/control) |
| 偵測 | `#5CB1D6` | 滑鼠、鍵盤、計時器、其他角色 | [偵測積木](/blocks/sensing) |
| 運算 | `#59C059` | 數學與邏輯 | [運算積木](/blocks/operators) |
| 字串 | `#00A6A6` | 拼接與切分文字 | [運算積木](/blocks/operators) |
| 變數 | `#FF8C1A` | 變數與清單 | [變數和清單](/blocks/variables) |
| 自製積木 | `#FF6680` | 你自己定義的積木 | [自製積木](/blocks/my-blocks) |
| Bilup | `#75C1C4` | `tw` 擴充功能的積木 | [Bilup 額外積木](/blocks/bilup-extras) |

清單積木用略有不同的橙色 `#FF661A`，以便和單值變數區分開。[積木區](/editor/blocks-palette)頁面介紹圓點、搜尋和版面。

有些分類會根據目前選中的對象顯示精簡的積木集。選中[舞臺](/editor/stage)時，運動分類會被替換成「已選中舞臺：沒有運動積木」的提示，而只對角色有效的外觀積木和偵測積木（說話、大小、圖層、碰到、拖曳模式）會隱藏，因為舞臺用不了它們。

## 核心積木與擴充功能積木

上面表格裡的每個分類都是核心分類：每個專案都自帶，不用載入，並且儲存成 Scratch 認識的格式。核心分類總是以相同順序出現。

[擴充功能](/extensions/overview)不一樣。載入一個擴充功能會把它的分類追加到積木區底部，順序按你載入的先後，使用擴充功能自己的顏色。Pen、Music、Video Sensing、Text to Speech、Translate 以及各個硬體擴充功能都是這樣。擴充功能積木以擴充功能 opcode 的形式儲存，所以使用它們的專案在執行時需要裝著同一個擴充功能。

積木區裡有兩項是 Bilup 特別處理的擴充功能：

- **Bilup**（`tw`）是 Bilup Blocks 擴充功能。它排在擴充功能列表的第一個，並被標記為與 Scratch 不相容，所以用了它的專案無法在 scratch.mit.edu 上執行。
- **Patching** 只在你加入了 [Patching 擴充功能](/extensions/patching)之後出現。它的積木執行 JavaScript，需要編譯器。

## 編譯器說明

Bilup 在執行前把指令碼編譯成 JavaScript。核心積木、本站介紹的額外積木以及大多數擴充功能積木都有編譯實作，所以專案在編譯和直譯兩種方式下行為一致。少數積木會回退到直譯器，外掛或在關閉編譯器時 Patching 擴充功能也可能表現不同。如果專案停止時指令碼不更新，通常就是[停用編譯器](/advanced/disable-compiler)這項設定造成的。

## 另請參閱

- [積木區](/editor/blocks-palette)
- [工作區](/editor/workspace)
- [Bilup 額外積木](/blocks/bilup-extras)，收錄原版 Scratch 沒有的積木
- [擴充功能概覽](/extensions/overview)
