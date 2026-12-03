---
title: Bilup 积木
sidebar_position: 2
---

# Bilup 积木

**Bilup 积木**（内部 id `tw`）是一个小扩展，提供两个原版 Scratch 没有的侦测积木。它捆绑在编辑器中，所以加载瞬间完成，也能离线工作。

从**添加扩展**加载它并选择 **Bilup 积木**。分类标题显示扩展名 **Bilup**。

:::warning
Bilup 积木被标记为与 Scratch 不兼容。使用它的项目无法上传到 Scratch 网站，而且这些积木在 Scratch 中并不存在。
:::

## 积木

### last key pressed

```scratch
(last key pressed)
```

一个报告积木，返回最近按下的键，形式是键名：`space`、`a`、`up arrow` 等等。它报告键本身而不是布尔值，所以你可以做菜单、文本输入或可重新绑定的控制，而不必一个个检查每个键。

如果你现在需要知道某个键是否被按住，请改用标准侦测积木 `key [ ] pressed?`。*last key pressed* 关心的是事件，不是当前状态。

### `[button]` mouse button down?

```scratch
<[0] mouse button down?>
```

一个布尔积木，报告某个鼠标按钮是否被按住。下拉菜单提供三个选项：

| 下拉项 | 值 | 通常是 |
| --- | --- | --- |
| (0) primary | `0` | 左键 |
| (1) middle | `1` | 滚轮按下 |
| (2) secondary | `2` | 右键 |

这个输入除了下拉菜单还接受报告积木，所以按钮编号可以在项目运行时计算。标准 `mouse down?` 积木区分不了右键和中键，这个积木可以。

## 安全使用

- 两个积木读取的键盘和鼠标状态与内置侦测积木相同。没有任何数据通过网络发送，也不会弹出权限提示。
- 因为这些积木随扩展 ID `tw` 一起保存，使用它们的项目在编辑器、桌面应用和打包后的项目中都能继续工作。
- 如果你不小心添加了这个扩展，用**工具 → 管理扩展**移除它。用过它的积木会停止工作，直到你再次添加；移除步骤见[自定义扩展](/extensions/custom-extension#removing-an-extension)。
- 在把这些积木换成 Scratch 兼容的替代品之前，先备份项目，因为替换会改动脚本。

## 什么时候用它

*last key pressed* 适合名字输入和“按任意键”画面。鼠标按钮积木适合右键菜单、右键操作和中键平移。如果项目必须在 scratch.mit.edu 上运行，两个都别用。

## 另请参阅

- [侦测积木](/blocks/sensing)
- [扩展概览](/extensions/overview)
- [补丁](/extensions/patching)
