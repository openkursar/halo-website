---
title: Coming to Halo from Claude Code or Codex
description: "Open an existing repository in Halo, check AGENTS.md and CLAUDE.md, import skills and MCP servers, or connect a local copy of Claude Code or Codex."
type: how-to
audience: [developer]
related: [features/agent-engines, features/code-review, features/spaces, features/skills]
---

# Coming from Claude Code or Codex

To keep working on your project, [connect a model](#sign-in) and [open the repository root as a workspace](#open-repo). The default engine, **Halo SDK**, reads your project's `AGENTS.md` and `CLAUDE.md`. You don't need to install a CLI or clone the repo again.

If you want to run **Claude Code or Codex itself**, open **Settings › Advanced › AI Agent Engine** in the desktop app and expand the engine you want. Find your local installation and click **Use this version**, or choose **Install recommended version**. Check that the engine is selected, then start a new conversation. There's no need to restart Halo. Changing the default leaves existing conversations and running tasks on their current engine.

## How the concepts map {#mapping}

| In the terminal | In Halo |
|---|---|
| `cd project && claude` or `codex` | Create a workspace with **Custom Folder** and select `project`. |
| Ask a quick question outside a project | Use the built-in **Halo Workspace**. |
| Run tasks in separate terminals | [Open several conversations](/en/features/parallel-work). Conversations in the same workspace share the same files. |
| `claude --resume` | Reopen a previous Halo conversation. Importing settings doesn't bring over CLI transcripts. |
| Project instructions, skills and MCP | Check [what carries over](#carry-over) before importing anything. |
| Slash commands | Type `/` in the message box to see what's available in this conversation and engine. |
| `git diff`, `git commit` | Open [Changes](/en/features/code-review) to inspect a diff, request a review, stage files, commit or push. |
| `cron` with `claude -p` | Schedule a [Digital Human](/en/digital-humans/overview). |

## Sign in with your subscription {#sign-in}

In **Settings › AI Model**, choose an available sign-in option or add an API key. The account gives you access to a model. The engine runs the task. For example, signing in with ChatGPT doesn't switch the engine to Codex. See [Connect an AI model](/en/getting-started/setup-ai).

If you see **Claude Code CLI** under **OAuth Login** and want the CLI to manage your credentials, first connect or install Claude Code in **Advanced**. Return to the sign-in dialog, click **Run in Halo terminal** and follow the prompts. The CLI stores and refreshes the credentials. This sign-in method only works with the Claude Code engine.

## Open your repository {#open-repo}

1. In the desktop app, click the workspace name at the top left of the chat and choose **New Workspace**.
2. Under **Local Directory**, choose **Custom Folder › Browse** and select the root of your repository.
3. Check the workspace name and click **Create**.

Halo works directly in that folder. It stores conversation history in its own data directory, but skills you install for this workspace go into `.agents/skills/` in the project. See [Create a workspace](/en/features/spaces#create).

## Keep your configuration {#carry-over}

### Project configuration {#project-config}

- **Instructions.** Halo SDK reads `AGENTS.md` and `CLAUDE.md`. If you rely on Claude Code-specific settings in `.claude/settings.json`, select the Claude Code engine.
- **Skills.** Use `.agents/skills/<name>/SKILL.md` for new projects. Halo SDK also recognizes existing `.claude/skills/` folders. Check [Skills](/en/features/skills) before importing a second copy.
- **Project MCP servers.** Halo SDK doesn't load `.mcp.json` by default. That file can run local commands or connect to external servers. Review it first. If you trust the projects you open, turn on **Settings › Advanced › Claude Code compatibility › MCP servers**. This applies to new local Halo SDK conversations across projects, not just this repo.
- **Plugin skills.** In the same section, **Plugin skills** lets new Halo SDK conversations use read-only instructions and commands from enabled Claude Code plugins. It doesn't run plugin hooks or evaluate shell substitutions in commands.

### User-level skills and MCP servers {#user-config}

For a one-time import from the Claude CLI, open **Settings › Advanced › Claude Code compatibility** on the desktop. Expand either option below, click **Scan**, choose an action for each item, then click **Migrate**.

| Option | What it imports | If the name is already in use |
|---|---|---|
| **Migrate Skills from Claude CLI** | Copies skills from `~/.claude/skills/` to `~/.agents/skills/` | Skip, overwrite or rename the incoming skill to keep both. |
| **Migrate MCP Servers from Claude CLI** | Imports `mcpServers` from `~/.claude.json` | Skip to keep the connection in Halo. Overwriting updates the connection and its credentials. |

Check the results in [Skills](/en/features/skills) and [MCP servers](/en/features/mcp). These imports don't sync later changes or copy your user-level `CLAUDE.md`, `settings.json`, custom commands or subagents.

::: warning Keep the Claude configuration directories separate
Choosing **Claude CLI Default** (`~/.claude`) under **Config Directory** makes Claude Code in Halo share settings with the standalone CLI. Changes on either side affect the other. An API key or endpoint in the CLI configuration can take precedence over your selection in Halo. Use the one-time import if you only need skills or MCP servers.
:::

## What's different from the terminal {#differences}

- **Don't count on a confirmation prompt for every action.** The AI can run commands and edit or delete files directly. Save important changes in Git first. For parallel edits to one project, consider a separate Git worktree for each task.
- **Inspect results alongside the chat.** Preview files, check a page in [AI Browser](/en/features/ai-browser) or pick up the conversation from your phone with [Remote Access](/en/features/remote-access).

## For Codex users {#codex}

Choose **Codex** under **AI Agent Engine**, then connect your local installation or install the recommended version. Put project instructions in `AGENTS.md` and skills in `.agents/skills/`. Codex may not find skills stored only in `.claude/skills/`. See [Agent engines](/en/features/agent-engines#differences) for differences in commands, hooks and tool permissions.

::: done
Try this in a new conversation: “Without running commands or editing files, list the test command and pre-commit requirements from the project instructions you've already received. Say which details are missing.” Compare the answer with your project rules. If a key rule is missing, check the workspace root and the current engine first.
:::

## Next steps {#next-steps}

- [Changes, code review and Git](/en/features/code-review): inspect changes, request a review and commit.
- [Skills](/en/features/skills): manage and write skills.
- [Developer docs](/en/developers/): call Halo from other programs over HTTP.

<!-- public:start -->
For a comparison of the terminal and desktop workflows, see [Claude Code GUI](/en/seo/claude-code-desktop).
<!-- public:end -->
