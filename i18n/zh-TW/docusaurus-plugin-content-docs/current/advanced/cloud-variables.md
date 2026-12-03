---
title: 雲端變數
sidebar_position: 1
---

# 雲端變數

雲端變數是值由伺服器保存、並與執行同一專案的所有人共享的變數。專案用它做排行榜、計數器和簡單的多人玩法。

Scratch 把雲端變數放在自己的伺服器上，而且只對 scratch.mit.edu 上的專案開放。Bilup 使用另一臺伺服器，所以即使是同一個專案，Bilup 的雲端變數與 Scratch 的也不是同一個變數。任何使用雲端變數的專案下方都會出現 Bilup 的提示：*「Bilup 的雲端變數沒有連線到 Scratch 的雲端變數。任何人都能把使用者名稱改成任何內容，所以要當心冒充。」*

## 建立雲端變數

1. 開啟**變數（Variables）**，選擇**建立一個變數（Make a Variable）**。
2. 輸入名稱，勾選**雲端變數（儲存在伺服器上）（Cloud variable (stored on server)）**。這會強制變數變成全域變數，因為只有舞臺擁有雲端資料。
3. 確認。名稱會帶上雲端前綴（`☁`）。

雲端變數是數字。Bilup 傳送時不做轉換，而 `change variable by` 會在傳送前轉換兩端。請把文字編碼成數字，在接收端再解碼。

## 連線在什麼時候建立

編輯器不會只因為存在一個變數就連線。以下條件必須全部成立：

- 專案有 ID。本地的 `.sb3` 或新建但尚未儲存的專案沒有 ID，無法連線；變數在本機仍然可用。
- 設定了使用者名稱。可在**編輯 → 修改使用者名稱（Edit → Change Username）**中修改，或在 URL 中傳入 [`username`](/advanced/url-parameters#accounts-and-cloud)。在嵌入中，除非你自行設定，否則會產生一個隨機名稱。
- **停用雲端變數（Disable Cloud Variables）**處於關閉狀態。這個開關在設定的**一般 → 移除限制（General → Remove Limits）**下，也在**編輯（Edit）**選單中。
- 專案確實包含雲端資料，而且你不是在編輯別人的專案卻沒有儲存權限。

如果雲端變數無法使用，**建立一個變數**對話框會提示：*「雖然你可以建立雲端變數，但除非把此專案上傳到 Scratch 或用類似 Packager 的工具轉換，否則它們不會運作。」* 把專案儲存到 Bilup 會給它一個 ID，問題隨之消失。

Bilup 不施加 Scratch 那 10 個雲端變數的限制。執行階段上限被設為 `Infinity`，不過當新變數會讓專案超過 10 個時，對話框仍會警告，因為上傳到 Scratch 的專案會丟掉多出來的變數。

## 選擇伺服器

預設伺服器是 `wss://clouddata.turbowarp.org`。可在設定的**一般 → 雲端服務 → 雲端變數伺服器（General → Cloud Service → Cloud Variable Server）**中修改。值必須以 `ws://` 或 `wss://` 開頭；其他內容都會被拒絕，欄位保留原來的值。同一個設定也可以透過 [`cloud_host`](/advanced/url-parameters#accounts-and-cloud) URL 引數傳入，當你修改該設定時，Bilup 會把該引數寫入網址列。

在使用雲端變數的專案下方，Bilup 會顯示一個小小的雲端標記，可從兩個主機中選擇：

| 標籤 | 主機 |
| --- | --- |
| US East (TurboWarp) | `wss://clouddata.turbowarp.org` |
| EU (9gr) | `wss://clouddata-eu.turbowarp.org` |

自訂主機會顯示為「正在使用自訂雲端變數伺服器」。只有專案具有 ID 時，該標記才會出現。

## 通訊協定

Bilup 透過 WebSocket 與伺服器通訊。每則訊息是一個 JSON 物件後接一個換行符，最多每 50 毫秒傳送一次。方法如下：

| 方法 | 欄位 | 含義 |
| --- | --- | --- |
| `handshake` | `user`、`project_id` | 通訊端一開啟就傳送。 |
| `create` | `name`、`value` | 向伺服器註冊一個雲端變數。 |
| `set` | `name`、`value` | 更新一個值。 |
| `rename` | `name`、`new_name` | 重新命名一個變數。 |
| `delete` | `name` | 移除一個變數。 |

用戶端送出的 `set` 看起來像這樣：

```json
{"method":"set","user":"alice","project_id":"123456789","name":"☁ score","value":42}
```

伺服器以相同的結構廣播變更，Bilup 會把收到的 `set` 套用到相符的變數上。比對是按名稱進行，所以重新命名是伺服器操作，而不是本機編輯。

伺服器可以用一個代碼關閉通訊端，這個代碼會改變 Bilup 接下來的行為：

| 代碼 | 含義 | 是否重新連線？ |
| --- | --- | --- |
| `4002` | 使用者名稱錯誤 | 否。Bilup 會開啟使用者名稱對話框。 |
| `4003` | 伺服器已滿 | 否。 |
| `4004` | 專案無法使用 | 否。 |
| 其他任何值 | 暫時故障 | 是，採用指數退避加抖動。 |

## 注意事項

- **身分只是一個名稱，不是帳號。** 通訊協定沒有密碼或權杖，任何人都可以佔用任何使用者名稱並寫入同一批變數。永遠不要存放隱私內容。
- **雲端資料按專案 ID 共享。** 兩個 ID 相同的專案會寫入同一批變數名稱。
- **不要把它當成儲存空間。** 值保存在伺服器上；Bilup 只保留它正在顯示的本機副本。
- **本機檔案不會同步。** 如果雲端變數「沒有作用」，先檢查專案是否有 ID。

## 驗證是否有效

在兩個分頁中開啟同一個專案，設定不同的使用者名稱，然後在其中一個裡修改變數。另一個應在不到一秒內更新。如果沒有，依序檢查雲端標記、使用者名稱和**雲端變數伺服器**欄位。

## 另請參閱

- [URL 引數](/advanced/url-parameters#accounts-and-cloud)中的 `cloud_host` 和 `username`
- [編輯器設定](/editor/settings)
- [Packager：特殊的雲端行為](/packager/special-cloud-behaviors)
