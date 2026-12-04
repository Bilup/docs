---
title: 你好，世界！
sidebar_position: 2
---

# 你好，世界！

下面是一个完整的扩展，它只加了一个积木：一个返回 "World!" 的报告积木。把它保存成 `hello-world.js`，放在你的[开发服务器](/building-extensions/introduction)能提供的位置（[下载](/example-extensions/hello-world.js)）。

```js
class HelloWorld {
  getInfo() {
    return {
      id: 'helloworld',
      name: 'It works!',
      blocks: [
        {
          opcode: 'hello',
          blockType: Scratch.BlockType.REPORTER,
          text: 'Hello!'
        }
      ]
    };
  }

  hello() {
    return 'World!';
  }
}

Scratch.extensions.register(new HelloWorld());
```

在编辑器里加载它：点“添加扩展”，滚到底部，“自定义扩展”，然后填本地服务器的 URL（或者粘贴代码／选文件）。现在**不要**勾选“不使用沙箱运行扩展”（Run extension without sandbox）。

稍等一会儿，积木区里会出现一个叫 "It works!" 的扩展。如果没有出现，打开开发者控制台找报错。常见原因是 JavaScript 语法错误、运行时错误（这两种都会显示在控制台里），或者广告拦截插件挡住了发往 localhost 的请求。

现在按代码运行的顺序把这个文件走一遍。

## 注册

```js
Scratch.extensions.register(new HelloWorld());
```

`Scratch` 是 Bilup 交给每个扩展的全局对象。`Scratch.extensions.register` 就是你的扩展告诉 Bilup“我存在”的方式。类名（`HelloWorld`）无所谓，也不需要唯一。

**每个扩展对象**调用一次 `register()`。如果一直不调用，Bilup 会等到加载超时，积木永远不出现。一个文件可以注册多个扩展对象；每个对象会变成单独的分类，在 `await` 之后完成的注册也会被接收。

## getInfo()

```js
getInfo() {
  return {
    id: 'helloworld',
    name: 'It works!',
    blocks: [
      {
        opcode: 'hello',
        blockType: Scratch.BlockType.REPORTER,
        text: 'Hello!'
      }
    ]
  };
}
```

调用 `register()` 之后，Bilup 会对你的对象调用 `getInfo()`，来了解这个扩展的情况。它必须返回一个描述扩展的对象：

| 字段 | 类型 | 说明 |
|:-:|:-:|:--|
| `id` | string | 这个扩展的唯一 ID。两个已加载的扩展不能共用 ID，而且 Bilup 只接受字母和数字（`/^[a-z0-9]+$/i`），所以不能有空格、短横线或符号。它会成为每个积木内部 opcode 的一部分，一旦有项目用了它，就**绝不能改**。 |
| `name` | string | 积木区里显示的名字。省略时默认用 `id`。 |
| `blocks` | array | 这个扩展提供的积木。 |

每个积木对象通常包含：

| 字段 | 类型 | 说明 |
|:-:|:-:|:--|
| `opcode` | string | 积木运行时要执行的那个方法的名字。`opcode: 'hello'` 会执行 `this.hello()`。在同一个扩展内必须唯一。 |
| `func` | string | 可选。要执行的方法名，用于它和 `opcode` 不一致的情况。想以后重命名方法又不动 opcode 时很有用。 |
| `blockType` | `Scratch.BlockType.*` | 积木的形状和行为。见下文。 |
| `text` | string | 积木上显示的标签。参数占位符写在这里（下一页讲）。 |
| `arguments` | object | 可选。在[处理输入](/building-extensions/inputs)里讲。 |

常见的积木类型：

| 值 | 形状 | 例子 |
|:-:|:--|:--|
| `Scratch.BlockType.COMMAND` | 堆叠积木，没有返回值 | 移动 10 步 |
| `Scratch.BlockType.REPORTER` | 圆形积木，返回字符串或数字 | x 坐标 |
| `Scratch.BlockType.BOOLEAN` | 尖角积木，返回 true/false | 按下鼠标？ |
| `Scratch.BlockType.HAT` | 满足条件时启动脚本 | 当响度 > 10 |
| `Scratch.BlockType.EVENT` | 发生事件时启动脚本 | 当角色被点击 |

`HAT` 和 `EVENT` 在[事件积木与帽子积木](/building-extensions/hats)里讲。`CONDITIONAL` 和 `LOOP`（C 形积木）在[自定义 C 积木](/building-extensions/custom-c-blocks)里讲。`BUTTON` 和 `LABEL` 根本不是积木：它们往积木区里放一个可点的按钮或一行文字，`XML` 则插入原始 Blockly XML。所有取值都列在 [Scratch 对象 API](/building-extensions/apis/scratch-api) 里。

## 积木函数

```js
hello() {
  return 'World!';
}
```

这就是 `opcode: 'hello'` 指定的方法。报告积木返回字符串或数字；布尔积木返回 `true` 或 `false`。不要返回 `null`、`undefined`、数组或对象；它们不是合法的积木值，会出问题。

## 快速迭代

改文件，然后刷新编辑器页面。有两件事能让这个过程更快：

- `?extension=` URL 参数会自动加载扩展。如果你的文件在 `http://localhost:8080/hello-world.js`，打开 `https://com.bilup.org/editor?extension=http://localhost:8080/hello-world.js` 就能不经扩展库直接加载它。重复这个参数可以一次加载多个扩展。
- 如果刷新后改动没生效，用浏览器的“强制刷新”（忽略缓存重新加载）。

## 练习

1. 把这个积木改成返回你最喜欢的数字而不是字符串，并把积木文字也改成对应的样子。
2. 改掉这个积木的 opcode（记得方法名也要一起改）。
3. 再加一个 `blockType: Scratch.BlockType.BOOLEAN` 的积木，随机返回 `true` 或 `false`。

## 下一步

接下来，[让积木接受输入](/building-extensions/inputs)。
