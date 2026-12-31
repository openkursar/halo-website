---
title: 内置能力：网页控制、团队协作、AI 终端和文字识别
description: 在工作区里直接让 Halo 操作网页、分工、运行终端、识别扫描件和管理工作区。了解输入框里的能力列表，以及数字人和外部工具的权限在哪里设置。
type: explanation
audience: [office]
since: "3.0"
related: [features/conversations, features/operate-halo, features/skills, digital-humans/capabilities]
---

# 内置能力

在工作区对话里，直接说要做什么。比如「把供应商网站上本月的对账单下载到这个工作区，和上月的表格比一下，列出差异」。Halo 会按需使用浏览器和文件工具，不用你先挑工具。

<!-- public:start -->
想了解 AI 桌面助手能在你电脑上做什么？见 [AI 桌面助手](/seo/ai-desktop-agent)。
<!-- public:end -->

## 在哪里查看 {#where}

点输入框的 **＋ › 能力**。看到「AI 会按需自动调用」，说明下面列的是可用能力，不是等你打开的开关。AI 正在回复时，**＋** 面板只显示能力。和数字人聊天时，请看[数字人自己的设置](#digital-humans)。

![输入框的加号菜单列出可以按需自动调用的能力](/images/features/capabilities/plus-panel.zh.webp)

## 哪些事可以直接交给 Halo {#switches}

### 网页控制 {#web-control}

[AI 浏览器](/features/ai-browser)能打开网页、点击、填表、截图和下载。需要登录时，你在 Halo 的浏览器里登录一次，再让它继续。通过[远程访问](/features/remote-access)操作时，网页也开在运行 Halo 的电脑上。

### 团队协作 {#team-collaboration}

「三份投标书分开看，最后按同一张清单对比报价和交付时间。」AI 可以请临时成员并行处理。想重复使用这套分工，可以请它保存为[数字人团队](/digital-humans/collaboration)。

### AI 终端 {#ai-terminal}

在 macOS、Windows 和 Linux x64 上，你和 AI 可以共用一个[交互式终端](/features/ai-terminal)。比如「开个终端连测试服务器，我来登录，登录后帮我查最近的错误日志」。密码直接输进终端，不用发到对话里。

### 文字识别 {#text-recognition}

「把这些收据截图里的日期和金额整理成表，拿不准的标出来。」[文字识别](/features/image-input#text-recognition)在本机提取英文和简体中文，不能解释图表。识别本身不消耗模型 token；交给模型处理的文字仍会计入上下文。

### 操作 Halo {#operate-halo}

「把这次对话改名为『季度对账』，再查一下对账助手上次为什么没跑完，先别改设置。」[操作 Halo](/features/operate-halo)能管理这台 Halo 上的多个工作区、数字人、团队、知识库和部分设置。删除等操作不一定有确认弹窗，请说清对象和范围。

如果列表里还有 **电子邮件**，配好邮箱后也可以直接[查邮件和日历](/features/email)。没有这一项时，请用已配置邮箱的数字人。

## 默认行为和生效时间 {#defaults}

工作区对话会自动获得当前环境支持的内置能力。默认引擎 [Halo SDK](/features/agent-engines) 可以在任务需要时再查找工具。工具按需加载不等于禁用：要限制一个外部服务，请到 [MCP 连接](/features/mcp#tool-switches)管理权限。

## AI 还在请我打开开关怎么办？ {#ask}

如果 **＋ › 能力** 里只有说明，直接说「检查你现在可以用的工具，能做就继续，缺什么告诉我」。比如找不到终端，先确认运行 Halo 的电脑是否支持；打不开网页，先确认在 AI 浏览器里登录的是正确账号。

## 其他内置工具 {#built-in-tools}

除了读写文件和执行命令，普通对话还可以搜索网页、查阅 [Halo 官方文档](/developers/docs-for-ai)、[管理数字人](/digital-humans/create)以及[读取或联系同一工作区里的其他对话](/features/cross-conversation)。这些工具不必去商店安装。

### 管理部分内置工具 {#built-in-mcp-extensions}

桌面版 **设置 › 高级 › 内置MCP扩展** 里有以下独立开关，默认开启。更改适用于新会话，不会打断正在进行的工作。

| 开关 | 作用 |
|---|---|
| **数字人** | 管理数字人的专用工具，与「操作 Halo」是两套工具 |
| **Cross-Conversation Interop** | 列出、读取同一工作区的其他对话，或给它们发消息 |
| **Cross-Conversation Sending** | 在上一项开启时，关掉这一项可保留读取、停用发送 |

同一面板的 **Plan Mode**、**Git Worktree**、**Scheduled Tasks** 和 **Notebook Editing** 见[设置参考](/features/settings)。

## 数字人的能力在哪里管？ {#digital-humans}

打开 **数字人**，选中一位，进入 **能力与设置 › 模型与能力**。这里可以单独设置 AI 浏览器、AI 终端、对话协作、电子邮件和 IM 推送。展开 **其他：网络搜索、记忆、操作 Halo** 可以切换网络搜索；记忆和操作 Halo 标为「内置 · 始终开启」。IM 访客和来自其他电脑的请求不能使用操作 Halo。详见[能力与设置](/digital-humans/capabilities)。

## 能力库是做什么的？ {#capability-library}

**数字人 › 能力库** 管理你添加的资源：

- 要让 AI 每次按同一套流程做周报，用[技能](/features/skills)。
- 要让 AI 调用外部系统提供的工具，接入 [MCP 服务器](/features/mcp)。
- 要安装在本机运行的程序，查看[命令行工具](/features/cli-tools)。

## 下一步 {#next-steps}

- [让 AI 帮你操作 Halo](/features/operate-halo)：哪些设置能直接改，哪些必须自己填
- [AI 浏览器](/features/ai-browser)：登录常用网站，再交给 AI 继续
- [工具权限](/advanced/security#tool-permissions)：了解工具执行前是否会要求确认
