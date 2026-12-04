---
title: 自訂 FPS
sidebar_position: 7
---

# 自訂 FPS

影格率是專案每秒推進指令碼的次數。Scratch 使用 30 FPS，Bilup 開箱也是如此。更高的影格率會讓每格發生的一切發生得更頻繁。

## 設定在哪裡

開啟**設定 → 一般 → 精選（Settings → General → Featured）**，找到**60 FPS（自訂 FPS）（60 FPS (Custom FPS)）**。關閉代表 30 FPS。開啟代表 60 FPS。說明文字裡連到**點擊以使用 30 或 60 以外的影格率（Click to use a framerate other than 30 or 60）**，它會開啟一個可輸入任何大於零的值的提示框。

預設值是 30。當你修改它時，Bilup 會把 `fps` 寫進 URL，所以重新載入同一個連結會保持該影格率。**在專案中儲存設定（Store settings in project）**會把它寫進專案，這樣別人開啟時也得到相同的影格率。

你也可以在 URL 中設定：

```
https://com.bilup.org/123456789?fps=60
https://com.bilup.org/123456789?fps=0
```

`fps=0` 會被接受，儘管設定裡的提示框會拒絕零，所以 URL 是選擇它的唯一方式。

## 更高的影格率會破壞什麼

每格移動固定距離的指令碼在影格變短時會移動得更快。`forever { move 1 step }` 在 30 FPS 下每秒走 30 步，在 60 FPS 下每秒走 60 步。重力、按影格計數的計時器、動畫速度，以及其他任何假定每秒 30 步的東西都是如此：它們跑得兩倍快。

這就是為什麼該設定自己的說明文字說大多數專案在 60 下無法正常運作，並建議在你只是想要更平滑的運動時改用[插值](/advanced/interpolation)。插值讓指令碼速率保持 30，只在中間把繪製變平滑；提高 FPS 則兩者都改變。

要讓專案不依賴影格率，請測量經過的時間並據此縮放移動。Bilup 以毫秒為單位把目前步驟的時長暴露為 `runtime.currentStepTime`，偵測類的 `timer` 報告器測量的是真實時間。常見的寫法是：

```text
set elapsed to ((timer) - (previous time))
change x by ((speed) * (elapsed))
set previous time to (timer)
```

這在任何影格率下都有效，但它是改寫指令碼，而不是改一個設定。

## 0 FPS

`fps=0` 代表「跟隨顯示」。執行階段每一動畫影格推進一步，`currentStepTime` 會由測得的螢幕重新整理時間更新。在 60 Hz 螢幕上，大多數時候它的表現像 60 FPS；在 144 Hz 螢幕上它跑得更快。

因為推進和繪製都由 `requestAnimationFrame` 驅動，分頁隱藏時什麼都不會執行。依賴計時器或依賴雲端變數在背景分頁持續更新的專案會暫停。30 和 60 這樣的固定影格率用計時器推進，所以它們在背景繼續推進，儘管瀏覽器會節流背景計時器。

影格率為 0 時會跳過插值。此時顯示的重新整理頻率已經和舞臺繪製的頻率一樣，沒有東西可以插值。

## 非常高的值

超過 250 FPS 後，Bilup 不再依賴每格一次計時器回呼。單次計時器回呼會補上經過時間裡能容納的所有步數，上限為 25 步，而且如果落後太多就丟棄積壓。這避免了瀏覽器把計時器夾到約 4 毫秒，也避免了無界的待處理步佇列。

極高的影格率是給實驗用的。它們消耗 CPU，讓按影格計數的指令碼變得極快，而且大多數瀏覽器本來也無法以那樣的頻率繪製。

## 檢查真實影格率

開啟**工具 → 偵錯器（Tools → Debugger）**，進入**效能（Performance）**分頁，查看**每秒影格數（Frames per second）**。圖表顯示執行階段實際達到的速率，在繁重的專案裡它常常低於所設定的值。在斷定更高影格率是改進之前，先拿它在 30 FPS 下與同一個專案比較。

## 另請參閱

- [插值](/advanced/interpolation)
- [防卡死計時器](/advanced/warp-timer)
- [URL 引數](/advanced/url-parameters)
- [編輯器設定](/editor/settings)
