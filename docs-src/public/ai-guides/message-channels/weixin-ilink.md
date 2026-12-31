# WeChat Bot / iLink (微信机器人) — Setup, Limits, Diagnosis

Provider type: `weixin-ilink-bot`. Source: `src/main/apps/runtime/im-channels/weixin-ilink.provider.ts`,
`ilink-api.ts`, `ilink-media.ts`, `src/main/ipc/weixin-ilink.ts`. UI:
`src/renderer/components/settings/WeixinIlinkInstanceCard.tsx`, `apps/AppBotBindingSection.tsx`.

Read `message-channels/index.md` first — this channel automates a **personal WeChat (微信)
account**, not WeCom's enterprise "Intelligent Bot" feature. If the user wants group-chat
support, permission control, or streaming, they want `message-channels/wecom-bot.md` instead —
none of those three exist here.
For Feishu users, see `message-channels/index.md` §1b.

## 1. What this actually is

`weixin-ilink.provider.ts`'s header states it plainly: "WeChat Personal Bot via iLink API
(微信个人号 via iLink API)". It automates the user's own personal WeChat account through the
iLink HTTP API (`https://ilinkai.weixin.qq.com`), using long-polling
(`POST /ilink/bot/getupdates`, default 35s hold per call) for inbound and `POST
/ilink/bot/sendmessage` for outbound. There is no WebSocket, no official WeCom involvement, and
no manual credential entry in the UI — everything is obtained through a QR login.
This is not a way to browse the user's WeChat contacts and history.

## 2. Setup — QR login is the only path

`configFields` in `weixin-ilink.provider.ts` is an empty array — do not offer or invent manual
fields (bot token, API key, etc.) for this channel.

Prefer reusing an existing entry over adding a duplicate. If the user already has a digital
human in a space, start in its settings:
**Messages & Notifications → Bot Access → Scan to add a bot → WeChat bot** (消息与通知 →
机器人访问权限 → 扫码添加机器人 → 微信机器人). This binds it directly. Otherwise:

1. In **Settings → Message Channels** (设置 → 消息通道), expand **WeChat Bot** (微信机器人), click **Add Bot**
   (添加机器人) to create an empty instance, then **Connect WeChat** (连接微信).
2. Halo requests a QR code (`GET /ilink/bot/get_bot_qrcode`) and renders it.
3. The user scans with WeChat. The status goes from `scaned` (waiting for confirmation) to `confirmed`
   (`weixinIlinkPollAuthStatus`, polled every ~2s, `WeixinIlinkInstanceCard.tsx`). Have them
   **confirm on the phone** with the intended WeChat account.
4. On `confirmed`, Halo persists `bot_token` + `accountId` (`ilink_bot_id`) + `baseUrl` into the
   instance config and reloads the channel manager. The token is saved as `botToken` and the
   instance is enabled, but long-polling won't start until it's bound.
5. Bind a digital human or named team member under **Backend** (后端) in the instance card — same
   binding model as every other channel (one instance → exactly one backend). Check the link,
   then have the user send a harmless direct message and confirm the answer in that chat. A scan
   alone isn't a chat.

There is no separate "manual setup" button for this channel — every instance goes through this
QR flow, including reconnecting after a session expiry.

Even if `halo_api_ref` → **channels** shows an operation to replace an existing instance's
token, it cannot pair a new bot. Replacing that credential changes which identity Halo uses;
**Disconnect** clears the saved login. Neither is a diagnostic step. Never ask for a QR
screenshot or credentials in chat.

## 3. What is NOT available (do not offer, do not promise)

- **No group chats.** `chatType: 'direct'` is hardcoded in the inbound handler — this channel
  only ever produces direct-message conversations.
- **No permission control UI.** `WeixinIlinkInstanceCard.tsx` has no owners/guest section.
  Treat anyone who can message the connected bot as having owner-level access to the bound
  digital human's abilities, subject to its own limits. There is no per-contact restriction here.
- **No streaming.** The provider builds a plain `ReplyHandle` with only `send`; there is no
  `streaming` capability.
- **No manual credential entry.** See §2 — QR login only.

## 4. Message semantics worth knowing

- **`context_token` gates every outbound send.** WeChat's protocol requires echoing back the
  `context_token` from the message being answered; for pushes Halo caches the latest one per
  `${accountId}:${userId}`. **Proactive push (`notify_bot`, auto-sync) to a contact who has never
  messaged first will fail** — `pushToChat` explicitly returns `false` with "no context_token —
  blocked until next inbound message from user" until that contact sends at least one message.
  This is a hard protocol constraint, not a Halo limitation to route around.
  The cache lives in memory. After restarting Halo or recreating the bot instance, even a saved
  contact may need to send a fresh direct message to **that sending bot**. Linking a chat from
  another bot or enabling IM Push cannot supply the missing context. Never request the token.
- **Session expiry ends the connection, not just one call.** iLink signals expiry with
  `errcode`/`ret === -14` on *either* the poll or the send path. On expiry the instance halts
  itself (`haltOnFatal()`) and requires a brand-new QR login — there is no silent token refresh.
- **Media items degrade gracefully.** A failed image/file/video download becomes a text
  placeholder (`[Image — download failed]` etc.) rather than dropping the whole message.
  Ask for the missing item again; don't claim to have read it. Files can also be sent back in
  the chat when the file tool is available and the user authorized the send.
- **Processing Notice** (处理中提示, Halo 3.0 and later) is the one reply setting on this card: on by
  default, a reply slower than 5 seconds is preceded by "已收到，正在处理…"; off, only the final
  reply is sent (`message-channels/index.md` §2).
- **The digital human's questions** (Halo 3.0 and later): with no permission control there is no
  owner list, so a question is sent only to this bot's own direct chats that have **Send scheduled
  task results here** (将定时任务结果发送到这里) on in the digital human's bot sessions. The answer
  is a plain reply in that chat — there is no `/answer` command or question number to type
  — and whoever writes in that chat can give it. Details in `message-channels/index.md` §2.
  Select only trusted recipients. If the bot lacks reply context, check the original work in
  Halo and answer there.

## 5. Diagnosis

If `halo_api_ref` is available, use **channels** to check the actual instance's binding, state,
last error and IM sessions first. Otherwise ask for those non-secret details on the card. A saved
session does not prove live reply context. Only retry or change a connection with authorization;
check its state again and verify a real direct reply before declaring success.

| Symptom | Likely cause | Where to check |
|---|---|---|
| QR code shown but never reaches "connected" | User hasn't scanned or confirmed yet, or scanned with the wrong WeChat account | Re-generate an expired QR code via **Refresh**; confirm the phone's WeChat account is the one meant to run the bot |
| Connecting or reconnecting | Ordinary network problems are retried automatically | Check access to `ilinkai.weixin.qq.com` and the message-channel proxy route before replacing the login |
| Instance was connected, now stopped with session expired | Session expired (protocol code `-14` on receive or send) | Console on receive: `Session expired (code -14) — re-auth via QR required`. Redo the QR login on the existing card (§2); network retries cannot renew a login |
| Connected but no conversation | Wrong backend or chat type | Check **Backend** and test a direct message, not a group |
| `notify_bot` / auto-sync push fails to a known contact | No `context_token` cached for that user | The contact must send at least one message to this bot first — this is a protocol requirement, not configurable (§4). Ask for a fresh message after a restart, even if the contact is listed |
| Direct replies work but scheduled pushes don't | Recipient or delivery path differs | Check the sending bot, selected recipient and a successful run with nonempty final text. For conditional pushes check **IM Push**, the condition and the `notify_bot` result instead; don't send a duplicate |
| Bot only ever sees direct messages, never groups | Expected — this channel has no group support | Point the user at WeCom Intelligent Bot (`wecom-bot.md`) if they need groups |
| A guest/random contact has owner-level access and the user wants to restrict it | No permission control exists for this channel | There is currently no way to restrict access per-contact for `weixin-ilink-bot`; this is a real gap, not a misconfiguration — do not claim a setting exists to fix it |

## Do not ask / do not assume

- **Do not ask for a bot token, API key, or app secret** — there is nothing to type in; QR login
  is the only onboarding path.
- **Do not offer group-chat, permission-control, or streaming options** for this channel — none
  exist (§3).
- **Do not assume a proactive push failure means the channel is broken** — check whether the
  target contact has messaged this bot since it started (§4) before treating it as a bug.
