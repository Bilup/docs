---
title: 非沙箱扩展
sidebar_position: 6
---

# 非沙箱扩展

非沙箱扩展以普通的 `<script>` 标签在主页面里运行，而不是在沙箱里。这给了它们访问 Bilup 内部的能力，也带来了一整套对应的责任。

## 扩展什么时候以非沙箱方式运行

Bilup 会自己决定每个扩展怎么加载：

- **从文件或粘贴的代码加载**：自定义扩展对话框里有一个“不使用沙箱运行扩展”（Run extension without sandbox）复选框。由你决定。
- **通过 URL 加载**：只有当 URL 以编辑器信任列表（`scratch-gui/src/lib/trusted-extension.js`）里的某个前缀开头时，它才会自动以非沙箱方式运行。你能用的前缀有：
  - `https://extensions.bilup.org/`
  - `http://localhost:8000/`

  这个列表里还有几个第三方扩展库主机。任何其他 URL 都会以沙箱方式加载。当有人打开的项目里带有一个不受信任的扩展时，**扩展安全**对话框会提供一个“给予完全访问权限”（Give it full access）复选框，所以用户仍然可以主动选择信任；而你自己添加的扩展总是被标记为自定义，因此总是会先询问，即使它放在扩展库的地址上。

由于你无法控制扩展库的域名，开发时就通过 `http://localhost:8000/` 来提供你的扩展。把你的[本地服务器](/building-extensions/introduction)指向端口 8000。必须是端口 `8000` 上的 `localhost`，一字不差；`127.0.0.1` 和 `0.0.0.0` 不会被当作受信任。

## 模板

语法和沙箱扩展几乎一样，只是包在一个[立即执行函数表达式（IIFE）](https://developer.mozilla.org/en-US/docs/Glossary/IIFE)里并开启严格模式：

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

IIFE 能防止非沙箱扩展互相覆盖。因为它们共享同一个页面，两个都声明了全局 `vm` 或 `helper` 的扩展会撞车。把所有东西包在一个带 `'use strict'` 的函数里，可以让你的变量保持私有，并让每个扩展都有自己的 `Scratch` 副本。

你的扩展定义的**每一个**变量、函数和类都必须活在这个 IIFE 里面。这个模板也是向后兼容的：只要它没用到非沙箱独有的特性，同一份代码以沙箱方式加载时照样能用。

下面是一个完整的非沙箱 hello world（[下载](/example-extensions/unsandboxed/hello-world-unsandboxed.js)）：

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

把它放在 `http://localhost:8000/hello-world-unsandboxed.js` 上提供，并加载这个确切的 URL。把它的积木放进一个把它加进列表的 `repeat (30)` 里；它会瞬间跑完，而沙箱版本至少要花一秒。

## 新的责任

非沙箱代码和用户的项目运行在同一个页面里，所以一个失误可能造成真实的伤害：

- **积木不能抛错。** 抛出的错误可能打断运行这个积木的脚本。
- **报告积木和布尔积木必须返回合法的值**（字符串、数字或布尔值）。返回 `undefined` 可能以莫名其妙的方式弄坏脚本。
- **积木不能卡进无限循环。** 沙箱扩展挂了通常只是自己停住；非沙箱的会冻住整个页面，这可能导致**数据丢失**。

如果你的扩展确实需要非沙箱模式，就大声地、尽早地失败：

```js
if (!Scratch.extensions.unsandboxed) {
  throw new Error('My Extension must run unsandboxed');
}
```

## 访问 Bilup 内部

最核心的特性是 `Scratch.vm`，也就是真正的 VM 对象：

```js
const vm = Scratch.vm;
```

从这里能够到的东西很多。记住所有声明都要放进 IIFE 里：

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

开发者控制台是探索的最佳方式：扩展加载之后，你可以在那里查看 `Scratch` 和 `vm`。[scratch-vm 源码](/contributing/project-structure)是查有什么可用的参考资料。

下面这个扩展通过 VM 切换加速模式（[下载](/example-extensions/unsandboxed/turbo-mode.js)）：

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

## 积木工具对象

沙箱积木只收到它的参数；它连是哪个角色运行了它都不知道。非沙箱积木会多收一个**第二个**参数，习惯上叫 `util`，也就是 BlockUtility。`util.target` 是运行这个积木的那个角色（目标）（[下载](/example-extensions/unsandboxed/block-utility-examples.js)）：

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
每个角色、脚本和积木都共享**同一个** `util` 对象。Bilup 不会每次调用都新建一个，而是更新这个共享对象的属性。所以 `util` 只在积木运行的那一刻有效。之后再读它（在 `setTimeout`、Promise 回调或事件处理器里）拿到的会是错误的目标。先把需要的东西存进局部变量：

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

一个常见的习惯是在 IIFE 顶部给常用的对象起别名：

```js
const vm = Scratch.vm;
const runtime = vm.runtime;
const Cast = Scratch.Cast;
```

## 需要权限的 API

沙箱扩展被墙隔开，所以它可以随便用 `fetch` 之类的东西。非沙箱扩展拥有页面的全部能力，所以在联网、开窗口或跳转之前必须先请求权限。这让用户能控制自己的隐私。这些权限检查也能阻止项目夹带任意 JavaScript（比如一个 `javascript:` 跳转 URL）。

发往某些知名静态主机的请求可能会被自动批准；其他的会询问用户。不要假定是哪种情况。你的代码必须处理用户说不的情况，表现得就像没有网络连接一样。

### 网络：fetch、WebSocket、图片、音频

用 `Scratch.fetch(url)` 而不是 `fetch(url)`。对于其他碰网络的 API，用 `await Scratch.canFetch(url)` 把它们挡住：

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

### 打开标签页或窗口

用 `Scratch.openWindow(url)` 而不是 `window.open(url)`。它总是在新标签页或新窗口里打开。如果你必须自己调 `window.open`，就用 `await Scratch.canOpenWindow(url)` 挡住它：

```js
const win = await Scratch.openWindow(url);
// with features:
const win = await Scratch.openWindow(url, 'width=400,height=400');
```

### 跳转页面

用 `Scratch.redirect(url)` 而不是 `location.href = url`，或者用 `await Scratch.canRedirect(url)` 挡住它。

### 保存文件

用 `Scratch.download(url, fileName)` 而不是自己拼一个 `<a download>` 链接，或者用 `await Scratch.canDownload(url, fileName)` 挡住它。它会点击一个临时链接然后清理掉：

```js
await Scratch.download('https://example.com/data.csv', 'data.csv');
```

设备访问和嵌入还有别的权限检查：`Scratch.canRecordAudio()`、`canRecordVideo()`、`canReadClipboard()`、`canNotify()`、`canGeolocate()`、`canEmbed()`。见 [Scratch API 参考](/building-extensions/apis/scratch-api)。

## 练习

先不要看提示，试着自己做；这能让你学会 VM 是怎么组织的。

1. 一个能点击绿旗的积木。（提示：`vm.greenFlag`。）
2. 一个返回角色 x 坐标的报告积木。（提示：`util.target.x`。）
3. 一个把角色移到舞台中心的命令积木。（提示：`util.target.setXY(0, 0)`。）

## 下一步

烦透了强制刷新？我们来搭一个[更好的开发服务器](/building-extensions/better-development-server)。
