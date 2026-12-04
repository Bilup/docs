---
title: 事件积木
sidebar_position: 5
---

事件积木启动脚本。它们大多是帽子积木，坐在堆叠顶部，其余则发送广播，触发项目中任何地方的帽子积木。只有某个帽子积木被触发时脚本才会运行，所以事件是你搭的每个堆叠的入口。

## 帽子积木

| 积木 | 说明 |
| --- | --- |
| `when green flag clicked` | 项目开始时运行。再次点击绿旗会从头重启脚本。 |
| `when (space) key pressed` | 字母、方向键和 `any` 的菜单。 |
| `when this sprite clicked` | 角色被点击时运行。舞台不显示。 |
| `when stage clicked` | 背景被点击时运行。选中舞台时显示，替代角色版本。 |
| `when backdrop switches to (backdrop1)` | 舞台切换到该背景时运行。 |
| `when (timer) > (10)` | 菜单：`timer`、`loudness`。边沿触发：值越过阈值时触发，而不是持续触发。 |
| `when I receive (message1)` | 收到匹配的广播时运行。 |

## 广播

| 积木 | 形状 | 说明 |
| --- | --- | --- |
| `broadcast (message1)` | 堆叠 | 启动每个匹配的 `when I receive` 脚本，然后不等待直接继续。 |
| `broadcast (message1) and wait` | 堆叠 | 启动接收方并暂停，直到它们全部执行完。 |

消息来自一个菜单。在菜单里选 **新消息（New message）** 会往项目里加一个名字；所有角色和舞台共用这份列表。广播名称是项目级的，所以两个角色不需要知道对方存在就能通信。

## 示例

**开始关卡。** `when green flag clicked` 设置变量，然后 `broadcast (Start)` 和 `broadcast (Spawn Enemies)`。每个接收脚本都保持简短，并放在它控制的角色上。

**过场动画的时机。** `broadcast (Scene 1) and wait` 后接 `switch backdrop to (Scene 2)`，保证第一幕的脚本在背景切换前已经执行完。

**按键菜单。** `when (up arrow) key pressed` 把选择标记上移，另一个 `when (enter) key pressed` 脚本对当前选项执行操作。每个键都有自己的帽子积木，而不是一条很长的条件链。

## 另请参阅

- [控制积木](/blocks/control)，了解等待和循环
- [侦测积木](/blocks/sensing)，了解 `when ... >` 背后的值
- [外观积木](/blocks/looks)，用于 `switch backdrop to ... and wait`
