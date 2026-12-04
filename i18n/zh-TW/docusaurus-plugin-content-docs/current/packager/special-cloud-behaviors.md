---
title: 特殊雲端行為
sidebar_position: 5
slug: /packager/special-cloud-behaviors
---

# 特殊雲端行為

:::info
這是 [Bilup 打包器](/packager/overview) 的一個選項。
:::

特殊雲端行為給少數保留的[雲端變數](/advanced/cloud-variables)名稱賦予專案之外的含義：它們讀取頁面、導覽、設定使用者名稱或執行程式碼。該功能與 HTMLifier 的思路相同。在打包器的雲端變數區域用 `cloudVariables.specialCloudBehaviors` 開啟它。

要使用其中一個，就用表格中的確切名稱建立一個普通雲端變數。`☁` 前綴是名稱的一部分；對於 `☁ url`，變數名就是字面上的 `☁ url`。

啟用該選項後，每個保留名稱都會被路由到打包器的提供者，而不是網路和本機儲存提供者。因此這些名稱從不被同步或儲存，也不計入普通雲端流量。

## 唯讀

| 名稱 | 值 |
| --- | --- |
| `☁ url` | 頁面 URL，在專案啟動時寫入一次。向它寫入不會有任何效果。 |
| `☁ pasted` | 使用者貼到頁面上的文字（`paste` 事件）。 |

## 動作

| 名稱 | 設定後的效果 |
| --- | --- |
| `☁ redirect` | 把目前分頁導覽到該值 |
| `☁ open link` | 在新分頁中開啟該值 |
| `☁ username` | 改變偵測「使用者名稱」積木回傳的名稱 |
| `☁ set clipboard` | 把該值複製到剪貼簿 |
| `☁ room id` | 改變用於雲端同步的專案 ID |

實際中重要的細節：

- 兩個導覽變數只接受 `http:`、`https:`、`data:`、`file:` 和 `mailto:` URL。其他一律忽略。`data:` URL 會在新分頁中開啟，因為瀏覽器阻擋最上層導覽到 `data:`。`mailto:` URL 會在目前分頁中開啟，因為在新分頁中開啟會留下一個空白分頁。
- `☁ open link` 使用 `window.open`，所以彈出視窗攔截器可能靜默丟棄它。如果瀏覽器很嚴格，請從專案中的點擊或按鍵觸發它。
- `☁ set clipboard` 呼叫 `navigator.clipboard.writeText`。剪貼簿寫入需要權限和安全環境；失敗不會回報給專案。
- `☁ room id` 把新的同步 ID 建構成 `<original project id>-<value>`。把它設為空字串會恢復原始 ID。只有得到相同結果的 ID 的玩家才能互相看到，這使它成為一個不需要額外變數的房間選擇器。重新連線需要一點時間，本機儲存的雲端值不受影響。

## 執行程式碼

### ☁ eval

:::warning
`☁ eval` 需要單獨的 **unsafe** 選項（`cloudVariables.unsafeCloudBehaviors`）。不安全行為在專案沙箱之外執行任意 JavaScript。取決於環境，這會給專案對機器的完全控制權，包括安裝惡意軟體。除非你信任該專案並且需要該功能，否則請保持關閉。
:::

設定 `☁ eval` 會用 `eval` 把該值作為 JavaScript 執行。結果寫入 `☁ eval output`；例外或拒絕寫入 `☁ eval error`。非原始值會被轉換成字串。如果程式碼回傳 Promise，最終的值或拒絕會在它完成時寫入，所以輸出可能不會在同一影格出現。

## 另請參閱

- [雲端變數](/advanced/cloud-variables)
- [打包器概覽](/packager/overview)
