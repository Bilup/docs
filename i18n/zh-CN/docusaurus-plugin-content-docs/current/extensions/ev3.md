---
title: LEGO MINDSTORMS EV3
sidebar_position: 13
---

# LEGO MINDSTORMS EV3

**LEGO MINDSTORMS EV3**扩展驱动 LEGO MINDSTORMS EV3 主机上的马达并读取传感器。这个扩展捆绑在编辑器中，保持与 Scratch 相同的 ID 和积木文字。

从**添加扩展**加载它并选择 **LEGO MINDSTORMS EV3**。

## 要求

主机通过蓝牙连接，由 Scratch Link 助手桥接。你需要：

- 一台已开启蓝牙的电脑，以及支持蓝牙的浏览器。
- 已安装并正在运行的 **Scratch Link**。
- 已开机、已启用蓝牙、PIN 设为 **1234** 的 EV3 主机。

添加扩展会打开连接对话框，消息是*“Connecting. Make sure the pin on your EV3 is set to 1234.”* 如果蓝牙已关闭或 Scratch Link 没有运行，对话框会说明这一点，而不是去扫描。

## 端口

马达用输出端口 **A**、**B**、**C** 或 **D** 寻址。传感器用输入端口 **1**、**2**、**3** 或 **4** 寻址。如果某个积木指定的端口上什么都没插，它什么也不做；脚本仍会继续。

## 积木

| 积木 | 类型 | 作用 |
| --- | --- | --- |
| `motor [PORT] turn this way for [TIME] seconds` | 命令积木 | 让马达正转 0–15 秒 |
| `motor [PORT] turn that way for [TIME] seconds` | 命令积木 | 让它朝相反方向转 |
| `motor [PORT] set power [POWER] %` | 命令积木 | 设置马达功率，0–100 |
| `motor [PORT] position` | 报告积木 | 当前旋转位置，0–360 |
| `when button [PORT] pressed` | 帽子积木 | 该输入端口上的触动传感器被按下时运行 |
| `button [PORT] pressed?` | 布尔积木 | 那个触动传感器被按下时为真 |
| `when distance < [DISTANCE]` | 帽子积木 | 距离传感器读数低于某个值（0–100）时运行 |
| `when brightness < [DISTANCE]` | 帽子积木 | 光传感器读数低于某个值（0–100）时运行 |
| `distance` | 报告积木 | 当前距离传感器读数 |
| `brightness` | 报告积木 | 当前光传感器读数 |
| `beep note [NOTE] for [TIME] secs` | 命令积木 | 在主机扬声器上播放一个音调 |

距离和亮度积木没有端口输入：主机把这两个传感器作为自身的读数来报告，所以把对应的传感器插到主机上，然后直接使用这些积木。

## 提示

- 带时长的马达积木会等满整个时长，即使没接马达，所以一串这样的积木能保持可预测的节奏。
- 马达功率会保持。设置一次功率，然后用带时长的积木做动作；时间到它们会停住马达。
- 旋转位置在 360 处回绕，所以长时间转动不会给出累计计数。
- 距离和亮度读数是 0–100，不是厘米或勒克斯。在真实的桌子或房间上校准阈值。
- 用完从状态按钮断开主机；否则它会一直与这个编辑器标签页保持配对。

## 安全使用

这个扩展向已配对的主机发送马达和传感器命令。它不读取文件或屏幕，命令只留在主机和浏览器之间。扩展库把硬件扩展标记为需要网络连接；Scratch Link 本身必须先安装。测试新脚本时让轮子离开桌面。

## 另请参阅

- [LEGO BOOST](/extensions/boost)
- [LEGO Education WeDo 2.0](/extensions/wedo2)
- [扩展概览](/extensions/overview)
