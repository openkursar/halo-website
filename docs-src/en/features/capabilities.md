---
title: "Built-in capabilities and permissions"
description: Ask Halo to use a browser or terminal, read scans and manage workspaces. Check permissions for Digital Humans and external tools.
type: explanation
audience: [office]
since: "3.0"
related: [features/conversations, features/operate-halo, features/skills, digital-humans/capabilities]
---

# Built-in capabilities

In a workspace conversation, start with the result you want. Try “Download this month’s statement from the supplier’s website into this workspace. Compare it with last month’s spreadsheet and list the differences.” Halo can use the browser and file tools as needed. You don’t have to pick them first.

<!-- public:start -->
See [AI desktop agent](/en/seo/ai-desktop-agent) for more examples of what Halo can do on your computer.
<!-- public:end -->

## Where to look {#where}

Click **+ › Capabilities** in the composer. “AI will automatically use these when needed” means the rows describe what’s available. There’s no switch to turn on. While the AI is replying, **+** shows only capabilities. In a Digital Human chat, check [that Digital Human’s settings](#digital-humans) instead.

![The composer’s plus menu lists capabilities the AI can use automatically](/images/features/capabilities/plus-panel.en.webp)

## What you can ask Halo to do {#switches}

### Web Control {#web-control}

[AI Browser](/en/features/ai-browser) can open sites, click, fill in forms, take screenshots and download files. If a site needs a login, sign in inside Halo’s browser and ask the AI to continue. Even with [Remote Access](/en/features/remote-access), pages open on the computer running Halo.

### Team Collaboration {#team-collaboration}

“Review these three bids separately, then compare prices and delivery dates against the same checklist.” The AI can bring in temporary collaborators to work in parallel. Ask it to save the group as a [Digital Human team](/en/digital-humans/collaboration) if you want to work with them again.

### AI Terminal {#ai-terminal}

On macOS, Windows and Linux x64, you and the AI can share an [interactive terminal](/en/features/ai-terminal). Try “Open an SSH session to the test server. I’ll sign in, then you can check the latest error logs.” Type the password in the terminal, not in chat.

### Text Recognition {#text-recognition}

“Make a table of dates and amounts from these receipt screenshots. Flag anything you’re unsure about.” [Text Recognition](/en/features/image-input#text-recognition) extracts English and Simplified Chinese text locally. It doesn’t interpret charts. Recognition itself uses no model tokens; text sent to the model still counts toward its context.

### Operate Halo {#operate-halo}

“Rename this chat ‘Quarterly reconciliation’ and find out why the accounting assistant’s last run stopped. Don’t change any settings yet.” [Operate Halo](/en/features/operate-halo) can manage workspaces across this installation, Digital Humans, teams, knowledge bases and some settings. Name the target precisely: actions such as deletion may run without a confirmation dialog.

If the list includes **Email**, you can also [check mail and calendars](/en/features/email) once you have a mailbox connected. Otherwise, use a Digital Human with email access.

## Defaults and when changes apply {#defaults}

Workspace conversations automatically get the built-in capabilities supported by your environment. The default engine, [Halo SDK](/en/features/agent-engines), can look up tools as a task calls for them. Loading on demand doesn’t disable a tool. To restrict an external service, manage its permissions under [MCP connections](/en/features/mcp#tool-switches).

## What if the AI asks me to turn something on? {#ask}

If **+ › Capabilities** lists descriptions without switches, say “Check the tools you have now and continue if you can. Tell me what’s missing if you can’t.” For a missing terminal, check the computer running Halo supports it. For a website, check which account is signed in inside AI Browser.

## Other built-in tools {#built-in-tools}

Alongside file and command tools, ordinary conversations can search the web, look up [Halo’s official guides](/en/developers/docs-for-ai), [manage Digital Humans](/en/digital-humans/create) and [read or message other conversations in the workspace](/en/features/cross-conversation). None of these requires a Store install.

### Manage some built-in tools in Settings {#built-in-mcp-extensions}

On desktop, **Settings › Advanced › Built-in MCP Extensions** has the following separate switches. They’re on by default. Changes apply to new sessions without interrupting work in progress.

| Switch | What it controls |
|---|---|
| **Digital Humans** | Dedicated Digital Human management tools, separate from Operate Halo |
| **Cross-Conversation Interop** | List, read and message other conversations in this workspace |
| **Cross-Conversation Sending** | With the previous option on, turn this off to keep reading but stop sending |

For **Plan Mode**, **Git Worktree**, **Scheduled Tasks** and **Notebook Editing** in the same panel, see the [Settings reference](/en/features/settings).

## Where do I set a Digital Human’s capabilities? {#digital-humans}

Open **Digital Humans**, select one and go to **Capabilities and settings › Model & Capabilities**. Set AI Browser, AI Terminal, Conversation Collaboration, Email and IM Push separately. Expand **Other: web search, memory, operate Halo** to toggle Web Search. Memory and Operate Halo show **Built-in · always on**. IM guests and requests from other computers never get Operate Halo. See [Capabilities and settings](/en/digital-humans/capabilities).

## What’s in the Capability library? {#capability-library}

Use **Digital Humans › Capability library** to manage resources you add:

- For a repeatable process, such as preparing a weekly report, use a [skill](/en/features/skills).
- To use tools from an external service, connect an [MCP server](/en/features/mcp).
- For programs that run locally, see [CLI tools](/en/features/cli-tools).

## Next steps {#next-steps}

- [Let the AI operate Halo](/en/features/operate-halo): what it can change and what you enter yourself
- [AI Browser](/en/features/ai-browser): sign in to a website and hand it back to the AI
- [Tool permissions](/en/advanced/security#tool-permissions): when tools run without asking for confirmation
