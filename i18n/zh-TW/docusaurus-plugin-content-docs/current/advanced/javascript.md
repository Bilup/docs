---
title: JavaScript 與編譯器
sidebar_position: 2
---

# JavaScript 與編譯器

JavaScript 在 Bilup 裡出現在三個地方：**編譯器**，它自動把積木變成 JavaScript；**Patching 擴充功能**，它執行你在專案裡寫的程式碼片段；以及**擴充功能**，它們加入用 JavaScript 寫的積木。本頁講前兩個，以及它們背後的全域物件。

## 編譯器

Bilup 在指令碼首次執行時編譯它，然後保留編譯後的形式。這就是同一個專案比在 Scratch 裡快得多的原因。編譯器預設開啟，指令碼首次觸發時短暫的停頓就是那次編譯。

你很少需要去想它。有兩種情況值得了解：

- **偵錯與 Scratch 的差異。** 關掉編譯器，看看它是否有責任。見[停用編譯器](/advanced/disable-compiler)。
- **閱讀輸出。** 產生的程式碼沒有格式、沒有註解，而且名字像 `b0`。它適合用來檢查某個積木做了什麼，不適合用來學 JavaScript。

要把它輸出到主控台，請在你關心的指令碼開始之前執行這句：

```js
vm.enableDebug();
```

每個指令碼在編譯時會輸出。用 `vm.disableDebug()` 停止；更早編譯的指令碼不會再輸出，直到它們重新編譯。

## 從專案裡執行 JavaScript

[Patching 擴充功能](/extensions/patching)加入三個積木，拼寫都是 `js (...)`：

| 積木 | 類型 | 用途 |
| --- | --- | --- |
| `js (1 * 3)` | 報告器 | 求一個表達式的值並報告它。 |
| `js (1 === 1)` | 布林 | 把表達式當作條件求值。 |
| `js (console.log("hello"))` | 命令 | 為了副作用而執行陳述式。 |

從**加入擴充功能 → Patching（Add Extension → Patching）**載入它。程式碼被放進編譯後的指令碼裡，所以編譯器必須開著；關掉時這些積木會擲出 `Patching blocks require the compiler`。

程式碼在編譯後指令碼的作用域裡執行，那裡存在這些名字：

| 名字 | 它是什麼 |
| --- | --- |
| `target` | 執行該指令碼的角色或舞臺。 |
| `runtime` | 執行階段：舞臺大小、目標物件、全域狀態。 |
| `stage` | 舞臺目標物件。 |
| `thread` | 目前執行緒（進階）。 |

所以包含 `target.x` 的報告器報告角色的 x 位置，包含 `console.log(runtime.stageWidth)` 的命令會輸出舞臺寬度。命令形式接受由分號分隔的多個陳述式；報告器和布林形式期望一個表達式，並且不允許 `return`。

## 主控台

每個執行專案的頁面都會設定 `window.vm`，所以 `vm` 在瀏覽器主控台裡可用。開啟開發人員工具（大多數瀏覽器裡是 `F12`，或用瀏覽器選單），選擇 **Console**，然後試試：

```js
vm.greenFlag();
vm.stopAll();
vm.setFramerate(60);
vm.setTurboMode(true);
vm.runtime.stageWidth;
vm.runtime.targets.map(t => t.getName());
```

在桌面版中，開啟 **View → Toggle Developer Tools**。

`vm` 是即時的：改動立即生效，而且沒有復原。

## 什麼是真正的全域

| 全域 | 何時存在 | 它是什麼 |
| --- | --- | --- |
| `vm` / `window.vm` | VM 掛載之後 | 正在執行的 `VirtualMachine`。 |
| `Scratch` | 非沙箱擴充功能載入之後 | 擴充功能 API 物件。 |
| `Scratch.vm` | 與 `Scratch` 一起 | 同一個 VM。 |
| `Scratch.renderer` | 與 `Scratch` 一起 | `RenderWebGL` 實例。 |
| `Scratch.renderer.canvas` | 與 `Scratch` 一起 | WebGL 畫布。 |
| `Scratch.gui` | 與 `Scratch` 一起 | `getBlockly()`、`getBlocklyEagerly()`、`wm`、`git`。 |
| `Scratch.translate` | 與 `Scratch` 一起 | 翻譯輔助函式。 |
| `ScratchBlocks` | 編輯器工作區載入之後 | Blockly 實例。 |

有兩個大家期待的名字**並不**存在：`Scratch.canvas`（請用 `Scratch.renderer.canvas`）和 `Scratch.addons`（外掛沒有全域 API 物件）。

`Scratch` 只在非沙箱擴充功能載入期間被賦值，之後保留下來。如果你沒有載入過這樣的擴充功能，請用 `vm`。

## 安全

編輯器頁面上 JavaScript 周圍沒有沙箱。

Patching 程式碼、非沙箱擴充功能和控制台片段都與編輯器執行在同一個頁面裡。那個頁面有你的 Bilup 工作階段、本機儲存裡的設定、專案，以及帶你 Cookie 的網路存取。它們中的任何一個都能讀取或改動這一切。

Bilup 在執行專案 JavaScript 之前會警告。帶 Patching 積木的專案會顯示**此專案包含 JavaScript Patching 積木。**，隨後是：*「JavaScript Patching 以對 Bilup 的完整存取權限執行。它可能竊取你的登入工作階段、接管你的帳號、讀取或修改專案與設定，或執行其他惡意程式碼。只有在你信任此專案作者時才繼續。」*

- 把 `js (...)` 積木、擴充功能 URL 和控制台片段當成同一件事：你選擇要執行的程式碼。
- 不要貼上陌生人的片段。「貼上這個以解鎖 X」是常見的攻擊手法。
- `Scratch.canFetch`、`Scratch.canOpenWindow` 和其他 `can*` 輔助函式向安全性管理員要求同意。它們不是沙箱；無視它們的程式碼不會被阻擋。

擴充功能比一堆 `js (...)` 積木更容易審查，因為它的程式碼在一個檔案裡。無論如何，它都以完整存取權限執行。

## 打包

[Packager](/packager/overview)把編譯後的執行階段與專案打包在一起，所以依賴編譯器的程式碼在編輯器外也能繼續運作。它不是安全邊界：同樣的 JavaScript 在打包後的頁面裡執行。

## 另請參閱

- [Patching 擴充功能](/extensions/patching)
- [停用編譯器](/advanced/disable-compiler)
- [非沙箱擴充功能](/building-extensions/unsandboxed)
- [建置擴充功能](/building-extensions/introduction)
