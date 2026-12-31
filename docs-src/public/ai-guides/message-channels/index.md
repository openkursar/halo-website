# Message Channels — WeCom Bot, WeChat iLink Bot, Feishu Bot, and IM Wiring

Last updated: 2026-12-30

Read this whenever the user wants a digital human reachable from an IM app (WeCom, WeChat,
Feishu), asks "why isn't my bot replying", or confuses the available channel types. This document
covers the **channel/instance layer** — how a bot connection is created, authorized, and bound
to a digital human. For the inbound/outbound *messaging* mechanics once a channel exists
(triggering, `notify_bot`, what NOT to ask), read `create-digital-human/im-triggers.md` — the
two documents are complementary. Never collect credentials, authorization links or QR codes in chat.

| Document | Read it when |
|---|---|
| §1a of this document | "配企业微信", scheduled results, conditional pushes or a one-way alert; for mail see `email-setup/index.md` |
| §3 of this document | Connecting an existing digital human, creating a new one by scanning, or routing to a team member — the starting screen changes the result |
| §4 of this document | Connected but silent, reconnecting or missing contacts; for a pending decision see §2 |
| `message-channels/wecom-bot.md` | Setting up, debugging, or explaining **WeCom Intelligent Bot** (企业微信智能机器人) — QR onboarding, manual setup, permission control, owner claiming, real-name resolution, group @mentions and commands |
| `message-channels/weixin-ilink.md` | Setting up or debugging **WeChat iLink Bot** (微信个人号机器人) — QR login, session expiry, its narrower feature set |
| §1b of this document | Setting up or debugging **Feishu Bot** (飞书机器人, Halo 3.0 and later) — QR onboarding, manual setup, the group @mention rule |
| `create-digital-human/im-triggers.md` | Inbound/outbound message mechanics once a channel is connected: `@`-mention rule in groups, `notify_bot`, what fields do NOT exist in the App Spec |

## 1. The #1 confusion: which IM channels exist, and two different "WeCom/WeChat bot" products

Which bidirectional IM channel types Halo's Settings → Message Channels (设置 → 消息通道) page
offers depends on the Halo version and build:

- **Halo 3.0 and later — three:** WeCom Intelligent Bot, WeChat Bot, and Feishu Bot (飞书机器人,
  §1b).
- **Halo 2.1.x — two:** WeCom Intelligent Bot and WeChat Bot. There is no Feishu Bot card; Feishu
  exists there only as a one-way notification channel (§1a).

`src/shared/types/im-channel.ts`'s `IM_CHANNEL_TYPES` tuple lists four (`wecom-bot`, `feishu-bot`,
`dingtalk-bot`, `weixin-ilink-bot`). From 3.0, three have a real `ImChannelProvider`
implementation, registered in `src/main/apps/runtime/index.ts`:

```
imChannelManager.registerProvider(new WecomBotProvider())
imChannelManager.registerProvider(new WeixinIlinkBotProvider())
imChannelManager.registerProvider(new FeishuBotProvider())
// Future: imChannelManager.registerProvider(new DingTalkBotProvider())
```

`dingtalk-bot` exists only as a type-level tag and a UI label mapping — there is no provider, no
connection, no way to create an instance. **Never offer DingTalk as a bidirectional IM channel to
a user** (DingTalk *does* exist for one-way notifications — see §1a). **Offer Feishu Bot only when
the user's Message Channels page shows a Feishu Bot (飞书机器人) card** — check available providers
(§4) or ask them to look rather than assuming; on a 2.1.x build it is not there.

WeCom Intelligent Bot and WeChat Bot look similar in the UI but are built on unrelated platform
APIs and must never be conflated when talking to a user:

| | **WeCom Intelligent Bot** (企业微信智能机器人) | **WeChat Bot** (微信机器人) |
|---|---|---|
| Provider type | `wecom-bot` | `weixin-ilink-bot` |
| What account it runs as | An official WeCom (企业微信) **AI Bot** feature, created inside a WeCom workspace | The user's own **personal WeChat (微信) account**, automated via an API called "iLink" |
| Underlying transport | Persistent WebSocket to `openws.work.weixin.qq.com`, using `@wecom/aibot-node-sdk` (`wecom-bot.provider.ts`) | HTTP long-polling against `ilinkai.weixin.qq.com` (`weixin-ilink.provider.ts`, `ilink-api.ts`) |
| Setup credential | `botId` + `secret` (a config field pair), obtained via QR scan-authorization or typed in manually | `bot_token` obtained **only** via QR login in the UI — there are no manually-typed credential fields (`configFields: []` in `weixin-ilink.provider.ts`) |
| Group chat support | Yes — group and direct | Direct chats only (`chatType: 'direct'` is hardcoded in `weixin-ilink.provider.ts`; there is no group concept) |
| Permission control (owners/guests) | Exposed in Settings UI (`ImInstancePermissionSection.tsx`) | **Not exposed in the UI at all** — the `WeixinIlinkInstanceCard.tsx` component has no permission section. Treat anyone who messages the bot as having owner-level access to the backend's available abilities |
| Streaming replies | Configurable per instance | Not implemented — no `streaming` handling in `weixin-ilink.provider.ts` |
| Multi-device behavior | Explicit standby/arbitration — see `wecom-bot.md` | Not implemented; a new QR login replaces the token, account ID and base URL for that instance |

If a user says "企业微信号" or "ilink" while trying to set up a work-facing group bot, they
almost certainly want **WeCom Intelligent Bot**, not the iLink channel — iLink automates a
*personal* WeChat account and cannot join WeCom's enterprise workspace at all. Confirm which
platform (WeCom app icon vs. WeChat app icon) they mean before proceeding.

## 1a. "配企业微信" has a second, unrelated meaning — IM channels vs. notify-channels

Before doing anything, work out whether the user wants a **conversation** or a **one-way
alert**. Halo has two completely separate WeCom integrations and the phrase "配置企业微信"
(or just "WeCom") is genuinely ambiguous between them:

| | **IM channels** (this document) | **Notify channels** |
|---|---|---|
| Direction | Bidirectional — the bot receives messages and replies | One-way outbound only — Halo pushes a message, nothing comes back |
| Purpose | A digital human you chat with over WeCom/WeChat/Feishu | A digital human tells you something happened (a scheduled run finished, an alert fired) |
| Source | `src/shared/types/im-channel.ts`, `src/main/apps/runtime/im-channels/` | `src/main/services/notify-channels/` — `wecom.ts`, `dingtalk.ts`, `feishu.ts`, `email.ts`, `webhook.ts` (all five implemented) |
| Configured via | Settings → Message Channels → **WeCom Intelligent Bot** / **WeChat Bot** / **Feishu Bot** (3.0 and later) cards, or a digital human's **Bot Access** (§3) | Settings → Message Channels → the **One-way** (单向) notification cards further down the same page (WeCom/DingTalk/Feishu/Email/Webhook) |
| App Spec field | Not in the spec at all — see §2 | None. `output.notify` is schema-only: the runtime never reads it, so do not write it into a spec. `notify_channel` loads on its own once any notification channel is enabled in Settings, and offers only the enabled ones (`src/main/apps/runtime/notify-tool.ts:118-148`); the model decides when to call it, so ask for the push in `system_prompt`. Desktop toasts follow the digital human's own **Messages & Notifications** (消息与通知) › **System Notifications** (系统通知) level: **Important** (default — milestones, escalations, outputs), **All** or **None** (`AppConfigPanel.tsx`, `userOverrides.notificationLevel`) |
| Agent tool | None — replying is just normal chat output. Proactive messages to known chats are separate (below) | `notify_channel` (the app decides at runtime whether to push) |

Concretely: DingTalk **does exist** in Halo, but only as a one-way notify-channel — never offer it
as a chat-back bot (§1). Feishu has a notify-channel and, from Halo 3.0, also the
bidirectional Feishu Bot (§1b). WeCom likewise has a real notify-channel *and* a real IM channel.
In each case the two are configured independently — enabling one does not enable the other. Ask
the user "do you want to talk to it, or just get notified by it?" when it isn't obvious which they
mean.

**“Send it to our group” can still mean a bot chat.** Check the intended destination and frequency:

- **Every scheduled result to a chat:** digital human → **Messages & Notifications** (消息与通知) →
  **Reachable Contacts** (可联系的联系人) → **Send scheduled task results here** (将定时任务结果发送到这里).
  Halo forwards nonempty final text after successful runs, not errors or pending decisions
  (`execute.ts`, `im-auto-sync.ts`). **Manual runs can also reach every selected chat.** Review
  recipients before testing. Don't send a second copy. Switching off IM Push hides the contact
  controls but doesn't stop automatic delivery. To stop it, clear the recipient checkbox. For direct
  chats, check the decision implications in §2 before changing it.
- **Only certain results to a chat:** leave that box clear. Under **Model & Capabilities** (模型与能力)
  check **IM Push** (IM推送), normally on. Give a condition and destination, e.g. “Use `notify_bot`
  to message the operations group only if a check fails.” The tool needs permission and an available
  contact; verify which chat it names. An ordinary inbound reply needs neither.
- **One-way alert:** `notify_channel` is subject to the current request's permissions. Tell the
  digital human when to call it and which channel to use. This is independent of bot binding,
  IM Push and mailbox access.

For one-way WeCom use **Corp ID, Agent ID, Secret**, not a Bot ID. **Check the recipients before
sending:** a blank Default User ID falls back to `@all` even if a Default Party ID is supplied
(`notify-channels/wecom.ts`). Don't assume a department alone limits delivery. Feishu uses App ID
and App Secret with chat or user defaults; DingTalk uses App Key, App Secret and Agent ID. Webhook
sends HTTP to the configured URL; check method, headers and any signing secret in Settings.

**Test** can contact a real destination. Get authorization first. In this version WeCom, Feishu and
DingTalk tests check token acquisition, Email verifies SMTP, and Webhook sends a fixed test payload
(`notify-channels/index.ts` and the five providers). None tests an incoming bot conversation. Don't
claim receipt without evidence from the intended destination.

## 1b. Feishu Bot (飞书机器人) — Halo 3.0 and later

A Feishu / Lark app bot on Feishu's long connection (`feishu-bot.provider.ts`, built on
`@larksuiteoapi/node-sdk`). It uses the same instance-to-digital-human binding and the same
inbound gates as the other channels (§2). Only describe it after the user confirms their Message
Channels page has a **Feishu Bot** (飞书机器人) card (§1).

- **Onboarding.** Expand the Feishu Bot card → **Scan to add** (扫描添加) and scan with the Feishu
  app. On the confirmation page the user can rename the bot and change its icon; keeping the
  availability scope to themselves or a few members usually lets the tenant publish the app
  without admin review. Scan-to-add from global Settings creates and binds a default digital human;
  to keep an existing digital human, start there instead (§3). **Manual setup**
  (手动设置) instead takes the **App ID** and **App Secret** (应用密钥) of an existing Feishu app,
  plus the **Deployment** (部署): Feishu (China) (飞书（中国）) or Lark (International)
  (Lark（国际版）).
  Use a bot with long-connection message events. Have the user enter credentials directly in
  Halo, choose the backend, check **Permission Control** and enable it. If the
  connection won't start, check the deployment and the App ID format (`cli_` followed by 16 hex
  characters). If Feishu rejects the credentials, verify the ID and secret belong to the same app.
- **Owner.** As with WeCom, setup does not tell Halo who the owner is: right after setup the user
  sends the bot one direct message, and the first person to message it in a direct chat becomes
  its owner. Owners and guests are managed with the same permission editor as WeCom, guest skills
  included (`message-channels/wecom-bot.md` §3).
  Auto-claim requires permission control on and no owners listed. Scanning enables this; manual
  defaults vary. Have the intended owner message it before widening access.
- **Groups.** **Require @mention in groups** (在群聊中需要 @ 提及) is on by default, so the bot
  answers only group messages that @ it. Feishu delivers un-mentioned group messages at all only
  when the tenant granted the sensitive "all group messages" permission; only then does turning
  the toggle off let the bot answer every delivered group message. **Quote Reply (Group)** (引用回复（群聊）)
  decides whether group replies quote the triggering message; direct messages never quote.
  Also check **Reply Scope** (§2).
- **Replies.** **Streaming** (流式传输) shows progress live in a Feishu card that is then replaced
  by the final answer; with it off, only the final reply is sent, plus the **Processing Notice**
  (处理中提示) described in §2. The bot can also send files into the chat.
- **One machine per bot.** Feishu hands each event to exactly one connection, so the same App ID
  connected from two machines splits the messages at random between them. Keep a given bot on one
  Halo; Halo also refuses duplicate enabled connections for the same App ID on one installation.
  That includes trying to bind a second enabled instance of a bot already in use by another
  digital human (`binding.ts`). Rebinding the existing instance is different (§3).
- **"Connected · no messages received yet"** (已连接 · 尚未收到消息) means the link is up but nothing
  has arrived — typically the Feishu app is still waiting for administrator approval, or the person
  messaging it is outside its availability scope. A direct message from an in-scope user clears it
  once it reaches Halo.
  If the inbound count stays at zero (§4), check publication, approval, scope and event delivery.
  If it rises but there's no answer, follow the inbound checks in §4 instead of pairing again.

## 2. Shared architecture — read once, applies to every channel type

**“Can a customer in this group read my other chats?”** A digital human's IM turn doesn't get
`conversation_read` or `conversation_send`, even if **Conversation Collaboration** is enabled
for the owner's local chats and independent runs. This exclusion applies to IM sessions, not
just guests. A bot treating someone as an owner doesn't turn an IM thread into a desktop chat.
Don't promise complete isolation from that fact: check the actual sender rules, accessible
memory, knowledge sources, files, external tools and where results are forwarded. Never test
by reading a private conversation into the group. For a team, check the team's own shared
context separately. See `spaces-and-agents/index.md` and `knowledge-base/index.md`.

- **Active instance = one live connection, bound to exactly one digital human.** Each configured "Bot"
  in Settings is an `ImChannelInstanceConfig` (`src/shared/types/im-channel.ts`) with an `appId`.
  Several instances may point at the same digital human (N:1), but one instance never serves
  two apps. This binding is what "which digital human answers this bot" means. With `teamId`,
  that digital human is a named team member answering in the team's context (§3).
- **All inbound messages funnel through one place**: `src/main/apps/runtime/dispatch-inbound.ts`.
  Whatever channel-specific detail you're debugging, the gates it applies (owner-claim,
  `replyScope`, busy-buffering, permission context) are identical for every provider type.
  Not every provider exposes every setting. WeCom and Feishu **Reply Scope** (回复范围) selects
  all, groups only or direct only. A scope rejection isn't a connection failure.
- **Config lives in `config.json` under `imChannels.instances[]`**, managed through
  Settings → Message Channels (设置 → 消息通道) and Bot Access. There is no per-channel config file.
- **An instance with no `appId` or `enabled: false` never connects** — `ImChannelManager` only
  calls `createAndStartInstance` when both are set (`manager.ts`).
  A duplicate credential can also prevent the later enabled, bound instance from starting.
- **Processing Notice** (处理中提示, Halo 3.0 and later) — a switch on every bot card (WeCom,
  Feishu, WeChat), **on** by default. With Streaming off, a reply that has not arrived within 5
  seconds is preceded by "已收到，正在处理…" so the sender knows the message arrived; a faster
  reply comes alone. Switched off, only the final reply is sent. While Streaming is on the
  switch is greyed out: the streaming message itself shows the status. Before 3.0 that notice was
  sent at once for every message and could not be turned off.
  The switch doesn't cover separate acknowledgments for messages added while the digital human
  is already working (`dispatch-inbound.ts:993-1003`).
- **"?" next to each setting** (Halo 3.0 and later): the reply and permission settings on a bot card
  each have a **?** that opens a short explanation, and it opens with a tap on a phone or in the
  remote web page too. Point the user at it rather than paraphrasing a setting from memory.
- **Answering the digital human's questions in IM** (Halo 3.0 and later). When the digital human
  asks for a decision, every enabled, connected bot bound to it — or to its team — tries to send the
  question at once (`src/main/apps/runtime/im-escalation.ts`). **There is no `/answer` command and
  no question number to type**; never tell a user to type one.
  - **Direct chats only.** The question reads "「name」的任务需要你决定：{summary}", then the
    details (cut at 1500 characters, with "（完整内容请在 Halo 里查看）" when more is in Halo),
    then the choices as `A.`, `B.` … — sub-questions are numbered `1.`, `2.` when the
    escalation includes a list of questions — and ends with "直接回复我就行，也可以在 Halo 里回答。"
    (`formatQuestion()`, `im-escalation.ts:120-139`).
  - **Who receives it** (`receivesImQuestions()`, `im-sender-standing.ts:43-52`): with permission
    control on, the direct chats of the IDs in the owner list; with it off, this bot's own direct
    chats whose **Send scheduled task results here** (将定时任务结果发送到这里) is on. **Selecting
    a private chat in this case can also let that person answer questions.** A linked push
    destination on another bot is not an owner chat. Halo only knows a direct chat once someone
    has messaged the bot there — an owner who gets no questions should message the bot once.
    Check whether the DM passed Reply Scope and registered (§4).
  - **Groups** get the question never. Only the group a team's work came from is told
    "「name」的这项工作在等主人决定。主人可以直接回复机器人的私聊，或在 Halo 里回答。"; selecting a
    group for results doesn't subscribe it to questions.
  - **The answer is an ordinary reply** in that direct chat, and it does reach the AI: the runtime
    attaches the open question and a short-lived grant for that one answer, and the AI submits only
    what the owner actually said (`relay-actions.ts:63-112`). If the question was already
    answered, closed or expired, the AI says so (`relay-actions.ts:32-43`). There is no fixed
    confirmation text, and the first accepted answer wins, from IM or Halo alike.
    For multiple questions keep the answers in question order. If you can't submit the answer,
    ask the owner to answer in Halo; don't claim it went through (`relay-actions.ts:110-118`).
  - An owner's direct message is accepted for this even when **Reply Scope** excludes direct
    chats, while a question is open (`dispatch-inbound.ts:808-819`) — with permission control off,
    that means a direct chat selected for results. The question also stays answerable in Halo,
    including whenever the bot was offline.

## 3. Configuration — shortest path

**Already have the digital human?** In its settings go to **Messages & Notifications → Bot
Access** (消息与通知 → 机器人访问权限). Choose **Scan to add a bot** (扫码添加机器人) and the
platform, then continue at step 4. Or choose **Bind an existing bot** (绑定已有机器人). This
attaches the bot to this digital human. The section requires a digital human in a space.
**Bot connection settings** opens global settings. **Rebind** reconnects the bot and stops new
messages going to the previous backend. Confirm the move first; to share only a push destination
instead, use §4.

**Want a new default digital human?** Use the global WeCom or Feishu scan flow below.
For iLink, choose an existing backend. For manual WeCom or Feishu credentials use
**Manual setup** in step 3 instead of scanning; follow the matching guide (§1b for Feishu).

1. Open **Settings → Message Channels** (设置 → 消息通道).
2. Expand the **WeCom Intelligent Bot** (企业微信智能机器人), **WeChat Bot** (微信机器人), or —
   on Halo 3.0 and later — **Feishu Bot** (飞书机器人) provider card.
3. Click **Scan to add** (扫描添加) for WeCom or Feishu (recommended — creates and binds a default
   digital human automatically) or **Add Bot** (添加机器人) → **Connect WeChat** (连接微信) for
   iLink.
4. Scan the QR code with the corresponding phone app and approve.
   For iLink from global Settings, choose **Backend** (后端) on the instance card.
5. **WeCom and Feishu** — send the bot one direct message afterward. This is not optional
   busywork: the scan-auth flow never tells Halo the scanning user's inbound ID (for WeCom, its `userid`),
   so Halo cannot know who the owner is until they message the bot once (`dispatch-inbound.ts`'s
   owner auto-claim gate, detailed for WeCom in `message-channels/wecom-bot.md` §3). With permission
   control on and the list empty, the first direct sender becomes owner. **Do this immediately,
   before inviting others.** Check the owner list.
6. Confirm the instance card shows a green **Connected** (已连接) dot.
   Verify the reply in the intended chat (§4).

**Want a team member to reply?** On the global card select **Backend** (后端) → the named
member under the team. That member answers as part of the team and can involve teammates.
Verify the reply again after a change.

Full field-by-field detail, the manual (non-QR) setup path, and permission control are in the
per-channel companion documents (§1b for Feishu) — read the one matching the user's platform
before configuring anything, since the setup flows differ even on the same settings page.

## 4. Verification

If `halo_api_ref` is available, use its **channels** group first. Look up the actual operations
there; don't assume a public HTTP route is available to you. Without access, ask the user for the
card's state, intended backend and non-secret error text. Don't ask them to paste config or logs.

- **“Which bot is this?”** Check per-instance status for binding, enabled state, link and last
  error. The legacy WeCom summary can't distinguish bots. Provider fields, permission defaults
  and notification product help are not current configuration. If needed, use **settings** for
  masked, read-only configuration or credential failures. Don't treat fallback defaults after a
  read failure as saved settings. Pairing, creation and rebinding belong in the UI.
- **“Where did the message go?”** Check the digital human's **IM / Remote** (IM / 远程) tab or
  list its threads (**channels** or **digital-human**). Look for `source: im`, not a local or HTTP
  thread. Check linked chats separately. For Feishu, compare reachability and inbound count before
  and after a user message. Don't inject a test via the digital human's chat API: it refuses IM
  threads. An arrival isn't proof the digital human answered.
- **“Can you fix it?”** Use only the authorized operation on the verified target. For a single
  broken connection prefer the instance-specific retry over reconnecting every WeCom bot or
  reloading all channels. For automatic results distinguish the bot's own recipient setting from
  a push link on another bot; removing a chat can also remove its name and other push links, and
  it can reappear on the next incoming message. After a change re-read the affected status or
  recipient setting. Report configuration, a successful run and actual delivery separately.

**Read the signs in order:**

- **Ask the user to look at the instance card's connection dot** in Settings → Message Channels.
  A green dot / "Connected" (已连接) means the transport is live. A sky-blue "Standby" dot
  (WeCom only) means the same bot credential is already active on another device — that's normal,
  not broken; see `wecom-bot.md`.
- **Disabled, unbound or Binding unavailable** (绑定已失效): check that the backend exists in a
  space, is selected and the instance is enabled. Don't create a duplicate.
- **Connecting / Reconnecting:** Halo retries automatically. Check the last error and retry time.
  **Reconnect now** (立即重新连接) retries immediately. If a proxy meant only for AI requests keeps
  failing, **Connect directly** (直接连接) changes the route for message channels, not just one bot.
  Confirm network policy and authorization first.
- **Stopped:** correct the cause before reconnecting. An expired WeChat login needs another scan.
- **Connected but silent:** check which backend and machine answer, first owner DM, scope and
  group @mention. If only a guest can't act, check guest permissions and the digital human's own
  capabilities. Don't disable permission control as a test.
- **The only real end-to-end check is a live message.** Ask the user to send the bot a message
  from their phone and confirm the digital human replies. This is the sole way to verify the full
  path (owner claim → replyScope → dispatch → agent run) — a green connection dot alone does not
  prove a message will be accepted (e.g. it can still be blocked by `replyScope` or an unclaimed
  owner, both silent-to-the-dot conditions).
  Use a harmless question in the intended chat.
- **An IM session only appears after a real inbound message passes the gates.** If the user says
  they don't see the new contact/session in the digital human's **IM / Remote** list, try the same
  live-message test above in an allowed chat, with an @mention in the group if required. A first
  DM can claim ownership under group-only scope without registering a chat (`dispatch-inbound.ts`
  checks scope before registration). If another bot already knows that chat and the user only
  wants to send there, choose **Reachable Contacts → Add from existing chats** (从已有会话添加).
  The original bot still carries the push and handles incoming replies. Check
  that it's online; for `notify_bot` check IM Push too. For iLink, even a listed contact may need
  to message the sending bot again after restart (`message-channels/weixin-ilink.md` §4).

## 5. Do not ask / do not assume

- **Do not ask which subscription type receives IM messages.** IM channels are configured
  entirely outside the App Spec (Settings → Message Channels or Bot Access), not via `subscriptions`. See
  `create-digital-human/im-triggers.md` §"Questions you should NOT ask".
- **Do not offer to type in a WeChat iLink `bot_token`.** There is no manual-entry UI for this
  channel — `weixin-ilink.provider.ts`'s `configFields` is an empty array. QR login is the only
  onboarding path.
- **Do not assume WeChat iLink supports group chats, permission control, or streaming.** None of
  the three exist for this channel (see the comparison table above); don't ask the user to
  configure them, and don't promise them.
- **Do not assume a "Disconnected" WeCom instance is broken** before checking whether it's
  actually in `standby` — that state means it's working correctly, just yielded to another
  device, and is a normal condition, not a failure.
- **Do not offer Feishu Bot on a build whose Message Channels page has no Feishu Bot card.** It
  exists from Halo 3.0; on 2.1.x Feishu is only a one-way notification channel (§1a).
- **Do not suggest running the same Feishu bot on two machines.** Unlike WeCom there is no standby
  arbitration — Feishu splits the messages between the two connections (§1b).
