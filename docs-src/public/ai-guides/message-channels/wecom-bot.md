# WeCom Intelligent Bot (企业微信智能机器人) — Setup, Permissions, Diagnosis

Provider type: `wecom-bot`. Source: `src/main/apps/runtime/im-channels/wecom-bot.provider.ts`,
`wecom-bot-scan-auth.ts`, `wecom-bot-default-spec.ts`, `owner-claim.ts`. UI:
`src/renderer/components/settings/MessageChannelsSection.tsx` (`InstanceCard`),
`WecomScanAuthDialog.tsx`, `ImInstancePermissionSection.tsx`, `apps/AppBotBindingSection.tsx`.

Read `message-channels/index.md` first if you haven't — it disambiguates this channel from
WeChat iLink Bot, which is a different platform entirely.

For a two-way conversation use **WeCom Intelligent Bot**, not the one-way WeCom notification
card. For a missing reply check §7; owner and guest controls in §3 also apply to Feishu.
Never collect secrets or QR codes in chat.

## 1. Two ways to create an instance

### A. Scan to add (推荐 / recommended) — `WecomScanAuthDialog.tsx`

**The starting screen decides who answers.** To connect a digital human the user already has,
open its settings → **Messages & Notifications → Bot Access → Scan to add a bot → WeCom bot**
(消息与通知 → 机器人访问权限 → 扫码添加机器人 → 企业微信机器人). To create a new default digital
human with the bot, use **Settings → Message Channels → WeCom Intelligent Bot → Scan to add**
(设置 → 消息通道 → 企业微信智能机器人 → 扫描添加).

A device-flow QR authorization (`wecom-bot-scan-auth.ts`, RFC 8628-style) from global Settings:

1. Halo requests a short-lived `scode` + `auth_url` from WeCom (`generateScode()`), 5-minute TTL.
2. Renders `auth_url` as a QR code. The user scans with the WeCom app and taps "Agree".
3. Halo polls `query_result` (`pollResult()`, every 3s by default) until WeCom returns `{ botId, secret }`.
4. On success, Halo **auto-creates a new, minimal automation app** as the bound digital human
   (`wecom-bot-default-spec.ts` — a generic "be helpful, reply in the user's language" prompt,
   **no `subscriptions`** since IM is the trigger) and appends a new `ImChannelInstanceConfig`
   with `permissionEnabled: true` (forced on, regardless of any product-level default — see §3).
   From Bot Access, Halo appends the same kind of instance with permission control forced on
   but keeps the chosen digital human instead of creating one.
5. The dialog explicitly does not auto-close on success: it shows "send the bot a message to
   bind yourself as owner" (`WecomScanAuthDialog.tsx` success state) because scan-auth never
   returns the scanning user's WeCom `userid`.

This is a device-flow scan (Halo's own client, not the bot itself) — do not confuse it with a
message an end user sends to the bot.

**Have the intended owner send a direct message immediately, before anyone else can.** Check the
owner confirmation and the owner list, then verify a reply in the intended chat. Get a fresh QR
code if it expires.

### B. Manual setup (手动设置)

Start in **Settings → Message Channels → WeCom Intelligent Bot**.
Click **Manual setup** to create a blank instance, then fill in:

| Field | Meaning |
|---|---|
| Bot ID (`botId`) | WeCom's bot identifier, format `aib-xxx` |
| Secret (`secret`) | Long-lived secret, paired with Bot ID |
| WebSocket URL (`wsUrl`) | Optional override; defaults to `wss://openws.work.weixin.qq.com` |
| Backend (后端) | Which digital human in a space or named team member receives messages from this bot |

Both `botId` and `secret` come from the user's own WeCom workspace admin console — Halo cannot
generate or look these up; if the user doesn't have them yet, point them at **Scan to add**
instead, which sidesteps needing them at all.

Have the user enter credentials directly in Halo, check **Permission Control** (manual defaults
vary), enable the instance and test the intended chat.

**WeCom's admin console offers two connection modes for the bot; Halo only implements one.**
`wecom-bot.provider.ts` connects via a persistent outbound WebSocket (`openws.work.weixin.qq.com`)
— this is WeCom's "长连接" (persistent connection) mode. WeCom also offers a "使用 URL 回调" (URL
callback / webhook) mode, which Halo has no code path for at all. If the user's bot is configured
for URL callback, it will never connect no matter how correct `botId`/`secret` are — the fix is on
the WeCom side: workspace admin console → the bot → API 配置 → switch to **使用长连接**.

A duplicate `botId` across two *enabled* instances triggers an inline warning
(`getDuplicateWarning` in `MessageChannelsSection.tsx`) — each real bot can only be bound to one
digital human at a time. On one Halo the first enabled, bound instance wins; later duplicates
are refused (`manager.ts`). Across machines, see §6. Check the existing binding instead of adding a
second connection. Use **Bind an existing bot** on the destination digital human and confirm
**Rebind** only if the old one should stop receiving new messages. To share just a push destination,
use **Add from existing chats** (§7).

## 2. Reply scope, quote reply, streaming

- **Reply Scope** (回复范围, `replyScope`): `all` (default for new manual instances) / `group` only /
  `direct` only. An ordinary message outside scope gets a bilingual rejection reply, not silence
  (`DM_REJECTED_MESSAGE` / `GROUP_REJECTED_MESSAGE` in `dispatch-inbound.ts`).
  First-DM owner claiming happens before this check, even under group-only scope. Verify ordinary
  replies in an allowed chat; see §3 for decision replies.
- **Quote Reply (Group)** (`quoteReply`, config field, default **on**): group replies carry WeCom's
  quote-bubble UI. Turning it off routes group replies through a plain push instead
  (`wecom-bot.provider.ts` `buildReplyHandle`). Direct messages always keep the quote bubble
  regardless of this setting.
- **Streaming** (`instance.streaming`, default **off** — "current streaming pipeline is
  unstable" per `im-channel.ts`): shows thinking/tool-call progress live. **Requires Quote Reply
  to be on** — the UI disables the Streaming toggle when Quote Reply is off
  (`isQuoteReplyEnabled` gate in `InstanceCard`), and turning Quote Reply off force-clears
  Streaming if it was on. Reason: a suppressed quote bubble routes through the no-req_id push
  path, which streaming needs a req_id-bearing session to attach to.
- **Processing Notice** (处理中提示, `processingNotice`, default **on**; Halo 3.0 and later) — the
  same switch on every channel, described in `message-channels/index.md` §2. Greyed out while
  Streaming is on.
  Without streaming it acknowledges a wait longer than five seconds; disable it to send just
  the final reply.

Reply Scope and Streaming take effect on the **next** inbound message with no
reconnect and no restart of Halo required — `ImChannelManager.configEqual()` deliberately excludes
these fields from its stop+recreate diff (`manager.ts`: "read at dispatch time from
currentConfigs... do NOT require a WebSocket reconnect when changed").
Changing WeCom's Quote Reply can recreate the connection (`manager.ts` compares provider config;
only `nameResolveUrl` is hot-updatable in `WecomBotProvider`). Check the next message, not one
already in progress; no Halo restart is needed.

## 3. Permission control — owners, guests, and auto-claim

**Permission Control** (权限控制, `permissionEnabled`) is the master switch. It cannot grant an
ability the backend lacks. Check this bot's card, not a new bot's defaults:

- **`false`/unset** — no owner/guest restrictions. Everyone who messages the bot is treated as
  an owner. Don't turn this off to diagnose a guest's missing tool.
- **`true` with empty `owners`** — no one, **including the creator**, has owner privileges until an
  owner is claimed (see below). This is why the scan-auth path (§1A) forces
  `permissionEnabled: true` on creation — scanned WeCom bots default to locked, not open.
- **`true` with `owners: [userid, ...]`** — listed IDs are owners (full access, unrestricted by
  guest policy below); everyone else is a guest.

**Owner auto-claim** (`owner-claim.ts`, `maybeClaimOwner`): when `permissionEnabled` is true and
`owners` is empty, the **first person to send the bot a direct message** is automatically bound
as sole owner. This is deliberate — asking the user to look up their own WeCom `userid` is
error-prone. Group chats never auto-claim (first-sender-wins would be unsafe in a group). Until
someone claims it, group messages get a throttled guidance reply at most once per 10 minutes per
chat (`buildNoOwnerGuideMessage`, `NO_OWNER_GUIDE_INTERVAL_MS` in `dispatch-inbound.ts`). A
successful claiming DM gets an owner confirmation. Under group-only scope it directs the owner
back to the group instead of sending a separate rejection or registering a direct chat.

**Adding owners beyond the auto-claimed one**: `dispatch-inbound.ts` injects the sender's raw
platform ID into the conversation as `senderIdentity` (direct chats) or a `<msg-sender id=...
name=... />` tag (group chats) — the digital human genuinely has this value in context. So the
practical way for a user to find *someone else's* WeCom `userid` to add as an additional owner is
to have that person message the bot and ask it directly (e.g. "what is my user ID"); the AI can
read it straight out of its own context and answer. Do this privately, if direct chats are in scope.
Verify the person's identity and the ID as received by this bot, not a display name. Paste the
verified ID into **Owner User IDs** (主人用户 ID)
manually — there is no picker or lookup UI for this field, it's a plain textarea (comma/newline
separated).
Replace a wrong ID directly; leaving the list empty reopens first-sender claiming.

**Guest policy** (`guestPolicy`, only meaningful once `owners` is non-empty): a whitelist —
`allowedTools` for built-in tools plus individual toggles for
Halo capabilities (`allowAiBrowser`, `allowEmail`, `allowNotify`, `allowApps`, `allowFileSend`,
`allowOcr`, `allowTerminal`) and a per-server whitelist for user-installed MCP servers
(`allowedUserMcp`). `guestPolicy: undefined` (the default when guest access is off) means guests
can still chat and use memory. **Guest Access** (访客访问权限) is not a ban on conversation.
Turn it on to choose additional permissions (AI Browser, Email, Notifications, Digital Humans,
File Send, OCR, Terminal). Terminal is unavailable with **No commands** or **Only these**.
Don't broaden command access just to enable it. Check the digital human's own capabilities and service configuration
too. A guest's message can't join an owner's running turn (`app-chat-live-turn.ts`). If a group
batch contains both owners and guests, the batch runs under guest restrictions
(`dispatch-inbound.ts:579-595`); compare a private owner request.

**Skills for guests** (Halo 3.0 and later; `guestPolicy.allowedSkills`, command names or unambiguous legacy folder aliases). With
guest access on, the guest permissions show a **Skills** (技能) group listing the skills this
digital human can load (global and space skills, as on its skills page), one switch each, **all
off** by default:

- A guest can use only the ordinary skills switched on here; asking for any other is refused, and the
  refusal names the ones that are allowed.
- Halo-managed command-line tool skills follow command access instead; a customized or moved copy
  is an ordinary skill. Skills for tools using the owner's organization sign-in are never lent to
  guests (`turn-skills.ts`).
- A skill may read its own folder for that guest, even with file viewing off — but that grants
  no access to other skills' folders and no permission to write to them.
- Everything else a skill does — running commands, changing files, sending email — still needs
  the guest switches on this page, checked one action at a time. If only `npm run:*` commands are
  allowed, a skill that tries to run `python3` is refused and told why.
- A skill whose own pre-approvals (`allowed-tools` in its `SKILL.md`) go beyond what guests are
  allowed does not load at all, and the reason names the entries that go beyond, e.g.
  `Bash(python3:*)`. Remove that entry from the skill if unnecessary. If the owner intends
  to allow that scope, enter only the part inside `Bash(…)` under **Only these**, not the wrapper. A skill with hooks loads only when guests may run any
  command. Prefer removing an unnecessary pre-approval over broadening guest access. Never grant
  unrestricted commands just to clear an error. A tool already withheld or checked on every call
  stays that way; listing it doesn't itself block the skill or bypass that check (`turn-skills.ts`).
- A skill requiring a native sub-agent (`context: fork`) cannot run in this application;
  the old **Subtasks** advice no longer applies. Use a non-forking skill or a supported
  collaborator instead.
- **Collaboration** (协作) on lets guests' turns hand work to temporary collaborators, held to
  the same guest limits.
- A guest's message that starts with `/` (e.g. `/some-skill`) is passed to the digital human as
  plain text, never run as a skill command; the owner's messages are unaffected. The IM controls
  in §5 are handled separately.
- The model may still see a skill's name and description, so a guest who asks what it can do
  may hear about skills that are switched off — using them is still refused.
- Before 3.0, guests on a permission-controlled bot could not use skills at all.

**Questions from the digital human** (Halo 3.0 and later): when the bound digital human asks for a
decision, owners with a known direct chat get the question in that chat and simply reply there —
there is no `/answer` command or question number to type. Groups get no question; only the group
a team's work came from hears that one is waiting. Who receives it depends on permission control —
see `message-channels/index.md` §2. With permission control off, this bot's own direct chats
selected for scheduled results can receive and answer questions instead. Select only trusted people.

**The defaults applied to a *new* instance are build-specific, not fixed.** `defaultEnabled`,
`defaultGuestAccess`, `defaultGuestPolicy`, `ownerIdHint`, and `ownerSetupGuideUrl`
(`ImChannelsPermissionDefaults`, `src/main/foundation/product-config.ts`) are all read from
`product.json` → `imChannels.permissionControl`, a per-build configuration file — its actual
content varies by which build of Halo the user is running and is not something to assume or
recite from memory. To find out what a given install's defaults actually are, use `halo_api_ref`
→ **channels** permission defaults if available. Otherwise either look at
what a freshly-added manual instance's Permission Control section shows in Settings → Message Channels
(the toggle state and any pre-filled hint text reflect the live values), or ask the user what
they see. Creation defaults do not retroactively change existing instances. Turning guest access
back on restores saved choices; the first time it's turned on, the build's default tool list
applies, or workspace file viewing if none was specified (`withGuestAccess` in
`src/shared/apps/capability-policy.ts`).

## 4. Real-name resolution (optional, separate credential)

WeCom bots created after WeCom's April 2026 anonymization change receive **opaque encrypted
sender IDs** instead of real names/userids. The **Name Resolution URL** field
(`nameResolveUrl`, optional) helps identify chats:

1. In the WeCom client: Workspace → Intelligent Bot → this bot → Permissions → authorize
   "Message" (a capability **separate from** the bot's own `botId`/`secret` connection
   credential).
2. Paste the resulting `streamableHTTP` URL (contains an `apikey` query param) into Name
   Resolution URL in Halo, never into chat.
3. Halo fetches a point-in-time directory of up to ~20 recent chatId→name mappings on cache miss
   (`identity-resolve.ts`, `wecom-identity-resolve.ts`), and applies it to **whole chats/sessions
   only** — never to an individual sender inside a group (a resolved name for a group chatId is
   the *group's* name, not any member's).

This grant **expires 7 days after authorization** and must be re-copied — the UI surfaces this as
an `expired` status (amber, "re-copy the link from WeCom and paste it here"). Absence of this
field simply means chat IDs display as-is; it is fully optional and never blocks messaging.
Owner claiming doesn't depend on it either. Check new incoming messages after saving. After a
transient failure, Halo retries on a later inbound message once the cooldown has passed.

## 5. Group mentions and commands

WeCom delivers a group message only when the bot is mentioned, and the mention arrives as
**plain text at the start of the body**: `@Halo AI 团队 这个群的 ID 是什么`. The callback carries
no structured mention data, and a bot name may contain spaces, so where the name ends cannot be
told from the text. Halo 3.0 and later does not try (`isCommand` in
`src/main/apps/runtime/dispatch-inbound.ts`):

- **The digital human reads the message as typed, every `@` included** — its own and anyone
  else's. `@小助手 @张三 帮忙跟进一下` tells it that 张三 was addressed. There is no "Bot Name" or
  mention-removal setting, and none is needed.
- **Commands** (`/stop`, `/clear` and their aliases, listed in
  `create-digital-human/im-triggers.md`) count in a group when the message starts with `@` and
  its **last word** is the command: `@Halo AI 团队 /stop`, `@HaloBot /stop` and
  `@Halo @助手 /clear` all work, and so does a message that is only `/stop` if delivered. Case does not
  matter, and the special space WeCom inserts after a mention counts as a space.
- **Not commands**: text after the command (`@Halo /stop doing that`), a message that does not
  start with `@` (`please /stop`), or a word without the slash (`stop`, `停止`). These reach the
  digital human as ordinary messages.
- **Direct messages**: the command must be the whole message.
- By the same rule, any group message that starts with `@` and ends with the word `/stop` stops the
  current answer. `/stop` (`/halo-stop`, `/halo-cancel`) interrupts; `/clear` (`/halo-clear`,
  `/halo-reset`) clears conversation context. Don't use a real command to test connectivity.

Before 3.0, Halo removed the leading `@word` tokens from group messages and matched commands
against what was left. `@HaloBot /stop` worked, but a bot name with spaces did not
(`@Halo AI 团队 /stop` became `AI 团队 /stop`, which is not a command), and a leading `@colleague`
was removed as well.

## 6. Multi-device standby (informational, not a failure)

WeCom's protocol grants the live bot slot to whichever device connected most recently. If the
same `botId`/`secret` pair is configured on two Halo installs, `ConnectionArbiter`
(`wecom-bot.provider.ts`) detects repeated supersede events and yields: the losing device enters
**`standby`** (sky-blue dot, "In use on another device"), periodically probing to reclaim the
slot if the other device goes away, and sends **one** desktop notification per standby episode.
The user can force-reclaim immediately via **Use on this device** (calls `reconnect()`, which
resets the arbiter and overrides the automatic backoff). This is expected behavior for a shared credential, not a
bug — do not diagnose it as a connection failure.

Confirm which machine should answer first: this can move the other machine into standby. Leave
only the intended instance enabled for a lasting fix. Feishu does not arbitrate this way.

## 7. Diagnosis

If `halo_api_ref` is available, use **channels** to check the specific instance's binding, enabled
state, link, last error and IM chats first. The legacy WeCom status is only a summary; its reconnect
can interrupt **all** WeCom bots. Otherwise ask for the card's state and non-secret error text.
Check the intended backend and machine before changing anything. Only reconnect or move a bot with
authorization. Recheck its state and have the user verify a harmless question and answer in the
actual direct chat or group; a green dot alone doesn't prove a reply.

| Symptom | Likely cause | Where to check |
|---|---|---|
| Disabled or binding unavailable | No active backend | Verify **Backend**, space and Enabled switch before checking credentials |
| Instance stuck "Disconnected", never goes green | Missing/invalid `botId` or `secret` | Check the instance reason for `Bot ID is required` or `Secret is required` (`manager.ts` validates before start). Console: `event=start_skip reason="missing botId or secret"` if caught at startup; re-check the two fields in Halo |
| Instance stuck "Disconnected" despite correct `botId`/`secret` | WeCom-side bot is configured for "使用 URL 回调" (webhook) instead of "使用长连接" — Halo only speaks the persistent-connection protocol | Have the user check WeCom admin console → the bot → API 配置, switch to 使用长连接 (see §1B) |
| Instance stuck "Disconnected", network-adjacent, or keeps connecting or reconnecting | Outbound access to `openws.work.weixin.qq.com:443` may be blocked (corporate firewall/proxy) | Ask the user to confirm the machine can reach general internet sites; if behind a strict corporate firewall, IT needs to allow outbound secure WebSocket access to that host. Halo retries automatically while connecting or reconnecting; check last error and retry time. For proxy settings see `message-channels/index.md` §4 |
| Instance shows sky-blue "Standby" | Same bot credential is live on another device | Normal — see §6. "Use on this device" to reclaim |
| Bot connects but never replies to DMs | Wrong backend, owner setup or scope | If no owner is claimed yet and `permissionEnabled: true`, have the intended owner DM the bot once (auto-claims); check `owners` in the instance config. Under group-only scope the first DM can claim ownership without starting an ordinary chat |
| Bot replies in DM but ignores group messages (or vice versa) | Missing group @mention or `replyScope` mismatch | @mention the correct bot. Check the instance's Reply Scope setting; user gets an explicit rejection message, not silence, when scoped out |
| Group replies show as plain text, no quote bubble | Quote Reply toggled off for that instance | `quoteReply: false` in config — expected, not a bug |
| Streaming toggle greyed out / won't turn on | Quote Reply is off | Turn Quote Reply on first — Streaming requires it (§2) |
| Sender shows an opaque ID instead of a real name | No Name Resolution URL configured, or it expired | §4 — check `identityResolution.status` in instance status; `expired` needs a fresh 7-day grant |
| A `/stop` or `/clear` sent in a group is answered as an ordinary message | Something follows the command, the message does not start with `@`, or — before 3.0 — the bot's name contains spaces | §5 — end the message with the command: `@Halo AI 团队 /stop` |
| "This bot is already in use by another instance" warning | Same `botId` configured on two enabled instances | Only one instance can hold the WebSocket slot per real bot — identify the intended one first, then delete or disable the duplicate with authorization |
| Owner claimed the wrong user | First DM sender ≠ intended owner | Manually edit **Owner User IDs** in the Permission Control section; replaces the auto-claimed value |
| `notify_bot` / scheduled push to a chat never delivers; target missing | That chat has never messaged the bot within its reply scope | A chat only becomes a known, pushable session after at least one accepted inbound message (`ImSessionRegistry`, registered in `dispatch-inbound.ts`) — have the target person message the bot or the group `@`-mention the bot once first. On 3.0 and later, a chat that already talks to another bot on this machine can instead be added from the digital human's **Reachable Contacts** → **Add from existing chats**; see `create-digital-human/im-triggers.md` §B |
| Scheduled push missing for a known chat | Wrong sender, recipient or delivery path | Confirm the sending bot is online. For automatic results check **Send scheduled task results here** (将定时任务结果发送到这里) for that chat and a successful run with nonempty text. For conditional alerts check **IM Push** and the `notify_bot` result instead. Avoid both paths for the same result |
| A task works for the owner only | Guest restrictions | §3 — check the specific permission, not name resolution. If the engine can't enforce guest permissions the request doesn't start; Halo recommends Halo SDK or Claude Code (`app-chat.ts:1458-1464`) |
| A guest is told a skill cannot be used | The skill is switched off for guests, or its own pre-approvals go beyond the guest switches (the reason names them) | §3 "Skills for guests" — check the named rule, hooks and fork requirements first. For an intended grant, switch it on, or allow the named rule, or remove it from the skill |
| The owner never gets the digital human's question in IM | No known owner DM, permission control is off and no direct chat has **Send scheduled task results here** on, or the bot was offline when the question was asked | `message-channels/index.md` §2 — check the open question in Halo; failed IM delivery doesn't close it |
| Every reply is preceded by "已收到，正在处理…", or the user wants it gone | Processing Notice is on (the default) and the reply took over 5 seconds | §2 — switch **Processing Notice** off, or turn Streaming on |

## Do not ask / do not assume

- **Do not ask the user for their WeCom `userid` up front** for the scan-auth flow — it isn't
  available at scan time; the first-DM auto-claim (§3) obtains it without ever having to ask.
- **Do not offer to configure per-message @-mention filtering.** WeCom's platform itself only
  forwards `@`-mentioned messages to the bot in groups — Halo never even receives the rest. See
  `create-digital-human/im-triggers.md`.
- **Do not treat `standby` as an error requiring troubleshooting** — see §6.
- **Do not send the user looking for a "Bot Name" or mention-removal setting.** None exists:
  the digital human reads group messages with their mentions, and commands work without it (§5).
