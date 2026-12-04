---
title: 商業使用
sidebar_position: 3
slug: /packager/commercial-use
---

# 我可以出售用打包器製作的專案嗎？

:::note
本頁是相關授權的摘要，不是法律意見。如果涉及金錢或合約，請諮詢律師。
:::

簡短回答：你可以出售你擁有權利的專案建置產物。你不能做的是出售 Scratch 的商標或他人的資源，彷彿它們是你自己的。

## 你的專案

你製作的專案，包括它的腳本、造型、音效和美術，都屬於你。打包它不會把所有權轉移給 Bilup，打包器也不會給你的內容新增授權。建置產物如何分發由你決定。

如果專案包含他人的作品，你需要他們的許可。Scratch 網站上共享的大多數專案都在 [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) 下發佈，它允許轉售，但要求署名，並帶有相同方式共享的條件。有些創作者會新增自己的條款或授予額外許可；請查看專案的說明。

## 建置產物中的程式碼

一個包包含 Bilup 執行環境腳手架以及 Scratch 的一部分。相關授權（如生成檔案的版權標頭中所載）：

| 元件 | 授權 |
| --- | --- |
| `@bilup/packager` 及其執行環境腳手架 | Mozilla Public License 2.0 (MPL-2.0) |
| Scratch 引擎程式碼 | BSD 3-Clause |
| Electron（桌面目標） | MIT |

BSD 和 MIT 是寬鬆授權：你可以使用、修改和再分發這些程式碼，包括用於商業產品，只要保留版權聲明。MPL-2.0 是檔案級 copyleft：如果你修改了 MPL 授權的原始檔本身，你必須以 MPL-2.0 提供那些修改後的檔案。僅打包專案不會修改它們，你自己的專案檔案也不受 MPL-2.0 約束。

Bilup 對編輯器和執行環境的自身修改以 GPL-3.0 發佈，如專案倉庫中所述。那約束的是分發編輯器本身，而不是你在其中創作的專案資料。

## Scratch 商標與資源

Scratch 名稱、Scratch 標誌、Scratch 貓、Gobo、Pico 及其他角色是 Scratch Team 的商標。Scratch 專案的內容授權明確排除商標，所以打包後的建置不應暗示它由 Scratch Team 製作或背書。

如果你使用 Scratch 素材庫中的角色、音效或背景，請把它們當作 Scratch 的材料，而不是你的。不要把它們當作原創作品呈現，也不要圍繞它們建置品牌。關於 Scratch 自己的措辭，見 [Scratch FAQ](https://scratch.mit.edu/faq) 中對「我是否可以使用／改編 Scratch 支援材料……」和「我可以出售我的 Scratch 專案嗎？」的回答。

## 擴充功能

擴充功能是獨立的軟體，有自己的授權。如果你打包的專案從 URL 載入自訂擴充功能，該擴充功能的授權適用於它：打包器不會為它重新授權。[Bilup 擴充功能庫](https://extensions.bilup.org/) 中的擴充功能帶有 `License` 標頭；出售前請檢查。

用自訂擴充功能打包也會改變信任模型：打包器以非沙箱方式執行自訂擴充功能，所以建置產物可以做到該擴充功能在玩家電腦上能做到的任何事。

## 實用清單

- 你擁有或已獲得專案中每個造型、音效、腳本和擴充功能的許可。
- 建置產物沒有把 Scratch 品牌當作自己的品牌使用。
- 必要的版權聲明完整；不要刪除生成 HTML 或 `script.js` 中的標頭。
- 你保留了所用確切選項的副本，以便之後重建同樣的產物。

## 另請參閱

- [打包器概覽](/packager/overview)
- [離線](/packager/offline)
- [授權與商業使用](/editor/packaging#licensing-and-commercial-use)
