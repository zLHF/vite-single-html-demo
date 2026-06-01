# vite-single-html-demo

English | [中文](README_CN.md)

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that converts any single-entry Vite frontend project (React, Vue, Svelte, etc.) into one self-contained HTML file for offline demo, file:// distribution, and zero-dependency sharing.

## What It Does

One `SKILL.md` file that teaches Claude Code (or any AI coding assistant) how to:

- Install and configure `vite-plugin-singlefile`
- Build a production single HTML with all JS/CSS inlined
- Handle common pitfalls (file:// protocol, routing, fonts, public assets)
- Verify the output works offline with zero external dependencies

## Install

### Option 1: Claude Code (recommended)

Copy the skill to your local skills directory:

```bash
mkdir -p ~/.claude/skills/vite-single-html-demo
curl -o ~/.claude/skills/vite-single-html-demo/SKILL.md https://raw.githubusercontent.com/zLHF/vite-single-html-demo/main/SKILL.md
```

Then invoke it in any Claude Code session:

```
/vite-single-html-demo
```

### Option 2: Manual

Read `SKILL.md` and follow the steps. It works with any Vite project, no AI tools required.

## Usage

In a Claude Code session, when you need to package a Vite project as a single HTML:

```
> 帮我把这个项目打包成单个HTML文件，方便演示
```

Claude Code will automatically detect and load this skill.

## What's Covered

| Topic | Details |
|-------|---------|
| Core config | `base`, `viteSingleFile()`, `copyPublicDir`, `inlineDynamicImports` |
| Routing | Hash router required for file:// protocol |
| Assets | public/ handling, dynamic paths, image references |
| CSS/Tailwind | v3 vs v4, PostCSS vs Vite plugin |
| Fonts | Local vs remote, base64 size impact |
| Frameworks | React, Vue, Svelte (pure SPA); Nuxt/SvelteKit excluded |
| Verification | File check + browser runtime verification |
| Security | .env leak warning, CSP limitations |

## Requirements

- A Vite-based frontend project
- Single HTML entry point (SPA)
- No SSR/SSG framework

## License

MIT
