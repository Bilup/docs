---
title: 外观积木
sidebar_position: 3
---

外观积木改变角色或舞台显示的内容：造型、背景、大小、图形效果、图层和对话气泡。选中舞台时，只对角色有效的外观积木（说话、显示/隐藏、大小、图层）会消失，因为舞台只有一个可见造型，也没有自己的大小。

## 说话与思考

| 积木 | 说明 |
| --- | --- |
| `say (Hello!)` | 显示对话气泡，直到被替换或清除。 |
| `say (Hello!) for (2) seconds` | 显示气泡，等待，然后清除。 |
| `think (Hmm...)` | 显示思考气泡，直到被替换或清除。 |
| `think (Hmm...) for (2) seconds` | 显示思考气泡，等待，然后清除。 |

说或思考空值会清除气泡。气泡在 330 个字符处被截断。

## 造型与背景

| 积木 | 说明 |
| --- | --- |
| `switch costume to (costume1)` | 接受造型名称或编号。手动输入 `next costume` 和 `previous costume` 这两个字符串也能用。 |
| `next costume` | 前进一个造型，到末尾会绕回。 |
| `switch backdrop to (backdrop1)` | 仅舞台。菜单还提供 `next backdrop`、`previous backdrop` 和 `random backdrop`。 |
| `switch backdrop to (backdrop1) and wait` | 切换，然后等待 `when backdrop switches to` 脚本执行完。 |
| `next backdrop` | 前进舞台背景。 |
| `costume (number)` / `costume (name)` | 报告这个角色当前的造型。 |
| `backdrop (number)` / `backdrop (name)` | 报告舞台当前的背景。 |
| `costumes` | 报告所有造型名称，形式为 JSON 数组。仅 Bilup。 |

## 大小与效果

| 积木 | 说明 |
| --- | --- |
| `change size by (10)` / `set size to (100) %` | 仅角色。 |
| `size` | 以百分比报告大小。 |
| `change (color) effect by (25)` / `set (color) effect to (0)` | 菜单：`color`、`fisheye`、`whirl`、`pixelate`、`mosaic`、`brightness`、`ghost`。 |
| `clear graphic effects` | 重置目标上的所有效果。 |

`ghost` 限制在 0-100，`brightness` 限制在 -100-100；其他效果没有限制。把 `ghost` 设为 100 会让角色完全透明，但仍然可以点击，也仍然能碰到其他角色。

## 图层

| 积木 | 说明 |
| --- | --- |
| `go to (front) layer` | 菜单：`front`、`back`。仅角色。 |
| `go (forward) (1) layers` | 菜单：`forward`、`backward`。相对当前图层移动。 |

## 示例

**造型动画。** 一个 `forever` 循环里放 `next costume` 和 `wait (0.1) seconds`，就循环出一段走路动画。默认帧率下大约每秒十帧。

**淡出。** 先 `set (ghost) effect to (50)`，再在 `repeat (10)` 循环里用 `change (ghost) effect by (5)` 配一个短等待，最后角色完全不可见。`clear graphic effects` 能让它回来。

**切换场景。** `switch backdrop to (Night) and wait` 保证背景已经就位，下一块积木才运行，所以负责摆放角色的 `when backdrop switches to (Night)` 脚本在脚本继续时已经执行完了。

## 另请参阅

- [造型](/editor/costumes)
- [舞台](/editor/stage)
- [事件积木](/blocks/events)，用于 `when backdrop switches to`
- [Bilup 额外积木](/blocks/bilup-extras)
