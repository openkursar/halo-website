# IM / WeCom Triggering — How It Actually Works

Read this whenever the digital human should be reachable via WeCom (or another IM channel), or
should proactively push messages to IM contacts. This is where guessing produces the most
visibly wrong questions, because the mechanism is genuinely not part of the App Spec.

**Scope boundary**: this document covers what the App Spec can/cannot express and how a bound
channel's messages reach the digital human you create or update (`create_automation_app` /
`update_automation_app`). It does not cover creating or authorizing the IM channel connection itself — setting up
a WeCom bot instance, scanning a QR code, reply scope, permission control (owners/guests), or
distinguishing WeCom Intelligent Bot from WeChat iLink Bot. For all of that, read
`message-channels/index.md` (+ `message-channels/wecom-bot.md`, `message-channels/weixin-ilink.md`)
— it is written for the same Settings-page flow a user would ask about after this app already exists.

| Request | Mechanism |
|---|---|
| “Answer people who message the bot.” | Bind the bot in **Settings → Message Channels**. No subscription. Reply normally. |
| “Remind this group tomorrow.” | `set_reminder` in that conversation when available. No new digital human. |
| “Send every completed report to this group.” | Schedule the work, then enable **Send scheduled task results here** for that group. |
| “Alert the duty manager only when a threshold is crossed, or send a file to another chat.” | Have the prompt call `notify_bot` for a reachable contact. |
| “Notify the configured email or webhook destination.” | Use `notify_channel`, not a bot binding. The destination comes from channel settings. |

## Two separate mechanisms — do not conflate them

### A. Inbound: someone messages the bot, it replies (conversational)

Routing has **nothing to do with `subscriptions`, `config_schema`, or any spec field**:

1. In Halo Settings → Message Channels, the user connects a WeCom Bot (or other IM channel)
   and creates an "instance".
2. That instance binds **1:1 to exactly one digital human's `appId`** (several instances may
   point at the same app, but one instance never serves two apps) —
   `src/shared/types/im-channel.ts`: *"Each Instance binds to exactly one digital human
   (appId). Multiple Instances can bind to the same appId (N:1 supported)."*
   If the intended destination is a team, check the team binding rather than creating a second
   assistant: `teamId` names the team and `appId` the member who answers on its behalf.
3. Every inbound message on that instance goes to `dispatchInboundMessage()`
   (`src/main/apps/runtime/dispatch-inbound.ts`), which routes ordinary, permitted messages to
   a normal AI chat turn for the bound app, not an automation run. Standalone chats are
   isolated per `appId + channel + chatType + chatId`. That file's header states:
   *"No routing logic — appId is provided by the caller (ImChannelManager)."*
   A team member answers in the team's conversation for that chat. People in the same group
   share a thread. Even with Conversation Collaboration on, IM chats don't get `conversation_read`
   or `conversation_send`. Don't promise complete isolation: check access to shared resources,
   memory and tools separately (`message-channels/index.md` §2).
4. When a WeCom bot is created through the QR scan-auth flow in global Settings, Halo auto-creates a minimal app
   with **zero subscriptions** — `src/main/apps/runtime/im-channels/wecom-bot-default-spec.ts`
   says it outright: `// No subscriptions — IM message is the trigger.`
   Scanning from an existing digital human's **Bot Access** binds that one instead. Check
   whether the user already has the assistant before creating anything.

**So: for a WeCom-reachable digital human, `create_automation_app` needs no `subscriptions`
entry at all.** The IM wiring happens in Settings after the app exists. If the user also wants
scheduled background work, add a `schedule` subscription for that — additive, not a
replacement.

The same applies to independent file and webhook jobs.

**Reply here:** end the turn with the reply. `notify_bot` refuses a push to the very chat being
answered. For an authorized attachment here, use `send_file_to_chat` if offered, with a readable
absolute local path in `filePath` and an optional display `filename`. Don't use an API chat turn
to impersonate a person in an IM thread.

### B. Outbound: the app pushes a message on its own initiative (`im-push`)

The opposite direction. Choose between a targeted tool call and automatic result forwarding.
For the tool call, the spec can declare the permission:

- Add `"im-push"` to `permissions[]`.
- At runtime, if the permission is granted **and** the app already has at least one known IM
  contact, a `notify_bot` tool appears (`src/main/apps/runtime/notify-tool.ts`).
  The permission defaults on, but the owner can disable it. Only pushable IM contacts count,
  including linked chats. A guest may have further restrictions.
- `notify_bot`'s description embeds a live contact directory (`instanceId:chatId` → display
  name) built at run time from the app's own IM sessions, plus — in Halo 3.0 and later — the
  chats the user added from other bots (next point). Targets are chosen by the agent during
  the run; they are never pre-declared in the spec.
  Specify the authorized audience, condition and permitted content in `system_prompt`.
  Resolve ambiguous names before sending. Use the exact `to` from the
  directory and send `message`, `file` (absolute local path, optional display `filename`), or
  both. Unlike `send_file_to_chat`, this tool takes `file`, not `filePath`. Don't hardcode an ID
  in a portable spec. If the text went through but the file failed, don't resend the text.
- **Chats another bot already knows** (Halo 3.0 and later): in the digital human's settings,
  **Messages & Notifications** (消息与通知) →
  **Reachable Contacts** (可联系的联系人) → **Add from existing chats** lists the groups and
  direct chats that other bots on this machine already know. A ticked chat becomes a push
  target for this digital human without having to message it first, and gets its own
  **Send scheduled task results here** (将定时任务结果发送到这里) switch, off by default for a new link.
  Replies in that chat still go to the digital human its bot is bound to; removing the link only
  stops this digital human's pushes to that chat.
- **On a new ownerless bot with Permission Control on, have the intended owner message it
  privately first** (see below).
- If `im-push` is granted but no contact exists yet, the tool is simply absent. The correct
  guidance is then: "connect an IM channel in Settings → Message Channels and have someone
  message this digital human once" — or, on 3.0 and later, add a chat another bot already
  knows as above — not a spec change (`src/main/apps/runtime/prompt/capabilities.ts`).
  For a WeCom group, have someone @mention the bot in the intended group. Use a chat allowed
  by Reply Scope.
- **Delivered pushes are recorded** (Halo 3.0 and later): a message or file sent with
  `notify_bot`, a pushed run result and a question for the owner are normally written into that chat's
  history in Halo under a **Sent proactively** (主动发送) label, and become the chat's latest
  message. Before 3.0 they were not, so a reply to a push showed up there without the message
  it answered.
  Look under **IM / Remote** (IM / 远程) on the digital human the chat belongs to. A listed
  contact may go offline or lose its binding.
  Check the send result; if a push was accepted but reply context couldn't be recorded, don't
  resend it just to restore context. If a relay includes `reply_to`, use it only for the
  authorized response, not as permission to read or forward the rest of a conversation.

**Automatic result forwarding is not a `notify_bot` call.** With **Send scheduled task results
here** checked, Halo attempts to send nonempty final text after a successful run, not ordinary
chat replies, errors or a run waiting for an answer. It doesn't attach generated files. A
**manual run can also send to every selected chat**, even with IM Push switched off. Check all
recipients before testing; clear the recipient checkbox to stop forwarding. Switching off IM
Push hides **Reachable Contacts** in settings but doesn't clear those choices. Review the entire
result for that audience. Don't send it again with `notify_bot`. If only exceptions should be
sent, use a conditional push instead of forwarding every successful result. A successful run
alone doesn't prove delivery.

**Check before changing a recipient.** When available, consult `halo_api_ref`'s `channels` group
for the current bot status and `channels` or `digital-human` for sessions and linked chats. Only
real IM sessions (`source: "im"`) are candidates. For this digital human's own chat check
`proactive`; for another bot's chat, check this digital human's entry in `pushLinks` and its
`autoSync` flag. The linked record's top-level `appId` identifies the original owner, not the
sender being added. Use the appropriate exposed operation only with authorization, then read
back the selection. Don't remove the original chat to turn off a link; that also removes other
senders' links.

A and B are independent: an app can be conversational without pushing, or push from scheduled
runs without ever being bound to a chat.

For example, it can push through a linked contact without having a bot bound to it.

## Questions you should NOT ask

- ~~"Should it respond to every message, or only when @-mentioned / prefixed with X?"~~ — In
  WeCom group chats the platform only delivers `@`-mentioned messages to the bot; Halo never
  sees the rest. Nothing to configure — and the mentions stay in the text the digital human
  reads (`message-channels/wecom-bot.md` §5).
  Don't apply this rule to every channel.
- ~~"Which subscription type receives WeCom messages?"~~ — None. Omit `subscriptions`. Do not
  use `source.type: "wecom"`; it is schema-only with no event producer.
- ~~"Which chat IDs should trigger this?"~~ — Scoping is implicit in which bot instance the
  user binds to the app, not an ID list in the spec.
  For an outbound push, ask for the person or group if unclear, not a technical ID.

## Legitimate requests whose answer is "not in the spec"

These behaviors are real but live on the IM channel *instance*, not the App Spec.
`create_automation_app` / `update_automation_app` cannot set them — tell the user where to go:

| What they want | Where it is configured |
|---|---|
| Reply only in groups, or only in DMs | Settings → Message Channels → edit the instance → **Reply Scope** (`replyScope`: `all` / `group` / `direct`) |
| Restrict who may command the bot | Same place → **Permission Control** (`owners` allowlist, `guestPolicy`) |
| Streaming replies | Same place → **Streaming** (`streaming`, opt-in, default off) |

These are WeCom controls; not every channel offers them. WeCom Streaming requires **Quote
Reply (Group)**. Don't broaden owner access to get around a guest restriction.

## Built-in behaviors worth knowing (informational, not configurable)

- The first identifiable person to DM an ownerless permission-controlled instance is auto-bound as owner;
  group chats never auto-claim.
  This happens even with group-only reply scope. Have the intended owner message first and
  check the confirmation.
- `/halo-stop` (also `/stop`, `/halo-cancel`) aborts the running generation for that chat;
  `/halo-clear` (also `/clear`, `/halo-reset`) resets its context. Both are handled before the
  message reaches the AI, case-insensitively. In a direct chat the command must be the whole
  message. In a group it also counts as the **last word of a message that starts with `@`** —
  `@Halo AI 团队 /stop`, `@Halo @助手 /clear` — because group messages carry the bot's mention
  and a bot name may contain spaces (Halo 3.0 and later; `message-channels/wecom-bot.md` §5).
  Text after the command, no `@` at the start of a prefixed command, or no slash makes it an
  ordinary message. A message consisting only of `/stop` or `/clear` also counts if delivered.
- When the app asks for a decision (an escalation, `report_to_user`), the bound bot tries to send the
  question to its owner's direct chat (Halo 3.0 and later). In 3.0.4 and later the owner just replies there in
  their own words: the AI receives the open question with a temporary grant and submits only what
  the owner said — the same as answering in Halo. There is **no `/answer` command and no question
  number** to type. Groups get no question; only the group a team's work came from hears that
  one is waiting. Nothing in the spec configures this; who receives the question follows the
  instance's permission control (`message-channels/index.md` §2). The owner no longer has to open
  Halo to unblock it.
  **Decisions are private.** For `type: "escalation"`, each enabled, connected bot serving the app or
  its team can send to the known direct chats of current owners. **Without Permission Control,
  the bot's own direct chats selected for result delivery receive questions instead.** Check
  that audience before enabling delivery. A link to another bot's chat doesn't confer this
  authority. If delivery fails, the question remains in Halo until answered, closed or expired.
  The grant is for that answer alone. If unavailable or expired, ask the owner to answer in Halo.
- A message arriving while the app is still answering may join the turn in progress or be
  buffered and merged into the next round — never run concurrently in the same chat.
  A message with different permissions cannot join that turn. Don't promise a separate run per message.
