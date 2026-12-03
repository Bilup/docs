---
title: micro:bit
sidebar_position: 12
---

# micro:bit

**micro:bit**扩展把项目连接到 BBC micro:bit：它的两个按钮、运动传感器、5×5 LED 显示屏和三个输入引脚。这个扩展捆绑在编辑器中，保持与 Scratch 相同的 ID 和积木文字。

从**添加扩展**加载它并选择 **micro:bit**。

## 要求

板子通过蓝牙与编辑器通信，由 Scratch Link 助手桥接。你需要：

- 一台已开启蓝牙的电脑，以及支持蓝牙的浏览器。
- 已安装并正在运行的 **Scratch Link**。没有它，连接对话框会说*“Make sure you have Scratch Link installed and running”*。
- 一块通信固件足够新的 micro:bit。如果太旧，对话框会提供更新。

## 连接

加载扩展会打开连接对话框。Bilup 扫描附近的板子；从列表中挑你的那台，然后等**已连接**。这个扩展在扩展库中被标记为需要网络连接，分类里保留一个状态按钮，让你看到连接状态、重新连接或之后断开。

如果板子没有出现，对话框提供**更新我的设备**。这个流程会让你用 USB 线连接 micro:bit，按**执行更新**，然后通过 USB 刷入通信固件。如果固件早于 WebUSB 支持，对话框则改为链接到 microbit.org 上的固件指南。

## 积木

| 积木 | 类型 | 作用 |
| --- | --- | --- |
| `when [BTN] button pressed` | 帽子积木 | 按钮 A、B 或任一按钮被按下时运行 |
| `[BTN] button pressed?` | 布尔积木 | 按钮被按住时为真 |
| `when [GESTURE]` | 帽子积木 | 在 **moved**、**shaken** 或 **jumped** 时运行 |
| `display [MATRIX]` | 命令积木 | 在 5×5 显示屏上点亮一个图案；点击积木编辑 LED |
| `display text [TEXT]` | 命令积木 | 在显示屏上滚动文本 |
| `clear display` | 命令积木 | 关闭每个 LED |
| `when tilted [DIRECTION]` | 帽子积木 | 朝 **front**、**back**、**left**、**right** 或 **any** 倾斜时运行 |
| `tilted [DIRECTION]?` | 布尔积木 | 朝那个方向倾斜时为真 |
| `tilt angle [DIRECTION]` | 报告积木 | 报告某个方向的角度 |
| `when pin [PIN] connected` | 帽子积木 | 引脚 0、1 或 2 与地连通时运行 |

引脚积木是做自制开关时要用的那个：在某个引脚和 GND 之间接一个按钮或一片铝箔，电路闭合时帽子积木就会触发。

## 提示

- 显示屏很小，板子也只认得普通字母，所以 *display text* 可能会丢掉带重音的字符和不常见的符号。
- 手势在板子上检测，所以摇线缆而不是摇板子不会有效果。
- 一次只能连接一块板子。把电脑交给别人之前先断开，否则他们的项目可能会占用连接。

## 安全使用

这个扩展是通往已配对设备的细桥。它不读取文件或屏幕，交换的数据只留在板子和浏览器之间。蓝牙配对由 Scratch Link 和操作系统处理；Bilup 永远看不到你系统的蓝牙设置。

## 另请参阅

- [侦测积木](/blocks/sensing)
- [扩展概览](/extensions/overview)
- [LEGO BOOST](/extensions/boost)
