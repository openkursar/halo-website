---
title: "A tour of Halo: rail, conversations and tasks"
description: "Learn the Halo window: the six entries on the left rail, the conversation view, composer buttons, the More menu, the task panel, search and Settings."
type: explanation
audience: [beginner]
related: [getting-started/first-chat, features/spaces, features/capabilities]
---

# A tour of Halo

Can't find something? You can also just ask Halo, for example "Where do I open the knowledge base?". Below, everything is described by where it is on screen.

![The Halo window: a column of icons on the far left, then the conversation list, the conversation and message box in the middle, and the files panel on the right](/images/getting-started/app-tour/overview.en.webp)

## The left rail {#nav-rail}

The column of icons on the far left. The top four are the main places; the bottom two are tasks and settings. The icons have no text; hover over one to see its name.

| Entry | What it's for |
|---|---|
| **Conversation** | Talk to Halo and give it tasks. It opens your most recently used workspace; the first time, that's the Halo Workspace |
| **Digital Humans** (hover shows "Digital Humans · Extensions") | AI members that stay on duty. The page has three tabs: **My Digital Humans**, **Teams** and **Capability library** (skills, MCP connections and command-line tools) |
| **Knowledge Base** | Import your documents so the AI can cite them in answers |
| **Store** (hover shows "Explore · Store") | Install Digital Humans and skills that others have made |
| **Tasks** (bottom) | Opens the task panel. The number on the icon counts tasks that are running or need you |
| **Settings** (bottom) | All settings |

## The conversation view {#conversation-view}

Click **Conversation**. From left to right there are four areas:

1. **Conversation list**: **New** at the top. Depending on your workspace, you may see **Pinned**, **Categories**, **Teams**, **Digital Humans** and **Conversations**. Look under **Conversations** for tasks you gave Halo directly. Each conversation's **⋯** menu has **Rename** and **Delete**. Deleting an ordinary conversation doesn't ask for confirmation, so be sure first.
2. **Conversation**: your messages and Halo's, including its thinking, the tools it uses and its task plans. The message box is at the bottom.
3. **Canvas**: appears on the right when you preview a file or open the browser or a terminal. You can maximize it or close it.
4. **Workspace resources**: the far right, with **Files**, **Digital Humans**, **Skill** and **MCP** tabs. It opens by itself when Halo writes a file.

Along the top:

- On the left, **Workspace** › the current workspace's name. Click the name to switch workspaces; the menu also has **New Workspace** and **Manage workspaces**.
- In the middle, the current conversation's title.
- On the right, **Search**, a folder icon that opens or closes workspace resources, and **More**.

## Composer buttons {#composer}

| Button | What it does |
|---|---|
| **＋** (Add files, context and capabilities) | **Add**: attach files and folders in the desktop app, or upload files from a remote device. **Context**: set a goal, reference a conversation or chat with a Digital Human. **Capabilities**: see what Halo can use as needed |
| **Knowledge** | Load knowledge bases into this conversation |
| The model name (next to Send) | Change this conversation's model and its "Deep Thinking" level |
| Send / Stop | Turns into a red square while a reply runs; click it or press <kbd>Esc</kbd> to stop |

Type `@` in the message box to pick Digital Humans, files and conversations, or `/` for skills and commands.

**Only seeing Capabilities under ＋?** While Halo is replying, that’s the only section shown. Add and Context return when the reply finishes.

**Working across several messages?** In a regular conversation, click **＋ › Context › Set a goal**, describe what the finished work should include and send it. The goal stays above the message box, where you can edit it. For a quick correction, just send another message.

**Looking for a switch?** Items marked “AI will automatically use these when needed”, such as Web Control, Text Recognition and Operate Halo, don’t need a switch. To check prices on a page, for example, send the URL and the items to check. See [Capabilities](/en/features/capabilities).

**Need a different engine?** Fresh installations use Halo SDK by default. The model generates answers; the engine coordinates the work. In an existing regular conversation, click the model name and expand **Advanced** to see the [conversation engine](/en/features/agent-engines).

## The More menu {#more-menu}

Click **More** (⋯) at the top right:

- **Open browser**: opens the built-in AI Browser window. Desktop app only.
- **Open terminal**: opens a terminal in the current workspace's folder. Available on macOS, Windows and Linux x64.
- **Changes**: review, stage and commit Git changes. Shortcut <kbd>⌃</kbd> <kbd>⇧</kbd> <kbd>G</kbd> (macOS) / <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>G</kbd> (Windows, Linux).

![The More menu at the top right, open: Open browser, Open terminal and Changes](/images/getting-started/app-tour/more-menu.en.webp)

## The task panel {#task-panel}

Click **Tasks** at the bottom of the rail to open the task panel next to it. It has three groups:

- **Needs you**: questions waiting for your answer, tasks that failed, finished results you haven't looked at, and teams waiting for your decision.
- **Running**: conversations that are replying, and Digital Humans that are running or queued.
- **Pinned**: conversations you pinned.

Click an item to go there. A Digital Human waiting for an answer opens right at its question; answer it there. More in [The task panel](/en/features/tasks).

![The task panel: one Digital Human waiting for your answer under Needs you, and one running under Running](/images/getting-started/app-tour/task-panel.en.webp)

## Search {#search}

Press <kbd>⌘</kbd> <kbd>K</kbd> (macOS) / <kbd>Ctrl</kbd> <kbd>K</kbd> (Windows, Linux), or click **Search** at the top right, to:

- search conversations, files, tasks, knowledge bases and Digital Humans;
- run **Quick actions**: New Conversation, New Digital Human, Switch Workspace, Open Knowledge Base, Open Settings.

![The search window: the search box and All workspaces at the top, then five quick actions and recent conversations](/images/getting-started/app-tour/search.en.webp)

To search only the current conversation, press <kbd>⌘</kbd> <kbd>F</kbd> / <kbd>Ctrl</kbd> <kbd>F</kbd> in the desktop app. The conversation list has no search box of its own; use this search to find older conversations.

## Workspaces {#workspaces}

The **Halo Workspace** is the built-in default: it works without choosing a folder and suits everyday questions and one-off tasks. For a real project, create a workspace linked to the project folder, so its files, conversations and memory stay separate. More in [Workspaces](/en/features/spaces).

## Settings {#settings}

Click **Settings** at the bottom of the rail. The sections on the left are: AI Model, Message Channels, App Store, Appearance, System, Advanced, Remote Access, Recommend Halo and About. When you connect to the desktop app remotely, System, Advanced and Remote Access are hidden. The web client for Halo Server includes some Advanced settings. Each setting is explained in the [Settings reference](/en/features/settings).

## After you close the window {#closing}

On macOS and Windows, closing the window only sends Halo to the background, and Digital Humans, schedules and Remote Access keep working. On Linux, closing the window quits Halo. To keep Digital Humans on duty, see [Keep Digital Humans running](/en/digital-humans/keep-running).

## On a phone or in a browser {#narrow}

In the Android app, or when you open Halo remotely in a phone browser, the screen is narrow: the left rail becomes a **Navigate** button at the top, and the top-right buttons move into **More**. To connect from your phone, see [Halo on your phone](/en/features/mobile).

## Next steps {#next-steps}

- [Workspaces](/en/features/spaces): give a project its own workspace.
- [Digital Humans overview](/en/digital-humans/overview): what AI members on duty can do for you.
- [Capabilities](/en/features/capabilities): what Web Control, AI Terminal and Operate Halo can do.
- [Glossary](/en/guide/glossary): what workspace, Digital Human, skill, knowledge base and other terms mean.
