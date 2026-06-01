# vite-single-html-demo

[English](README.md) | 中文

一个 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 技能，将任何单入口 Vite 前端项目（React、Vue、Svelte 等）打包为一个自包含的 HTML 文件，用于离线演示、file:// 分发、零依赖交付。

## 它做了什么

一个 `SKILL.md` 文件，教会 Claude Code（或任何 AI 编程助手）如何：

- 安装和配置 `vite-plugin-singlefile`
- 构建出所有 JS/CSS 内联的生产级单 HTML 文件
- 处理常见陷阱（file:// 协议、路由、字体、public 资源）
- 验证产物离线可用，零外部依赖

## 安装

### 方式一：Claude Code（推荐）

将技能复制到本地技能目录：

```bash
mkdir -p ~/.claude/skills/vite-single-html-demo
curl -o ~/.claude/skills/vite-single-html-demo/SKILL.md https://raw.githubusercontent.com/zLHF/vite-single-html-demo/main/SKILL.md
```

然后在任何 Claude Code 会话中调用：

```
/vite-single-html-demo
```

### 方式二：手动使用

阅读 `SKILL.md` 并按步骤操作。适用于任何 Vite 项目，无需 AI 工具。

## 使用场景

在 Claude Code 会话中，当你需要把 Vite 项目打包为单个 HTML 时：

```
> 帮我把这个项目打包成单个HTML文件，方便演示
```

Claude Code 会自动检测并加载这个技能。

## 覆盖内容

| 主题 | 详情 |
|------|------|
| 核心配置 | `base`、`viteSingleFile()`、`copyPublicDir`、`inlineDynamicImports` |
| 路由 | file:// 协议下必须使用 Hash 路由 |
| 资源 | public/ 处理、动态路径、图片引用 |
| CSS/Tailwind | v3 与 v4 区别、PostCSS 与 Vite 插件 |
| 字体 | 本地 vs 远程、base64 体积影响 |
| 框架 | React、Vue、Svelte（纯 SPA）；Nuxt/SvelteKit 不适用 |
| 验证 | 文件检查 + 浏览器运行时验证 |
| 安全 | .env 泄露警告、CSP 限制 |

## 前提条件

- 基于 Vite 的前端项目
- 单 HTML 入口（SPA）
- 无 SSR/SSG 框架

## 许可证

MIT
