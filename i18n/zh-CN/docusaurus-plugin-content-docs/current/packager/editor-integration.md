---
title: 编辑器集成
sidebar_position: 7
---

# 编辑器集成

Bilup 编辑器可以把当前项目直接交给打包器，所以你可以从编辑一步走到打包好的构建，无需保存再重新上传文件。在[菜单栏](/editor/menu-bar)中使用 **文件 → 打包项目**；打包器会在 `https://packager.bilup.org` 的编辑器窗口中打开。底层是编辑器与打包器之间一次小的 `postMessage` 握手，这里为工具开发者记录它。

## 握手

1. 编辑器在 `https://packager.bilup.org/?import_from=<editor-origin>` 打开打包器。
2. 打包器把 `{ p4: { type: 'ready-for-import' } }` 回发给编辑器。
3. 编辑器回复 `{ p4: { type: 'start-import' } }`，好让打包器显示加载状态。
4. 编辑器导出项目并发送 `{ p4: { type: 'finish-import', data, name } }`，传输 SB3 的 `ArrayBuffer`。
5. 如果导出失败，编辑器改为发送 `{ p4: { type: 'cancel-import' } }`。

每条消息都包在一个 `p4` 对象里。

## finish-import

```js
source.postMessage({
  p4: {
    type: 'finish-import',
    data: buffer,        // SB3 ArrayBuffer
    name: 'My Project.sb3'
  }
}, origin, [buffer]);    // buffer is transferred, not copied
```

## 说明

- 编辑器只处理来源为 `https://packager.bilup.org` 的消息。
- SB3 通过 `vm.saveProjectSb3('arraybuffer')` 生成。
- 文件名是当前项目标题加上 `.sb3`。

## 另请参阅

- [打包器概览](/packager/overview)
