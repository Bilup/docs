---
title: CORS
sidebar_position: 6
---

# CORS：为什么你的 fetch 积木不起作用

来自项目或扩展的请求失败了，控制台说了一些关于 CORS 的话，而你在 Bilup 里怎么改都没用。这是预期行为。CORS 由浏览器强制执行，Bilup 在网页版无法把它关掉。

## CORS 是什么

CORS（Cross-Origin Resource Sharing，跨源资源共享）决定一个来源的页面能否读取另一个来源的响应。来源是协议、主机和端口：`https://com.bilup.org` 和 `https://example.com` 即使都是 HTTPS，也是不同的来源。

默认情况下，浏览器允许页面*发送*跨源请求，但不允许它*读取*响应。服务器必须主动同意，返回一个指定调用方或为 `*` 的 `Access-Control-Allow-Origin` 响应头。当响应头缺失或不匹配时，浏览器会隐藏响应并报告 CORS 错误。请求可能仍然到达了服务器；被拦住的只是读取。

这保护了已登录的用户。没有它，你访问过的任何页面都能读取你的银行、你的邮件，或任何信任你 Cookie 的站点。

## 失败长什么样

控制台里会出现类似这样的消息：

```
Access to fetch at 'https://example.com/data.json' from origin
'https://com.bilup.org' has been blocked by CORS policy:
No 'Access-Control-Allow-Origin' header is present on the requested resource.
```

项目看到的是一个被拒绝的 Promise 或一个网络错误。包在 try/catch 里的 `fetch` 能拿到错误；不处理错误的积木可能直接停下。

带自定义请求头、使用 `GET`/`POST`/`HEAD` 以外的方法，或使用非简单内容类型的请求会触发**预检**：浏览器先发送 `OPTIONS`，等服务器允许该方法和请求头。服务器可能允许简单的 `GET`，却在真实请求的预检上失败。

## 什么不管用

- **修改 Bilup 设置。** 网页编辑器里没有 CORS 设置，也没有能关掉它的插件。
- **禁用编译器或使用 Patching。** 请求是页面发出的，所以同样的规则照样适用。
- **向用户请求权限。** Bilup 的安全管理器可以询问项目能否访问某个主机，但浏览器的 CORS 检查是另一回事，仍然生效。
- **使用 `no-cors` 模式。** 它返回一个你读不到的不透明响应，这很少是项目想要的。

## 有效的修复办法

**使用会发送该响应头的主机。** 如果你只是要提供一个文件，把它放在允许跨源读取的静态主机上。

Bilup 对项目文件有一个内置例外：当直接通过 `project_url` 抓取失败时，它会改走 `/api/proxy?url=`，这是一个同源端点，在服务端抓取文件。这就是为什么一些不支持 CORS 的主机仍能加载。该端点是为项目数据准备的，不是给积木用的通用代理，而且可能不可用或受限流。

**自己跑一个代理。** 一台小服务器抓取目标 URL，然后带上 `Access-Control-Allow-Origin: *` 重新发送响应。这行得通，因为浏览器与你的服务器通信，你的服务器再与目标通信。公共代理确实存在，但不可靠，而且能看到你的全部流量；不要通过它们发送凭据。

**使用解除了限制的桌面版。** 桌面版有一个叫**允许扩展访问任何网站（Allow extensions to access any website）**的设置。开启后，应用会重写 HTTP(S) 响应上的 CORS 和 CSP 响应头，让项目和扩展能读取原本会阻止它们的站点。它自己的警告说得很明确：

> 这会禁用若干为保护你而设计的网页安全功能。恶意的项目或扩展将能够访问你网络上的任何网站或设备。

请把这当作真实的取舍。只在你信任的项目上临时开启，不要长期开着。桌面版的安装见[安装](/getting-started/installation)。

**运行打包后的项目？** 打包出的 HTML 文件仍然是网页，仍然受浏览器的 CORS 规则约束。Packager 不会移除它们，所以一样需要服务端响应头或代理。

## 如果你控制服务器

在你希望公开的响应上返回该响应头：

```
Access-Control-Allow-Origin: *
```

对于需要凭据的请求，不允许使用 `*`；请返回确切的来源，并加上 `Access-Control-Allow-Credentials: true`。对于需要预检的请求，用包含页面所发内容的 `Access-Control-Allow-Methods` 和 `Access-Control-Allow-Headers` 来回应 `OPTIONS`。

把许可范围保持得窄一些。私有 API 上的通配符会让任何网站都能借访问者的网络位置读取它。

## 验证原因

打开浏览器的开发者工具，进入 **Network**，重放该请求。CORS 失败会把请求显示为被阻止或失败，**Console** 里会给出原因。如果请求根本不存在，说明项目从未发出它；如果请求存在且返回 200，控制台却仍在报错，说明响应缺少该响应头。

在桌面版中，同样的检查可以用 **View → Toggle Developer Tools** 完成。

## 另请参阅

- [嵌入](/advanced/embedding)
- [未共享项目](/advanced/unshared-projects)
- [JavaScript 与编译器](/advanced/javascript)
- [安装](/getting-started/installation)
