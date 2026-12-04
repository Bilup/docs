---
title: 分享你的擴充功能
sidebar_position: 13
---

# 分享你的擴充功能

要分享一個擴充功能，你得有個地方託管它。

如果你只想在自己的專案裡用自己寫的擴充功能，並且透過[打包器](/packager/overview)分發出去，那你不需要託管或提交任何東西。打包器總會在匯出的專案裡以非沙箱方式封裝並執行擴充功能。

## 沙箱擴充功能

[沙箱擴充功能](/building-extensions/sandbox)可以託管在任何透過 HTTPS 提供靜態檔案的地方。[GitHub Pages](https://pages.github.com/) 就是個常見選擇。注意 GitHub 的 `raw.githubusercontent.com` 連結**不能**當作擴充功能 URL；請改用 GitHub Pages（或其他靜態主機）。

它到了公開的 HTTPS URL 之後，在編輯器裡用「新增擴充功能」、「自訂擴充功能」加上那個 URL 來載入，或者用 `?extension=<url>` 自動載入。

## 非沙箱擴充功能

[非沙箱擴充功能](/building-extensions/unsandboxed)只有在受信任的來源上才會自動以非沙箱方式執行（信任前綴見[非沙箱那一頁](/building-extensions/unsandboxed)）。既然那些擴充功能庫網域不歸你管，實際可行的選擇是：

- **自己託管，讓使用者主動選擇信任。** 像上面那樣把它放在任何公開的 HTTPS URL 上。有人載入那個 URL 時，Bilup 會以沙箱方式載入它，除非他們明確選擇信任，所以要把這一步寫進給你的使用者的說明裡。
- **把它放進 Bilup 擴充功能庫。** 擴充功能庫在 [extensions.bilup.org](https://extensions.bilup.org)，從這個來源提供的擴充功能會自動以非沙箱方式執行。擴充功能庫的儲存庫（Bilup 原始碼樹裡的 `extensions/`）包含站點本身、`extensions/extensions.json` 登錄檔以及必需的檔案標頭；規則和提交方式見[提交擴充功能](/extensions/push-rules)。

## 下一步

[收尾](/building-extensions/wrapping-up)。
