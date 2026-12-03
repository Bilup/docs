---
title: CORS
sidebar_position: 6
---

# CORS：為什麼你的 fetch 積木無法運作

來自專案或擴充功能的請求失敗了，主控台說了一些關於 CORS 的話，而你在 Bilup 裡怎麼改都沒用。這是預期行為。CORS 由瀏覽器強制執行，Bilup 在網頁版無法把它關掉。

## CORS 是什麼

CORS（Cross-Origin Resource Sharing，跨來源資源共享）決定一個來源的頁面能否讀取另一個來源的回應。來源是通訊協定、主機和連接埠：`https://com.bilup.org` 和 `https://example.com` 即使都是 HTTPS，也是不同的來源。

預設情況下，瀏覽器允許頁面*傳送*跨來源請求，但不允許它*讀取*回應。伺服器必須主動同意，傳回一個指定呼叫方或為 `*` 的 `Access-Control-Allow-Origin` 標頭。當標頭缺少或不相符時，瀏覽器會隱藏回應並回報 CORS 錯誤。請求可能仍然到達了伺服器；被擋住的只是讀取。

這保護了已登入的使用者。沒有它，你造訪過的任何頁面都能讀取你的銀行、你的郵件，或任何信任你 Cookie 的網站。

## 失敗長什麼樣子

主控台裡會出現類似這樣的訊息：

```
Access to fetch at 'https://example.com/data.json' from origin
'https://com.bilup.org' has been blocked by CORS policy:
No 'Access-Control-Allow-Origin' header is present on the requested resource.
```

專案看到的是一個被拒絕的 Promise 或一個網路錯誤。包在 try/catch 裡的 `fetch` 能拿到錯誤；不處理錯誤的積木可能直接停下來。

帶自訂標頭、使用 `GET`/`POST`/`HEAD` 以外的方法，或使用非簡單內容類型的請求會觸發**預檢**：瀏覽器先傳送 `OPTIONS`，等伺服器允許該方法和標頭。伺服器可能允許簡單的 `GET`，卻在真實請求的預檢上失敗。

## 什麼沒有用

- **修改 Bilup 設定。** 網頁編輯器裡沒有 CORS 設定，也沒有能關掉它的外掛。
- **停用編譯器或使用 Patching。** 請求是頁面發出的，所以同樣的規則照樣適用。
- **向使用者要求權限。** Bilup 的安全性管理員可以詢問專案能否存取某個主機，但瀏覽器的 CORS 檢查是另一回事，仍然生效。
- **使用 `no-cors` 模式。** 它傳回一個你讀不到的不透明回應，這很少是專案想要的。

## 有效的修正辦法

**使用會傳送該標頭的主機。** 如果你只是要提供一個檔案，把它放在允許跨來源讀取的靜態主機上。

Bilup 對專案檔案有一個內建例外：當直接透過 `project_url` 抓取失敗時，它會改走 `/api/proxy?url=`，這是一個同源端點，在伺服器端抓取檔案。這就是為什麼一些不支援 CORS 的主機仍能載入。該端點是為專案資料準備的，不是給積木用的通用代理，而且可能無法使用或受限流。

**自己跑一個代理。** 一臺小伺服器抓取目標 URL，然後帶上 `Access-Control-Allow-Origin: *` 重新傳送回應。這行得通，因為瀏覽器與你的伺服器通訊，你的伺服器再與目標通訊。公開代理確實存在，但不可靠，而且能看到你的全部流量；不要透過它們傳送憑證。

**使用解除了限制的桌面版。** 桌面版有一個叫**允許擴充功能存取任何網站（Allow extensions to access any website）**的設定。開啟後，應用程式會改寫 HTTP(S) 回應上的 CORS 和 CSP 標頭，讓專案和擴充功能能讀取原本會擋住它們的網站。它自己的警告說得很明確：

> 這會停用若干為保護你而設計的網頁安全功能。惡意的專案或擴充功能將能夠存取你網路上的任何網站或裝置。

請把這當成真實的取捨。只在你信任的專案上臨時開啟，不要長期開著。桌面版的安裝見[安裝](/getting-started/installation)。

**執行打包後的專案？** 打包出的 HTML 檔案仍然是網頁，仍然受瀏覽器的 CORS 規則約束。Packager 不會移除它們，所以一樣需要伺服器端標頭或代理。

## 如果你控制伺服器

在你希望公開的回應上傳回該標頭：

```
Access-Control-Allow-Origin: *
```

對於需要憑證的請求，不允許使用 `*`；請傳回確切的來源，並加上 `Access-Control-Allow-Credentials: true`。對於需要預檢的請求，用包含頁面所送內容的 `Access-Control-Allow-Methods` 和 `Access-Control-Allow-Headers` 來回應 `OPTIONS`。

把許可範圍保持得窄一些。私有 API 上的萬用字元會讓任何網站都能借造訪者的網路位置讀取它。

## 驗證原因

開啟瀏覽器的開發人員工具，進入 **Network**，重放該請求。CORS 失敗會把請求顯示為被阻擋或失敗，**Console** 裡會給出原因。如果請求根本不存在，代表專案從未送出它；如果請求存在且傳回 200，主控台卻仍在報錯，代表回應缺少該標頭。

在桌面版中，同樣的檢查可以用 **View → Toggle Developer Tools** 完成。

## 另請參閱

- [嵌入](/advanced/embedding)
- [未共享專案](/advanced/unshared-projects)
- [JavaScript 與編譯器](/advanced/javascript)
- [安裝](/getting-started/installation)
