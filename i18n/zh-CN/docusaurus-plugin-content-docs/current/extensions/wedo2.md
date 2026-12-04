---
title: LEGO Education WeDo 2.0
sidebar_position: 15
---

# LEGO Education WeDo 2.0

**LEGO Education WeDo 2.0**扩展控制 WeDo 2.0 智能集线器：它的马达输出、灯、扬声器，以及距离和倾斜传感器。这个扩展捆绑在编辑器中，保持与 Scratch 相同的 ID 和积木文字。

从**添加扩展**加载它并选择 **LEGO Education WeDo 2.0**。

## 要求

集线器通过蓝牙连接，由 Scratch Link 助手桥接。你需要：

- 一台已开启蓝牙的电脑，以及支持蓝牙的浏览器。
- 已安装并正在运行的 **Scratch Link**。
- 一个电池已充电、并接好马达和传感器的 WeDo 2.0 智能集线器。

加载扩展会打开连接对话框。WeDo 2.0 会自动扫描：打开集线器，找到后它就会出现在对话框里。如果没有，对话框提供**重试**和**更新我的设备**。

## 马达

马达菜单有四个选项：**motor**（默认输出）、**motor A**、**motor B** 和 **all motors**。集线器有两个输出，所以单端口积木用于一个附件，*all motors* 同时驱动两个。

| 积木 | 作用 |
| --- | --- |
| `turn [MOTOR] on for [TIME] seconds` | 运行 0–15 秒 |
| `turn [MOTOR] on` | 启动并让它一直转 |
| `turn [MOTOR] off` | 停住它 |
| `set [MOTOR] power to [POWER]` | 设置驱动功率，0–100 |
| `set [MOTOR] direction to [DIRECTION]` | **this way**、**that way** 或 **reverse** |

## 灯、声音与传感器

| 积木 | 类型 | 作用 |
| --- | --- | --- |
| `set light color to [HUE]` | 命令积木 | 设置集线器 LED 的颜色，0–360 |
| `play note [NOTE] for [TIME] seconds` | 命令积木 | 在集线器上播放一个音调 |
| `when distance [OP] [REFERENCE]` | 帽子积木 | 距离读数 `<` 或 `>` 某个值时运行 |
| `distance` | 报告积木 | 当前距离传感器读数 |
| `when tilted [DIRECTION]` | 帽子积木 | 朝 **up**、**down**、**left**、**right** 或 **any** 倾斜时运行 |
| `tilted [DIRECTION]?` | 布尔积木 | 朝那个方向倾斜时为真 |
| `tilt angle [DIRECTION]` | 报告积木 | 某个方向的倾斜角 |

距离用传感器自己的单位报告，不是厘米。在传感器前面移动物体，同时观察 *distance* 报告积木，以此挑一个阈值。

## 提示

- 功率和方向会保持，所以在脚本开头设置一次，然后使用开/关和带时长的积木。
- 带时长的马达积木会等满整个时长，即使没接马达，这让计时可预测。
- 距离和倾斜来自插在输入端口上的运动传感器，所以移动或倾斜传感器本身，而不是集线器。
- 项目停止时马达会停。长时间运行的模型不该指望标签页关闭后马达还转。
- 用完从状态按钮断开，否则集线器会一直连着那个编辑器标签页。

## 安全使用

这个扩展只发送马达、灯和声音命令，并读取集线器的传感器。它不读取文件或屏幕。蓝牙配对由 Scratch Link 和操作系统处理。运行驱动脚本前，让模型远离桌边。

## 另请参阅

- [LEGO BOOST](/extensions/boost)
- [LEGO MINDSTORMS EV3](/extensions/ev3)
- [扩展概览](/extensions/overview)
