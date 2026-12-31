---
title: 从 Claude Code 迁移到 Halo，也可接入 Codex
description: 在 Halo 里打开已有仓库，核对 AGENTS.md 和 CLAUDE.md，导入技能和 MCP 服务器，或接入本机的 Claude Code 和 Codex。
type: how-to
audience: [developer]
related: [features/agent-engines, features/code-review, features/spaces, features/skills]
---

# 从 Claude Code / Codex 迁移

想在 Halo 里接着做手头的项目？[连接模型](#sign-in)，再把[仓库根目录设为工作区](#open-repo)就能开始。默认的 **Halo SDK** 能读项目里的 `AGENTS.md` 和 `CLAUDE.md`，不必先装命令行工具，也不用复制仓库。

如果你需要的是 Claude Code 或 Codex **引擎本身**，先在桌面端打开 **设置 › 高级 › AI Agent 引擎**，展开对应引擎。选择本机已有的版本，点 **使用此版本**，或点 **安装推荐版本**。确认选中了目标引擎，再新建会话。无需重启；改默认引擎不会切换已有会话或正在运行的任务。

## 概念对照 {#mapping}

| 在终端里 | 在 Halo 里 |
|---|---|
| `cd project && claude` 或 `codex` | 用 **自定义文件夹** 新建工作区，选中 `project` |
| 临时问个问题 | 直接用默认的 **Halo 工作区** |
| 开几个终端分别跑任务 | [同时开几个会话](/features/parallel-work)。同一工作区的会话会读写同一批文件 |
| `claude --resume` | 在 Halo 里重新打开之前的 Halo 会话；导入设置不会导入终端里的聊天记录 |
| 项目指令、技能和 MCP | 先检查[哪些配置可以沿用](#carry-over)，再决定要不要导入 |
| `/` 斜杠命令 | 在输入框里输入 `/`，查看当前引擎和会话可用的命令与技能 |
| `git diff`、`git commit` | 在 [变更](/features/code-review) 里看差异、让 AI 评审、暂存、提交或推送 |
| `cron` 加 `claude -p` | 让[数字人](/digital-humans/overview)按计划运行 |

## 用已有的订阅登录 {#sign-in}

在 **设置 › AI 模型** 里选择可用的账号登录方式，或配置 API Key。登录账号决定模型从哪里来，选择引擎决定谁来执行任务。比如，登录 ChatGPT 不等于切到了 Codex。见 [连接 AI 模型](/getting-started/setup-ai)。

如果 **OAuth登录** 下有 **Claude Code CLI**，并且你要用这种方式登录，先在 **高级** 里接入或安装 Claude Code。再回到登录窗口，点 **在 Halo 终端中运行**，按提示完成登录。这种方式由 CLI 保存和刷新凭据，只适用于 Claude Code 引擎。

## 打开你的仓库 {#open-repo}

1. 在桌面端对话页左上角点当前工作区名称，选择 **新建工作区**。
2. 在 **本地目录** 下选 **自定义文件夹 › 浏览**，选中仓库根目录。
3. 确认工作区名称，点 **创建**。

Halo 直接使用这个目录，不会再克隆一份。会话记录保存在 Halo 的数据目录里；安装到工作区的技能则会写入项目的 `.agents/skills/`。见 [新建工作区](/features/spaces#create)。

## 沿用配置 {#carry-over}

### 项目里的配置 {#project-config}

- **项目约定**：Halo SDK 会读取 `AGENTS.md` 和 `CLAUDE.md`。如果依赖 `.claude/settings.json` 里的 Claude Code 专用设置，请选用 Claude Code 引擎。
- **技能**：新项目用 `.agents/skills/<技能名>/SKILL.md`。Halo SDK 也能识别已有的 `.claude/skills/`，先在 [技能](/features/skills) 里检查，避免重复导入。
- **项目 MCP**：默认不加载项目的 `.mcp.json`。文件中的命令能在本机运行，也能连接外部服务器。只在检查过配置、信任相关项目后，才打开 **设置 › 高级 › Claude Code 兼容性 › MCP 服务器**。这项设置适用于新建的本地 Halo SDK 会话，不只针对当前仓库。
- **插件技能**：同一处的 **插件技能** 可让新建的 Halo SDK 会话使用已启用的 Claude Code 插件中的只读指令和命令。它不会运行插件钩子，也不会执行命令里的 shell 替换。

### 用户级的技能和 MCP {#user-config}

要从 Claude CLI 做一次性导入，在桌面端打开 **设置 › 高级 › Claude Code 兼容性**。下面两个入口都先点 **扫描**，逐项选择，再点 **迁移**。

| 入口 | 来源 | 同名时怎么办 |
|---|---|---|
| **从 Claude CLI 迁移技能** | 从 `~/.claude/skills/` 复制到 `~/.agents/skills/` | 选跳过、覆盖，或改名保留两份 |
| **从 Claude CLI 迁移 MCP 服务器** | 导入 `~/.claude.json` 里的 `mcpServers` | 想保留 Halo 现有连接就选跳过。覆盖会更新同名连接及其凭据 |

导入后检查 [技能](/features/skills) 和 [MCP 服务器](/features/mcp)。这两个入口不会同步后续修改，也不会迁移用户级的 `CLAUDE.md`、`settings.json`、自定义命令或子代理。

::: warning 建议保留独立的 Claude 配置目录
在 **配置目录** 里选择 **Claude CLI 默认**（`~/.claude`），会让 Halo 里的 Claude Code 和独立 CLI 共用配置。两边的改动会互相影响，CLI 里设置的 API Key 或接口地址还可能优先于 Halo 的选择。只想复用技能或 MCP 时，用上面的一次性导入即可。
:::

## 和终端里不一样的地方 {#differences}

- **不要等每一步都弹窗确认**。AI 可以直接运行命令、编辑或删除文件。先用 Git 保存重要改动；要并行改同一项目，可以为每个任务准备独立的工作树。
- **可以边聊边检查**。在文件栏预览结果，用 [AI 浏览器](/features/ai-browser) 检查页面，或通过 [远程访问](/features/remote-access) 从手机继续。

## Codex 用户 {#codex}

在 **AI Agent 引擎** 里选 **Codex**，接入本机安装或安装推荐版本。优先把项目规则写在 `AGENTS.md`，技能放在 `.agents/skills/`。如果技能只在 `.claude/skills/` 里，Codex 可能找不到。命令、钩子和工具权限的差异见 [Agent 引擎](/features/agent-engines#differences)。

::: done
在新会话里试试：「不要运行命令或修改文件。根据你已经收到的项目说明，列出测试命令和提交前的要求，没写的就说没写。」对照仓库里的约定检查回答。若缺了关键规则，先确认工作区根目录和当前引擎。
:::

## 下一步 {#next-steps}

- [变更、代码评审与 Git](/features/code-review)：检查改动、发起评审和提交。
- [技能](/features/skills)：管理和编写技能。
- [开发者文档](/developers/)：用 HTTP API 让其他程序调用 Halo。

<!-- public:start -->
想比较终端和桌面端的工作方式，见 [在 Halo 里使用 Claude Code](/seo/claude-code-desktop)。
<!-- public:end -->
