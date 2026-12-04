---
title: Git 版本控制
sidebar_position: 22
---

Bilup 在編輯器內提供 Git 版本控制。它提交專案的快照、保留可讀的歷史、支援分支和合併，並可以推送到遠端倉庫。該實作在瀏覽器中執行：**isomorphic-git** 執行 Git 操作，**lightning-fs** 提供檔案系統。無需安裝任何東西。

倉庫儲存專案的文字表示、其提交歷史和一個可選的 `README.md`。它存在於瀏覽器儲存中，並可以隨 `.sb3` 檔案一起移動。

## 開啟版本控制

開啟 **工具（Tools）→ Git**。**版本控制（Version Control）** 視窗有一個側邊欄，包含這些檢視：

| 檢視 | 用途 |
| --- | --- |
| **更改（Changes）** | 暫存檔案、選擇提交類型、寫訊息、提交，或復原上一次提交。 |
| **歷史（History）** | 瀏覽提交及其分支圖、還原某個提交，或把它下載為 `.sb3`。 |
| **分支（Branches）** | 建立、切換和刪除分支；預覽並套用合併。 |
| **差異（Diff）** | 對照上一次提交讀取工作樹中的更改。 |
| **遠端（Remote）** | 新增遠端、推送、拉取、擷取、複製另一個倉庫，以及匯入或匯出倉庫設定。 |
| **自述檔案（Readme）** | 編輯儲存在倉庫中的 README。 |

如果專案沒有倉庫，視窗會提供 **初始化倉庫（Initialize repository）**，或一個按 URL 複製現有專案的欄位。

**遠端** 檢視在桌面應用中隱藏。

## 提交更改

**更改** 檢視列出工作樹。檔案可以單獨或一次性全部暫存和取消暫存。在訊息框上方，**提交類型（Commit type）** 提供新功能（New feature）、錯誤修正（Bug fix）、文件（Documentation）、程式碼風格（Code style）、重構（Refactor）、效能（Performance）、測試（Tests）、建置系統（Build system）、持續整合（Continuous integration）、雜項（Chore）和還原（Revert）。寫一條訊息並選擇 **提交（Commit）**。

**復原上一次提交（Undo last commit）** 反轉最近的提交。檢視底部的 **危險區域（Danger zone）** 可以完全刪除倉庫。

## 歷史和差異

**歷史** 列出提交及其訊息和分支圖。選擇某個提交會顯示其作者、提交者、日期、父提交、分支和更改的檔案。從那裡你可以 **還原此提交（Restore this commit）** 或 **下載為 .sb3（Download as .sb3）**。

**差異** 把工作樹與上一次提交對比。Bilup 對比的是專案的文字表示（Fractch 樹）而不是原始 JSON，因此指令碼的更改會以可讀的新增和刪除列顯示。

## 分支和合併

**分支** 顯示目前分支、本機分支和已擷取的遠端分支。你可以建立分支，並切換或刪除現有分支。在你拉取或推送之前，遠端分支是唯讀的。

要合併工作，在 **合併來源…（Merge from…）** 下選擇一個分支並點選 **預覽（Preview）**。如果合併有衝突，視窗會列出每個衝突檔案並要求你選擇 **我方（Ours）** 或 **對方（Theirs）**，然後 **套用合併（Apply merge）**。對於需要手工編輯的衝突，**在編輯器中解決（Resolve in editor）** 會帶著衝突標記開啟檔案。

## 遠端

**遠端** 管理一般的 Git 遠端。新增名稱和 URL，選擇一個服務（GitHub、GitLab、Gitee 或其他（Other）），並在遠端需要驗證時提供 **個人存取權杖（Personal access token (PAT)）**。來自[版本控制設定](/editor/settings)的作者名稱被用作私有倉庫的使用者名稱；如果為空，Bilup 使用 GitHub 風格的 `x-access-token` 佔位符。

從同一個檢視你可以：

- **推送（Push）** 一個分支並將其設為上游。
- **拉取（Pull）** 到目前分支。
- **擷取（Fetch）** 遠端分支和標籤而不更改專案。
- **複製另一個倉庫（Clone another repository）** 到編輯器中，替換目前專案。
- **匯出設定（Export config）** 或 **匯入設定（Import config）**，以便在倉庫之間重用遠端、作者和預設分支。

### Bilup 帳戶 Git

Bilup 帳戶 Git（Bilup Accounts Git）是託管選項。倉庫位於 **git.bilup.org**，一個為 Bilup 營運的 Gitea 實例。使用 [Bilup 帳戶](/getting-started/introduction)登入以建立倉庫、推送目前專案，並複製公開或私有倉庫。同一個帳戶提供你的身分，因此你不需要為這個主機單獨準備 GitHub 權杖。

在 **遠端** 檢視中使用來自 git.bilup.org 的倉庫 URL。對於私有倉庫，請保持設定作者名稱，因為 Bilup 在驗證時把它用作 HTTP 使用者名稱。

## README

**自述檔案** 編輯 `README.md`，它與倉庫一起提交。當倉庫被嵌入時，它會隨專案一起複製和移動。

## 專案內的倉庫

倉庫在你工作時儲存在瀏覽器中。要把它帶進 `.sb3`，請在 **設定（Settings）→ 實驗性（Experimental）** 中開啟 **儲存時嵌入 Git 倉庫（Embed Git Repository on Save）**。然後 Bilup 把 Fractch 樹和 `.git` 打包到封存內的 `.bilup-git/` 資料夾中。

關閉該選項時，儲存會寫入一般專案檔案。儲存的檔案沒有倉庫，儲存可以直接串流寫入磁碟，而不必在記憶體中建置整個封存。

## 用 Git 代替即時編輯

Git 是非同步工作的正確工具：人們分別編輯、提交，之後再合併分支。要在同一時刻編輯同一個專案，請使用[即時協作](/editor/collaboration)。

## 另請參閱

- [專案管理](/editor/project-management)
- [還原點](/editor/restore-points)
- [即時協作](/editor/collaboration)
- [設定](/editor/settings)
