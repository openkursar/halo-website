---
name: create-digital-human
description: Authoring guide for Halo digital humans (automation apps). Read before calling create_automation_app or update_automation_app.
---

# Creating a Halo Digital Human — What the Tools Don't Tell You

Last updated: 2026-12-30

`create_automation_app`'s tool description explains the JSON **shape** of an App Spec, but not
how the platform actually behaves at runtime. Everything below was verified against Halo's
source (file paths cited). If a statement here contradicts observed behavior, trust the
observed behavior and report the discrepancy — this document is maintained by hand.

**First decide whether anything needs creating.** A digital human owns a standing, independent
job. Do a one-off task directly. Never create a digital human for a reminder. For “remind me in
an hour” or “post here every morning”, use `set_reminder` in the digital human's own chat.
If unavailable here, tell the user where to ask.
A reminder starts a new turn in that same conversation: write a self-contained `message` and
supply exactly one of `after_minutes` or `at` for a single reminder, or `every` or **five-field**
`cron` for repeats. Use the computer's local time, keep repeats at least five minutes apart,
and report the first due time returned. Use `list_reminders` and `cancel_reminder` there
to manage them. If the job already exists, change it rather than creating a second copy.

## 0. How to read the rest of this guide

The companion documents live next to this one. Read them with the same tool and the same
directory prefix you used for this file:

| Document | Read it when |
|---|---|
| `create-digital-human/interview-checklist.md` | **Always**, before calling `create_automation_app` — what to ask the user, and what NOT to ask |
| `create-digital-human/im-triggers.md` | The digital human should be reachable via WeCom / any IM channel, or should proactively push IM messages — covers the App Spec side (what fields exist, `notify_bot`) |
| `create-digital-human/spec-reference.md` | You need exact field syntax, permission defaults, or output/escalation/memory semantics |
| `create-digital-human/examples.md` | You want a production-quality `system_prompt` structure to model after |

Read at least `interview-checklist.md` before every creation. Read the others on demand.

This topic (creating and configuring a digital human's *own spec*) has a hard boundary with
several sibling topics — read across it, don't duplicate it:

| Document | Read it when |
|---|---|
| `message-channels/index.md` (+ `message-channels/wecom-bot.md`, `message-channels/weixin-ilink.md`) | The user is doing anything on the **Settings → Message Channels** side: creating/authorizing a bot instance, binding it to an app, reply scope, permission control (owners/guests), name resolution. `im-triggers.md` covers what the App Spec can and cannot express about IM; `message-channels/` covers the channel/instance layer that exists entirely outside the spec |
| `spaces-and-agents/index.md` | The user asks how a digital human relates to the space it lives in — working directory, persistent memory (the digital human and the workspace have separate memories), MCP tool access differences between chatting with it directly vs. its scheduled/triggered runs, or whether it can move to another space (**Change workspace** is a separate action, not a spec edit) |
| `ai-browser/index.md` + `ai-browser/scripting.md` | The digital human's task involves web automation — how AI Browser tools work, login-state reuse, and how to write a `browser_run` script instead of ad-hoc clicking |
| `skills-and-mcp/index.md` | You need to know how `requires.skills` / `requires.mcps` dependencies are actually installed, scoped (global vs. space), or authored — this guide only covers how those two fields behave inside an App Spec, not the mechanics of skills/MCP servers themselves |
| `ai-model-setup/index.md` | A run fails with a model/provider/credential error, or the user asks about `recommended_model` (informational only — it does not select or configure a model, engine or provider) — model/provider configuration is entirely outside the App Spec. Check the digital human's own settings as well as the configured sources. |

### Choose the operation

- **Create:** confirm the intended workspace and authorization for what will happen automatically.
  `create_automation_app` takes `spec` as a **JSON string** containing `name`, `description`,
  `system_prompt` and the fields the job needs. It installs in the current space and attempts
  activation. Don't uninstall an existing namesake to make room.
- **Change:** identify the installation with `list_automation_apps` if necessary. Read the update
  section of `create-digital-human/interview-checklist.md` first. A new threshold may be a saved
  setting, a new time a schedule change, and a new recipient a contact setting — none necessarily
  calls for rewriting the prompt. The dedicated `get_automation_status` returns `user_config`;
  the local assistant HTTP API masks all `userConfig` values but replaces the whole object on
  write. Never write back a redacted object. Prefer a narrow operation or the settings form.
- **Inspect:** when available, look up `halo_api_ref`'s `digital-human` group for current
  installations, available skills, settings or run history; `channels` for bot status and IM
  sessions. Follow only operations exposed here, using IDs from current results. If the needed
  operation isn't available, guide the user in the UI. Never copy private settings into a reply.
- **Run:** `trigger_automation_app` starts real work, not a dry run. Only trigger when authorized,
  including any automatic sends. Report started, queued or already busy as returned; don't poll
  or re-trigger. When asked later, call `get_automation_status` for that `app_id`. Compare
  `latest_run_id` with the run in question before interpreting `latest_run_status` and
  `latest_run_output`. Output can be partial while running; `last_error` is app-level. If a newer
  run has overtaken it, look up the specific run instead. A successful run alone doesn't prove delivery.

## 1. Decide the trigger type first — it changes everything downstream

| The user wants it to run... | Use | Detail |
|---|---|---|
| On a timer / repeating interval | `subscriptions: [{ source: { type: "schedule", config: { every / cron } } }]` | `spec-reference.md` |
| When a local file changes | `subscriptions: [{ source: { type: "file", config: {...} } }]` | `spec-reference.md` |
| When an external system POSTs to Halo | `subscriptions: [{ source: { type: "webhook", config: {...} } }]` | `spec-reference.md` |
| When someone messages it on WeCom / an IM channel | **No `subscriptions` at all.** This is NOT a subscription source. | `im-triggers.md` |
| Only when explicitly asked (main chat, or `trigger_automation_app`) | `subscriptions` may be omitted entirely | — |

A digital human can have a schedule *and* be reachable over IM at the same time — those are
two independent mechanisms, not alternatives.

A chat turn and a manual run have different tools and context. For a schedule, confirm the
interval or time and days; never assume one. Translate the user's time into e.g. `"every":"30m"`
or `"cron":"0 9 * * *"`. For files combine absolute folder `path` and workspace-relative `pattern`;
a pattern alone can match other watched workspaces. For webhooks use a unique `path` and verify
reachability and signing before relying on delivery.

**Several subscriptions doing different jobs.** Give each one an `id` (`subscriptions[].id`,
optional, unique within the app — validation rejects a repeat) and write each job into
`system_prompt` under that name. From Halo 3.0 the Trigger section of a run's first message
names the subscription that fired (`src/main/apps/runtime/service.ts`):

```
Scheduled run for "Daily Brief" — subscription "morning-report" (cron: 0 9 * * *). Time: …
Triggered by event "file.created" for "Inbox Sorter" — subscription "inbox-files". Time: …
```

So the prompt can say: *when the trigger names subscription "morning-report", send the daily
report; when it names subscription "evening-report", send the evening summary.* An unnamed
subscription appears as `subscription #2` — its position in the list, counting from 1 — which
changes when the list is reordered, so name them instead. There is no per-subscription prompt
field. Before 3.0 the trigger carried only the schedule (`(cron: 0 9 * * *)`), so a prompt had
to tell runs apart by time.

Say what a manual run should do when it names neither subscription. File and webhook events
can also arrive during a run or be grouped together. Instruct the agent to handle each event
under its own subscription's rules, not just the one that started the run.

**Mainland China working days only.** A schedule can set `workday_calendar: true` in its
`source.config` (schedules only; a boolean). The cron or interval still decides the time of day;
a public holiday calendar decides which days count: public holidays are skipped and make-up
working days on a weekend run. So the schedule itself must fire every day — `0 9 * * *`, never
`0 9 * * 1-5`, which would miss every make-up Saturday. The day is judged by the local date of
the computer running Halo. On a day the calendar does not cover (next year's arrangement not
published yet, or no calendar available), the run is skipped and the timeline says so once that
day; it never guesses. In the app this is the **Only on mainland China working days** switch
under the schedule. Halo versions before 3.0 ignore the field and run every day.

## 2. The #1 mistake: don't invent trigger-matching questions for IM/WeCom

Do **not** ask the user things like "should the bot respond to every message, or only when
mentioned / only messages with a certain prefix?" for a WeCom digital human. In WeCom **group
chats**, the WeCom platform itself only forwards a message to the bot when the bot is
`@`-mentioned — Halo never receives the other messages, so there is nothing to filter and
nothing to configure (`src/main/apps/runtime/dispatch-inbound.ts`).
Direct 1:1 chats deliver every supported message without requiring a mention, also not
configurable per app.

Reply scope and access are configured on the bot, not in the App Spec. A bot binding alone
doesn't send scheduled results.

Full detail — including what *is* configurable and where — in `create-digital-human/im-triggers.md`.

## 3. Schema fields that exist but do nothing yet

`subscriptions[].source.type` accepts `webpage`, `rss`, and `wecom` at the schema level
(`src/main/apps/spec/schema.ts`), but:

- `webpage` and `rss` have no event producer implemented (stated in
  `src/main/apps/spec/PROTOCOL.md` §3.2 — "V2 planned feature and is not yet implemented").
- `wecom` as a *subscription source* (`{ type: "wecom", config: { chatId } }`) builds an event
  filter for a `wecom.message` event (`src/main/apps/runtime/event-filter-mapping.ts`), but **nothing in
  the runtime ever emits that event**. Real WeCom delivery uses channel-instance binding
  (`dispatch-inbound.ts`), not the event bus.

Never offer these three as working options. For page-change or RSS monitoring, use a
`schedule` subscription that polls with AI Browser instead.

Never offer `custom` either: the schema accepts it but it doesn't register a working event
filter. For external events consider a webhook. The spec's `filters` don't pre-filter events;
write conditions into `system_prompt`.

## 4. Never put credentials in `config_schema`

The digital human runs inside the user's own Halo browser session — cookies and auth can
already be there. Never create a `config_schema` field for a password, cookie, or session token.
These settings reach the model.
If a task needs the user logged into a specific site, declare it in `browser_login`:

```json
"browser_login": [{ "url": "https://internal-system.example.com", "label": "Internal System" }]
```

This prompts the user to log in before the automation runs and stores no secret
(`src/shared/apps/spec-types.ts`; used by a real production browser-automation app — see
`create-digital-human/examples.md` §3).

The sign-in link doesn't verify login or block a run. Check the signed-in page before acting;
stop and ask the user to sign in privately if necessary.

## 5. Quick facts you need on almost every call

- **Permissions are additive-only and most default ON.** `ai-browser`, `ai-terminal`, `email`,
  `im-push` and `web-search` all default ON unless the user explicitly turned one off. Listing a
  permission never turns anything off; omitting one of these default-ON permissions doesn't
  disable it. When replacing the list, preserve any intended `conversation-collab` grant:
  omitting it can remove access if the spec was its only grant. Declare what the app
  genuinely uses (`im-push` is required for the `notify_bot` tool to appear).
  Actual tool availability also depends on setup and sender restrictions. Conversation
  Collaboration defaults off; don't enable access to other conversations without authorization.
  Operate Halo isn't a permission switch.
- **Any web-interaction task must declare `permissions: ["ai-browser"]` and instruct the agent
  to use AI Browser tools** — never HTTP fetch or a generic MCP for browser work.
- **`output.notify` is schema-only — the runtime never reads it.** Don't put
  `output.notify.system`/`output.notify.channels` in a spec expecting it to trigger desktop
  toasts or channel pushes; it silently does nothing. The desktop toast is actually a per-app
  **user override** (`app.userOverrides.notificationLevel`) set afterward in the app's own
  Settings panel, not something `create_automation_app` configures. External channel delivery
  (email/wecom/dingtalk/feishu/webhook) and conditional IM push are both **AI-driven at runtime**: the agent
  itself decides during a run whether to call `notify_channel` or `notify_bot` (needs
  effective `im-push` + a reachable IM contact) — if a task must reliably notify, say so in
  `system_prompt`, don't rely on a spec field. See `create-digital-human/spec-reference.md`'s
  `output` section.
  `notify_channel` requires a configured, enabled destination. Say when, who may receive what,
  and how to handle failure. Specify format in the prompt too, not `output.format`. Automatic
  forwarding of successful results is a separate per-contact choice; don't duplicate sends.
- **`update_automation_app` requires a prior `get_automation_status` call** — updates merge only
  at the top level, so guessing the current spec corrupts fields you didn't intend to touch.
  Send `app_id` and a JSON-stringified `updates` object. Supplied objects and arrays are replaced
  in full. Sending only `requires.skills` drops `requires.mcps`, including disabled entries. Read the
  checklist before using the `frequency` shorthand: it drops the first schedule's calendar flag.
- **Declare every skill the `system_prompt` relies on in `requires.skills`.** Use a local
  skill's folder name; Halo normalizes Store-installed skills to their Store slug unless
  `bundled: true` requests packaging. Skip Halo's
  own skills (`docx`, `pdf`, `pptx`, `xlsx`, ...). A skill the space can load does not have to be
  declared to run, but sharing or exporting carries only declared dependencies; a recipient
  cannot rely on an undeclared skill being present. Halo does not infer and add the list for
  you. After creating or updating, tell the user which skills you declared. A prompt-name match
  in a tool result is a hint, not proof that the digital human uses that skill. See
  `create-digital-human/spec-reference.md`'s `requires` section for local folders, Store
  references, packaging limits, and the difference between creating and updating.
- **`create_automation_app` attempts rollback on dependency failure** — local loadable skills
  need no installation; remaining declared skills are installed after creation. If that fails,
  Halo attempts to uninstall and delete the new digital human. Rollback is best-effort, not a
  transaction over the app and all installed skills. Check what remains, fix the missing skill
  or its id, then retry.
  An activation warning leaves the app installed. Updates don't install missing skills.
  Read back status, saved spec and `next_run` where applicable; report outstanding setup
  separately from what was saved, run or delivered.
- **Web search is on by default, but the owner can turn it off.** Memory also has its own
  enabled setting, and disposable team members have no memory of their own. Do not promise
  these are unconditionally available. OCR is not controlled by `requires.skills`.
  Never ask the user to enable these as part of the creation interview.
- **Persistent memory lets a digital human remember across runs.** When memory is enabled,
  its `memory.md` (normally `{space}/.halo/apps/{appId}/memory.md`) supplies context that the agent can
  update. If the task needs to remember previous outcomes, make that requirement explicit.
  Describe what to remember in `memory_schema` and when to update it in the prompt. Check the
  destination system before repeating consequential work. A plain space conversation can use
  workspace memory too, so "remember what happened last time" alone doesn't justify creating a
  digital human. Full detail: `spaces-and-agents/index.md`.
- **`requires.mcps` is a real least-privilege gate for scheduled/webhook/file-triggered runs, not
  documentation** — a user-installed MCP server not listed there is silently unavailable to this
  app's autonomous runs even if it's active in the space and the user can see it working when
  they chat with the digital human directly. It has no effect on built-in capabilities like
  `ai-browser` and `ai-terminal` — those have their own permissions. From Halo 3.0 a listed
  connection that is unusable stops the run instead: when one the owner has not switched off for
  this digital human is not installed, turned off, waiting for sign-in or failing in the space,
  its runs (scheduled, event-triggered, started by hand or continued) do not start and call no
  model. The timeline shows a **Not started** entry naming each connection and why, with **Open
  Tools & Resources**; it counts as a failed run toward the usual pause after five in a row. See
  `create-digital-human/spec-reference.md`'s `requires` section before assuming an MCP-dependent
  automation will "just work" on its schedule.
  Use the server's spec ID.
