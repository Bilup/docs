---
title: 非沙箱擴充功能
sidebar_position: 6
---

# 非沙箱擴充功能

非沙箱擴充功能以普通的 `<script>` 標籤在主頁面裡執行，而不是在沙箱裡。這給了它們存取 Bilup 內部的能力，也帶來了一整套對應的責任。

## 擴充功能什麼時候以非沙箱方式執行

Bilup 會自己決定每個擴充功能怎麼載入：

- **從檔案或貼上的程式碼載入**：自訂擴充功能對話框裡有一個「不使用沙箱執行擴充功能」（Run extension without sandbox）核取方塊。由你決定。
- **透過 URL 載入**：只有當 URL 以編輯器信任清單（`scratch-gui/src/lib/trusted-extension.js`）裡的某個前綴開頭時，它才會自動以非沙箱方式執行。你能用的前綴有：
  - `https://extensions.bilup.org/`
  - `http://localhost:8000/`

  這個清單裡還有幾個第三方擴充功能庫主機。任何其他 URL 都會以沙箱方式載入。當有人開啟的專案裡帶有一個不受信任的擴充功能時，**擴充功能安全**對話框會提供一個「給予完整存取權」（Give it full access）核取方塊，所以使用者仍然可以主動選擇信任；而你自己新增的擴充功能總是被標記為自訂，因此總是會先詢問，即使它放在擴充功能庫的位址上。

由於你無法控制擴充功能庫的網域，開發時就透過 `http://localhost:8000/` 來提供你的擴充功能。把你的[本機伺服器](/building-extensions/introduction)指向埠 8000。必須是埠 `8000` 上的 `localhost`，一字不差；`127.0.0.1` 和 `0.0.0.0` 不會被當作受信任。

## 範本

語法和沙箱擴充功能幾乎一樣，只是包在一個[立即執行函式運算式（IIFE）](https://developer.mozilla.org/en-US/docs/Glossary/IIFE)裡並開啟嚴格模式：

```js
(function(Scratch) {
  'use strict';
  class MyExtension {
    getInfo() {
      return { /* ... */ };
    }
  }
  Scratch.extensions.register(new MyExtension());
})(Scratch);
```

IIFE 能防止非沙箱擴充功能互相覆蓋。因為它們共享同一個頁面，兩個都宣告了全域 `vm` 或 `helper` 的擴充功能會撞車。把所有東西包在一個帶 `'use strict'` 的函式裡，可以讓你的變數保持私有，並讓每個擴充功能都有自己的 `Scratch` 副本。

你的擴充功能定義的**每一個**變數、函式和類別都必須活在這個 IIFE 裡面。這個範本也是向後相容的：只要它沒用到非沙箱獨有的特性，同一份程式碼以沙箱方式載入時照樣能用。

下面是一個完整的非沙箱 hello world（[下載](/example-extensions/unsandboxed/hello-world-unsandboxed.js)）：

```js
(function(Scratch) {
  'use strict';

  if (!Scratch.extensions.unsandboxed) {
    throw new Error('This Hello World example must run unsandboxed');
  }

  class HelloWorld {
    getInfo() {
      return {
        id: 'helloworldunsandboxed',
        name: 'Unsandboxed Hello World',
        blocks: [
          { opcode: 'hello', blockType: Scratch.BlockType.REPORTER, text: 'Hello!' }
        ]
      };
    }
    hello() {
      return 'World!';
    }
  }
  Scratch.extensions.register(new HelloWorld());
})(Scratch);
```

把它放在 `http://localhost:8000/hello-world-unsandboxed.js` 上提供，並載入這個確切的 URL。把它的積木放進一個把它加進清單的 `repeat (30)` 裡；它會瞬間跑完，而沙箱版本至少要花一秒。

## 新的責任

非沙箱程式碼和使用者的專案執行在同一個頁面裡，所以一個失誤可能造成真實的傷害：

- **積木不能拋錯。** 拋出的錯誤可能打斷執行這個積木的指令。
- **報告積木和布林積木必須回傳合法的值**（字串、數字或布林值）。回傳 `undefined` 可能以莫名其妙的方式弄壞指令。
- **積木不能卡進無限迴圈。** 沙箱擴充功能掛了通常只是自己停住；非沙箱的會凍住整個頁面，這可能導致**資料遺失**。

如果你的擴充功能確實需要非沙箱模式，就大聲地、儘早地失敗：

```js
if (!Scratch.extensions.unsandboxed) {
  throw new Error('My Extension must run unsandboxed');
}
```

## 存取 Bilup 內部

最核心的特性是 `Scratch.vm`，也就是真正的 VM 物件：

```js
const vm = Scratch.vm;
```

從這裡能夠到的東西很多。記住所有宣告都要放進 IIFE 裡：

```js
// GOOD
(function(Scratch) {
  const vm = Scratch.vm;
  // ...
}(Scratch));

// BAD: leaks a global
const vm = Scratch.vm;
(function(Scratch) { /* ... */ }(Scratch));
```

開發者主控台是探索的最佳方式：擴充功能載入之後，你可以在那裡檢視 `Scratch` 和 `vm`。[scratch-vm 原始碼](/contributing/project-structure)是查有什麼可用的參考資料。

下面這個擴充功能透過 VM 切換加速模式（[下載](/example-extensions/unsandboxed/turbo-mode.js)）：

```js
(function(Scratch) {
  'use strict';

  if (!Scratch.extensions.unsandboxed) {
    throw new Error('This Turbo Mode example must run unsandboxed');
  }
  const vm = Scratch.vm;

  class TurboMode {
    getInfo() {
      return {
        id: 'turbomodeunsandboxed',
        name: 'Turbo Mode',
        blocks: [
          {
            opcode: 'set',
            blockType: Scratch.BlockType.COMMAND,
            text: 'set turbo mode to [ENABLED]',
            arguments: {
              ENABLED: { type: Scratch.ArgumentType.STRING, menu: 'ENABLED_MENU' }
            }
          }
        ],
        menus: {
          ENABLED_MENU: { acceptReporters: true, items: ['on', 'off'] }
        }
      };
    }
    set(args) {
      vm.setTurboMode(args.ENABLED === 'on');
    }
  }
  Scratch.extensions.register(new TurboMode());
})(Scratch);
```

## 積木工具物件

沙箱積木只收到它的參數；它連是哪個角色執行了它都不知道。非沙箱積木會多收一個**第二個**參數，習慣上叫 `util`，也就是 BlockUtility。`util.target` 是執行這個積木的那個角色（目標）（[下載](/example-extensions/unsandboxed/block-utility-examples.js)）：

```js
getSpriteName(args, util) {
  return util.target.getName();
}
doesVariableExist(args, util) {
  const variable = util.target.lookupVariableByNameAndType(args.NAME.toString(), args.TYPE);
  return !!variable;
}
```

:::warning
每個角色、指令和積木都共享**同一個** `util` 物件。Bilup 不會每次呼叫都新建一個，而是更新這個共享物件的屬性。所以 `util` 只在積木執行的那一刻有效。之後再讀它（在 `setTimeout`、Promise 回呼或事件處理常式裡）拿到的會是錯誤的目標。先把需要的東西存進區域變數：

```js
// UNRELIABLE: util.target may have changed
myBlock(args, util) {
  setTimeout(() => alert(util.target.getName()), 1000);
}

// RELIABLE: capture the target now
myBlock(args, util) {
  const target = util.target;
  setTimeout(() => alert(target.getName()), 1000);
}
```
:::

一個常見的習慣是在 IIFE 頂端給常用的物件取別名：

```js
const vm = Scratch.vm;
const runtime = vm.runtime;
const Cast = Scratch.Cast;
```

## 需要權限的 API

沙箱擴充功能被牆隔開，所以它可以隨便用 `fetch` 之類的東西。非沙箱擴充功能擁有頁面的全部能力，所以在連網、開視窗或跳轉之前必須先請求權限。這讓使用者能控制自己的隱私。這些權限檢查也能阻止專案夾帶任意 JavaScript（比如一個 `javascript:` 跳轉 URL）。

發往某些知名靜態主機的請求可能會被自動核准；其他的會詢問使用者。不要假定是哪種情況。你的程式碼必須處理使用者說不的情況，表現得就像沒有網路連線一樣。

### 網路：fetch、WebSocket、圖片、音訊

用 `Scratch.fetch(url)` 而不是 `fetch(url)`。對於其他碰網路的 API，用 `await Scratch.canFetch(url)` 把它們擋住：

```js
// Instead of fetch(url):
const response = await Scratch.fetch(url);

// WebSocket:
if (await Scratch.canFetch(url)) {
  const ws = new WebSocket(url);
}

// Image / Audio:
if (await Scratch.canFetch(src)) {
  const image = new Image();
  image.src = src;
}
```

### 開啟分頁或視窗

用 `Scratch.openWindow(url)` 而不是 `window.open(url)`。它總是在新分頁或新視窗裡開啟。如果你必須自己呼叫 `window.open`，就用 `await Scratch.canOpenWindow(url)` 擋住它：

```js
const win = await Scratch.openWindow(url);
// with features:
const win = await Scratch.openWindow(url, 'width=400,height=400');
```

### 跳轉頁面

用 `Scratch.redirect(url)` 而不是 `location.href = url`，或者用 `await Scratch.canRedirect(url)` 擋住它。

### 儲存檔案

用 `Scratch.download(url, fileName)` 而不是自己拼一個 `<a download>` 連結，或者用 `await Scratch.canDownload(url, fileName)` 擋住它。它會點擊一個暫存連結然後清理掉：

```js
await Scratch.download('https://example.com/data.csv', 'data.csv');
```

裝置存取和嵌入還有別的權限檢查：`Scratch.canRecordAudio()`、`canRecordVideo()`、`canReadClipboard()`、`canNotify()`、`canGeolocate()`、`canEmbed()`。見 [Scratch API 參考](/building-extensions/apis/scratch-api)。

## 練習

先不要看提示，試著自己做；這能讓你學會 VM 是怎麼組織的。

1. 一個能點擊綠旗的積木。（提示：`vm.greenFlag`。）
2. 一個回傳角色 x 座標的報告積木。（提示：`util.target.x`。）
3. 一個把角色移到舞臺中心的指令積木。（提示：`util.target.setXY(0, 0)`。）

## 下一步

煩透了強制重新載入？我們來架一個[更好的開發伺服器](/building-extensions/better-development-server)。
