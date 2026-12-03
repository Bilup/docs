---
title: 云变量
sidebar_position: 1
---

# 云变量

云变量是值由服务器保存、并与运行同一项目的所有人共享的变量。项目用它做排行榜、计数器和简单的多人玩法。

Scratch 把云变量放在自己的服务器上，而且只对 scratch.mit.edu 上的项目开放。Bilup 使用另一台服务器，所以即使是同一个项目，Bilup 的云变量与 Scratch 的也不是同一个变量。任何使用云变量的项目下方都会出现 Bilup 的提示：*"Bilup 的云变量没有连接到 Scratch 的云变量。任何人都能把用户名改成任何内容，所以要当心冒充。"*

## 创建云变量

1. 打开**变量（Variables）**，选择**建立一个变量（Make a Variable）**。
2. 输入名称，勾选**云变量（存储在服务器上）（Cloud variable (stored on server)）**。这会强制变量变为全局变量，因为只有舞台拥有云端数据。
3. 确认。名称会带上云前缀（`☁`）。

云变量是数字。Bilup 发送时不做转换，而 `change variable by` 会在发送前转换两端。请把文本编码成数字，在接收端再解码。

## 连接在什么时候建立

编辑器不会仅因为存在一个变量就连接。以下条件必须全部成立：

- 项目有 ID。本地的 `.sb3` 或新建但尚未保存的项目没有 ID，无法连接；变量在本地仍然可用。
- 设置了用户名。可在**编辑 → 修改用户名（Edit → Change Username）**中修改，或在 URL 中传入 [`username`](/advanced/url-parameters#accounts-and-cloud)。在嵌入中，除非你自行设置，否则会生成一个随机名称。
- **禁用云变量（Disable Cloud Variables）**处于关闭状态。这个开关在设置的**通用 → 移除限制（General → Remove Limits）**下，也在**编辑（Edit）**菜单中。
- 项目确实包含云端数据，而且你不是在编辑别人的项目却没有保存权限。

如果云变量不可用，**建立一个变量**对话框会提示：*"虽然你可以创建云变量，但除非把此项目上传到 Scratch 或用类似 Packager 的工具转换，否则它们不会工作。"* 把项目保存到 Bilup 会给它一个 ID，问题随之消失。

Bilup 不施加 Scratch 那 10 个云变量的限制。运行时上限被设为 `Infinity`，不过当新变量会让项目超过 10 个时，对话框仍会警告，因为上传到 Scratch 的项目会丢掉多出来的变量。

## 选择服务器

默认服务器是 `wss://clouddata.turbowarp.org`。可在设置的**通用 → 云服务 → 云变量服务器（General → Cloud Service → Cloud Variable Server）**中修改。值必须以 `ws://` 或 `wss://` 开头；其他内容都会被拒绝，字段保留原来的值。同一个设置也可以通过 [`cloud_host`](/advanced/url-parameters#accounts-and-cloud) URL 参数传入，当你修改该设置时，Bilup 会把该参数写入地址栏。

在使用云变量的项目下方，Bilup 会显示一个小小的云标记，可从两个主机中选择：

| 标签 | 主机 |
| --- | --- |
| US East (TurboWarp) | `wss://clouddata.turbowarp.org` |
| EU (9gr) | `wss://clouddata-eu.turbowarp.org` |

自定义主机会显示为"正在使用自定义云变量服务器"。只有项目具有 ID 时，该标记才会出现。

## 协议

Bilup 通过 WebSocket 与服务器通信。每条消息是一个 JSON 对象后跟一个换行符，最多每 50 毫秒发送一次。方法如下：

| 方法 | 字段 | 含义 |
| --- | --- | --- |
| `handshake` | `user`、`project_id` | 套接字一打开就发送。 |
| `create` | `name`、`value` | 向服务器注册一个云变量。 |
| `set` | `name`、`value` | 更新一个值。 |
| `rename` | `name`、`new_name` | 重命名一个变量。 |
| `delete` | `name` | 删除一个变量。 |

客户端发出的 `set` 看起来像这样：

```json
{"method":"set","user":"alice","project_id":"123456789","name":"☁ score","value":42}
```

服务器以相同的结构广播变更，Bilup 会把收到的 `set` 应用到匹配的变量上。匹配按名称进行，所以重命名是服务器操作，而不是本地编辑。

服务器可以用一个代码关闭套接字，这个代码会改变 Bilup 接下来的行为：

| 代码 | 含义 | 是否重连？ |
| --- | --- | --- |
| `4002` | 用户名错误 | 否。Bilup 会打开用户面对话框。 |
| `4003` | 服务器已满 | 否。 |
| `4004` | 项目不可用 | 否。 |
| 其他任何值 | 临时故障 | 是，采用指数退避加抖动。 |

## 注意事项

- **身份只是一个名称，不是账号。** 协议没有密码或令牌，任何人都可以占用任何用户名并写入同一批变量。永远不要存放隐私内容。
- **云端数据按项目 ID 共享。** 两个 ID 相同的项目会写入同一批变量名。
- **不要把它当作存储。** 值保存在服务器上；Bilup 只保留它正在显示的本地副本。
- **本地文件不会同步。** 如果云变量"不起作用"，先检查项目是否有 ID。

## 验证是否有效

在两个标签页中打开同一个项目，设置不同的用户名，然后在其中一个里修改变量。另一个应在不到一秒内更新。如果没有，依次检查云标记、用户名和**云变量服务器**字段。

## 另请参阅

- [URL 参数](/advanced/url-parameters#accounts-and-cloud)中的 `cloud_host` 和 `username`
- [编辑器设置](/editor/settings)
- [Packager：特殊的云行为](/packager/special-cloud-behaviors)
