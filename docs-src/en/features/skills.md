---
title: "Skills: install and use reusable AI skills in Halo"
description: Halo skills are reusable instructions the AI follows. Install them from the Store or add your own, then let the AI pick them or call one with /name.
type: how-to
audience: [office]
related: [features/mcp, features/office-documents, digital-humans/store]
---

# Skills

::: say
> Install the code-commit skill from the store

Halo installs the skill with that name from the Store, into the current workspace by default. To make it available in every workspace, add "install it globally". Once installed, it shows up under **Digital Humans › Capability library › Skills**.

**Prerequisite**: the Store must have a skill with that name. If you are not sure of the name, search **Store › Skill** first.
:::

## What a skill is {#what-is-a-skill}

A Halo skill is a folder with a `SKILL.md` file in it. The file holds the steps, rules and examples the AI follows for one kind of task. Think of it as a work instruction for the AI: you write it once, and the AI does the task the same way every time.

You can use a skill in two ways:

- **The AI picks it**: the AI reads each skill's description and loads a skill by itself when the task calls for it. You don't have to name it.
- **You call it**: type `/command-name` in the composer, for example `/weekly-report`.

A minimal skill looks like this:

```
weekly-report/          ← the folder name is the command: /weekly-report
└── SKILL.md
```

```markdown
---
name: weekly-report
description: Use when the user asks for a weekly report or a summary of this week's work
---

1. Group items under "Done this week", "In progress" and "Next week"
2. Give each item its result and owner
3. List the issues that need someone's help at the end
```

Typical uses for skills:

| Skill | Purpose |
|---|---|
| `weekly-report` | Write the weekly report in a fixed format |
| `meeting-notes` | Turn meeting notes into minutes and action items |
| `write-prd` | Write a product requirements document from your team's template |
| `code-review` | Review code against your team's rules |

::: tip
The more specific `SKILL.md` is, the more accurately the AI works. Include examples, constraints and the output format. Every field, multi-file skills and packaging are covered in [Writing skills](/en/developers/skills).
:::

## Use a skill {#use}

- **Let the AI choose**: just describe the task, for example "Write this week's report". A skill whose description matches is loaded automatically.
- **Call it with `/`**: type `/` in the composer. The menu lists the available skills and the engine's own commands. Use <kbd>↑</kbd> <kbd>↓</kbd> to move, <kbd>Enter</kbd> to select and <kbd>Esc</kbd> to close.
- **Start from the skill card**: in the skill detail, click **Use**. The composer is filled with `/command-name `; add your request and send.

The menu depends on your [agent engine](/en/features/agent-engines). To start without the current chat’s context, choose **More › Use in a new conversation** in the skill details. See [Commands and shortcuts](/en/features/commands).

## Where you manage skills {#manage}

Every installed skill is in **Digital Humans › Capability library › Skills**: a card wall covering global skills and every workspace.

| Control | What it does |
|---|---|
| **Search Skills** | Find skills by name and description |
| Scope filter | **All workspaces**, **Global**, or one workspace |
| Source filter | **My skills**, **Digital human skills**, **Built-in skills** (includes Office document skills) |
| Card buttons | Power icon **Enable** / **Disable**; **Update to v…** when the Store has a newer version |
| **More** menu | **Open skill folder** (desktop only), **Move to workspace**, **Delete** |
| Top buttons | **Manual Add Skill**, **Install from Marketplace** |

Click a card to open the skill detail, which shows the **Skill Instructions** (the rendered `SKILL.md`). Click **Edit** to change them and save. **Save custom copy** saves a copy under a new **Command name**; the original stays unchanged, and the copy no longer receives Store updates. A command name may contain only lowercase letters, numbers and hyphens.

Under **All workspaces**, click **Load skills** for each workspace you want to search. Only loaded workspaces are searched. Global skills appear once. To see why a project used an old template, select that workspace, search for `weekly-report` and expand **Other versions** in the details. Check the scope before editing: changes affect other chats and Digital Humans using that copy.

### Disable, delete or restore a skill {#disable-uninstall}

**Disable** keeps the files in place. Click **Enable** to bring the skill back. If you disable a workspace copy, an enabled global copy with the same name can take over.

To remove a skill, choose **More › Delete** on the card and review the confirmation. The skill and its supporting files move to the Trash or Recycle Bin. For a link, only the link is removed. If the folder is already missing, only its entry is removed. Look under **Previously removed skills** for records from older versions.

### Skills you put on disk yourself {#unmanaged}

Place an existing skill in a [skill directory](#scope). On desktop, **More › Open skill folder** shows the actual files. Halo preserves local edits to Store and built-in skills. To keep both the original and a customized version, save a copy with a different command name such as `weekly-report-short`.

## Install from the Store {#install-from-store}

The Store collects ready-made skills from several sources.

1. Click **Store** in the nav rail and open the **Skill** tab. Or click **Install from Marketplace** in **Digital Humans › Capability library › Skills**, which opens the Store's skill list directly.
2. Search or browse by category, and open a skill's detail. The detail shows the skill's documentation and its dependencies.
3. Click **Add**.
4. Under **Install to**, choose **Global (all workspaces)** or a workspace, then click **Install**. Skills with several files show download progress.
5. The card changes to **Added**, and the detail shows **Use**.

Installing and updating need a network connection; offline, the button reads **Offline**. Installing a skill on its own doesn't install the other skills it declares (see [Skill dependencies](#dependencies)). Browsing, updates and Store sources are covered in [Store](/en/digital-humans/store).

## Add your own skill {#add-skill}

In **Digital Humans › Capability library › Skills**, click **Manual Add Skill** to open the Add Skill dialog. It has three modes:

| Mode | Use it to | What to fill in |
|---|---|---|
| **Visual** | Write a simple skill from scratch | **Skill Name** (required), **Description** (when the AI should use it) and **Instructions**. The command name is derived from the name; click the pencil icon to change it. Allowed characters: `a-z`, `0-9` and `-` |
| **Markdown** | Write the complete `SKILL.md` | The `name` and `description` at the top of the file are required |
| **Import** | Bring in a skill you already have | Drop it in, or click **Browse skill folder...**; see the table below |

What **Import** accepts:

| You import | Requirement |
|---|---|
| **Single .md file** | Treated as a one-file skill and renamed `SKILL.md` |
| **Skill folder** | Must have `SKILL.md` at its root |
| **.zip archive** | Files at the root of the archive or inside one single folder; 10 MB at most |

Finally, under **Install to**, choose **Global (all spaces)**, the Halo Workspace or any workspace (the current workspace is the default), and save. To stop halfway, click **Close and keep draft**; your draft is still there next time.

The Add Skill dialog works in the desktop app and in the web client.

::: tip
You can also describe how you do a task and say "turn this into a skill and install it". Halo writes the `SKILL.md` and installs it.
:::

Import creates an independent copy. Later changes to the source don’t sync. The limits are 10 MB and 2,000 files. If a name is taken, change the command name to keep both versions or edit the original in the library.

### Reuse Claude Code skills {#claude-code}

Halo also looks in `.claude/skills/` under your home and workspace directories. Check the library before importing. For a one-time migration on desktop, use **Settings › Advanced › Claude Code compatibility › Migrate Skills from Claude CLI**.

To use instructions and commands from enabled Claude Code plugins, turn on **Plugin skills** in the same section and start a new Halo SDK conversation. Plugin instructions are read-only. Claude Code hooks, shell substitutions and plugin files don’t carry over. See [Coming from Claude Code or Codex](/en/guide/from-claude-code).

## Global and workspace skills {#scope}

Every skill is either global or belongs to one [workspace](/en/features/spaces).

| | Global skill | Workspace skill |
|---|---|---|
| Who can use it | Conversations and Digital Humans in every workspace | Only conversations and Digital Humans in that workspace |
| New skill location | `~/.agents/skills/weekly-report/SKILL.md` | `.agents/skills/weekly-report/SKILL.md` under the workspace root |

- **The workspace wins on a name clash**: when a workspace skill and a global skill have the same folder name (which is the command name), that workspace uses its own version. The command name counts, not the display name.
- **Change the scope later**: on the card, open **More › Move to workspace** and pick **Global (all workspaces)** or a workspace.
- Moving a skill takes its supporting files with it. To keep it in both places, [copy it](#copy). See [Where Halo keeps your data](/en/advanced/config-paths).

## Export a skill {#export}

<Badge type="info" text="Desktop only" />

To send a skill to a colleague, export it as a `.zip`:

1. Open the skill detail and click **Share**.
2. Click **Export** ("Save a package file you can share by hand") and choose where to save it.
3. "Saved to" followed by the file path means the export is done. The archive holds the skill's whole folder, with `SKILL.md` at the root.

Your colleague installs it with **Import** in the [Add Skill dialog](#add-skill). Export is not available in the web client or the Android app. To publish to the Store instead, click **Share to Store** in the same dialog; see [Publishing to the Store](/en/developers/store-publishing).

## Copy an existing skill into a workspace {#copy}

If another workspace has a skill you want here, copy it into the current workspace:

1. Open a Digital Human in the destination workspace and go to **Capabilities and settings › Tools & Resources › Skills**.
2. Click **Choose existing**, select the **Source workspace** and search for the skill.
3. Click **Copy to this workspace**. The original stays unchanged and the copy is shared in this workspace. If it’s already in scope, check whether it’s disabled or overridden.

## Built-in Office document skills {#office-skills}

Halo ships four global skills, `docx` (Word), `xlsx` (Excel), `pptx` (PowerPoint) and `pdf`, plus the diagnostic `office-runtime-check`. They run in a runtime that comes with Halo, so you don't install Office, Node.js or npm.

- Say "Make me a slide deck" and the AI picks `pptx` by itself. You can also call `/docx`, `/xlsx`, `/pptx` or `/pdf`.
- In the Capability library, choose **Global** and filter by **Built-in skills**. Disable a skill temporarily and enable it when you need it again.

What they can do and their limits are in [Office documents](/en/features/office-documents).

## How Digital Humans use skills {#digital-humans}

[Digital Humans](/en/digital-humans/overview) can use all skills installed in their workspace and globally. A skill is not private to one Digital Human: the Digital Humans and conversations in a workspace share one set of skills.

Search or refresh the list under **Capabilities and settings › Tools & Resources › Skills**. You can **Choose existing**, create a **New skill** or **Import** one. To get the same format on each run, specify the skill and its inputs in the Digital Human’s instructions. See [Capabilities and settings](/en/digital-humans/capabilities).

## Which skills guests can use {#guests}

When you talk to a Digital Human yourself, every available skill works. When someone else reaches it through a WeCom or Feishu bot (a guest), or a teammate on another computer borrows it, skills are allowed one at a time:

1. Open the bot's **Guest Permissions** and turn on **Guest Access**.
2. In the **Skills** group of **Guest Allowed Tools**, turn on only the skills guests should use. All are off by default.

Allowing a skill does not allow what it does. A skill may read its own folder; running commands, changing files or sending email still depend on the other switches on the same page. If a skill pre-approves more tools than those switches allow, it does not run. The Office document skills, for example, must run commands to create files, so guests can't use them by default.

Full guest permissions are in [Owner and guest permissions](/en/digital-humans/permissions); teammates' permissions are in [Teams across computers](/en/digital-humans/cross-computer-teams).

## See the skills a conversation can use {#workspace-resources}

In a conversation, click **Open workspace resources** in the header and switch to the **Skill** tab. It lists every skill this workspace can use: its workspace skills plus the global skills that are not overridden.

- Each row is marked **Global** or **This workspace**.
- Click a row to view the skill details or open its `SKILL.md` in the canvas.
- Hover and click **Use** to put `/command-name ` in the composer, with the skill's description shown.

With no skills, the tab says "No skills available yet." The rail's other tabs are covered in [Files and the canvas](/en/features/files-and-canvas).

## Skill dependencies {#dependencies}

A skill can declare the [MCP connections](/en/features/mcp) and other skills it needs:

- When you install a Digital Human from the Store, the skills it declares are installed with it; if one of them fails, the whole install is rolled back. Installing a skill on its own doesn't install the other skills it declares; add them yourself. Dependencies of dependencies are not followed.
- Add and test missing MCP connections in the Capability library. For scheduled runs, check the Digital Human’s MCP dependencies too.
- When you publish to the Store, Halo checks that the dependencies can be found.

How to declare dependencies is in [Writing skills](/en/developers/skills#dependencies).

## Troubleshooting {#troubleshooting}

### My skill is not in the / menu

- Check that the skill is enabled and that its scope includes this workspace: look for it under **Open workspace resources › Skill**.
- Click **Use** in the skill details to put the command straight into the composer, or say “Use the weekly-report skill.”

### A skill with this name already exists

Nothing has been overwritten. Enter a new command name and click **Save as new skill** to keep both. **Replace existing** is offered only for a single editable personal skill that isn’t a link.

### "Unsupported file type. Drop a .md file, a .zip archive, or a skill folder."

Import accepts only a `.md` file, a `.zip` archive or a folder with `SKILL.md`. An archive can be 10 MB at most.

### I can't find Export or open the skill folder in the web client

Exporting a `.zip` and **Open skill folder** work only in the desktop app. The web client says "Open in the desktop client to reveal a skill folder."

### Halo says the skill was not found in the store

Halo looks the skill up in the Store by name, so the name has to match. Search **Store › Skill** to make sure the skill exists; when you find it, clicking **Add** in its detail is the most direct way to install it.

### Two skills have the same name

Select the workspace and check the sources under **Other versions**. A workspace copy normally overrides a global copy. For two conflicting copies in the same scope, rename or disable one. For invalid instructions, check the header of `SKILL.md`, save it and refresh.

## Next steps {#next-steps}

- [MCP servers](/en/features/mcp): a skill tells the AI how to work, an MCP server gives it external tools. They are often used together.
- [Office documents](/en/features/office-documents): use the built-in document skills for Word, Excel, PowerPoint and PDF.
- [Store](/en/digital-humans/store): find more ready-made skills and Digital Humans.
