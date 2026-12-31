---
title: "What is Halo? An open-source AI desktop app"
description: "Write documents, use websites and edit code with your AI account. Schedule work or contact Digital Humans on WeCom, Feishu or WeChat."
type: explanation
audience: [all]
related: [getting-started/install, digital-humans/overview, guide/from-claude-code, advanced/security]
---

# What is Halo

::: say
> What can you do for me? Give me a few examples that fit my work.

Halo checks its own official documentation and suggests examples you can say as they are, matched to your work.
:::

## In one sentence {#in-one-sentence}

Describe a task in plain language and Halo gets to work on your computer, whether you need a document written, a spreadsheet cleaned up, a form filled in or code changed. For recurring work, Digital Humans can run on a schedule, take requests in WeCom, Feishu or WeChat, and share a larger task as a team.

## What it can do for you {#what-it-does}

| You are | Halo helps you | Start here |
|---|---|---|
| An office user | Make Word, Excel, PowerPoint and PDF files from one sentence; tidy files; have the AI open websites to look things up or fill in forms | [Get started](/en/getting-started/) |
| Someone who wants the AI to work on its own | Create Digital Humans that summarize, check and report on a schedule; connect WeCom, Feishu and WeChat; form teams | [Digital Humans overview](/en/digital-humans/overview) |
| A developer | Edit project files, run tests and review changes. Use the AI Terminal (macOS, Windows and Linux x64), skills and MCP | [Coming from Claude Code or Codex](/en/guide/from-claude-code) |
| An IT admin | Remote Access, a phone client, the headless Halo Server, a Federation Gateway for teams across networks, a private store | [For IT and admins](/en/advanced/) |

More examples in [Use cases](/en/use-cases/).

## How it works {#how-it-works}

- **It runs on your computer**: macOS 12 or later, 64-bit Windows and 64-bit Linux. You can also reach your computer remotely from a browser or the Android app; see [Remote Access](/en/features/remote-access).
- **It uses the AI model you choose**: sign in with a Claude, ChatGPT, GitHub Copilot, Tencent or Kiro account, or enter an API key; see [Connect an AI model](/en/getting-started/setup-ai). Halo itself is free; model costs are charged by the platform behind your account or key.
- **Halo SDK is the default engine.** You don’t need to install Claude Code. Try “Open the supplier’s website and put the latest prices in a spreadsheet.” Halo can use the [AI Browser](/en/features/ai-browser) and [skills](/en/features/skills) as needed, without asking you to turn on Web Control first. Connect other tools through [MCP](/en/features/mcp).
- **Digital Humans run in the background on a schedule**: while Halo is running and the computer is awake, they start on time; see [Keep Digital Humans running](/en/digital-humans/keep-running).

## Where your data is {#data}

Conversations, files, Digital Humans and their memories are stored on your computer. What's sent to the AI model is handled by the model provider you chose. For the other services Halo connects to (updates, the store, usage statistics and so on), which of them can be turned off and how, see [Security, privacy and data flow](/en/advanced/security#data-flow).

## How it relates to Claude Code {#claude-code}

Halo began as a desktop interface for Claude Code. Today, Claude Code is one of several [agent engines](/en/features/agent-engines). The desktop app can connect to your local Claude Code or Codex installation, or you can use the built-in Halo SDK. Changing the default affects new conversations and tasks. Existing conversations keep their original engine.

To keep using your projects and tools, see [Coming from Claude Code or Codex](/en/guide/from-claude-code).

## The name {#name}

Halo is pronounced `/ˈheɪləʊ/` (“HAY-loh”).

<!-- public:start -->
## Open source {#open-source}

Halo is open source; the code is on [GitHub](https://github.com/openkursar/hello-halo), and issues and pull requests are welcome. For how it started and what it's after, see [Philosophy](/en/guide/philosophy#story).

To see how Halo differs from other AI desktop assistants, read [AI desktop agent](/en/seo/ai-desktop-agent).
<!-- public:end -->

## Next steps {#next-steps}

- [Install Halo](/en/getting-started/install): download, install and open it for the first time.
- [Your first task](/en/getting-started/first-chat): make a real file from one sentence.
- [Digital Humans overview](/en/digital-humans/overview): let the AI work on its own schedule.
