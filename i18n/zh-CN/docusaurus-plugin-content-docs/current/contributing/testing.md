---
title: 测试
sidebar_position: 4
---

# 测试

Bilup 保留了 Scratch 的测试配置：scratch-gui 用 Jest，scratch-vm 用 tap。本页列出真实存在的脚本以及它们运行什么。

## scratch-gui

所有命令都在 `scratch-gui` 中运行。脚本定义在 `package.json`：

| 脚本 | 运行的命令 | 覆盖范围 |
| --- | --- | --- |
| `test` | `test:lint`, `test:unit`, `build`, `test:integration` | 完整链条，包含一次生产构建 |
| `test:lint` | `eslint . --ext .js,.jsx` | 仅代码检查 |
| `test:unit` | `jest test/unit/addons` | 仅插件单元测试 |
| `test:collab` | `jest --config jest.collab.config.js` | 协作引擎 |
| `test:smoke` | `jest --runInBand test/smoke` | 浏览器冒烟测试 |
| `test:integration` | `jest --maxWorkers=4 test/integration` | Selenium 集成测试 |

`pnpm test` 很重：它检查代码、运行插件套件、构建编辑器，然后启动浏览器。开发期间请改运行范围更窄的脚本。

### 单元测试

`test/unit/` 的内容远超插件套件：其中有 `components`、`containers`、`reducers`、`themes`、`git`、`lib`、`rotur` 和 `collaboration` 的目录。这些组里只有两组有脚本：`test:unit` 运行 `test/unit/addons`，`test:collab` 用自己的配置运行 `test/unit/collaboration`。

要运行其他任何文件或目录，直接调用 Jest：

```bash
npx jest test/unit/reducers
npx jest test/unit/themes
npx jest test/unit/addons/<file>.test.js
```

`test:collab` 使用 `jest.collab.config.js`，它跳过 enzyme/jsdom 的设置，并把 CSS 导入映射到一个 stub。这就是它能在没有 DOM 的情况下运行纯逻辑协作测试的原因。

### 集成测试

集成测试用 Selenium 和 chromedriver 驱动一次真实构建。它们需要先完成构建：

```bash
pnpm run build
pnpm run test:integration
```

`chromedriver` 固定在 `devDependencies` 中（117.0.3）。如果它与你安装的 Chrome 不匹配，请安装匹配的版本。要观察浏览器，设置 `USE_HEADLESS=no`：

```bash
USE_HEADLESS=no npx jest --runInBand test/integration/blocks.test.js
```

只运行一个文件时 `--runInBand` 很有用，因为套件会启动真实的浏览器会话。

## scratch-vm

VM 使用 tap 和 npm：

```bash
npm run test             # lint + tap
npm run tap              # unit and integration tests
npm run tap:unit
npm run tap:integration
npx tap test/unit/<file>.js
```

`npm run coverage` 会在 `test/unit` 和 `test/integration` 上写出 lcov 报告。`package.json` 中的 tap 配置把超时设为 300 秒，并设置适中的覆盖率阈值。

积木和编译器都在 VM 里，所以当你改动运行时行为时，要运行的就是这个套件。新增或修改积木时，在 `test/` 下新增或更新一个夹具，让行为被固定下来。

## 改动后该运行什么

| 改动 | 运行 |
| --- | --- |
| 某个 React 组件或容器 | `npx jest test/unit/components` 或对应的路径 |
| 某个 reducer、selector 或 action creator | `npx jest test/unit/reducers` |
| 主题引擎 | `npx jest test/unit/themes` |
| 实时协作 | `pnpm run test:collab` |
| 某个插件 | `pnpm run test:unit` |
| 积木、编译器或运行时选项 | `cd scratch-vm && npm run tap:unit` |
| 任何需要在浏览器中加载项目的改动 | `pnpm run build`，然后 `pnpm run test:integration` |
| 文档 | 在 `docs` 中运行 `npm run build` |

至少要让代码检查通过，并且编辑器能构建成功，再打开拉取请求。

## 另请参阅

- [构建与运行](/contributing/building-running)
- [贡献指南](/contributing/guidelines)
- [部署](/contributing/deploying)
