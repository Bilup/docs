---
title: 搭建开发服务器
sidebar_position: 2
---

# 搭建开发服务器

直接在你要提交的那个仓库里开发，这样路径、文件头和检查从一开始就是真实的。

## 获取仓库

你需要 Node.js 20 或更新版本，以及 git。然后：

```bash
git clone https://github.com/Bilup/extensions.git
cd extensions
npm install
```

`npm install` 会下载开发服务器和用于自动补全的类型定义。如果你没有主仓库的推送权限，先在 GitHub 上 fork 一份，再克隆自己的 fork；其余步骤完全一样。

## 启动服务器

```bash
npm start
```

终端会打印 `Development server is ready on http://localhost:8000/`。开发期间让它一直开着。它会监听 `extensions/`、`images/`、`translations/` 等内容文件夹，文件改动时自动重新构建，并发送禁用缓存的响应头，所以普通刷新就足以看到改动。

## 创建扩展文件

扩展放在 `extensions/` 里。把新作品放进你自己的文件夹，通常用 GitHub 或 Scratch 用户名：

```
extensions/
  your-name/
    timekit.js
```

这个文件夹只用于组织；别人仍然可以编辑这个文件，而且名字以后很难改，所以一开始就挑一个你能接受的名字。

这时文件可以是空的。开发服务器会把 `extensions/` 下每个 `.js` 文件按对应路径发布出去，不管它有没有被注册，所以在浏览器里打开 [http://localhost:8000/your-name/timekit.js](http://localhost:8000/your-name/timekit.js)。你应该能取到这个文件；空文件会显示一个空白页。返回 404 说明文件夹或文件名和 URL 对不上。

## 为什么端口 8000 很重要

只有来自一小组受信任地址的扩展，Bilup 才会不经询问直接以非沙箱方式运行。其中两个是：

- `https://extensions.bilup.org/`
- `http://localhost:8000/`

端口必须正好是 `localhost:8000`。`127.0.0.1` 和其他端口都不受信任，从那里加载的扩展会以[沙箱](/building-extensions/sandbox)方式运行，行为和正式发布后不一样。在 8000 端口测试，你测的就是扩展库实际会运行的版本。

## 在编辑器里加载它

在[编辑器](https://com.bilup.org/editor)里打开**添加扩展**，滚到底部选择**自定义扩展**，然后粘贴 URL：

```
http://localhost:8000/your-name/timekit.js
```

更快的循环是 `?extension` URL 参数，编辑器一打开就会加载扩展：

```
https://com.bilup.org/editor?extension=http://localhost:8000/your-name/timekit.js
```

因为这个地址受信任，不会弹出安全提示，也没有需要勾选的复选框，扩展直接获得完整权限。这很方便，而且和发布之后拿到的权限完全一样。

如果分类没有出现在积木区底部，说明扩展加载失败。打开开发者控制台：语法错误、加载时抛出的异常、空地址或打不开的地址，以及广告拦截插件挡住 `localhost`，都会显示在那里。

## 在分支上工作

让 `main` 保持干净，把工作做在分支上，这样拉取请求里就是一组整齐的改动：

```bash
git checkout -b add-timekit
```

## 下一步

现在[编写扩展文件](/extensions/writing-extensions/first-blocks)。
