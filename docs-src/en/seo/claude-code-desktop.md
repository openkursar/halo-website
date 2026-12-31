---
title: A desktop GUI for Claude Code and Codex
description: "Connect Claude Code or Codex to Halo, open an existing repository, inspect Git diffs and request a review. Learn how the engine and model account work together."
type: landing
audience: [developer, beginner]
edition: public
related: [guide/from-claude-code, getting-started/install, features/remote-access]
---

# Claude Code GUI

To use Claude Code in a graphical interface, open **Settings › Advanced › AI Agent Engine** in the Halo desktop app. Expand **Claude Code**, select your local installation or click **Install recommended version**. Check that Claude Code is selected, then start a new conversation. No restart is required.

Halo is an independent, open-source app. Its default engine is **Halo SDK**. If you just want help understanding a codebase, fixing a bug or reviewing a diff, [connect a model](/en/getting-started/setup-ai) and start there. You don't need Claude Code for those tasks.

## In a terminal vs in Halo {#cli-vs-halo}

| Task | Typical terminal workflow | In Halo |
|---|---|---|
| Start a session | Run `claude` or `codex` in the repo | Open the repo as a workspace and choose an [agent engine](/en/features/agent-engines) if needed. |
| Inspect the result | Switch between editor, browser and terminal | Open files, web pages and terminals alongside the chat. |
| Review edits | Run `git diff` | In [Changes](/en/features/code-review), compare, stage and commit files or request a quick review or a team review. |
| Run several tasks | Open more terminals | Use separate conversations or workspaces and track progress in **Tasks**. |
| Repeat a task | Schedule a script | Schedule a Digital Human or a team. |

Try asking: “Open the local preview in the browser and check whether the submit button is visible on a narrow screen.” In a workspace chat, **+ › Capabilities** shows [what the AI can use](/en/features/capabilities) as needed. There's no switch to turn on first.

## Already using the Claude Code CLI {#already-using-claude-code}

- **Keep your working tree.** Create a workspace with **Custom Folder** and point it at the repo. Halo reads and edits those files directly.
- **Bring over skills and MCP servers separately.** Open **Settings › Advanced › Claude Code compatibility**, scan and select what to import. If you only need your project's `CLAUDE.md`, the default engine already reads it.
- See [Coming from Claude Code](/en/guide/from-claude-code) for project `.mcp.json` files, plugin skills and how to handle duplicate names.

## Use other model providers {#domestic-models}

Choose the model provider separately from the engine. For DeepSeek, Kimi, Zhipu GLM, Qwen or MiniMax, check the providers under **Settings › AI Model › Custom API** or enter an OpenAI- or Anthropic-compatible endpoint. See [Connect an AI model](/en/getting-started/setup-ai) for setup and [Models and accounts](/en/features/models) for switching accounts or models.

## FAQ {#faq}

### Is Halo Anthropic's official Claude Code desktop app?

No. Halo is an independent open-source project under the MIT license, not a product of Anthropic or OpenAI. Halo is free. Model costs depend on your subscription or API provider.

### Do I need to install the Claude Code CLI first?

Not for Halo SDK. To use the Claude Code engine or sign in through the Claude Code CLI, first connect or install Claude Code in **Advanced**. If Halo doesn't list your installation, choose **Use Claude Code on this computer** and select the executable or installation folder.

### Can I use Codex?

Yes. Expand **AI Agent Engine › Codex**, connect a local installation or install the recommended version. Check that Codex is selected and start a new conversation. Changing the default doesn't switch existing conversations or running tasks. Signing in with ChatGPT doesn't select Codex for you.

### Can I continue from my phone?

Yes. Leave Halo running and your computer awake. Enable **Settings › Remote Access**, then connect from a mobile browser or the Android app. See [Remote Access](/en/features/remote-access).

## Next steps {#next-steps}

- [Install Halo](/en/getting-started/install): downloads and system requirements for macOS, Windows and Linux
- [Coming from Claude Code](/en/guide/from-claude-code): reuse skills, MCP servers and project settings
- [What is Halo?](/en/guide/what-is-halo): workspaces, Digital Humans and teams
- [Remote Access](/en/features/remote-access): connect from another device
