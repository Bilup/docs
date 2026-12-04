---
title: 贡献指南
sidebar_position: 5
---

# 贡献

本页覆盖把改动放进 Bilup 的实际流程：代码在哪里、你工作时各包如何链接、样式规则，以及如何打开拉取请求。如果你还没搭好本地构建，请先读[构建与运行](/contributing/building-running)。

## 代码在哪里

Bilup 分布在 [GitHub 上的 Bilup 组织](https://github.com/Bilup) 下的几个仓库里。你最可能接触的是：

- [scratch-gui](https://github.com/Bilup/scratch-gui) 是编辑器和社区站点。大部分 UI 工作在这里进行。
- [scratch-vm](https://github.com/Bilup/scratch-vm) 运行项目并持有积木定义和编译器。它播放声音所用的音频引擎来自其依赖中的 `scratch-audio` 包，而不是一个自己独立检出的仓库。
- [scratch-blocks](https://github.com/Bilup/scratch-blocks)、[scratch-render](https://github.com/Bilup/scratch-render) 和 [scratch-paint](https://github.com/Bilup/scratch-paint) 是其他引擎包。

每个包做什么见[项目结构](/contributing/project-structure)。

Bilup 是 TurboWarp 的分叉，而 TurboWarp 是 [Scratch](https://scratch.mit.edu/) 的分叉。因为这个谱系，你读到的很多代码（以及你做的很多修复）并不专属于 Bilup。上游也有同样的 bug，通常最好也在上游报告或修复。

## pnpm 链接工作流

开发期间引擎包不从 npm 拉取。它们从你本地的同级检出符号链接过来，所以 scratch-vm 中的改动会被 scratch-gui 构建直接采用，无需重新发布任何东西。只有这些包位于同一个父目录下作为同级目录时这才能工作。

在 `scratch-gui` 中：

```bash
pnpm install
pnpm run link   # runs: npm link scratch-vm scratch-blocks scratch-render scratch-paint
```

`link` 会用包名调用 `npm link`，所以它要求同级检出的名字正好是这些。如果后续安装重置了链接，再运行一次 `pnpm run link`。`pnpm run reinstall` 会清空 `node_modules` 和 lockfile，重新安装并重新链接，一步完成。

一个值得记住的后果：由于链接基于相对路径，你的目录布局是构建的一部分。请保持这些检出按同级目录命名和放置。

## 样式规则

有些规则由 linter 强制执行，有些是必须手动遵守的项目约定。

提交前运行 linter：

```bash
pnpm run lint   # eslint check
```

scratch-vm 和 scratch-gui 都用 `npm run lint` 做同样的检查；scratch-vm 还有 `npm run fix-js`，它运行 `eslint-auto-fix`，自动修复能修的部分。

有两条约定 linter 抓不到，但它们是所有仓库都硬性执行的规则：

- **不写代码注释。** 不要给代码加解释性注释。唯一允许的注释是 lint 需要的标记，例如 `eslint-disable` 行。这条适用于每个 Bilup 仓库。
- **不用长破折号。** 任何地方都不要用长破折号：代码里、界面文案里、正文里都不要用。用逗号、括号，或用「到」表示范围。

几条容易踩到的包特定规则：

- scratch-gui 的 CSS 只用 postcss-simple-vars 处理。没有 `lighten()` 或 `darken()`；请改用 `color-mix()`。
- css-loader 在 scratch-gui 中会哈希类名并转成驼峰形式。裸的 `:global {}` 块会静默丢掉其中的规则；要导入真正的全局 CSS，请改用 `import '!!style-loader!css-loader!./x.css'`。
- 社区站点的 CSS 自定义属性使用 `--mw-*` 前缀。编辑器在 `documentElement` 上设置 `--text` 这类不带前缀的属性名，所以社区侧使用无前缀名称会冲突。见[主题](/internals/theming)。
- scratch-blocks `core/` 下的改动需要用 Closure 重新编译，任何新符号都必须在 `goog.global` 块中导出，否则 Closure 会把它剥掉。见[构建与运行](/contributing/building-running)。

## 测试你的改动

打开拉取请求前，运行相关的测试套件。scratch-gui 和 scratch-vm 有各自的套件和命令，见[测试](/contributing/testing)。至少要让代码检查通过，并且应用能构建成功。

## 打开拉取请求

1. fork 你要改的仓库，如果你有权限也可以推送一个分支。不要直接向默认分支提交。
2. 在名称能说明用途的主题分支上做改动。
3. 运行 `pnpm run lint`（以及测试），确认构建成功。
4. 向对应的 Bilup 仓库打开拉取请求。说明改动做了什么、为什么。如果它修复 bug，说明如何复现。
5. 如果你的改动跨多个包（例如 GUI 依赖的 VM 改动），请在描述中注明，让审查者能检出匹配的分支。

## 许可

Bilup 继承 TurboWarp 和 Scratch 的许可。许可是按仓库区分的：`scratch-gui` 是 GPL-3.0，`scratch-vm` 是 MPL-2.0，原始的 Scratch BSD 许可在需要的地方保留。贡献即表示你同意你的改动以相同条款发布。捆绑的插件来自 [Scratch Addons](https://scratchaddons.com/) 项目；见[插件系统](/internals/addons-system)。

## 另请参阅

- [构建与运行](/contributing/building-running)
- [项目结构](/contributing/project-structure)
- [测试](/contributing/testing)
- [部署](/contributing/deploying)
- [内部概览](/internals/overview)
