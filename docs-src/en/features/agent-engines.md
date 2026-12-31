---
title: "Agent engines: switch engines or set a default"
description: Compare Halo SDK, Claude Code, Codex and DeepSeek dsh. Explore long-running tasks, open-source models, benchmarks and how to switch engines per chat.
type: explanation
audience: [developer]
related: [features/models, features/settings, guide/from-claude-code]
---

# Agent engines

## What an agent engine is {#what-is-an-engine}

Just want to switch chat models? Use the [model card](/en/features/models#model-per-conversation) beside the composer. There's no need to install an engine. The model answers your request. The engine passes messages to the model, runs tools such as file readers and editors, and sends the results back.

**Halo SDK is the default agent engine built by the Halo team.** We use it to run software development and office workflows in parallel at scale. Agents can split up bug fixes, run tests and review each other's changes. Digital Humans can reconcile monthly reports from multiple offices and prepare a briefing on a schedule. Give them a goal, acceptance criteria and clear authority to act, and they can work without someone supervising each step.

Signing in to ChatGPT doesn't enable Codex, and using a Claude model doesn't require installing Claude Code. The exception is an account that delegates sign-in and requests to [Claude Code CLI](/en/features/models#claude-code-cli).

<!-- public:start -->
Want Claude Code and Codex side by side in a graphical app? See [Claude Code GUI](/en/seo/claude-code-desktop).
<!-- public:end -->

## The engines {#engines}

| Engine | When to use it | Requirements |
|---|---|---|
| **Halo SDK** (default) | Long-running, unattended development and office workflows, parallel agents and open-source models | Included with Halo |
| **Claude Code** | Keep a Claude Code workflow or use CLI-delegated sign-in | Connect a local installation or download a compatible version |
| **Codex** (experimental) | Try OpenAI's engine with GPT models | Connect a local installation or download a compatible version. Requires a single OpenAI-compatible Chat Completions or Responses account. |
| **DeepSeek dsh** (experimental) | Use dsh with DeepSeek models | Must be included in your build |

## Switch engines {#switch}

### Change just this workspace conversation {#conversation-engine}

1. Click the model name beside the composer. Expand **Advanced** and check **Current engine**.
2. Select a **Conversation engine** and click **Change engine**. If the option says **Set up…**, connect an installation as described below. If an account or group is incompatible, choose a compatible model source.
3. Running work finishes on the original engine. The new engine takes over on the next turn after the conversation becomes idle, with your history, goals and task context. To cancel before then, click **Keep using** followed by the original engine's name.

No restart is needed. Internal execution state may not transfer. For long jobs, ask Halo to record completed steps and files to check before switching. Running several engines at once uses more memory.

### Change the default for new conversations and tasks {#default-engine}

On desktop, open **Settings › Advanced › AI Agent Engine** and select an available engine. New conversations and tasks use that default. Existing conversations and running work don't switch automatically. If the Claude Code or Codex installation you explicitly selected becomes unavailable, Halo keeps your choice and requests may fail to start. Reconnect the installation or switch to Halo SDK yourself. Don't count on automatic fallback.

![AI Agent Engine options in Advanced with Halo SDK selected by default](/images/features/agent-engines/advanced-engines.en.webp)

### Connect Claude Code or Codex {#install}

Expand the engine's settings on the computer running Halo. Choose one route:

- **Already installed:** Click **Scan for installations**. If Halo can't find it, choose a local file or select **Enter path manually**, enter the executable or installation folder and click **Check path**. Once it's compatible, choose **Use this version**. Halo leaves the local installation's files alone.
- **Not installed:** Click **Install recommended version** and wait for the download and compatibility check. For a specific version, you can check availability before downloading. For a company mirror, enter a trusted address under **Source settings**. Codex needs an npm-compatible registry; Claude Code needs the official release directory layout.

Check which engine is selected as the default. To try it in just one chat, leave the global default on your original engine and switch inside that conversation. Installing an engine doesn't supply a model account. Provider charges still apply.

## What differs per engine {#differences}

### How Halo SDK keeps long tasks on track {#halo-sdk}

Of the four engines in Halo, only **Halo SDK** lets you [set a goal](/en/features/conversations#goal) for a workspace conversation. For example, set the goal to “Reconcile the monthly reports from all branches” and specify what counts as done: cover every branch, cite the source of each discrepancy and flag missing data separately.

- **Goal reminders and working memory.** The engine stores the goal, completion criteria and to-do list outside the chat history. It periodically brings them back to the model’s attention, even after the conversation has been compressed.
- **Repetition and stagnation checks.** When the agent repeats a tool call with the same arguments or keeps hitting the same kind of error, the engine reports what repeated and whether the result changed. The model can then try another approach. Detection runs locally, without a separate review model.
- **Unfinished work.** When the model tries to finish, the engine checks for an active goal or new or changed unfinished tasks. It can prompt the model to check what remains, such as two branches still missing from an otherwise complete report.
- **Open-source models and tool-call formats.** Feedback on malformed arguments helps models correct tool calls. Unfinished-work checks help models that tend to stop early. Native tool calling is the default. Integrators can also select XML or JSON for models without a native tool interface. You don't need to pick a format in chat.
- **Multimodal input.** With a compatible model, the agent can match frames from a screen recording to sounds, such as an alert that plays before an error appears. See [Analyze recordings](/en/features/image-input#media).

### Feature comparison {#feature-matrix}

| Feature | Halo SDK | Claude Code | Codex | DeepSeek dsh |
|---|---|---|---|---|
| Workspace conversation [goals](/en/features/conversations#goal) | Yes | No | No | No |
| [Load-balancing groups](/en/features/load-balancing) | Yes | Yes | No | Yes |
| Claude Code CLI-delegated sign-in | No | Yes | No | No |
| Write protection for [memory](/en/features/memory) | Yes | Yes | No | No |
| Requests to Digital Humans from colleagues on other computers or restricted guests | Allowed | Allowed | Refused | Refused |
| **Continue in client** for IM sessions | Yes | Yes | Hidden | Hidden |
| Stop a reply | Stops this turn | Stops this turn | Stops this turn | Ends the engine session |

- **Memory and permissions:** Halo SDK and Claude Code lock writes to memory files and enforce read-only boundaries. Codex and dsh lack the same permission controls, so Halo won't run the restricted requests above on them. See [Teams across computers](/en/digital-humans/cross-computer-teams) and [Owner and guest permissions](/en/digital-humans/permissions).
- **Continue in client** copies a Digital Human's IM session to a new desktop conversation. It requires an engine that can copy a session.
- **DeepSeek dsh** has no multiple-choice question cards and can't exclude individual MCP tools. To disable a tool, turn off the entire [MCP server](/en/features/mcp).
- Engines offer different [slash commands](/en/features/conversations#slash-menu) and [Deep Thinking](/en/features/models#deep-thinking) levels. Reading images also depends on the model.

## Halo SDK and Claude Code benchmarks {#benchmarks}

**The two engines achieved similar success rates** on two task benchmarks using the same model. In a separate concurrency test, **Halo SDK started faster and used less memory**. The Halo team measured earlier SDK builds. These are not official leaderboard scores or measurements of the current Rust core.

### Startup and memory under concurrency {#runtime}

With 32 concurrent sessions, the model server received the first request from every session in **381 ms** with Halo Worker and **4,708 ms** with Claude Code. Sampled peak memory (summed process-tree RSS) was **235 MiB** and **10,707 MiB**, respectively.

![Cold startup, memory, warm turns and CPU time for 1, 8 and 32 concurrent sessions](/images/features/agent-engines/runtime-comparison.png)

The test used an Apple M4 Pro with 24 GiB of memory, a local simulated model server and Claude Code 2.1.233. The chart shows medians of five runs with a text workload. RSS can count shared memory more than once. Startup time measures neither model inference nor time to finish a task.

### Resolving software issues · SWE-bench Verified {#swe-bench}

Both engines used GLM-5.3-Flash. The top-right chart compares the same 442 issues with valid results for both engines. Each resolved **351 issues (79.4%)**. The top-left chart covers different sets of issues, so those percentages aren't a head-to-head comparison.

![SWE-bench Verified results across available and matched tasks, with overlap in resolved issues](/images/features/agent-engines/swe-bench-verified.png)

### Complex terminal tasks · Terminal-Bench 2.1 {#terminal-bench}

Both engines used GLM-5.3-Flash again. Network, environment or grading constraints excluded 21 of 89 tasks for both engines. Each ran the remaining 68 tasks three times, counting all three rounds rather than the best result. Halo SDK passed **144/204 (70.6%)** and Claude Code passed **145/204 (71.1%)**, a difference of one successful attempt.

![Terminal-Bench 2.1 overall results, individual rounds and consistency across attempts](/images/features/agent-engines/terminal-bench-2.1.png)

<!-- public:start -->
[Evaluation methods and results](https://github.com/openkursar/hello-halo/blob/main/src/sdk/halo-sdk/README.md#performance-and-evaluations) · [Runtime benchmark report](https://github.com/openkursar/hello-halo/blob/main/src/sdk/halo-sdk/docs/benchmarks/runtime.md)
<!-- public:end -->

## When to switch {#when-to-switch}

If just one task needs a different engine, change that conversation alone. Change the default when you want new chats to use it too. If you run into compatibility problems or high memory use, compare the same model in a new Halo SDK chat.

## Coming from Claude Code {#claude-code-compatibility}

Claude Code reads `CLAUDE.md` and `.claude/` settings in your workspace and user settings from the Claude config directory. **Settings › Advanced › Claude Code compatibility › Config Directory** defaults to Halo's own directory, not `~/.claude`. Connecting an installation and sharing configuration are separate decisions. See [Coming from Claude Code](/en/guide/from-claude-code).

## Next steps {#next-steps}

- [Models and accounts](/en/features/models): choose a model and reasoning level.
- [Settings reference](/en/features/settings#agent-engine): other advanced settings.
- [Multi-model collaboration](/en/features/multi-model): give subtasks different models without switching engines.
