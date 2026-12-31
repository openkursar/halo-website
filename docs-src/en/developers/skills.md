---
title: "Writing skills for Halo: SKILL.md reference"
description: "Write skills for Halo: the SKILL.md format and its fields, companion files and scripts, where Halo finds skills and how it names them, testing, and packaging."
type: reference
audience: [developer]
---

# Writing skills

A skill is a folder whose `SKILL.md` tells the AI how to do one kind of task: the steps, the rules, the output format. This page is for writing them: the file format, companion files and scripts, how Halo finds and names skills, testing, and packaging. To install and use skills, see [Skills](/en/features/skills).

## The folder {#folder}

```text
weekly-report/
├── SKILL.md            required: frontmatter and instructions
├── template.md         optional: files SKILL.md refers to
└── scripts/
    └── collect.js
```

- The skill's `name` is its command, and Halo names the folder after it: this skill runs as `/weekly-report`.
- Save `SKILL.md` and scripts as UTF-8. You can include images, templates and other binary resources. Check the whole folder before importing: at most 2,000 files and 10 MB in total.
- The AI reads `SKILL.md` when it uses the skill, and usually opens the other files only when `SKILL.md` sends it there. Refer to them by their path inside the folder, and say when to read or run each one.

## SKILL.md {#skill-md}

```markdown
---
name: weekly-report
description: Use when the user asks for a weekly report or a summary of this week's work. Writes it in the team's format from the week's notes.
---

# Weekly report

1. Read this week's notes in `notes/` of the workspace.
2. Group the items under "Done", "In progress" and "Next week", using `template.md`.
3. Give each item its result and owner. List blockers last.
```

The frontmatter between the `---` lines follows the Claude Code skill format:

| Field | What it does |
|---|---|
| `name` | The command and folder name. Use lower-case letters, digits and `-`: in the folder name, characters other than letters, digits, `-` and `_`, such as spaces, become `_`. A name with non-ASCII characters, such as Chinese, is turned into an ASCII command name (`周报` becomes `zhou-bao`), and the original is kept as the display name |
| `description` | When to use the skill. The AI decides from this text alone whether to load it, so name the situations and requests it covers, not just the topic |
| `argument-hint` | Hint for the command's argument, such as `[issue-number]`. Include an example in the instructions too, as not all engines display hints |
| `user-invocable` | `false` keeps it out of the **/** menu; the AI can still load it. Halo adds `user-invocable: true` when the field is missing |
| `disable-model-invocation` | `true` stops the AI from loading it by itself: only typing the command runs it |
| `allowed-tools` | Tools the skill may use without asking, such as `Read, Grep, Glob`; an inline YAML list `[A, B]` is turned into that form. When a bot guest or a teammate drives the turn, a skill doesn't load if this list goes beyond what they are allowed, or if it runs hooks or a sub-agent they aren't allowed |
| `model` | Model to use while the skill runs |
| `context`, `agent` | `context: fork` runs the skill in a sub-agent; `agent` names the sub-agent type |
| `hooks` | Commands the engine runs at points of the skill's lifecycle |

For the default **Halo SDK** engine, start with `name`, `description` and the instructions. The other fields describe Claude Code conventions. Support varies by [agent engine](/en/features/agent-engines); don't rely on a field to grant permissions or enforce a safety rule.

### Write a description the AI acts on {#description}

- Start with when to use it: "Use when the user asks for…", "Use for files that…".
- Name the words people actually use for the task, in the languages they use.
- Keep one skill to one kind of task. Two tasks that need different steps make two skills.
- Put rules and examples in the body, not in the description.

## Scripts {#scripts}

A skill can carry scripts for the AI to run:

- **Command-line scripts** (Node.js, Python, shell) run on the computer running Halo, so the program they need must be installed there. Say in `SKILL.md` exactly which command to run and what to do with its output.
- **Browser scripts** run inside a web page through `browser_run`. Their format, timeouts and debugging are in [Browser scripts](/en/developers/digital-humans/production#browser-scripts). `browser_run` accepts `.js` files inside the workspace and scripts under `.agents/skills/` or `.claude/skills/` in a parent directory of the workspace or your home folder.

## Where Halo finds skills {#discovery}

| Scope | Folder |
|---|---|
| Workspace | `.agents/skills/<name>/SKILL.md` in the workspace folder |
| Global | `~/.agents/skills/<name>/SKILL.md` |

Halo also reads `.claude/skills/`, `.agents/commands/` and `.claude/commands/` in both locations. Use the paths in the table for new skills. Workspace copies take precedence over global copies. Disabling one copy can make another copy with the same name active.

**Edit a skill through the API:** [List skill copies](/en/developers/api/store#post-api-skills-list) and use `effectiveId` to identify the active copy. Send `id` and `spaceId` to `POST /api/skills/read`. Then put those two fields inside `ref` and send it with the returned `revision` and the complete `content` to `POST /api/skills/save`. If the revision conflicts, read again and merge the changes. Saving replaces only `SKILL.md`, leaving supporting files intact.

Exact paths per operating system are in [Where Halo keeps your data](/en/advanced/config-paths).

## Test a skill {#test}

1. Install it in a test workspace: in the **Capability library** under **Skills**, click **Manual Add Skill** and import the folder.
2. Type `/` and the command to run it, and check the result.
3. Ask for the task in your own words, without naming the skill, to check that the description makes the AI pick it.
4. For a Digital Human, check that its **Capabilities and settings › Tools & Resources › Skills** lists the skill.

## Package and share {#package}

- **Export** (desktop app): a skill exports as a `.zip` of its files with `SKILL.md` at the root. See [Export a skill](/en/features/skills#export).
- **Import** accepts a single `.md` file, a folder, or a `.zip` of up to 10 MB with the files at its root or inside one folder.
- **Publish** it to a Store: see [Publish to the Store](/en/developers/store-publishing).
- **Ship it with a Digital Human**: put it under `skills/<id>/` in the package and list it in the Digital Human's `requires.skills` with `bundled: true` and its `files`. Use the same name for the folder, the `name` in `SKILL.md` and the `id`. See [DHP protocol](/en/developers/dhp#package).

As a spec, a skill is an item of `type: skill`. These fields matter when you install one through the API or serve one from a Store source:

For a multi-file skill, `skill_files` holds text and `skill_assets` holds binary resources. Use a relative path as each key, for example `"skill_assets": {"images/logo.png": {"encoding": "base64", "content": "…"}}`. Don't put the same path in both maps.

<!-- generated:spec-fields skill only=type,name,description,version,author,skill_content,skill_files,skill_assets,skill_modes -->
_Generated from the Halo schema._

### Top-level fields {#fields-top}

| Field | Type | Required | Default / values | Description |
|---|---|---|---|---|
| `name` | `string` (non-empty) | Yes | — | The name people see. For a skill it is also the folder name and the slash command, so a non-ASCII skill name is turned into an ASCII command name and the original is kept in `display_name`. |
| `version` | `string` (version) | Yes | — | Your version of the package, such as `1.0.0`. A Store update must carry a higher version. |
| `author` | `string` | No | — | Who made it. Optional for a skill. When published, it becomes the namespace of the Store address, `<author>/<name>`. |
| `description` | `string` (non-empty) | Yes | — | One or two sentences on what it does, shown in lists and the Store. |
| `type` | `literal` | Yes | `skill` | Kind of package: `automation` (a Digital Human), `mcp`, `skill`, or `extension` (reserved). |
| `skill_content` | `string` | No | — | The whole `SKILL.md` of a one-file skill. |
| `skill_files` | `map<string, string>` | No | — | UTF-8 text files keyed by relative path. `SKILL.md` takes precedence over `skill_content`. |
| `skill_modes` | `map<string, number>` | No | — | File modes by relative path, integers from 0 to 511. For example, 493 represents `0755`. |

### `skill_assets` {#field-skill-assets}

| Field | Type | Required | Default / values | Description |
|---|---|---|---|---|
| `<key>.encoding` | `literal` | Yes | `base64` | Encoding of this file. |
| `<key>.content` | `string` | Yes | — | Base64-encoded file bytes. |
<!-- /generated:spec-fields -->

### Dependencies {#dependencies}

A skill's dependencies are part of its spec, not of `SKILL.md`: `requires.mcps` and `requires.skills`, as in a Digital Human's spec. Set them in the skill's `spec.yaml` in a Store source, or in the spec you install through the API.

- Installing a skill on its own doesn't install the skills it declares, and MCP connections are never installed for you.
- A Digital Human's **Available Skills** shows the MCP connections a skill declares as "Required connections".

## Related {#related}

- [Skills](/en/features/skills): install, use, scope and guests
- [Production-grade Digital Humans](/en/developers/digital-humans/production): skills with browser scripts in practice
- [MCP configuration reference](/en/developers/mcp): when the AI needs a tool rather than instructions
