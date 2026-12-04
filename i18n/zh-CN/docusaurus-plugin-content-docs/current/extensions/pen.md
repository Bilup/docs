---
title: 画笔
sidebar_position: 6
---

# 画笔

**画笔**扩展在舞台上方的一个独立图层上绘制。角色可以留下轨迹、盖印自己的造型、画三角形或打印文本。它捆绑在编辑器中，可离线工作，并且使用与 Scratch 画笔扩展相同的 ID 和积木文字——另外还有几个只有 Bilup 才有的积木。

从**添加扩展**加载它并选择**画笔**。

:::note
选中舞台时，画笔分类会显示 *Stage selected: less pen blocks* 标签，并隐藏需要可移动角色的积木。选中一个角色就能看到完整的一组。
:::

## 绘制积木

| 积木 | 作用 |
| --- | --- |
| `erase all` | 清除整个画笔图层，包括图章和打印的文本 |
| `stamp` | 在角色当前位置和大小绘制它当前的造型 |
| `pen down` / `pen up` | 角色移动时开始或停止留下轨迹 |
| `set pen color to [COLOR]` | 用取色器把画笔设为某个 RGB 颜色 |
| `change pen [COLOR_PARAM] by [VALUE]` | 调整颜色、饱和度、亮度或透明度 |
| `set pen [COLOR_PARAM] to [VALUE]` | 设置这四个分量之一 |
| `change pen size by [SIZE]` / `set pen size to [SIZE]` | 设置线条粗细 |

颜色参数菜单提供 **color**（色相）、**saturation**、**brightness** 和 **transparency**，并接受报告积木。透明度从 0（不透明）到 100（不可见）。

## Bilup 专有积木

这些积木在 Bilup 的构建里，不属于 Scratch。使用它们的项目在 scratch.mit.edu 上不会显示同样的积木，所以别把它们放进必须在 Scratch 中打开的项目。

### draw triangle between `[x0] [y0]`, `[x1] [y1]` and `[x2] [y2]`

用当前画笔颜色和粗细，在三个舞台坐标之间于画笔图层上画一个三角形。坐标是舞台坐标，所以 `0 0` 是中心。

### 打印文本

七个积木配置字体，*print* 用它绘制：

| 积木 | 默认值 |
| --- | --- |
| `set print font to [FONT]` | `Arial`（自由文本，不是下拉菜单） |
| `set print font size to [SIZE]` | 16 |
| `set print font color to [COLOR]` | 取色器 |
| `set print font stroke color to [COLOR]` | 取色器 |
| `set print font stroke width to [WIDTH]` | 0 |
| `set print font weight to [WEIGHT]` | normal、bold，或 100–900 |
| `set print font italic [OPTION]` | off 或 on |
| `print [TEXT] at x: [X] y: [Y]` | 0, 0 处的 `Hello!` |

文本会被栅格化到画笔图层上，所以之后无法选中或编辑，*erase all* 会连同其他所有东西一起清除它。

## 旧式积木

较早的 `set pen shade to`、`change pen shade by`、`set pen color to [number]` 和 `change pen color by [number]` 积木仍然可以运行，所以在 Scratch 3 之前做的项目仍能工作。它们从积木区中隐藏。在新项目里请使用那四个颜色参数积木。

## 安全使用

- 画笔图层与角色分开。画在上面的东西都不是角色，所以无法点击、侦测或移动；只有 *erase all* 能清除它。
- 每个画笔操作都是本地离线的。不会请求任何权限。
- 默认情况下，画笔粗细被截断到 1–1200。**High Quality Pen** 和 **Remove Miscellaneous Limits** 都会解除这个限制，给出更锐利、更粗的线条；见[高质量画笔](/advanced/high-quality-pen)和[移除限制](/advanced/remove-limits)。
- 每帧都绘制很费性能。只在有变化时清除并重画，避免让 *stamp* 在大造型下进入紧凑循环。

## 另请参阅

- [高质量画笔](/advanced/high-quality-pen)
- [外观积木](/blocks/looks)
- [扩展概览](/extensions/overview)
