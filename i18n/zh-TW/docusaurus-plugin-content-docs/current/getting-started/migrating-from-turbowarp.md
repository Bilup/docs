---
title: 從 TurboWarp 遷移
sidebar_position: 6
---

# 從 TurboWarp 遷移

Bilup 建構在 TurboWarp 之上，所以編輯器會讓你感到熟悉。編譯器、外掛系統、自訂影格率、自訂舞臺大小、插值、高質量畫筆和打包器都保留了。專案是相同的 `.sb3` 格式，所以 TurboWarp 專案透過 **檔案**，然後 **從你的電腦載入** 就能開啟，無需轉換。

不同的是編輯器周邊的平台：帳戶、社群、Git 託管和協作。

## 一覽

| 方面 | TurboWarp | Bilup |
| --- | --- | --- |
| 編輯器 | 瀏覽器和桌面 | 與社群站點同一個建置 |
| 編譯器與外掛 | 有 | 有，相同的外掛集和編譯器 |
| 社群與帳戶 | 沒有內建社群 | Bilup Accounts、發佈、追蹤、留言、錢包、通知 |
| 版本控制 | 未內建 | 編輯器內 Git，倉庫託管在 git.bilup.org |
| 即時協作 | 未內建 | 帶線上狀態、游標和聊天的房間 |
| 擴充功能 | 擴充功能庫和自訂 URL | 相同，外加 Bilup 擴充功能庫 |
| 中文本地化 | 編輯器翻譯 | 編輯器、文件和桌面都有簡體與繁體中文 |
| 桌面應用程式 | 有 | 有，帶 Bilup 專屬的額外功能 |

## 社群與帳戶

編輯器和社群站點出自同一個建置，所以瀏覽專案、開啟編輯器和發佈都在 [com.bilup.org](https://com.bilup.org/) 上完成。用 Bilup Accounts 登入後，可以用 **儲存到 Bilup** 把專案存到你的帳戶、發佈它、追蹤其他使用者、接收通知，以及使用帶每日獎勵和裝飾品的錢包。登入期間，你的編輯器設定會在裝置間同步。

建置、執行、打包或在本地儲存仍然不需要帳戶。見[專案管理](/editor/project-management)。

## git.bilup.org 上的 Git

Bilup 在專案檔案裡放了一個 Git 倉庫。**工具** 選單開啟版本控制，其中包含變更、歷史、分支、差異、遠端、Bilup Accounts Git 和 Readme 檢視。通用遠端可以搭配任何 Git 託管服務。**Bilup Accounts Git** 把倉庫託管在 [git.bilup.org](https://git.bilup.org/) 上，所以你可以用自己的 Bilup Accounts 登入來建立、推送和複製公開或私有倉庫，而不必另外準備權杖。見[Git](/editor/git)。

## 即時協作

在 **工具** 中，然後 **即時協作**，建立或加入房間。主機會轉送編輯，參與者能看到彼此的線上狀態、游標和聊天。私有房間會把加入請求排隊，等待主機批准，主機也可以移除參與者。協作還是 alpha 狀態；請保留還原點或一份副本。

連線設定裡有一個 **對等端主機（Peer host）** 欄位，讓學校或實驗室執行自己的信令伺服器，而不使用預設的公開伺服器。見[協作](/editor/collaboration)。

## 擴充功能

內建擴充功能和自訂擴充功能 URL 仍然保留。在此之上，Bilup 在 [extensions.bilup.org](https://extensions.bilup.org/) 執行一個擴充功能庫，可以從編輯器擴充功能庫裡的 Bilup 擴充功能庫入口進入。擴充功能庫中的擴充功能由社群貢獻，且不執行在沙箱裡；編輯器在載入前會提醒你。見[擴充功能概覽](/extensions/overview)。

## 中文本地化

Bilup 提供編輯器的完整簡體中文（zh-CN）和繁體中文（zh-TW）翻譯，這份文件也用這兩種語言以及英文發佈。你可以在[設定](/editor/settings)裡變更介面語言。

## Bilup 工具與設定

**工具** 選單在 Git 和協作之外，還加入了偵錯器、變數管理器、專案資源管理器、簡單專案分析器、效能分析器和待辦清單，以及終端機。設定裡有版本控制、變數管理器和雲端服務頁面，外觀選項中包含磨砂玻璃主題。見[外掛](/editor/addons)、[主題](/editor/themes)和[設定](/editor/settings)。

## 桌面端額外功能

Bilup 桌面應用程式（版本 2.1.2）把庫和擴充功能打包進來以供離線使用，並加入了對 `.sb3`、`.sb2` 和 `.sb` 的原生處理、多視窗、內建打包器、當機回報和更新檢查。可以從 [desktop.bilup.org](https://desktop.bilup.org/) 取得。見[安裝](/getting-started/installation)。

## 切換前需要知道的

- **連結可能仍指向 turbowarp.org。** 較早的 TurboWarp 文件、外掛頁面和致謝使用 `turbowarp.org` 位址。Bilup 的編輯器和文件在 `bilup.org` 上；請使用 [com.bilup.org](https://com.bilup.org/) 和 [docs.bilup.org](https://docs.bilup.org/)。
- **選擇你的雲端伺服器。** 預設是 `wss://clouddata.turbowarp.org`，與 TurboWarp 使用的伺服器相同。你可以在雲端服務設定裡修改，或者用 `cloud_host` 引數。見[雲端變數](/advanced/cloud-variables)。
- **帳戶是分開的。** Bilup Accounts 有自己的登入；Scratch 帳戶和任何 TurboWarp 個人檔案都不會帶過來。
- **專案在共同的功能範圍內可以雙向移動。** TurboWarp 的 `.sb3` 可以在 Bilup 中開啟。回去時，只用兩個編輯器都支援的積木和擴充功能；社群、Bilup Accounts、Git 託管和即時協作在 TurboWarp 中沒有對應物。

## 哪些保持不變

- 積木、編譯器和執行時行為。見[積木概覽](/blocks/overview)。
- [自訂 FPS](/advanced/custom-fps)、[自訂舞臺大小](/advanced/custom-stage-size)、[高質量畫筆](/advanced/high-quality-pen)、[插值](/advanced/interpolation)和[移除雜項限制](/advanced/remove-limits)。
- [打包器](/packager/overview)以及 [URL 引數](/advanced/url-parameters)、[嵌入](/advanced/embedding)和[雲端變數](/advanced/cloud-variables)。

## 另見

- [簡介](/getting-started/introduction)
- [編輯器導覽](/getting-started/editor-tour)
- [從 Scratch 遷移](/getting-started/migrating-from-scratch)
