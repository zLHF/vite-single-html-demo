---
name: vite-single-html-demo
description: Use when needing to convert a single-entry Vite frontend project into one self-contained HTML file for offline demo or file:// distribution. Triggers include "打包成单个HTML", "单文件演示", "offline demo", "single HTML file", "no server needed".
---

# Vite Single HTML Demo

## Overview

将单入口 Vite SPA 打包为一个自包含 HTML 文件，双击即可在浏览器中运行。核心方法：**Vite 生产构建 + vite-plugin-singlefile 插件**，JS/CSS 内联到 HTML。

**前提条件：** 项目必须是单 HTML 入口 SPA。多入口、SSR 框架（Nuxt/SvelteKit/Astro）不适用。

## When to Use

**适用：**
- 纯前端 SPA + mock 数据的离线演示
- 投资人/客户/同事的零环境演示
- 产品 Demo 录屏的本地运行

**不适用：**
- 多入口/多 HTML 页面项目
- SSR/SSG 框架（Nuxt、SvelteKit、Astro）
- 依赖远程 API 且无法 mock 的项目
- 需要 Service Worker / PWA 的项目
- 使用 Web Worker / WASM 的项目（可能产出独立文件，插件不保证内联）

## Core Steps

### Step 1: Install

检测项目使用的包管理器，用对应的命令安装：

```bash
# 检测：看项目根目录的 lockfile
# pnpm-lock.yaml → pnpm add -D vite-plugin-singlefile
# yarn.lock       → yarn add -D vite-plugin-singlefile
# bun.lockb       → bun add -d vite-plugin-singlefile
# package-lock.json → npm install --save-dev vite-plugin-singlefile
```

### Step 2: Create a dedicated build config

**不要直接修改主配置文件**，这会污染正常生产构建。在项目根目录创建独立配置：

```bash
# 复制现有配置（适配实际文件名：.ts / .js / .mts / .mjs）
cp vite.config.ts vite.config.singlefile.ts
```

修改 `vite.config.singlefile.ts`。**在复制后的原配置上最小增量修改**，保留所有原有字段（`resolve.alias`、`define`、`css.postcss`、`esbuild` 等），只做以下三处改动：

```typescript
// 在复制后的原配置上最小增量修改：
// 1. 保留所有原有配置不变（resolve.alias, define, css, esbuild 等）
// 2. plugins 末尾追加 viteSingleFile()
// 3. 只覆盖 base 和 build 中与单文件输出相关的字段

import { viteSingleFile } from 'vite-plugin-singlefile';

export default defineConfig({
  // ...保留原配置所有顶层字段（resolve, define, css, esbuild, optimizeDeps 等）...

  plugins: [
    // ...保留原项目所有插件不动（react/vue/svelte/tsconfigPaths/SVGR/UnoCSS 等）...
    viteSingleFile(), // 只在末尾追加这一个
  ],

  base: './',
  build: {
    target: 'es2020',             // 兼顾兼容性，不用 esnext
    assetsInlineLimit: 100000000, // 强制内联 Vite 模块图中的资源
    copyPublicDir: false,         // 不复制 public/，避免多文件产物
    outDir: 'dist-singlefile',   // 独立输出目录，不污染原 dist
    sourcemap: false,             // 内联后 sourcemap 无用且膨胀
    rollupOptions: {
      output: {
        manualChunks: undefined,     // 禁用显式代码分割
        inlineDynamicImports: true,  // 强制内联动态 import()，要求单入口
      },
    },
  },
});
```

**关键配置说明：**
| 配置 | 作用 |
|------|------|
| `base: './'` | 相对路径，file:// 协议兼容 |
| `viteSingleFile()` 在最后 | 内联 JS/CSS 到 HTML，放最后确保处理其他插件产物 |
| `copyPublicDir: false` | 避免将 public/ 复制到 dist |
| `outDir: 'dist-singlefile'` | 独立输出，不与原 dist 冲突 |
| `sourcemap: false` | 避免额外 .map 文件和体积膨胀 |
| `target: 'es2020'` | 兼容主流浏览器 |
| `inlineDynamicImports: true` | 强制内联动态 import() 产出的 chunk |

### Step 3: Build

```bash
npx vite build --config vite.config.singlefile.ts
```

产物在 `dist-singlefile/index.html`（配置中显式指定了独立 outDir）。

### Step 4: Verify & Deliver

**验证分两步：文件检查 + 浏览器实跑。**

```bash
# 1. 确认 dist-singlefile/ 只有单文件（含子目录和隐藏文件）
find dist-singlefile -type f
# 期望：只列出一个 index.html

# 2. 粗筛外部资源引用（仅作辅助，不能替代浏览器验证）
grep -oE '(src="[^"#]*"|href="[^"#]*")' dist-singlefile/index.html | grep -v 'data:' | grep -v 'javascript:'
```

**浏览器验证（关键，不可跳过）：**
- 用浏览器直接打开 HTML 文件（拖入浏览器窗口，或 macOS `open`、Linux `xdg-open`）
- 打开 DevTools Console + Network tab
- 确认：无 404 错误、无外部网络请求、关键交互路径可点击

**复制交付：**
```bash
cp dist-singlefile/index.html ./demo-交付名称.html
```

## Must-Check Before Building

打包前逐项确认：

- [ ] **路由：** 使用 Hash 路由（`createHashRouter` / `HashHistory`）。file:// 下 History API 的刷新、深链接、路径解析不可靠
- [ ] **public/ 资源：** favicon、manifest.json、og-image 不会进 HTML。引用的 public 资源需迁移到 `src/assets` 通过 import 引入，或转为 data URI
- [ ] **字体：** CSS 中的远程字体 URL（Google Fonts 等）离线会 404。改用本地文件 import 或系统字体
- [ ] **动态资源路径：** 运行时拼接的路径（如 `` `/img/${name}.png` ``）Vite 无法静态分析，产物中会断裂。`new URL('./asset.png', import.meta.url)` 是 Vite 支持的静态写法，可以用
- [ ] **环境变量：** `VITE_` 前缀变量会写死进 HTML。**不要放密钥/令牌**
- [ ] **已有 Service Worker 注册代码：** 运行时会报错，需移除
- [ ] **许可证：** 依赖代码全部内联进 HTML，分发时有开源许可证合规义务。检查是否有 GPL 等强 copyleft 依赖

## Quick Reference

| 场景 | 处理方式 |
|------|---------|
| Tailwind CSS v4 | `@tailwindcss/vite` 插件自动处理 |
| Tailwind CSS v3 | 用 PostCSS 插件（不是 Vite 插件），配置方式不同 |
| CSS Modules | 自动内联 |
| 图标库（lucide-react 等） | 具名导入 tree-shaking 有效，动态导入可能全量打包 |
| 本地字体文件（import 引入） | 内联为 base64，注意体积膨胀约 33% |
| 远程字体（Google Fonts） | 不会内联，离线不可用，需替换或移除 |
| React 项目 | 用 `@vitejs/plugin-react` |
| Vue 项目 | 用 `@vitejs/plugin-vue` 替换 react 插件 |
| Svelte 纯 SPA | 用 `@sveltejs/vite-plugin-svelte`，可用 |
| Nuxt / SvelteKit | **不适用**，有独立构建管线 |
| `<img src="/assets/...">` | 硬编码路径不会被内联，改用 import 或 data URI |
| `import.meta.env` | 构建时替换为字面量，检查无敏感信息 |

## Common Issues

### 白屏（file:// 协议下不工作）
**排查 DevTools Console 错误：**
- `base` 为 `/` → 改为 `'./'`
- History API 路由 → 改用 Hash 路由
- 外部资源引用 → 改为内联

### 构建产物仍为多文件
**`find dist-singlefile -type f` 查看实际产物：**
- public/ 资源被复制 → 设 `copyPublicDir: false`
- sourcemap 文件 → 设 `sourcemap: false`
- favicon/manifest → 移除 HTML 中的引用
- 动态 import() chunk → 确认 `inlineDynamicImports: true` 已设置；如 Rollup 报多入口错误，说明项目不适合此方案

### 样式丢失（Tailwind CSS）
**排查顺序：**
1. CSS 文件是否有正确的 Tailwind 引入语句
2. Tailwind 插件是否在 viteSingleFile 之前
3. v3 用 PostCSS、v4 用 `@tailwindcss/vite`，版本和配置方式是否匹配
4. content/source 扫描路径是否覆盖组件文件

### 体积过大（>3MB）
- 移除不必要的字体，用系统字体替代
- 大图片改用小尺寸占位图
- 检查是否有动态导入导致的全量打包
- base64 内联有约 33% 膨胀，大文件影响明显

### 离线打开后功能异常
**排查 DevTools Network tab：**
- 远程字体 404 → 本地化或移除
- CDN 请求 → mock 或移除
- analytics/埋点 → 移除

## ⚠️ Important Limitations

这是 **Demo/离线演示工具**，不是网站部署方案：
- 不能替代正常的生产构建和部署
- 内联 JS/CSS 违反生产 CSP 策略，不要用于线上部署
- Chrome/Safari/Firefox 对 file:// 行为不完全一致，需多浏览器测试
