---
title: URL 引數
sidebar_position: 3
---

# URL 引數

Bilup 在頁面載入時從查詢字串讀取選項。引數可以開啟某個功能或設定某個值，這讓連結可重現，也讓嵌入能攜帶正確的選項。

語法是標準的：`?` 開始查詢，`name=value` 對用 `&` 連接，開關沒有值。

```
https://com.bilup.org/123456789?turbo&fps=60&username=alice
```

除特別說明外，這些引數在 `/editor.html` 的編輯器、播放器和嵌入播放器裡都有效。它們在啟動時套用一次；之後修改設定可能改寫 URL，所以從網址列複製的連結反映目前狀態。

## 載入專案

| 引數 | 作用 | 範例 |
| --- | --- | --- |
| 專案 ID（路徑） | 按數字 ID 載入專案。 | `https://com.bilup.org/123456789` |
| `project_url` | 從直連網址載入 `.sb3` 或 `project.json`。主機必須允許 [CORS](/advanced/cors)；省略通訊協定時按 `https://` 處理。 | `?project_url=https://example.com/project.sb3` |
| `clone` | 在開啟專案之前從 git 儲存庫複製它。 | `?clone=https://git.bilup.org/user/repo.git` |
| `token` | 按 ID 載入時提供 Scratch 專案權杖，而不是向詮釋資料服務索取。 | `?token=abc123` |

`project_url` 和專案 ID 是二選一的關係。當同時有 `project_url` 和 `platform_project` 時，嵌入把它們當作一個專案：ID 給它命名，URL 提供資料。

## 執行階段

| 引數 | 作用 | 範例 |
| --- | --- | --- |
| `fps` | 設定[影格率](/advanced/custom-fps)。接受 `0` 或正數；負數會彈出警告並被拒絕。 | `?fps=60` |
| `60fps` | 用於 60 FPS 的舊開關。存在 `fps` 時被忽略。Bilup 自己更新 URL 時會移除它。 | `?60fps` |
| `turbo` | 開啟渦輪模式。 | `?turbo` |
| `interpolate` | 開啟[插值](/advanced/interpolation)。 | `?interpolate` |
| `hqpen` | 開啟[高品質畫筆](/advanced/high-quality-pen)。 | `?hqpen` |
| `nocompile` | [停用編譯器](/advanced/disable-compiler)。 | `?nocompile` |
| `stuck` | 開啟[防卡死計時器](/advanced/warp-timer)。`warp_timer` 可作為別名接受。 | `?stuck` |
| `clones` | 設定分身數量上限。必須是 0 或更大的數字；其他值會彈出警告並被忽略。 | `?clones=1000` |
| `offscreen` | [移除圍欄](/advanced/remove-fencing)，讓角色可以離開舞臺。 | `?offscreen` |
| `limitless` | [移除雜項限制](/advanced/remove-limits)。 | `?limitless` |

`fps=0` 跟隨顯示器的重新整理率：執行階段每一動畫影格推進一步，分頁隱藏時推進和繪製都會停止。設定會拒絕 0，所以 URL 是設定它的唯一方式。

## 顯示

| 引數 | 作用 | 範例 |
| --- | --- | --- |
| `size` | 以 `WIDTHxHEIGHT` 設定[自訂舞臺大小](/advanced/custom-stage-size)。只在啟動時讀取一次。 | `?size=640x360` |
| `scale` | 在全螢幕時把舞臺寬度限制為舞臺自身寬度的 `scale` 倍。`scale=1` 保持原始大小。 | `?scale=1` |
| `fullscreen-background` | 設定全螢幕時舞臺背後的顏色。值是 CSS，所以要把 `#` 轉義為 `%23`。 | `?fullscreen-background=%23111` |
| `startFullscreen` | 進入一次全螢幕，然後把自己從 URL 裡移除，這樣之後重新整理不會再次強制全螢幕。 | `?startFullscreen` |

`size` 在每一邊都被夾在 1 到 4096 像素之間。設定欄位標的是 0–1024，但它們使用同一個 4096 上限，所以兩條路徑接受相同的範圍。

## 帳號與雲端變數 {#accounts-and-cloud}

| 引數 | 作用 | 範例 |
| --- | --- | --- |
| `username` | 設定 `username` 積木和[雲端變數](/advanced/cloud-variables)使用的名稱。它不會寫入本機儲存。 | `?username=alice` |
| `cloud_host` | 把雲端變數指向另一個 WebSocket 伺服器。當你修改**雲端變數伺服器（Cloud Variable Server）**時，編輯器會寫入該引數。 | `?cloud_host=wss://clouddata.turbowarp.org` |

預設雲端主機是 `wss://clouddata.turbowarp.org`。雲端變數只在專案有 ID 時才連線，所以從本機檔案開啟的專案即使設了使用者名稱和主機也不會同步。

## 協作

| 引數 | 作用 | 範例 |
| --- | --- | --- |
| `room` | 在存在使用者名稱後加入一個[即時協作](/editor/collaboration)房間。讀取之後，Bilup 會把 `room` 和 `username` 從 URL 中移除。 | `?room=ABCD12` |

## 擴充功能 {#extension}

| 引數 | 作用 | 範例 |
| --- | --- | --- |
| `extension` | 從 URL 載入擴充功能。重複該引數可載入多個。除非已經受信任，否則每一個都會走通常的擴充功能安全提示。 | `?extension=https://example.com/a.js` |

```
https://com.bilup.org/?extension=https://example.com/a.js&extension=https://example.com/b.js
```

## 僅限嵌入的引數

這些只由[嵌入播放器](/advanced/embedding)讀取。

| 引數 | 作用 | 範例 |
| --- | --- | --- |
| `autoplay` | 專案載入後啟動並按下綠旗。 | `?autoplay` |
| `addons` | 在嵌入內啟動外掛系統。它是開關，不是清單。 | `?addons` |
| `settings-button` | 在嵌入的舞臺標題列加入**開啟設定（Open settings）**按鈕。 | `?settings-button` |

音效仍然不能在觀看者與頁面互動之前開始，所以 `autoplay` 會啟動指令碼，但不會繞過瀏覽器的音訊原則。

## 另請參閱

- [嵌入](/advanced/embedding)
- [雲端變數](/advanced/cloud-variables)
- [CORS](/advanced/cors)
- [編輯器設定](/editor/settings)
