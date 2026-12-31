---
title: Claude Code 桌面版：图形界面与 Codex 接入
description: 用 Halo 打开本机仓库、接入 Claude Code 或 Codex、查看 Git 差异并发起评审。了解默认引擎、模型账号和命令行配置的区别。
type: landing
audience: [developer, beginner]
edition: public
related: [guide/from-claude-code, getting-started/install, features/remote-access]
---

# Claude Code 桌面版（图形界面）

想用图形界面操作 Claude Code？在 Halo 桌面端打开 **设置 › 高级 › AI Agent 引擎**，展开 **Claude Code**，选择本机安装的版本或点 **安装推荐版本**。确认已选中 Claude Code 后，新建会话即可，无需重启。

Halo 是独立的开源应用，默认引擎是 **Halo SDK**。如果只是想让 AI 读代码、修问题、评审改动，[连接模型](/getting-started/setup-ai)后就能开始，不必安装 Claude Code。

## 在终端里用和在 Halo 里用 {#cli-vs-halo}

| 要做的事 | 终端里常用的做法 | 在 Halo 里 |
|---|---|---|
| 开始工作 | 在仓库里运行 `claude` 或 `codex` | 把仓库作为工作区打开，按需选择 [Agent 引擎](/features/agent-engines) |
| 看运行结果 | 切换编辑器、浏览器和终端 | 在对话旁边的画布里打开文件、网页和终端 |
| 检查改动 | `git diff` | 在 [变更](/features/code-review) 里对比、暂存、提交，或发起快速评审、团队评审 |
| 同时做几件事 | 开几个终端 | 在不同会话或工作区里交代任务，从 **任务** 面板看进度 |
| 定时工作 | 定时执行脚本 | 让数字人按计划运行，必要时组队分工 |

在工作区里可以直接说「在浏览器里打开本地预览，检查提交按钮在窄屏上有没有被挡住」。输入框 **＋ › 能力** 列出可用的[能力](/features/capabilities)，AI 会按需使用，不用逐项打开。

## 已经在用 Claude Code 命令行 {#already-using-claude-code}

- **仓库不用搬**：新建工作区时选 **自定义文件夹**，指向已有仓库。Halo 直接读写这份文件。
- **技能和 MCP 可以单独导入**：在 **设置 › 高级 › Claude Code 兼容性** 里扫描并选择要迁移的项目。只想沿用项目里的 `CLAUDE.md`，默认引擎也能读取。
- 项目 `.mcp.json`、插件技能和同名配置的处理见 [从 Claude Code 迁移](/guide/from-claude-code)。

## 用国内模型 {#domestic-models}

模型账号和引擎分开选。要用 DeepSeek、Kimi、智谱 GLM、通义千问或 MiniMax 等模型，在 **设置 › AI 模型 › 自定义 API** 里查看可用提供商，或填写兼容 OpenAI 或 Anthropic 的接口地址。配置方法见 [连接 AI 模型](/getting-started/setup-ai)，切换账号和模型见 [模型与账号](/features/models)。

## 常见问题 {#faq}

### Halo 是 Anthropic 官方的 Claude Code 桌面版吗？

不是。Halo 是独立的开源项目（MIT 协议），不是 Anthropic 或 OpenAI 的官方产品。Halo 本身免费，模型费用取决于你的订阅或 API 提供商。

### 要先安装 Claude Code 命令行吗？

用默认的 Halo SDK 不需要。如果要用 Claude Code 引擎或通过 Claude Code CLI 登录，则要先在 **高级** 里接入或安装 Claude Code。已有安装没列出来时，可选 **使用这台电脑上的 Claude Code**，指定可执行文件或安装目录。

### 能用 Codex 吗？

能。展开 **AI Agent 引擎 › Codex**，接入本机安装或下载推荐版本。确认选中后新建会话。改默认引擎不会切换已有会话和正在运行的任务。登录 ChatGPT 账号也不会自动切换到 Codex 引擎。

### 能在手机上继续吗？

能。电脑保持开机并运行 Halo，在 **设置 › 远程访问** 里开启服务，再用手机浏览器或 Android 应用连接。见 [远程访问](/features/remote-access)。

## 下一步 {#next-steps}

- [安装 Halo](/getting-started/install)：macOS、Windows 和 Linux 的系统要求与下载方式
- [从 Claude Code 迁移](/guide/from-claude-code)：沿用技能、MCP 和项目配置
- [Halo 是什么](/guide/what-is-halo)：了解工作区、数字人和团队
- [远程访问](/features/remote-access)：在其他设备上继续工作
