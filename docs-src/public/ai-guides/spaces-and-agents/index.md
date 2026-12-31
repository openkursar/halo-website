# Spaces, Space Conversations, and Digital Humans

Last updated: 2026-12-30

Read this whenever the user asks "what's the difference between a space and a digital human",
"why doesn't my chat remember things next time", "where do my digital human's files go", or
wants to know whether a task needs a new digital human at all. Source of truth:
`src/main/services/space.service.ts`, `src/main/apps/manager/` (DESIGN.md + `service.ts`),
`src/main/apps/runtime/` (`execute.ts`, `app-chat.ts`), `src/main/services/agent/helpers.ts`,
`src/main/services/agent/send-message.ts`, `src/main/platform/memory/`.
For workspace changes see `src/main/apps/runtime/` (`execution-environment.ts`, `space-change.ts`);
for space memory see `src/main/services/agent/space-memory.ts`.

This topic has no companion documents yet — everything is in this file. For how a digital human
is actually authored (App Spec fields, triggers, IM binding), read
`create-digital-human/SKILL.md` instead; this document is about the surrounding container model.

## 1. What a Space is

A **Space** (`src/main/services/space.service.ts`) is Halo's top-level workspace unit — the thing
listed in the space switcher. The UI calls it a **Workspace (工作区)**. Each space has a
`SpaceIndexEntry` keyed by its `id`, with preferences loaded separately:

- `id`, `name`, `icon` — display identity.
- `path` — Halo's own record-keeping directory, normally under `~/.{dataFolderName}/spaces/{id}/`.
  `dataFolderName` is a build-time value from `product.json` (`getDataFolderName()`,
  `src/main/foundation/product-config.ts:674-680`), `halo` in the open-source template — so it is
  usually `~/.halo/spaces/{id}/`, but resolve it rather than quoting that literally to a user on
  an unknown build. This is **not** necessarily where the user's project files live.
- `workingDir` (optional) — a user-chosen project folder. When set, this is the space's real
  working directory: the AI's `cwd`, the Artifact panel root, and the file-explorer root. When
  unset, `path` itself serves that role for a normal named workspace.
- `preferences` — layout settings (artifact rail expanded, chat width) and workspace memory settings, stored in the
  space's own `.halo/meta.json`, never in the index.

`getSpaceDir(spaceId)` / `getWorkingDir(spaceId)` (`space.service.ts`, `services/agent/helpers.ts`
— two call sites, same logic: `workingDir || path`) resolve the normal named workspace's `cwd`. Both
the plain space conversation (`send-message.ts`) and a digital human's normal execution (`execute.ts`,
`app-chat.ts` via `execution-environment.ts`) use that directory for their `cwd`. **By default,
the main conversation and every digital human in one space can read and write the same project
directory.** There is no per-agent sandboxed folder within a space.

Separate memories do not create per-agent sandboxes. If two tasks would change the same file,
coordinate them. Check the actual execution environment for an existing session or teammate;
don't infer file access from workspace membership alone.

**Halo temp** (`halo-temp`) is the always-present default space. It is never written to
`spaces-index.json` (`registerHaloTemp()` re-registers it in memory on every load) and its
effective working directory is `{temp}/artifacts`, not a user-chosen project folder.
The ordinary space list omits it; use the separate built-in Halo Workspace lookup when needed.

When acting for the user, consult `halo_api_ref` group `workspace` if available. Start with the
current workspace unless the user names another. Match the actual workspace and path, not just
its display name. For a digital human's own settings, consult `digital-human`. Use only operations
exposed to this session. Otherwise guide the user through the UI; don't edit internal records by
hand. Read before changing anything, get authorization for the specific impact and verify the result.

## 2. Space conversation vs. Digital Human — the actual difference

Both "chatting in a space" and "chatting with a digital human" go through the same underlying
session machinery. Halo SDK is the default engine. An existing conversation or digital human
may use a different engine or model. Check the affected conversation before diagnosing differences
as missing memory or tools (`ai-model-setup/index.md`). The important differences are in
*what's attached* and when it runs:

| | **Space conversation** (the default chat you land in) | **Digital Human** (an installed automation app) |
|---|---|---|
| Backing entity | No `installed_apps` DB row — just a conversation/session keyed to the space | A row in `installed_apps`, identified by its installation UUID (`src/main/apps/manager/DESIGN.md` §2.5, §3) |
| Handler | `src/main/services/agent/send-message.ts` | `src/main/apps/runtime/app-chat.ts` (its own conversation on the workspace's chat board) or `execute.ts` (scheduled/triggered/manual runs) |
| `cwd` | `getWorkingDir(spaceId)` for ordinary chat (§1) | Normally **identical cwd to the space conversation it lives in**, **not** its memory directory |
| Persistent memory (`memory.md`) | Yes, **shared by every ordinary conversation in the space** — `{space.path}/.halo/memory.md`, topics under `{space.path}/.halo/memory/topics/`. On unless memory is turned off for the space | Yes, **its own** when enabled — `{space.path}/.halo/apps/{appId}/memory.md`, normally keyed by `space.path` (not `workingDir`, even if one is set) so it matches `AppManager`'s directory layout regardless of cwd. It reads the space's topics (read-only) only when its owner allows it and both memories are on |
| Skills available | Global skills + this space's skills (`.agents/skills/` and existing `.claude/skills/` under the working directory), resolved by engine and availability (§4) | The same library for owner use — skills are scoped to global-or-space, not a per-app `requires.skills` allowlist. IM guests and delegated turns can be more restricted |
| MCP servers available (interactive chat) | All effective non-paused installed MCP servers for the space (`getDbMcpServers`, global + space-scoped); eligible local Halo SDK chats may also use project `.mcp.json` when separately enabled | **Same starting point as the space conversation** for installed servers when you chat with the digital human directly as owner (`app-chat.ts` also calls `getDbMcpServers`), **minus** entries explicitly disabled in this app's `requires.mcps` (`app-chat.ts:1071-1077`). Check individual tool choices and sender restrictions too |
| MCP servers available (scheduled/triggered run) | n/a | **Built-in capabilities** (`ai-browser`, `ai-terminal`, `halo-email`, `halo-report`/`halo-notify`/`web-search`/`ocr`) have separate setup and availability rules. **Different for user-installed MCP servers**: a scheduled/webhook/file-triggered or manual automation run only gets ones explicitly listed and enabled in `requires.mcps` (`execute.ts` → `getMcpServersForRequires`, a hard allowlist), while chatting with the digital human directly as owner starts with *all* of the space's effective installed MCP servers minus any `requires.mcps` entry with `enabled: false` (`app-chat.ts` → `getDbMcpServers`, the opposite direction — a denylist). See `create-digital-human/spec-reference.md`'s `requires` section for the full mechanics |
| Can run without you present | Ordinary chat isn't a standing automation; check reminders and other work options below | Yes — schedule / webhook / file-watch subscriptions, or IM messages (see `create-digital-human/im-triggers.md`) |
| Survives being closed | Conversation history persists, and the space's conversations can keep its shared memory up to date | Its own conversations persist. When enabled, memory is actively maintained by the AI (`# now` / `# History` structure) across runs — see `src/main/platform/memory/DESIGN.md` |

**The practical rule of thumb**: if the user just wants to get something done right now in this
session, the space conversation is usually enough. Creating a digital human doesn't unlock extra
installed MCP servers or skills. Look for an existing one first. Create a digital human only when
the task needs to (a) run without the user watching (schedule/webhook/file/IM trigger), or (b)
remember state across sessions on its own initiative (price trackers, running logs, anything
where "what happened last time" matters), or (c) be reachable as a distinct chat identity over
IM or have a distinct, persistent role. See `create-digital-human/interview-checklist.md` for what to ask before creating one.

Start with what needs to carry over:

| The user wants… | Best fit |
|---|---|
| To continue the exact discussion | Reopen that conversation. Shared memory isn't a transcript. |
| A recurring preference across chats | Save the durable preference in workspace memory. For reusable instructions see `skills-and-mcp/index.md`. |
| Answers grounded in a collection of documents | Use `knowledge-base/index.md`. A file in a workspace isn't automatically learned. |
| A reminder, a second opinion or progress from another conversation | See `work/index.md` before creating anything persistent. |

## 3. “Move this to another project” — which object should change?

A digital human belongs to one space. **Tell the
user to choose carefully when creating one**: the folder, inherited skills and effective MCP
connections depend on that choice. Installation checks for an existing `(spec_id, space_id)`
pair, but after a move two digital humans can share a name in one space. Check the installation
ID, not just the name (`src/main/apps/manager/migrations.ts:204-214`).

Automation apps (digital humans) always have a `spaceId` — `execute.ts:550` says this directly
("Automation apps always have a spaceId"). Of these three, only skills and MCP servers can be installed with
`spaceId: null` (global scope, shared across every space). A digital human cannot move there.

### Move one digital human

Open its menu → **Change workspace (切换工作区)** → choose destination → **Preview change
(预览更改)**. Review work that will stop, retained conversations and pending decisions, inherited
skills, and connection changes for independent tasks and new chats separately. A same-name
connection in the destination can point somewhere else. Explain the effect and get approval
before **Move here (移动到这里)** (`WorkspaceMigrationDialog.tsx`, `src/main/apps/runtime/space-change.ts`).

The digital human's move is handled by `moveAppDefaultSpace`, not the generic
`moveToSpace(appId, newSpaceId)` (`apps/manager/service.ts`). It is
reachable via IPC (`app:move-space`) and HTTP (`POST /api/apps/{appId}/move-space`).
When using `halo_api_ref`, read the destination first and use the dedicated move operation
(`workspace` or `digital-human`), not a prompt update. The UI preview isn't implicit in the move.
**Ongoing runs and replies stop; memory, all conversations and pending decisions follow the
digital human; project files stay put.** Verify the new workspace, one existing conversation and
expected resources. If a move failed, check where it is now and what work stopped before retrying.
Don't rerun an external action blindly.

### Point the workspace at another folder

Desktop **Edit Workspace (编辑工作区) → Working directory (工作目录) → Change folder (更改文件夹)**.
This affects the workspace's digital humans too, including where files they may send come from.
Confirm the workspace and folder first. Use an existing accessible project folder outside Halo's
and the engine's own data directories. The built-in workspace can't be redirected. Wait for
active replies, runs and background work to finish; a busy workspace can refuse the change.
History stays. Neither folder's files move. Check relevant project instructions, paths and skills
at the new location. If the user wants files transferred, this isn't a file transfer.

### Change a resource's scope

Use the skill or MCP entry in the Capability library, not the digital human's workspace menu.
Check other users of the resource first. See `skills-and-mcp/index.md`.

### Delete a workspace or remove an unreachable entry

Read the actual deletion warning or request deletion impact with the workspace detail before
confirming. Name the work that stops, the digital humans that move and the data that will be lost.
Workspace conversations and Halo-owned workspace files are permanently deleted. A separate
external project folder is kept; **never promise that all files survive**. Listed digital humans
move to Halo Workspace with their memory and conversations; affected work stops. Deleting isn't
uninstalling them. Verify the relocated digital humans afterwards.

Removing an unreachable entry from the list leaves files in place but reconnecting the drive
won't bring back its conversations under that entry. Don't use either operation as a repair step.

## 4. Work directory layout, concretely

```
{space.path}/                              -- Halo's own record-keeping root
                                              (~/.{dataFolderName}/spaces/{id}/, default "halo")
{space.path}/.halo/meta.json                -- name, icon, preferences
{space.path}/.halo/memory.md                -- ordinary space conversations' shared memory
{space.path}/.halo/memory/topics/           -- workspace topics
{space.path}/.halo/apps/{appId}/             -- one digital human's normal data directory
{space.path}/.halo/apps/{appId}/memory.md    -- that digital human's persistent memory
{space.path}/.halo/apps/{appId}/memory/      -- run summaries + compaction archives, topics and snapshots

{workingDir || space.path}/                  -- the normal cwd for a named workspace
{workingDir || space.path}/.agents/skills/   -- space-scoped skills (shared by the space
                                                 conversation and digital humans in it, subject to §2)
{workingDir || space.path}/.claude/skills/   -- existing compatibility skills
```

Two different roots, two different purposes: `space.path` is where Halo keeps its own state
(never assume it means "the user's files"); `workingDir || space.path` is where the AI normally
reads/writes project content and where project skills are discovered.
`getSpaceDir()`'s own comment calls conflating the two "a category error that has caused real
bugs (e.g. file-export gates rejecting files the AI legitimately produced in its own cwd)" —
don't make the same mistake when explaining this to a user or writing code that touches it.

The two can coincide. For the actual data root see `getting-started/index.md`; for memory
layout see `src/main/platform/memory/paths.ts`. A legacy digital human can have a separate
`appDataPath`; check the actual memory location before reading it.

## 5. Verification

- **A space exists and is usable** if it appears in the space switcher and its working directory
  (Edit Workspace, or the space's file explorer panel) resolves to a real, accessible folder.
- **Where did it save my file?** Check the actual output path in the task or conversation first.
  A referenced file may be elsewhere or on a teammate's computer. For relative paths check the
  working directory (§1). Confirm the file exists and is readable before promising a download.
  A missing mount or inaccessible folder is a reason to restore access, not to silently work in
  a different directory.
- **A digital human is correctly scoped to a space** — check its detail page; the space it's
  installed into is shown there. After a change, verify the expected project folder and
  resources, not just its name. Remember that deleting a workspace relocates its digital humans (§3).
- **Memory is actually being used** — when authorized, look at the file on disk: `{space.path}/.halo/memory.md`
  for the space's conversations, `{space.path}/.halo/apps/{appId}/memory.md` for a digital human.
  There is no memory tool; the AI reads and edits these files with its normal file tools. If a
  user asks "why doesn't the assistant remember our last conversation" in the space chat, first
  check whether memory is turned off for the space, then whether anything was worth recording —
  most conversations record nothing.
  A file on disk alone doesn't prove a fact reached a new chat.

### “Why doesn't it remember?”

1. **Identify whose memory.** Check **Edit Workspace → Advanced → Workspace memory (工作区记忆)**
   for ordinary space conversations. A knowledge-base-only conversation doesn't load this workspace
   preamble (`send-message.ts:371`). A digital human has its own **Memory** settings. **Use workspace
   memory (使用工作区记忆)** lets it read workspace *topics* only, not write them or browse everyone's
   transcripts. Both memories must be on. A fact in the workspace's `memory.md` alone isn't a
   shared topic (`src/main/apps/runtime/turn/memory-lifecycle.ts`, `execute.ts:452-460`).
2. **Separate saved knowledge from current context.** A new ordinary conversation opens with a
   bounded view of memory, not every prior turn. A resumed thread can still contain earlier
   context; opening with a slash command skips the initial memory text. A read failure can also
   leave a turn without that snapshot. An old in-progress note may no longer be true. For exact
   wording reopen the original thread (`space-memory.ts`, `send-message.ts:476-480`,
   `app-chat.ts:1890-1900`).
3. **Check whether the fact was recorded.** Memory status can show size and topic count, not
   whether a particular fact was saved. When authorized, check the relevant `memory.md` or topic
   (§4) with normal file tools. If asked to remember a decision, save the minimum durable fact
   in the intended scope, not secrets or the entire
   exchange. For example: “Use Monday–Sunday weeks for this project's reports.” Verify with a
   fresh ordinary chat in that workspace, not by asking the same thread to repeat it.
4. **Memory off** keeps the stored material but stops using it in new conversations.
   **Automatic consolidation (自动整合) off** is different: memory still works, but older history
   can be archived instead of reorganized. A more diligent cadence uses the model more often.
   Check topic count, last consolidation and any failure notice before suggesting **Consolidate
   now (立即整合)**. It uses the model; starting it isn't proof of completion. Check the resulting
   status. Consolidation cannot recover something never recorded. Don't clear memory to
   troubleshoot recall.

When changing settings through the available reference, read the existing preferences or
installation overrides first. Workspace preferences merge; a digital human's memory settings
are sent together, so preserve unrelated choices. Verify in the affected scope and a new chat.

## 6. Do not ask / do not assume

- **Do not mix up the two memories.** A space conversation uses the space's shared memory
  (unless memory is turned off for the space); a digital human keeps its own, separate one and
  sees the space's topics only read-only, and only when its owner allows it.
- **Do not promise an interruption-free move or a file transfer.** Check the preview and confirm
  which workspace should change (§3). Don't move internal storage by hand. Make sure they pick the
  right space at creation time.
- **Do not offer to create a digital human just to get access to more tools or skills in the
  current session** — a space conversation already draws on the same skill library and installed MCP servers
  as a digital human's own interactive chat in that space (§2). Check the affected conversation's
  engine, permissions, workspace and effective resources first. Reasons to create one include
  autonomy (schedules/triggers) and a memory of its own, separate from the space's.
- **Do not confuse `space.path` with the AI's working directory.** For a named workspace they
  normally coincide when there's no custom `workingDir`. Always resolve through `getSpaceDir()`/`getWorkingDir()`
  logic, never assume `space.path` is where project files live.
- **Do not claim a digital human's scheduled/triggered runs and its interactive chat always have
  the same tool access — but do not claim the gap is `requires.mcps` either, unqualified.** Built-in
  capabilities (`ai-browser`, `ai-terminal`, `halo-email`) have separate availability rules,
  governed by permissions and setup, and `requires.mcps` has no effect on them at all. The real
  difference is scoped to **user-installed MCP servers**: scheduled/triggered runs only see ones
  declared and enabled in `requires.mcps` (allowlist), while owner chat starts with every effective MCP server the space
  has, minus any explicitly disabled there (denylist) — same field, opposite semantics depending
  on which path is running. Telling a user "add it to `requires.mcps`" is the right fix only when
  the missing capability is a real installed MCP server, not a built-in one — see
  `create-digital-human/spec-reference.md`.
  A required but unusable connection can stop the run before the model starts. For `image-gen` and
  `media`, a same-name installed service can replace a built-in fallback; `enabled: false` can
  suppress the fallback too.
