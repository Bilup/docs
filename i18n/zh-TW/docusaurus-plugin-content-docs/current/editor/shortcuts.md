---
title: 鍵盤快速鍵
sidebar_position: 15
---

Bilup 為常見的編輯器操作提供鍵盤快速鍵，你可以重新綁定它們。用 `Ctrl` 顯示的快速鍵在 Windows 和 Linux 上使用 `Ctrl`，在 macOS 上使用 `⌘`（Command）。

## 預設快速鍵

### 檔案

| 操作 | 快速鍵 |
| --- | --- |
| 儲存（Save） | `Ctrl+S` |
| 另存為副本（Save as a copy） | `Ctrl+Shift+S` |
| 從電腦載入（Load from computer） | `Ctrl+O` |
| 打包專案（Package project） | `Ctrl+P` |
| 還原點（Restore points） | `Ctrl+Shift+P` |

### 編輯

| 操作 | 快速鍵 |
| --- | --- |
| 復原（Undo） | `Ctrl+Z` |
| 重做（Redo） | `Ctrl+Y` |
| 複製（Copy） | `Ctrl+C` |
| 貼上（Paste） | `Ctrl+V` |
| 剪下（Cut） | `Ctrl+X` |

### 檢視

| 操作 | 快速鍵 |
| --- | --- |
| 設定（Settings） | `Ctrl+,` |
| 切換全螢幕（Toggle fullscreen） | `F11` |
| 切換背包（Toggle backpack） | `Ctrl+Shift+B` |
| 切換舞臺全螢幕（Toggle stage fullscreen） | `Ctrl+Shift+F` |

### 專案控制

| 操作 | 快速鍵 |
| --- | --- |
| 啟動專案（綠旗，Start project） | `Ctrl+Enter` |
| 停止全部（Stop all） | `Ctrl+Shift+Enter` |

### 編輯器導覽

| 操作 | 快速鍵 |
| --- | --- |
| 聚光燈搜尋（Spotlight search） | `Ctrl+K` |
| 積木標籤頁（Blocks tab） | `Ctrl+1` |
| 造型標籤頁（Costumes tab） | `Ctrl+2` |
| 音效標籤頁（Sounds tab） | `Ctrl+3` |

### 程式庫存取

| 操作 | 快速鍵 |
| --- | --- |
| 角色庫（Sprite library） | `Ctrl+Shift+A` |
| 造型庫（Costume library） | `Ctrl+Shift+C` |
| 音效庫（Sound library） | `Ctrl+Shift+M` |
| 擴充功能庫（Extension library） | `Ctrl+.` |
| 擴充功能管理器（Extension manager） | `Ctrl+Shift+E` |

### 角色和視窗

| 操作 | 快速鍵 |
| --- | --- |
| 複製角色（Duplicate sprite） | `Ctrl+Shift+D` |
| 刪除角色（Delete sprite） | `Ctrl+Shift+X` |
| 關閉視窗（Close window） | `Ctrl+Shift+K` |
| 切換視窗全螢幕（Toggle window fullscreen） | `Alt+W` |

### 協作

| 操作 | 快速鍵 |
| --- | --- |
| 協作聊天（Collaboration chat） | `/` |

## 管理器之外的快速鍵

一些鍵屬於單獨的功能，不能在快速鍵管理器中重新綁定：

| 操作 | 快速鍵 |
| --- | --- |
| 查詢列（Find bar） | `Ctrl+F` |
| 新增工作區書籤（Add a workspace bookmark） | `Ctrl+Alt+T` |
| 切換到書籤 1–9（Switch to bookmark 1–9） | `Ctrl+Alt+1` 到 `Ctrl+Alt+9` |
| 切換到書籤 10（Switch to bookmark 10） | `Ctrl+Alt+0` |
| 變數管理器（Variable manager） | `Ctrl+Shift+V` |
| 暫停或恢復專案（Pause or resume the project） | `Alt+X`（macOS 上是 `Option+X`） |

查詢列有自己的 `F3` 和 `Shift+F3` 結果導覽。請參閱[查詢列](/editor/find-bar)和[工作區書籤](/editor/bookmarks)。

## 快速鍵管理器

開啟**設定（Settings）→ 鍵盤快速鍵（Keyboard Shortcuts）**。該頁面在其類別下列出每個可重新綁定的快速鍵，並有一個**搜尋快速鍵（Search shortcuts）**欄位。如果沒有匹配，它顯示**沒有找到快速鍵（No shortcuts found）**。

要更改一個快速鍵：

1. 點擊該快速鍵的按鍵欄位。
2. 按下新的組合。
3. `Escape` 取消捕獲。

如果該組合已被使用，管理器會說出佔用它的操作並拒絕這個衝突。更改過的快速鍵會得到一個**重設（Reset）**控制項，而**全部重設為預設值（Reset all to defaults）**在你至少有一個自訂快速鍵後恢復每個綁定。

自訂綁定儲存在瀏覽器中的 `tw:shortcuts` 下。它們只屬於這個瀏覽器設定檔；它們不會被存進專案，也不透過你的帳戶同步。

## 另請參閱

- [選單列](/editor/menu-bar)
- [設定](/editor/settings)
- [查詢列](/editor/find-bar)和[工作區書籤](/editor/bookmarks)
