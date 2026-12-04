---
title: 发起拉取请求
sidebar_position: 8
---

# 发起拉取请求

一切就绪，接下来把工作变成对 [Bilup/extensions](https://github.com/Bilup/extensions) 的拉取请求。这是常规路径：检查自动运行，审核公开进行。

## 提交并推送

先确认你改了哪些东西。拉取请求里应该只有你的扩展、它的图片、注册那一行、翻译条目，以及你写了的话还有帮助页，别的不该有。

```bash
git status
git add extensions/your-name/timekit.js
git add images/your-name/timekit.svg
git add extensions/extensions.json
git add translations/extension-metadata.json
git add translations/extension-runtime.json
git commit -m "Add Time Kit extension"
git push -u origin add-timekit
```

如果你克隆的是自己的 fork，`origin` 就是这个 fork，直接推送即可；GitHub 会打印一个创建拉取请求的链接。如果你克隆的是没有写权限的主仓库，就推送到自己的 fork，再从那里发起请求。

最后一次提交之后，再跑一遍 `npm run validate` 和 `npm run lint`。这比等自动检查告诉你同样的事情要省事。

## 写描述

能回答下面这些问题的描述，审核会快很多：

- 这个扩展做什么，一两句话，以及它加了哪些积木。
- 它为什么应该进扩展库：它做了什么现有扩展做不到的事。
- 你怎么测试的，包括上一页清单里的那些情况。

## 检查

仓库会在拉取请求上运行同样的校验、Lint 和格式检查。某一项失败时，点开那个失败项就能看到文件和信息；内容和本地命令输出一样。修好后推到同一个分支，检查会重新运行。

检查通过并且有一位审核者批准后，拉取请求就会被合并。[REVIEW_PROCESS.md](https://github.com/Bilup/extensions/blob/main/REVIEW_PROCESS.md) 列出了审核者要确认的内容：扩展遵循规范、积木设计良好、每个都被测试过，以及代码是除你之外的人也能维护的。审核者是志愿者，所以安静一周之后礼貌地问一句没有问题。

## 合并之后

- 扩展会在 `https://extensions.bilup.org/your-name/timekit.js` 提供，项目可以从这个地址加载它。因为地址受信任，它以非沙箱方式运行。
- 它会出现在扩展库网站和编辑器的扩展库里，使用文件头里的名称和描述，以及元数据文件里的中文。
- 路径、扩展 ID、积木 opcode 和参数名从此成为别人项目的一部分。重命名其中任何一个都会破坏这些项目；[保持兼容性](/building-extensions/compatibility)说明了以后安全修改扩展的方式。
- 扩展会被无限期维护，你在的时候由你维护，之后由接手的人维护。一个坏掉的发布就会破坏真实的项目，这也是审核会问可维护性的原因。

## 如果被拒绝

扩展库是经过筛选的，[提交扩展](/extensions/push-rules)列出了会被拒绝的几类：重复已有功能的扩展、非常小众的工具、主要目的是变现的扩展，以及玩笑。

被拒绝并不代表你的代码有问题。小众扩展对你自己仍然有用：从自己的服务器加载它，或者用[打包器](/packager/overview)一起打包。

## 其他途径

拉取请求是推荐途径，但不是唯一途径。你可以在 [www.bilup.org](https://www.bilup.org/) 链接的 QQ 群里提问并 @ 维护者，或者发邮件到 support@bilup.org。这两种方式更慢，也没有自动检查，所以只在 git 确实不方便时使用。
