---
title: 侦测积木
sidebar_position: 7
---

侦测积木读取脚本周围的世界：碰撞、指针和键盘、计时器、日期以及其他角色的属性。它们大多是报告积木或布尔积木，所以插进其他积木的槽位而不是单独使用。选中舞台时，只对角色有效的积木（碰到、距离、拖动模式）会隐藏。

## 碰撞与距离

| 积木 | 说明 |
| --- | --- |
| `touching (mouse-pointer)?` | 菜单：`mouse-pointer`、`edge` 或任意角色。 |
| `touching color (#color)?` | 这个角色的任意像素在屏幕上与那个颜色重叠时为真。 |
| `color (#color) is touching (#color)?` | 把这个角色上的一种颜色与屏幕上别处的颜色比较。 |
| `distance to (mouse-pointer)` | 从这个角色到某个目标或指针的距离，单位为像素。 |

碰撞检测用造型的可见像素，而不是它的包围盒，所以空心的造型在中心空处不会被判定为碰到。移除围栏后，这些积木也能检测到舞台外的位置。

## 询问与回答

| 积木 | 说明 |
| --- | --- |
| `ask (What's your name?) and wait` | 显示输入框，并暂停这个脚本直到回答到达。 |
| `answer` | 最近一次的回答，以文本形式。 |

问题会排队：如果两个角色同时提问，第二个问题要等第一个回答完。停止项目会清空队列。

## 指针与键盘

| 积木 | 说明 |
| --- | --- |
| `key (space) pressed?` | 键被按住时为真。菜单包括字母、方向键和 `any`。 |
| `mouse down?` | 任意鼠标键被按住时为真。 |
| `mouse x` / `mouse y` | 指针在舞台坐标中的位置。 |
| `set drag mode (draggable)` | 菜单：`draggable`、`not draggable`。仅角色。 |

`mouse down?` 不区分按键。Bilup Blocks 扩展加了按按键区分的版本；见 [Bilup 额外积木](/blocks/bilup-extras)。

## 舞台、时间与声音

| 积木 | 说明 |
| --- | --- |
| `stage width` / `stage height` | 舞台尺寸，单位为像素，默认 480 × 360。仅 Bilup。 |
| `loudness` | 麦克风电平，从 0 到 100。没有可用麦克风时报告 -1。 |
| `timer` | 自上次重置计时器或项目启动以来的秒数。 |
| `reset timer` | 把计时器设回 0。 |
| `current (year)` | 菜单：`year`、`month`、`date`、`day of week`、`hour`、`minute`、`second`。 |
| `days since 2000` | 自 2000 年 1 月 1 日以来的天数，带小数部分。 |
| `online?` | 设备报告有网络连接时为真。仅 Bilup。 |
| `username` | 已登录用户的名字；没人登录时是空字符串。 |

## 其他角色

| 积木 | 说明 |
| --- | --- |
| `(x position) of (Stage)` | 读取其他角色或舞台的属性。菜单：`x position`、`y position`、`direction`、`costume #`、`costume name`、`size`、`volume`、`backdrop #`、`backdrop name`。 |

第二个菜单还会列出目标的变量，所以 `(score) of (Player)` 不用把变量设为全局也能用。读取目标没有的属性返回 0。

## 示例

**拖放。** 给角色 `set drag mode (draggable)`，然后用 `wait until <not <touching (mouse-pointer)?>>` 检测拖动结束，再吸附到网格。

**秒表。** 开始时 `reset timer`，然后在 `forever` 循环里用 `timer`，配 `join (Time: ) (round (timer))` 显示已经过的秒数。

**跟随领头者。** 跟随角色在 `glide` 积木里用 `(x position) of (Leader)` 和 `(y position) of (Leader)`，这样领头者自己的脚本不需要知道跟随角色存在。

## 另请参阅

- [事件积木](/blocks/events)，用于 `when key pressed` 和 `when this sprite clicked`
- [运算积木](/blocks/operators)，用于比较侦测到的值
- [自定义舞台大小](/advanced/custom-stage-size)
- [Bilup 额外积木](/blocks/bilup-extras)
