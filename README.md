# CSS i18n

> [!IMPORTANT]
> **Archived — Merged into Valaxy Core**
>
> Single-page CSS i18n has been built into Valaxy core and evolved with dynamic locale CSS generation (`/@valaxyjs/css-i18n.css`), Markdown container integration, TOC/outline filtering, and the `features.cssI18n` toggle. This repository is archived as the original 2022 prototype and reference.
>
> **已归档 — 现已合并内置到 Valaxy 核心**
>
> 单页 CSS 国际化能力已内聚到 Valaxy 核心并持续演进（按站点配置动态生成样式、Markdown 容器、TOC 过滤与 `features.cssI18n` 配置开关）。本仓库作为 2022 年的原始原型归档保留。
>
> - Documentation (EN): https://valaxy.site/guide/i18n#css-i18n-config
> - 文档（中文）: https://valaxy.site/zh/guide/i18n#css-i18n-config
> - Core implementation: https://github.com/YunYouJun/valaxy/blob/main/packages/valaxy/node/virtual/css-i18n.ts

Preview: [i18n in One Page by `css-i18n`](https://valaxy.site/guide/i18n)

[![css-i18n | NPM](https://img.shields.io/npm/v/css-i18n)](https://www.npmjs.com/package/css-i18n)

CSS I18n Plugin for Markdown-It.

- [markdown-it](https://github.com/markdown-it/markdown-it)
- [markdown-it-container](https://github.com/markdown-it/markdown-it-container)

## Usage

### Install

```bash
npm i markdown-it-container css-i18n
# pnpm add markdown-it-container css-i18n
```

### Use as markdown-it plugin

```ts
import { cssI18nContainer } from 'css-i18n'

import MarkdownIt from 'markdown-it'

const md = new MarkdownIt()
md.use(cssI18nContainer, {
  languages: ['zh-CN', 'en']
})
```

### CSS

```ts
// in client
import 'css-i18n/dist/index.css'

// source scss
// import 'css-i18n/src/index.scss'
```
