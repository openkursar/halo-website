---
title: Agent 引擎：为新对话或当前对话切换引擎
description: 比较 Halo SDK、Claude Code、Codex 和 DeepSeek dsh，了解目标复述、重复检查和开源模型适配，查看性能实测，按会话切换引擎。
type: explanation
audience: [developer]
related: [features/models, features/settings, guide/from-claude-code]
---

# Agent 引擎

## 引擎是什么 {#what-is-an-engine}

想从一个聊天模型换到另一个？直接在输入框旁的[模型卡片](/features/models#model-per-conversation)里选，不用装新引擎。模型决定谁来回答；引擎负责把消息交给模型、运行读写文件等工具，再把结果交回模型。

**Halo SDK 是 Halo 自研的默认 Agent 引擎。** 我们用它大规模并行处理软件开发和办公任务。比如，让多个 AI 分头修复问题、运行测试、交叉审查代码，或让数字人定时汇总各地报表、核对差异、生成简报。你可以一次交代目标和验收标准，让 AI 在授权范围内持续工作，不用守着每一步。

登录 ChatGPT 不等于启用 Codex，使用 Claude 模型也不要求安装 Claude Code。例外是把登录和请求都交给 [Claude Code CLI](/features/models#claude-code-cli) 的账号。

<!-- public:start -->
想在图形界面里同时用 Claude Code 和 Codex？见 [Claude Code 桌面版](/seo/claude-code-desktop)。
<!-- public:end -->

## 可选的引擎 {#engines}

| 引擎 | 适合什么情况 | 准备工作 |
|---|---|---|
| **Halo SDK**（默认） | 长时间无人值守的开发和办公、多 Agent 并行、使用开源模型 | 内置，无需另装 |
| **Claude Code** | 沿用 Claude Code 的工作方式，或使用 CLI 委派登录 | 接入本机安装或下载兼容版本 |
| **Codex**（实验性） | 想用 OpenAI 的引擎处理 GPT 系列任务 | 接入本机安装或下载兼容版本；需要单个兼容 OpenAI Chat Completions 或 Responses 的账号 |
| **DeepSeek dsh**（实验性） | 想搭配 DeepSeek 模型使用 dsh | 以安装版本是否包含为准 |

## 切换引擎 {#switch}

### 只换当前工作区对话 {#conversation-engine}

1. 点输入框旁的模型名，展开 **高级**，查看 **当前引擎**。
2. 在 **对话引擎** 里选新引擎，点 **切换引擎**。如果显示需要设置，先按下文接入引擎。提示账号或组不兼容时，换成兼容的模型来源。
3. 正在执行的工作仍由原引擎完成。会话空闲后的下一轮，新引擎会接手对话历史、目标和任务上下文。接手前想取消，点 **继续使用** 原引擎的按钮。

切换不需要重启。新引擎不一定能接续上一个引擎的内部执行状态。做长任务时，最好先让 Halo 记下已完成的步骤和待核对的文件。多个引擎同时运行会增加内存占用。

### 更改新对话和新任务的默认引擎 {#default-engine}

在桌面版打开 **设置 › 高级 › AI Agent 引擎**，选中可用的引擎。之后新建的对话和任务使用新默认值，既有对话和正在执行的工作不会自动切换。如果明确选择的 Claude Code 或 Codex 安装后来不可用，Halo 会保留选择，请求可能无法开始。重新接入该安装，或手动切回 Halo SDK；不要依赖自动回退。

![高级设置的 AI Agent 引擎选项，默认选中 Halo SDK](/images/features/agent-engines/advanced-engines.zh.webp)

### 接入 Claude Code 或 Codex {#install}

在运行 Halo 的电脑上展开对应引擎的设置，任选一种方式：

- **已经装过**：点 **扫描已安装版本**。找不到时，选择本地文件，或点 **手动输入路径**，填可执行文件或安装目录，再点 **检测路径**。确认兼容后选 **使用此版本**。Halo 不会改动这份本地安装。
- **还没装**：点 **安装推荐版本**，等下载和兼容性检查完成。需要特定版本时可先检查版本是否可下载。用公司镜像时在 **下载源设置** 里配置可信地址：Codex 需要兼容 npm 的源，Claude Code 需要保留官方发布目录结构的镜像。

检查设置中实际选中的默认引擎。只想在一个对话里试用，记得把全局默认留在原来的引擎，再回到该对话单独切换。安装引擎不会替你开通模型账号，模型用量仍由服务商计费。

## 各引擎有什么不同 {#differences}

### Halo SDK 如何持续推进长任务 {#halo-sdk}

在 Halo 的四种引擎中，只有 **Halo SDK** 支持给工作区会话[设置目标](/features/conversations#goal)。例如，你可以把目标写成「核对全部分公司的月报」，把「每家都要覆盖、每处差异都要标明来源、缺失数据单列」写成完成条件。

- **目标复述与工作记忆**：引擎把目标、完成条件和待办保存在普通对话历史之外，工作过程中定期提醒模型。即使上下文已经压缩，模型仍能对照最初的要求继续核对。
- **重复与停滞检查**：如果 AI 反复用相同参数调用工具，或连续遇到同类错误，引擎会把重复次数、结果是否变化等事实反馈给模型，帮助它调整做法。这项检查在本机完成，无需额外调用评审模型。
- **未完成事项检查**：模型准备结束时，如果仍有进行中的目标或新出现、发生变化的未完成待办，引擎会提醒它核查。比如，汇总表已经生成，但还有两家分公司的数据没核对。
- **开源模型与多种工具调用格式**：针对工具调用不稳定、容易提前收尾的模型，Halo SDK 提供参数纠错提示和未完成事项检查。除了默认的原生工具调用，SDK 还支持由接入方指定 XML 或 JSON 格式，让没有原生工具接口的模型也能调用工具。这不是聊天里需要手动选择的选项。
- **多模态输入**：搭配支持相应输入的模型，AI 可以按时间提取录屏画面和声音，核对操作、报错与提示音。见[音视频分析](/features/image-input#media)。

### 引擎功能对照 {#feature-matrix}

| 功能 | Halo SDK | Claude Code | Codex | DeepSeek dsh |
|---|---|---|---|---|
| 工作区会话[目标](/features/conversations#goal) | 支持 | 不支持 | 不支持 | 不支持 |
| [负载均衡组](/features/load-balancing) | 支持 | 支持 | 不支持 | 支持 |
| Claude Code CLI 委派登录 | 不支持 | 支持 | 不支持 | 不支持 |
| [记忆](/features/memory)写入保护 | 有 | 有 | 无 | 无 |
| 跨电脑同事、受限访客请求数字人工作 | 可以 | 可以 | 拒绝 | 拒绝 |
| IM 会话的 **在客户端中继续** | 有 | 有 | 隐藏 | 隐藏 |
| 停止回复 | 只停本轮 | 只停本轮 | 只停本轮 | 结束引擎会话 |

- **记忆与权限**：Halo SDK 和 Claude Code 会锁定记忆文件的写入并保护只读范围。Codex 和 dsh 缺少相同的权限约束，不能用来处理上述受限请求。见[跨电脑团队](/digital-humans/cross-computer-teams)和[主人与访客权限](/digital-humans/permissions)。
- **在客户端中继续**：把数字人的 IM 会话复制成桌面上的新对话，需要引擎支持复制会话。
- **DeepSeek dsh** 没有选择题卡片，也不能单独排除 MCP 工具。要禁用工具，请关掉整个 [MCP 服务器](/features/mcp)。
- 引擎提供的[斜杠命令](/features/conversations#slash-menu)和可用的[深度思考](/features/models#deep-thinking)级别各有不同。能否直接看图还取决于模型。

## Halo SDK 与 Claude Code 实测 {#benchmarks}

在同一模型的两项任务评测中，**两款引擎的完成率接近**。在单独的并发测试中，**Halo SDK 启动更快，内存占用更低**。以下是 Halo 团队对早期 SDK 版本的自测，不是官方榜单成绩，也不是当前 Rust 内核的实测结果。

### 并发启动与内存 {#runtime}

32 个会话并发启动时，所有会话的首个请求到达模型服务，Halo Worker 用了 **381 毫秒**，Claude Code 用了 **4,708 毫秒**。采样峰值内存（进程树 RSS 合计）分别为 **235 MiB** 和 **10,707 MiB**。

![1、8、32 个并发会话的冷启动、内存、热会话与 CPU 开销对比](/images/features/agent-engines/runtime-comparison.png)

测试使用 Apple M4 Pro、24 GiB 内存和本地模拟模型服务，对照 Claude Code 2.1.233。图中是普通文本负载下五次测量的中位数。RSS 可能重复计算共享内存；启动时间不代表模型推理或整个任务的耗时。

### 修复真实软件问题 · SWE-bench Verified {#swe-bench}

两款引擎都使用 GLM-5.3-Flash。看右上角的同题对照：在双方都有有效结果的 442 道题中，各自解决了 **351 道（79.4%）**。左上角两组有效样本不同，不能直接用来判断谁更强。

![SWE-bench Verified 全部有效结果、同题完成率和解决问题的重叠情况](/images/features/agent-engines/swe-bench-verified.png)

### 复杂终端任务 · Terminal-Bench 2.1 {#terminal-bench}

同样使用 GLM-5.3-Flash。在 89 个任务中，双方共同排除受网络、运行环境或评分限制的 21 个任务。剩下 68 个任务各跑三轮，不取最佳成绩。Halo SDK 通过 **144/204（70.6%）**，Claude Code 通过 **145/204（71.1%）**，相差一次。

![Terminal-Bench 2.1 三轮总成绩、分轮结果和任务通过的一致性](/images/features/agent-engines/terminal-bench-2.1.png)

<!-- public:start -->
[评测方法与结果说明](https://github.com/openkursar/hello-halo/blob/main/src/sdk/halo-sdk/README.zh-CN.md#性能与评测) · [运行时测试报告](https://github.com/openkursar/hello-halo/blob/main/src/sdk/halo-sdk/docs/benchmarks/runtime.zh-CN.md)
<!-- public:end -->

## 什么时候换引擎 {#when-to-switch}

只有一个任务需要特定引擎时，单独换那个对话即可。新建对话都想用它时，再改默认值。遇到引擎不兼容或资源占用高，可以用同一个模型在 Halo SDK 的新对话里对比。

## 从 Claude Code 来的用户 {#claude-code-compatibility}

Claude Code 引擎会读取工作区里的 `CLAUDE.md` 和 `.claude/` 设置，以及 Claude 配置目录里的用户级设置。**设置 › 高级 › Claude Code 兼容性 › 配置目录** 默认是 Halo 自己的目录，不是 `~/.claude`。接入本机安装和共用配置是两件事。迁移步骤见 [从 Claude Code 迁移到 Halo](/guide/from-claude-code)。

## 下一步 {#next-steps}

- [模型与账号](/features/models)：选择模型和深度思考级别。
- [设置参考](/features/settings#agent-engine)：高级设置的其他选项。
- [多模型协作](/features/multi-model)：引擎不变，给不同子任务分配模型。
