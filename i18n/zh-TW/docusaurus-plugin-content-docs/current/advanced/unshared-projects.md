---
title: 未共享專案
sidebar_position: 5
---

# 未共享專案

Scratch 上未共享的專案無法在 Bilup 裡透過 ID 開啟。執行階段向 Scratch 要求專案資料，Scratch 拒絕，於是 Bilup 回報說該專案大概未共享。這是 Scratch 的限制，不是 Bilup 的設定。

:::warning
除了 scratch.mit.edu 以外的任何網站，只要向你索取 Scratch 密碼，都是詐騙，即使它承諾能開啟你的未共享專案。沒有正當的例外。在那裡輸入密碼等於把帳號交出去。
:::

查詢失敗時，編輯器也會顯示這則訊息：

> 未共享的專案已不再可見。

它還補充：*「如果專案是最近共享的，這則訊息可能會在幾分鐘內錯誤地出現。」* 如果你剛共享了專案，先等一會兒，再斷定它壞了。

## 為什麼會這樣

對於沒有 **project token** 的匿名請求，Scratch 不提供專案資料。對於已共享的專案，Bilup 可以查詢專案的詮釋資料並從中讀出權杖，然後用該權杖載入專案檔案。對於未共享的專案，詮釋資料查詢失敗，所以既沒有權杖也沒有資料。

在同一個瀏覽器裡登入 Scratch 也沒有幫助。Bilup 執行在 `com.bilup.org` 上，而不是 `scratch.mit.edu`；它拿不到你的 Scratch Cookie，也不會索取你的密碼。唯一能為未共享專案取得權杖的一方是 Scratch 自己，而且是給專案擁有者的。

這是刻意的。在權杖出現之前，未共享的專案實際上對所有知道它 ID 的人都是公開的，這洩漏了大量未完成的和私人的作品。

## 那該怎麼辦

**開啟你自己的檔案。** 在 Scratch 編輯器裡用**檔案 → 儲存到你的電腦（File → Save to your computer）**下載 `.sb3`，然後在 Bilup 裡用**檔案 → 從你的電腦中上傳（File → Load from your computer）**開啟它。在 Bilup 裡工作，準備好後再把結果上傳回 Scratch。保留一份檔案副本；瀏覽器分頁不是備份。

**共享專案。** 分享未完成的作品是允許的。一旦共享，正常的 ID 查詢就能運作，專案也能在 Bilup 中開啟。

**不用 Scratch 也能協作。** Bilup 內建[即時協作](/editor/collaboration)，它不依賴 Scratch 帳號或專案 ID。它仍是 alpha，所以要保留還原點。

**嵌入或打包。** 先共享專案，或者下載 `.sb3` 並用 [Packager](/packager/overview)建置一個[可以嵌入](/packager/embedding)的獨立檔案。未共享的專案無法按 ID 嵌入，因為嵌入播放器用的是同一套查詢。

## 唯一的例外：你已經擁有的權杖

Bilup 接受 URL 中的專案權杖：

```
https://com.bilup.org/123456789?token=abcdef
```

如果你持有該專案的有效權杖，這就是提供它的方式。Bilup 無法替你為未共享的專案取得權杖，也不會向 Scratch 索取你的憑證。不要把權杖貼進你要分享的連結；在有效期內它會授予對專案的存取權。

## 給工具開發者

Bilup 按 ID 載入專案時使用的順序是：

1. 透過公開鏡像查詢該 ID 的詮釋資料。Bilup 先試 `https://trampoline.turbowarp.org/api/projects/<id>`，失敗時退回 `https://trampoline.turbowarp.xyz/api/projects/<id>`。
2. 從回應中讀取 `project_token`。
3. 帶上該權杖從專案主機抓取專案資料，例如 `https://projects.scratch.mit.edu/<id>?token=<token>`。

如果第 1 步傳回 404，Bilup 把該專案視為未共享並停止。它不會退回到未認證的下載，因為沒有什麼可下載的。

瀏覽器工具必須能讀取這兩個回應。如果鏡像或主機不允許跨來源讀取，即使伺服器應答了，瀏覽器也會攔住回應；那是 [CORS](/advanced/cors)，與共享是兩回事。伺服器端工具不受 CORS 約束，可以直接呼叫這些端點。

## 另請參閱

- [協作](/editor/collaboration)
- [嵌入](/advanced/embedding)
- [Bilup Packager](/packager/overview)
- [CORS](/advanced/cors)
