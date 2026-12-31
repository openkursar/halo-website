# Skills & MCP — Installing, Scoping, and Authoring

Last updated: 2026-12-30

Read this whenever the user wants to install/write a skill or MCP server, asks why a skill/tool
isn't showing up in a conversation or digital human, or confuses "skill" with "MCP server". This
topic has no companion documents — everything is in this file. For how a digital human *declares*
a dependency on a skill/MCP inside its own App Spec, see `create-digital-human/spec-reference.md`
(companion of `create-digital-human/SKILL.md`) — this document covers the install/scope mechanism
itself, that one covers the spec syntax.

Read `create-digital-human/SKILL.md` before creating or editing a digital human. For a program
invoked by command name, see **Command-line tools** in §2.

## 1. Concept: two different kinds of installed thing, one scope model

- **Skill** — a `SKILL.md` file (+ optional companion files) that becomes part of an agent's
  instructions/context. `AppTypeSchema` includes `'skill'` as one of four app types
  (`src/main/apps/spec/schema.ts:66`). A skill has no runtime process — it's read as text.
  Its instructions may use scripts or templates but can't grant access to a service.
- **MCP server** — an external tool-providing process/endpoint (`stdio`, `sse`, or
  `streamable-http`) that gets spawned/connected and exposes callable tools. Schema:
  `McpServerConfigSchema` (`schema.ts:270-283`): `transport`, `command`, `args`, `env`,
  `headers`, `cwd`. There is no `url` field — for `sse`/`streamable-http` the server URL goes in
  `command` (`src/main/services/agent/helpers.ts:438-441`). Installed MCP servers live in Halo's
  app database, not in `config.json`.

Both use the same scope identifiers: `spaceId: null` means global; a workspace ID selects
one space. A space MCP server overrides a global one with the same identifier.
Even a paused space installation can hide the global one: scope resolution precedes the
active-status check (`src/main/apps/manager/service.ts:399-411`, `src/main/services/agent/helpers.ts`).

For skills with the same command name, Halo SDK prefers an enabled space copy over a
global one, then a personal copy over a managed one within that scope. Equal-priority
conflicts load neither copy. Disabling one copy keeps its files and can reveal another.
Other engines may read files directly and resolve names or availability differently.

Skills are file-oriented: personal folders count without a Store install or an app record.
Names are matched case-insensitively; aliases of the same physical file count once. Claude
plugin skills come last. A tie at the highest usable priority loads **none** for that name,
not a lower-ranked fallback. See `src/main/apps/skills/catalog.ts` and `src/main/apps/skills/DESIGN.md`.

Disabling a copy excludes it from new Halo SDK sessions; existing sessions can retain loaded
instructions. This is not a filesystem permission or a per-digital-human skill grant. Halo SDK
receives an explicit catalog. Claude Code reads its own compatibility folders and receives links
for additional library skills (`src/main/services/agent/skill-availability.ts`). Library visibility
and an external engine's own discovery are not interchangeable guarantees.

**A real asymmetry between the two once scope is resolved:** access to *user-installed* MCP
servers is least-privilege and declared for scheduled/triggered automation runs (only the ones
listed in the app's own `requires.mcps` are injected, §3). This does **not** apply to Halo's
built-in capabilities (such as the browser, terminal, email, web search and OCR), which
have their own availability rules independent of `requires.mcps`. Don't tell a user their
automation "has no browser/terminal/email tools because it's not declared in `requires.mcps`" —
that's only true for third-party MCP servers the user installed; built-in capabilities are a
separate mechanism. `create-digital-human/spec-reference.md` is the authoritative reference for
this built-in-vs-MCP distinction.

Check setup, permissions and the tools actually available. Web search is on by default but can
be turned off by the owner. For `image-gen` and `media`, check for a same-name installed service
as well as the built-in fallback: `enabled: false` can suppress the fallback too
(`src/shared/apps/builtin-mcp.ts`, `src/main/apps/runtime/execute.ts:582-585`).

`requires.skills` declares dependencies for installation and sharing, not a runtime
allowlist. Declare each non-built-in skill the digital human relies on by folder name.
Skip Halo's built-in `docx`, `pdf`, `pptx` and `xlsx` skills. Undeclared dependencies
may work locally but will not travel with the package. Guest and cross-machine turns
can have additional restrictions on which skills they can load.

In particular, check the sender's capability policy (`allowedSkills`), not just the owner's
working session (`src/shared/apps/capability-policy.ts`, `src/main/apps/runtime/app-chat.ts`,
`src/main/apps/runtime/turn-skills.ts`).

**Don't confuse skill invocation with Halo's built-in commands.** `/skill-name` invokes
an available skill by its command name.
Separately, Halo has hardcoded IM-only control commands (`/halo-stop`, `/halo-clear` and
aliases) implemented as literal string matching in `src/main/apps/runtime/dispatch-inbound.ts`
— those are a different mechanism entirely, valid only in IM-channel messages, not in native
Halo chat. See `create-digital-human/im-triggers.md` for those.

### Where skills physically live

- Space (default): `<space-working-dir>/.agents/skills/<name>/SKILL.md`.
- Global (only when requested): `~/.agents/skills/<name>/SKILL.md`.

Use the skill roots advertised by the running client. Older versions may use the agent
configuration directory for global skills and `.claude/skills` for project skills.
Current versions also discover existing `.claude/skills` folders. Edit the intended copy
rather than creating a duplicate. Refresh an open library to see external changes;
a new Halo SDK session picks up the current catalog.

Single-file commands under `.agents/commands` or `.claude/commands`, at home or in the
current project, remain discoverable for compatibility. Personal, Store-installed, and
Halo-supplied skills use shared folders. Old installed records are migrated lazily without
overwriting an existing personal skill. Unreadable sources and conflicts are surfaced in the
library (`src/main/services/skills/paths.ts`, `src/main/apps/skills/migration.ts`).

### The Registry — where store installs come from

`src/main/store/registry.service.ts` defines 5 built-in registries (`BUILTIN_REGISTRIES`, lines
54-92): `official` (Halo's own Digital Human Protocol store, default), `mcp-official` (the public
MCP registry, queried live/proxy-style), `smithery`, `claude-skills`, `skillhub`. Some are
"mirror" sources (synced into local SQLite, browsable offline) and some are "proxy" sources
(queried live per request) — this distinction matters for store-browsing latency and offline
availability, not for the install steps. Adding a **custom** registry is blocked for loopback/private/link-local/cloud
metadata hosts as an SSRF defense (`isBlockedRegistryHost()`, `registry.service.ts:1399-1417`).

Check the selected source and connectivity before treating an empty result as unavailable.
Don't work around a blocked command or host.

## 2. Configuration — installing a skill or MCP server

### From a conversation (agent-driven)

Create a personal skill with the file tools: write `SKILL.md` with `name` and `description`
in YAML front matter, followed by the instructions. For edits, read the file and replace
only the requested passage. No separate registration is needed.

Example for `<space-working-dir>/.agents/skills/weekly-report/SKILL.md`:

```markdown
---
name: weekly-report
description: Draft a weekly progress report from the project notes when asked for a weekly update.
---
Read this week's notes. Separate completed work, risks and next steps. Cite the source of each item. Return a draft; do not send it.
```

For inventory, store installation, package import, availability, moves and removal, consult
`halo_api_ref` group `store` when available. Pass the current workspace explicitly unless
the user requests another scope. Check the exact copy and preview moves. Before moving,
replacing or deleting, explain the scope and impact on companion files and obtain consent.
On older builds, use the management operations the client actually provides. If access
is unavailable, guide the user through the capability library below. Never work around a
permission denial by editing files.

- **Discover and read:** a workspace inspection includes global copies; global alone is not
  every workspace. Follow pagination, warnings and truncation. Read the selected copy using its
  opaque ID **and the inspected workspace**, not an invented ID or path. Check supporting files,
  editability and revision. Don't rely on a display name alone.
- **Install:** use the Store listing's slug for a Store install. For a personal package import,
  include `type: "skill"`, `name`, `version`, `description` and the complete `SKILL.md`
  (`skill_content`) or a relative text file map (`skill_files`, including `SKILL.md`); the map
  takes precedence if both are supplied. `skill_assets` can carry binary resources. Reuse the
  request ID only for the same retry. Inspect scripts and resources first. Replacement is explicit
  and can remove obsolete files; don't replace a package just to edit its instructions.
- **Edit:** a revision-checked save replaces the instructions, preserving companion files. If
  the revision is stale, reread and reconcile instead of overwriting someone else's work.
- **Keep, move or remove:** disable to stop loading a copy; copy under a new name for an
  independent variant. A move preview identifies the source separately from the destination
  scope. Resolve conflicts first. Moving removes the old location; deletion trashes the package
  on the host computer, not the remote client. Use a fresh read revision for a move, replacement
  or deletion. Recheck the inventory afterwards; use the new reference after a move. Legacy
  recovery is for listed older removals, not an undo for current deletions.
- **MCP from a spec:** inspect the command or endpoint and its source before installing. For
  installed app records or a custom MCP spec check the `digital-human` group for the actual
  operations. Omitting the destination on a generic app install can install globally. If the
  build refuses remote MCP installation (`MCP_REMOTE_INSTALL_FORBIDDEN`), use the app UI;
  don't retry over HTTP. Verify the connection in the intended workspace (§3).

### From the Settings/Apps UI (human-driven)

The **Digital Humans · Extensions** (数字人 · 扩展) page has three tabs: **My Digital Humans**
(我的数字人), **Teams** (团队) and **Capability library** (能力库). Within the library, **Skills**
(技能), **MCP connections** (MCP 连接) and **Command-line tools** (命令行工具) each come
with its own buttons — there is no single combined "add skill/MCP" entry point:

- **Skills** tab: **Manual Add Skill** (手动添加技能) opens **Add Skill** (添加技能)
  (`SkillInstallDialog.tsx`): drop a single `.md` file, a skill folder (with `SKILL.md` at its
  root) or a `.zip`, then pick the scope, including **Global (all spaces)** (全局（所有空间）).
  **Install from Marketplace** (从市场安装) opens the Store (`SkillCardWall.tsx:112-113`).
- **MCP connections** tab: **Manual Add MCP** (手动添加MCP) opens **Add MCP Server**
  (添加MCP服务器) (`ManualAddDialog.tsx`) with a **Visual** (可视化) form or **JSON**. The
  visual form's transports are **Command line (stdio)** (命令行(stdio)), **SSE (Server-Sent
  Events)** and **HTTP (Streamable)**; for the last two the field becomes **URL**. Pasted JSON
  may be Cursor/Claude-Desktop style `{"mcpServers": {...}}`, which is unwrapped, and several
  servers in one paste are installed under their own names (`src/renderer/utils/mcpConfigCompat.ts`).
  **Install from Marketplace** opens the Store (`McpCardWall.tsx:173-176`).
  For **Move to workspace**, first check which digital humans would lose access, then verify both scopes.
- Importing from a standalone Claude Code CLI is not on this page: **Settings › Advanced ›
  Claude Code compatibility** (设置 › 高级 › Claude Code 兼容性) has **Migrate Skills from Claude CLI**
  (从 Claude CLI 迁移技能, reads `~/.claude/skills/`) and **Migrate MCP Servers from Claude CLI**
  (从 Claude CLI 迁移 MCP 服务器, reads `~/.claude.json`) (`CLIConfigSection.tsx:351,470`; see
  `getting-started/index.md` §6).
  Check for already-discovered skills and existing connections first: overwriting a same-name
  server can replace its configuration and credentials.

**Claude Code compatibility** also has two separate choices. **Plugin skills** lets new Halo SDK
conversations use read-only commands and instructions from enabled Claude Code plugins. **MCP
servers** lets new local Halo SDK conversations use the project's `.mcp.json`. Inspect the project
first: this can run local commands or connect to external services. Neither is a migration or a
reason to weaken restrictions.

### Command-line tools

This is for a program invoked by command name, separate from the interactive AI Terminal.
For a program already on the host, use **Command-line tools → Add → Add a program on this computer**.
For a distributable package choose **Import a tool package** and review its preview, or use
**Install from Marketplace**. Check the resulting command name, not just the display title. If it
conflicts, choose a distinct name. If the window reports tools unavailable, use the desktop host.
If Store signature verification fails, don't substitute an unverified download. Check **Commands**
and **Usage guide** in the tool's details; bundled instructions belong to the tool, not a separately
installed skill. Check for disabled, revoked or delisted status. A missing or changed external
program requires **Re-confirm**: verify the file and its source first. Confirm availability with
a documented read-only command before using it on user data.

### An automation app declaring a dependency (`requires`)

```yaml
requires:
  mcps:
    - id: some-mcp-server-id
      enabled: true   # per-app switch; false disables it for THIS app only, never globally
  skills:
    - some-skill-id                       # shorthand
    - id: another-skill-id
      bundled: true
      files: ["SKILL.md", "script.js"]    # required when bundled: true
```
(`RequiresSchema`, `schema.ts:330-335`; `McpDependencySchema` lines 243-258;
`SkillDependencySchema` lines 315-324.) When such an app is installed via
`installFromStore()`, its `requires.skills` are auto-installed too
(`installRequiredSkills()`, `registry.service.ts:659-758`) — bundled entries come from the
parent package, non-bundled entries are separately fetched from the store.

Use actual installed connection identifiers. For an ordinary local skill, declaring its folder
name is enough; publishing prepares the bundled-file metadata. Declare only the skills the
digital human actually needs, not everything visible in the space.

Sharing inspects only declared dependencies for packaging. A matching Store reference stays a
reference; an available personal folder can be included without a prior Halo installation;
Halo's own skills are not duplicated. Missing/unreadable dependencies can block the operation.
Prompt-name suggestions are a best-effort reminder, not an execution audit. Hand-placed folders
have text-file packaging limits: check for omitted binary resources, oversized files and links
(`src/main/apps/skill-discovery.ts`). Single-file commands aren't bundled as folders. For exact rules and
create/update behavior, read `create-digital-human/spec-reference.md`'s `requires` section.

## 3. Verification

- **Skill installed and visible?** Check **Capability library › Skills** for the installed
  copy and its enabled state. Use the normal skill invocation to check session availability.
  If a global edit has no effect in one workspace, check for a same-name workspace copy (§1).
  **Global** shows only global skills. **All workspaces** searches only loaded workspaces: use
  **Load skills** for the one you need. Clear source filters, check further pages and refresh
  after external edits. Check the command name, path, source, scope and conflict/override status.
  For a change in availability, verify in a new Halo SDK session.
  Example: “My weekly report still uses the old template.” Check the active workspace's
  `weekly-report` before changing anything global. If two personal copies tie, identify the
  intended one and offer to disable the other. Verify the template in a draft, without sending it.
- **MCP server connected?** **Test connection** on the card tests the selected installation directly
  (`probeMcpApp()`, `McpCard.tsx:93`, `src/main/services/agent/mcp-probe.ts:115-159,186-225`):
  it connects and lists tools, then closes. There is also a separate manual connection test
  (`testMcpConnections()`/`runMcpConnectionTest()`, `src/main/services/agent/mcp-manager.ts:247-397`)
  that spins up a throwaway session and reports per-server status, cached and broadcast over IPC
  as `agent:mcp-status`. A live conversation's own MCP status always outranks a stale probe
  result, and a `'pending'` session status never overrides a completed probe
  (`deriveStatus()`, `mcp-manager.ts:122`).
  A **newer** contradictory probe can invalidate a previous session verdict (`updateServerStatus()`,
  lines 192-217). The throwaway session uses `halo-temp`, not necessarily the target workspace.
  With `halo_api_ref` group `settings`, prefer the single-server probe for one connection. Check
  `result.status`, not just `success`. The broader test starts a real query and can cost tokens;
  tell the user before running it (`src/main/http/routes/agent.routes.meta.ts:74-97`).
  Check the effective installation, sign-in and health in the actual workspace. For a local
  program check executable, arguments and environment on the **host**; for a remote server
  check transport, URL and authentication. A successful probe doesn't prove tool access.
- **Which MCP servers does a specific automation actually get at runtime?** Only those in its own
  `requires.mcps` that are enabled — this is enforced by `getMcpServersForRequires()`
  (`src/main/services/agent/helpers.ts:532-572`), the least-privilege entry point used by
  `src/main/apps/runtime/execute.ts:551`. This is different from interactive owner chat, which uses
  `getDbMcpServers()` (`helpers.ts:484-501`) — **all** effective non-paused installed MCP servers for the space, minus
  any the app's `requires.mcps` marks `enabled: false` (`app-chat.ts:1071-1077`). Don't assume an
  automation app has access to every MCP server just because the space does.
  An installation still needs a usable, policy-permitted configuration (`helpers.ts:428-455`).
  Verify with a harmless read in the intended context; a successful owner chat doesn't verify a
  scheduled run. Don't trigger a real job with external effects as a connection test.
- **Tool loading is not permission.** Check the connection's individual tool choices, then
  **Halo SDK tool loading**. **Always loaded** presents tools directly; **On demand** allows
  supported sessions to discover them when needed. A short **Capability description** can help
  discovery. Other engines decide separately. Check available tools, including tool search if
  offered, before concluding that a connection is missing.
- **No restart is needed after installing/changing an MCP server.** MCP servers are resolved
  fresh at session-build time, not cached at app launch. Installing, uninstalling, pausing,
  resuming, or updating an MCP app fires `emitMcpChange()`
  (`src/main/apps/manager/service.ts:103`, fired from install/uninstall/pause/resume at lines
  582-771), which invalidates affected sessions
  (`invalidateAllSessions()`/`invalidateSessionsForSpace()`,
  `src/main/services/agent/session-manager.ts:1922-1961,1975-2010`) — a session with a turn in
  flight is marked for rebuild after the turn; an idle session is closed and the next turn
  builds a fresh one. If a user says a newly-added MCP tool "isn't showing up," send a
  new message before assuming anything is broken — don't tell them to restart Halo.
  A message that joins an in-flight turn needn't change tools mid-reply. Older conversations
  can retain tool context; try a new conversation before reinstalling. See `handleMcpAppsChange()`
  (`session-manager.ts:2508-2533`) for which sessions a change affects.

## 4. Diagnostics

Quoted messages below use `...` for omitted text and `/` between alternative failure states.

| Symptom (exact string) | Cause | Source |
|---|---|---|
| `App '${specId}' is already installed in space '${spaceId}'` / `'global scope'` | Name/spec collision — same skill or MCP already installed at that scope, or another app occupies that identifier | `src/main/apps/manager/errors.ts` (`AppAlreadyInstalledError`) |
| `App not found: ${appId}` | Stale/wrong id passed to uninstall or update | `manager/errors.ts` (`AppNotFoundError`) |
| `Built-in app '${specId}' (${appId}) cannot be ${operation}d...` | Attempted hard-delete of a bundled built-in app record, not a personal skill copy | `manager/errors.ts` (`BuiltinAppProtectedError`) — use uninstall (disable) instead, not delete. For a skill use its availability control to stop loading it; uninstalling a skill trashes its files (`manager/service.ts:619-621,682-694`) |
| `MCP server command '${command}' is blocked by security policy` | Command matched a security blacklist (deliberately generic, doesn't reveal the list). **Only reachable when the build declares a non-empty `security.mcpCommandBlacklist`** — `isMcpCommandBlocked()` returns false on an empty list (`src/main/services/security-policy.ts:242-255`) and the open-source template declares none, which is why `helpers.ts:443-455` describes itself as a no-op there. Don't offer this as a likely cause unless you know the build configures one | `manager/errors.ts` (`McpCommandBlockedError`); enforced at install and at runtime injection (`helpers.ts:443-455`) |
| "The MCP server failed to connect." | Live probe or session reported a connection failure | UI string, driven by `mcp-manager.ts` status tracking (`McpStatusCard.tsx:411`) |
| "The MCP server is disabled globally, so this digital human will not inject its tools at runtime." | The MCP *app itself* is disabled at Apps level (different from an app's own `enabled: false` in `requires.mcps`, which only affects that one app) | UI string (`AppMcpDepsSection.tsx:231`) |
| `Required MCP "${id}" disabled for this digital human (spaceId=${spaceId})` | This automation set `enabled: false` on that dependency in its own `requires.mcps` | `helpers.ts:550` (log) |
| `Required MCP "${id}" not found or not active` | The runtime couldn't resolve an active installation for this automation dependency. Check scope and status rather than assuming owner chat has the same requirements | `helpers.ts:560` (log) |
| Work activity: `Did not run: a connection it declares is unavailable: "<name>" (not installed / turned off / waiting for sign-in / failing)` | A server in `requires.mcps` (not `enabled: false`) is unusable, so the run is refused before any model call. In owner chat a missing server is just left out | `runtime/execute.ts:314-323`, `runtime/errors.ts:102-122` — install or turn it on in the digital human's **Tools & Resources** (工具与资源), restore sign-in or fix the failure as appropriate, or switch the entry off there only if the job works without it. Don't change a shared connection just to fix one automation |
| `{{count}} declared MCP dependency is not installed in this workspace.` | Missing dependency surfaced in the app's dependency panel | `AppMcpDepsSection.tsx` |
| `Skill dependency not found: {{ids}}. Install it first...` | Sharing/importing a package whose declared skill deps aren't present | `ShareToStoreDialog.tsx` |
| `SKILL.md not found. A skill package must contain SKILL.md at its root, or inside a single top-level folder.` | Malformed skill ZIP/folder import | `src/renderer/components/apps/skill-import-utils.ts:96` |
| `Could not extract ZIP...` / `ZIP archive is empty.` | Corrupt or empty ZIP on skill import | `skill-import-utils.ts:231,234` |
| Skill missing or unavailable | Check the selected workspace, command name, conflicts, disabled state and file readability before reinstalling. | Capability library › Skills |
| `Configuration must be an object` / `Invalid format: requires command (stdio) or type + url (http/sse)` | Pasted MCP JSON is malformed | `src/renderer/utils/mcpConfigCompat.ts:77,93` |
| `Configuration contains multiple servers. Paste a single server config here.` | Pasted a multi-server `{"mcpServers": {...}}` block into a single-server edit form | `mcpConfigCompat.ts:267` |
| (no name error) | Manual Add MCP checks a single server's name for being non-empty, but don't rely on the form to detect collisions: `validateMcpServerName` in `src/renderer/utils/mcpValidation.ts` has no caller, so its "Name can only include…" / "Name already exists" messages never appear. A duplicate in the same scope fails with the `already installed` error above; a workspace server named like a global one replaces it in that workspace (`listEffectiveByType`, `manager/service.ts:399-411`). Still suggest letters, digits and `. @ / _ -`, since the name becomes part of tool names | Check the installed identifier, not just the display name. When adding a global connection for a digital human, the form can warn about a same-name workspace connection (`ManualAddDialog.tsx:378-403`) |
| YAML/spec parse or validation errors (`APP_SPEC_PARSE_ERROR`, `APP_SPEC_VALIDATION_ERROR`) | Malformed skill/app spec YAML or a field that fails the Zod schema | `src/main/apps/spec/errors.ts`, `src/main/apps/spec/validate.ts` |

## 5. Never ask the user

- **Don't ask which scope to use by default.** Create personal skills in the current space.
  Use global scope only if the user wants the skill shared across spaces.
- **Don't make users copy files when they asked you to install a skill.** Use the available
  install operation or library import UI. Don't insist that existing personal folders be
  reinstalled through Halo or the Store before a digital human can declare/share them.
- **Don't offer `feishu`/`dingtalk`-style "not yet real" MCP transports or invented transport
  types.** The only valid `transport` values are `stdio` (default), `sse`, `streamable-http`
  (`McpServerConfigSchema`, `schema.ts:270-283`) — nothing else parses.
- **Don't ask for credentials to store inside an MCP server's spec-level config for well-known
  first-party integrations** (email, IM, etc.) — those are configured once globally in Settings,
  not per MCP server; only ask for non-secret `env`/`headers` values a genuinely custom third-party MCP
  server needs. Identify which variables or headers are required. Have the user enter secrets
  in the appropriate form, never in chat.
- **Don't assume direct file creation generates a unique command name.** Choose an unused
  ASCII folder name and matching command name. Check the intended scope before writing;
  installation-time name conversion and collision handling do not run for file edits.
  A non-ASCII spec name can become an ASCII command (e.g. Chinese to pinyin,
  `src/main/apps/spec/skill-identity.ts`). Check the resulting command; a personal import
  can reject an existing destination rather than silently picking a suffix.
- **Don't assume a scheduled/triggered automation's access to *user-installed MCP servers*
  mirrors the space's full MCP list.** That path is least-privilege (`requires.mcps` only, §3) —
  always check the app's own `requires` before telling a user "it should already have that
  tool." This applies only to user-installed MCP servers, not to built-in capabilities
  (ai-browser/ai-terminal/email), which are permission-flag gated and unrelated to
  `requires.mcps` — don't conflate the two when explaining why a tool is or isn't available.
- **Don't tell a user to restart Halo after adding/changing an MCP server.** That's not required
  (§3) — live session invalidation handles it on the next turn. Check a new message after the
  current turn or a fresh conversation instead.
