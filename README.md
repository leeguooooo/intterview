# Frontend interview notes · 前端面试笔记

A Chinese-language collection of frontend interview notes built with VuePress. Browse the [source notes](docs/) directly or run the site locally.

## 按主题阅读

| 主题 | 笔记 |
| --- | --- |
| 页面结构和样式 | [HTML](docs/HTML.md) · [CSS](docs/CSS/) |
| 语言基础 | [JavaScript](docs/JavaScript/) · [ES6](docs/ES6.md) |
| 网络和服务端 | [HTTP](docs/HTTP.md) · [Node.js](docs/Node.md) |

## 本地预览

在仓库根目录使用 Node.js 24.x 和 pnpm。启动后打开终端显示的本地地址。

```sh
pnpm install
pnpm dev
```

修改笔记后，可以运行 `pnpm docs:build` 检查站点能否生成。命令和版本要求见 [package.json](package.json)。
