---
title: 更好的开发服务器
sidebar_position: 11
---

# 更好的开发服务器

[简介](/building-extensions/introduction)里那个 Python HTTP 服务器能干活，但有两个别扭的地方。本页是可选的，但把这两点磨平能省掉扩展开发中的大部分摩擦。

## 两个问题

1. **缓存。** `python3 -m http.server` 设置的缓存头会让浏览器一直攥着你的旧文件。改完扩展之后，你往往得强制刷新（忽略缓存重新加载）才能看到变化。
2. **沙箱。** 任何不是从受信任源提供的文件都会以[沙箱](/building-extensions/sandbox)方式加载，这给每个积木强加了一帧的延迟。学习阶段这没什么，但它掩盖了积木发布后真正的表现。

## 在端口 8000 上提供服务，以非沙箱方式开发

`http://localhost:8000/` 是 Bilup 信任的源之一，所以从那里提供的扩展会自动以[非沙箱](/building-extensions/unsandboxed)方式加载，不会每次加载都弹提示。把你的静态服务器指向端口 8000，然后直接加载文件：

```bash
cd path/to/your/extensions
python3 -m http.server 8000
```

然后加载 `http://localhost:8000/your-extension.js`（或者用 `?extension=http://localhost:8000/your-extension.js` 自动加载）。必须是端口 `8000` 上的 `localhost`，一字不差；`127.0.0.1` 和 `0.0.0.0` 不受信任。

给扩展起一个包含你名字的 ID，比如 `yournamefetch`，这样它不会和别人的扩展 ID 撞车。

## 摆脱强制刷新

换一个会发送 no-cache 头的静态服务器，代替那个光溜溜的 Python 服务器。比如装了 Node.js 的话：

```bash
npx http-server -p 8000 -c-1
```

`-c-1` 关掉缓存，所以普通刷新总会取到最新文件。任何等价的静态服务器都行；唯一要紧的是它跑在端口 8000 上，并且不缓存。

## 下一步

有了更快的迭代循环，我们来聊聊[扩展能用的更多 API 和选项](/building-extensions/assorted-apis)。
