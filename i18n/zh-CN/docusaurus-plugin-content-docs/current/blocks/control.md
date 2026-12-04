---
title: 控制积木
sidebar_position: 6
---

控制积木决定其他积木何时运行、运行多频繁。它们大多是包裹一个堆叠的 C 形积木，其余则停止脚本或操作克隆。项目的结构大部分住在控制积木里，所以值得弄清哪些会等待、哪些不会。

## 等待

| 积木 | 说明 |
| --- | --- |
| `wait (1) seconds` | 暂停脚本。值为 0 或更小也仍会让出一帧。 |
| `wait until <condition>` | 暂停直到布尔值为真，每帧检查一次。 |

## 循环

| 积木 | 说明 |
| --- | --- |
| `repeat (10)` | 按固定次数运行包裹的堆叠，次数四舍五入为整数。 |
| `forever` | 无限运行包裹的堆叠。它是一块终止积木，所以后面接不了任何东西。 |
| `repeat until <condition>` | 运行包裹的堆叠直到布尔值为真。每轮之前检查，所以可能一次都不运行。 |
| `for each (i) in (10)` | 把选定的变量设为 1、2、3 等，每个值运行一次堆叠。变量不存在时会创建。 |

每个循环在每轮结束时让出，所以舞台会重绘，其他脚本也能继续。需要循环在一帧内跑完时，给[自定义积木](/blocks/my-blocks)勾上 **运行时不刷新屏幕（Run without screen refresh）**。

## 条件

| 积木 | 说明 |
| --- | --- |
| `if <condition> then` | 只在布尔值为真时运行包裹的堆叠。 |
| `if <condition> then ... else` | 为真时运行第一个分支，为假时运行第二个。 |

## switch 与 case

| 积木 | 说明 |
| --- | --- |
| `switch (value)` | 打开一个 switch 结构。把值和每个 `case` 比较。仅 Bilup。 |
| `case (value)` | 值匹配且之前没有 case 匹配时，运行它的堆叠。仅 Bilup。 |
| `case (value)` (fall-through) | 变体，会继续进入下一个 case 而不是停止。仅 Bilup。 |
| `default` | 没有 case 匹配时运行。仅 Bilup。 |
| `break` | 立即离开所在的循环或 switch。仅 Bilup。 |

在[设置](/editor/settings)里打开 **仅限原版兼容积木（Vanilla Compatible Blocks Only）** 时，switch 和 case 积木以及额外的 Strings 积木会隐藏。

## 停止

| 积木 | 说明 |
| --- | --- |
| `stop (all)` | 停止项目里的每个脚本。菜单：`all`、`this script`、`other scripts in sprite`（或 `other scripts in stage`）。 |

## 克隆

| 积木 | 说明 |
| --- | --- |
| `when I start as a clone` | 帽子积木。每个克隆体被创建时运行一次。 |
| `create clone of (myself)` | 制作角色的副本。菜单：`myself` 或任意角色。 |
| `delete this clone` | 删除正在运行脚本的克隆体。终止积木。 |

克隆体在克隆那一刻会带上父级的造型、位置、大小、效果、变量和局部列表。原始角色不是克隆体，所以 `delete this clone` 在那里什么也不做。除非开启[无限克隆](/advanced/infinite-clones)，Scratch 会把项目限制在 300 个克隆体。

## 示例

**定时序列。** `repeat (3)` 里放 `say (Ready) for (1) seconds`，会倒数三次，然后脚本继续。步骤之间的 `wait (1) seconds` 让每条消息各占一帧。

**生成器。** `repeat (10)` 里放 `create clone of (myself)` 和 `wait (0.2) seconds`，会错开生成十个克隆体；每个克隆体的 `when I start as a clone` 脚本给它一个随机位置，跑完后 `delete this clone`。

**按值选菜单。** `switch (choice)` 配 `case (1)`、`case (2)` 和 `default`，可以取代一串嵌套的 `if` 积木，也更好扩展。

## 另请参阅

- [Bilup 额外积木](/blocks/bilup-extras)，了解只用于兼容的控制积木
- [防卡死计时器](/advanced/warp-timer)，了解循环如何让出
- [自定义积木](/blocks/my-blocks)，了解自定义积木和 `return`
- [事件积木](/blocks/events)
