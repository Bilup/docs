---
title: 积木概览
sidebar_position: 1
---

积木是你拼起来搭建项目的零件。每块积木是一条指令，一叠积木就是一个脚本。Bilup 使用 Scratch 的积木语言，所以你熟悉的项目在这里能原样运行，另外还额外加了几块积木。

## 积木形状

积木的形状告诉你它放在哪里、做什么。

- **帽子积木**顶部是圆的。当某件事发生时，它们启动脚本，比如 `when green flag clicked`，它们上方不能放任何东西。
- **堆叠积木**是矩形的，上方有凹口，下方有凸起。它们做一件事并把控制权往下传，比如 `move 10 steps`。
- **C 形积木**包裹其他积木，比如 `repeat 10` 或 `if ... then`。里面的积木按 C 形积木的规则运行。
- **报告积木**是圆角椭圆，报告一个值，比如 `x position` 或 `answer`。它们插进圆角的槽位。
- **布尔积木**是带尖角的六边形，报告真或假，比如 `mouse down?`。它们插进六边形的槽位。
- **终止积木**底部是平的，所以后面接不了任何东西。`delete this clone` 就是一块终止积木。

## 积木区与分类

[工作区](/editor/workspace)左侧的积木区按分类组织积木，每个分类有一种颜色，该分类的积木都继承这个颜色。下面的顺序就是积木区使用的顺序。

| 分类 | 颜色 | 包含内容 | 页面 |
| --- | --- | --- | --- |
| 运动 | `#4C97FF` | 位置、方向、滑行 | [运动积木](/blocks/motion) |
| 外观 | `#9966FF` | 造型、背景、大小、效果、说话 | [外观积木](/blocks/looks) |
| 声音 | `#CF63CF` | 播放声音、音量、音频效果 | [声音积木](/blocks/sound) |
| 素材 | `#6E7A8A` | 项目自定义的素材库 | [Bilup 额外积木](/blocks/bilup-extras) |
| 事件 | `#FFBF00` | 帽子积木与广播 | [事件积木](/blocks/events) |
| 控制 | `#FFAB19` | 循环、条件、等待、克隆 | [控制积木](/blocks/control) |
| 侦测 | `#5CB1D6` | 鼠标、键盘、计时器、其他角色 | [侦测积木](/blocks/sensing) |
| 运算 | `#59C059` | 数学与逻辑 | [运算积木](/blocks/operators) |
| 字符串 | `#00A6A6` | 拼接与切分文本 | [运算积木](/blocks/operators) |
| 变量 | `#FF8C1A` | 变量与列表 | [变量和列表](/blocks/variables) |
| 自定义积木 | `#FF6680` | 你自己定义的积木 | [自定义积木](/blocks/my-blocks) |
| Bilup | `#75C1C4` | `tw` 扩展的积木 | [Bilup 额外积木](/blocks/bilup-extras) |

列表积木用略有不同的橙色 `#FF661A`，以便和单值变量区分开。[积木区](/editor/blocks-palette)页面介绍圆点、搜索和布局。

有些分类会根据当前选中的对象显示精简的积木集。选中[舞台](/editor/stage)时，运动分类会被替换成「已选中舞台：没有运动积木」的提示，而只对角色有效的外观积木和侦测积木（说话、大小、图层、碰到、拖动模式）会隐藏，因为舞台用不了它们。

## 核心积木与扩展积木

上面表格里的每个分类都是核心分类：每个项目都自带，不用加载，并且保存为 Scratch 认识的格式。核心分类总是以相同顺序出现。

[扩展](/extensions/overview)不一样。加载一个扩展会把它的分类追加到积木区底部，顺序按你加载的先后，使用扩展自己的颜色。Pen、Music、Video Sensing、Text to Speech、Translate 以及各个硬件扩展都是这样。扩展积木以扩展 opcode 的形式保存，所以使用它们的项目在运行时需要装着同一个扩展。

积木区里有两项是 Bilup 特殊处理的扩展：

- **Bilup**（`tw`）是 Bilup Blocks 扩展。它排在扩展列表的第一个，并被标记为与 Scratch 不兼容，所以用了它的项目无法在 scratch.mit.edu 上运行。
- **Patching** 只在你添加了 [Patching 扩展](/extensions/patching)之后出现。它的积木运行 JavaScript，需要编译器。

## 编译器说明

Bilup 在运行前把脚本编译成 JavaScript。核心积木、本站介绍的额外积木以及大多数扩展积木都有编译实现，所以项目在编译和解释两种方式下行为一致。少数积木会回退到解释器，插件或在关闭编译器时 Patching 扩展也可能表现不同。如果项目停止时脚本不更新，通常就是[禁用编译器](/advanced/disable-compiler)这项设置造成的。

## 另请参阅

- [积木区](/editor/blocks-palette)
- [工作区](/editor/workspace)
- [Bilup 额外积木](/blocks/bilup-extras)，收录原版 Scratch 没有的积木
- [扩展概览](/extensions/overview)
