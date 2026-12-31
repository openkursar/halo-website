---
title: "Capabilities and settings: each group explained"
description: "Each group of a Halo Digital Human's Capabilities and settings tab: identity, trigger, parameters, model and capabilities, tools, messages, advanced, YAML."
type: reference
audience: [office]
related: [digital-humans/create, digital-humans/triggers, digital-humans/manage, digital-humans/channels]
---

# Capabilities and settings

Open a Digital Human and switch to **Capabilities and settings**. The menu on the left lists the groups and doubles as a status board: unsaved changes, empty required fields and the schedule. At the top right you can switch between **Settings** and **YAML**.

After you change something that affects chats, **Quick restart** appears at the top. It deletes no data, but it stops any work in progress so that chats pick up the new settings.

## Identity & Instructions {#identity}

| Setting | What it does |
|---|---|
| **Name**, **Description** | Shown in the directory and in teams; teammates read the description when they hand out work |
| **System Prompt** | Its job description: what to do each time, how, and when to ask you. For long ones, click **Expand editor** |

Click **Save** when you're done, or **Reset** to discard changes.

## Trigger {#trigger}

| Setting | What it does |
|---|---|
| **Scheduled Execution** | Runs it on an interval or at set times; see [Schedules](/en/digital-humans/triggers#schedule) |
| Only on mainland China working days | Skips public holidays; see [Run only on mainland China working days](/en/digital-humans/triggers#working-days) |
| **HTTP Trigger** | Copy a command that lets another program start it; see [HTTP trigger](/en/digital-humans/triggers#http-trigger) |
| **Reminders** | Reminders set in its chats; cancel them here. See [Reminders](/en/digital-humans/reminders) |

With no schedule, the summary reads "Manual / IM trigger".

## Runtime Parameters {#runtime-parameters}

This group appears only when the Digital Human declares settings (for example, one from the Store that needs keywords to watch). It reads these values on every run. Empty required ones don't stop it; it just works without that information.

## Model & Capabilities {#model-and-capabilities}

### Model {#model}

The default is **Follow global**. Choose a specific model or a [load-balancing group](/en/features/load-balancing) compatible with the [engine](#engine). For a group, Halo picks an account for each request. Click **Reset to global** to go back. Removing the selected account also restores the global choice.

### Capabilities {#capabilities}

| Switch | Default | What it does |
|---|---|---|
| **AI Browser** | On | Opens web pages, clicks and fills in forms; see [AI Browser](/en/features/ai-browser) |
| **AI Terminal** | On | Runs commands in a terminal; works only on macOS and Windows |
| **Web Search** | On | Expand **Other: web search, memory, operate Halo** to switch off built-in search. If you also want to prevent browsing, check the browser and external tools separately. |
| **Conversation Collaboration** | Off | Reads other conversations in the same workspace and can message them; it acts in those conversations with full authority, so turn it on only for Digital Humans you trust |
| **Email** | On | Reads, sends and organizes mail and checks the calendar; set up the mailbox under **Settings › Message Channels** first. See [Email and calendar](/en/features/email) |
| **IM Push** | On | Messages the bot's contacts on its own; connect a bot first. See [Notifications and proactive push](/en/digital-humans/notifications) |

Expand **Other: web search, memory, operate Halo** to see two built-in capabilities that stay on. **Memory** has no switch here; **Advanced › Memory** controls whether the Digital Human reads and writes it. [Operate Halo](/en/features/operate-halo) lets a Digital Human check its teams and tasks and manage workspaces, Digital Humans and knowledge bases at your request. It's unavailable to bot guests and requests from other computers.

If a switch is on but its channel is missing (for example **Email** with no mailbox set up), click the yellow note below it to go to settings.

![Model & Capabilities with individual switches and the other built-in capabilities expanded](/images/digital-humans/capabilities/model-capabilities.en.webp)

## Tools & Resources {#tools-and-resources}

| Part | What it does |
|---|---|
| **MCP Tools** | The connections it declares and their status. You can **Enable for this digital human** or **Disable for this digital human** (affects only this one), **Add dependency**, **Browse MCP store**, **New connection** and **Test connection** |
| **Available Skills** | The workspace's and global skills. **Choose existing**, **New skill**, **Import** or **Browse skill store**; changes affect the other Digital Humans in the same scope |
| **Knowledge** | Tick the knowledge bases it may read, or **Add knowledge** and **Manage** |
| **Required Logins** | The websites it uses; click one to open it in Halo's browser and sign in |

The rule: chats inherit the workspace's connections (except ones explicitly disabled), while independent runs use only the connections it declares. If a declared connection isn't usable, that run shows **Not started**; see [A run shows "Not started"](/en/troubleshooting/digital-humans#not-started).

## Messages & Notifications {#messages-and-notifications}

| Part | What it does |
|---|---|
| **System Notifications** | **Important** (the default: milestones, questions and outputs), **All** (every run result) or **None** |
| **Message Channels** | The notification channels that are set up; the Digital Human decides when to send what |
| **Reachable Contacts** | Rename or remove a chat, or tick **Send scheduled task results here**. Manual runs can also send results. [Untick recipients](/en/digital-humans/notifications#auto-sync) to stop forwarding; turning off IM Push alone isn't enough. |
| **Bot Access** | **Scan to add a bot**, **Bind an existing bot** or **Unbind**; see [Message channels overview](/en/digital-humans/channels#binding) |

![The Messages & Notifications group: System Notifications set to Important, Message Channels listing Email, WeCom, DingTalk, Feishu and Webhook as not configured, then Reachable Contacts and Bot Access](/images/digital-humans/capabilities/messages-notifications.en.webp)

## Advanced {#advanced}

### Choose an engine for this Digital Human {#engine}

The model generates answers. The engine runs the work. Under **Advanced › AI Agent Engine**, choose what runs this Digital Human's chats, team assignments and scheduled tasks.

- **Default for new sessions** applies the current default to new chats and tasks. Existing conversations keep their engine. Halo SDK uses fewer resources when several Digital Humans work at once.
- **Pick a specific engine.** After you confirm **Change engine**, work in progress finishes on the current engine. The new engine takes over on the next idle turn with the conversation history, not the previous engine's internal execution state.
- **Can't select an engine?** Check account compatibility. Codex can't use a [load-balancing group](/en/features/load-balancing); choose a single account or a different engine. If an engine can't enforce team or guest restrictions, Halo refuses requests that need those safeguards rather than relaxing permissions.

| Part | What it does |
|---|---|
| **Upgrades** | Every Digital Human has it, but it only does something for ones installed from the Store. **Upgrade strategy** can be **Auto (silent patch/minor)** (the default; major versions ask first), **Notify only** or **Manual**; you can also click **Check for upgrades** |
| **App Spec** | Type, version, triggers, the workspace folder, and where its memory files are |
| **Memory** | Turning it off stops reads and writes but keeps existing memory. Adjust **Automatic consolidation** and **Consolidation cadence** here. **Use workspace memory** adds read-only access to workspace memory. |
| **Runtime Control** | **Restart Agent**: reloads the prompt and settings; chat history is kept. It does the same as **⋮ › Restart agent** at the top right of the page |
| **Danger zone** | **Clear Memory** (deletes its memory and run transcripts; Work activity entries stay), **Uninstall**, **Clear all conversations** (memory and reminders are kept) |

## YAML {#yaml}

The **YAML** tab edits the whole Digital Human definition; click **Save** when done, or **Reset** or **Export**. Its type can't be changed. Settings the visual editor can't handle (such as complex time rules, file-change and webhook triggers) are edited here. For the fields, see the [Digital Human spec reference](/en/developers/digital-humans/spec).

## Next steps {#next-steps}

- [Schedules and triggers](/en/digital-humans/triggers): have it start on time.
- [Runs and management](/en/digital-humans/manage): see what it did and answer its questions.
