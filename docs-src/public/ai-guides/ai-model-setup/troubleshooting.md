# AI Model Setup — Troubleshooting

Read this when the user reports a specific failure while configuring or using an AI source.
Every row in the Fetch Models and Test connection error tables below traces to the actual
error-producing code, not a guess.

Start at the **first operation that fails**. Use the user's error text with secrets removed.
Never request a configuration file, a key, a login code or a full authorization URL. Before
retrying a failed task, check whether it already sent a message, changed files or made a purchase.

| What failed? | Check |
|---|---|
| Real chat turn, long conversation or image input | §1 — Errors during a real chat turn |
| Fetch Models, empty list or disabled Save | §2 — "Fetch Models" fails |
| Test connection or an HTTP error during the test | §3 — "Test connection" fails |
| No reply, wrong model, only one conversation, digital human or engine fails | §4 — Chat produces no reply at all |
| Sign-in, missing provider, duplicate accounts or disappearing models | §5 — OAuth login seems stuck / "My provider disappeared from the list" |
| Model configuration or JSON warning | §6 — Model capability panel shows a warning |
| Unexpected bill, token count or missing cost | §7 — “Why did this cost so much?” / “Where did the cost go?” |

For complete setup and switching steps read `ai-model-setup/index.md`. For desktop diagnostics
use `getting-started/index.md`. If `halo_api_ref` is available, inspect **`settings`** for the
masked current configuration, credential failures, engine availability, effective capabilities
and subagent assignments; check **`conversation`** for the affected ordinary chat's selection
when needed. Read only what's relevant. If the settings read failed and returned defaults,
don't diagnose deleted accounts from that snapshot. Use the host UI if an operation isn't
available. Get authorization before changes or billable tests and verify the affected selection
and outcome afterward. Diagnosis alone is not permission to switch providers.

## Errors during a real chat turn (not Fetch Models / Test connection)

Check the account actually used (§4), not just the global default. That's the “current source”
in this table.

These come from the active engine, Halo or the upstream provider while an actual message
is being sent — a different code path from §"Fetch Models" / §"Test connection" below, and it
does **not** classify errors the way those two do: `send-message.ts:235-264`
(`fallbackMessage = err.message || 'Unknown error...'`) can pass through the raw `error.message`
almost verbatim. Windows Git Bash detection or subprocess stderr can replace it. So the exact
text the user sees can vary by provider and engine, or be a Halo-authored message — treat it
as a symptom to classify yourself, not a fixed string to match:

| Symptom (raw text, may vary by provider) | Likely cause | Fix |
|---|---|---|
| `fetch failed` | Network unreachable from the URL configured for the current source | Verify the source's API URL in Settings → AI Model, check network/proxy |
| `401` / `Unauthorized` / `invalid api key` | Current source's key/token is wrong or expired | Settings → AI Model → re-check the key, or re-login for OAuth |
| `403` / `Forbidden` | A valid account may lack the requested permission | Check the organization, plan, endpoint and exact model entitlement before replacing the key |
| `429` / `rate limit` / `insufficient quota` | Provider-side rate limit or exhausted quota | Wait and retry after the rate-limit interval, or switch to a different source with the user's agreement. For quota, check the right account's balance or reset date. |
| `context length exceeded` / context-limit wording | The conversation or large input exceeds the model's actual `contextWindow` (§5 of index.md) | Send `/compact` if offered by the active engine, or start a new conversation with a concise handoff. Reduce large inputs. If the model's real limit is higher than what Halo shows, the model capability preset may be wrong — check/raise `contextWindow` in the model's capability override panel only if the provider confirms the higher limit. Lower an overestimate. `[1m]` is a deliberate long-context choice, not a generic fix. |
| Error after an image was sent, and every message after it also fails | The conversation may have an image block the model or endpoint rejects on every subsequent turn, since context is cumulative | Check **Vision** (the current model's resolved `vision` capability, §5 of index.md) and the provider's actual image support. Before retrying, switch to a source/model whose `vision` is `true`, or correct the override if the model's real vision support is being misreported. If the old history still causes failures, keep it and try a fresh text-only chat. |
| `500` / `overloaded` / generic server error | Provider-side transient failure, or an upstream connection failure reported by a gateway | Check status and gateway detail. Retry after a short wait — a short text turn, not the entire workflow. |
| "There's an issue with the selected model (...). It may not exist or you may not have access to it." | Not necessarily a wrong model — it may be unavailable to this account, withdrawn, or affected by a Claude Code configuration conflict | Compare the exact ID with the account's current catalog and permissions, check for a replacement notice and reselect it. If only Claude Code fails, see §4 before changing any files. |

- Check network/proxy on the host running Halo. Switching the default (the radio button on any
  other source card) need not change a pinned chat (§4).
- A resolved `vision` of `false` can make Halo strip images before sending; it doesn't prove
  the provider rejected an image. For image **creation**, check the separate **Image generation**
  account instead.
- For Claude Code, a possible conflict is `CLAUDE_CONFIG_DIR/settings.json` holding a stale/bad
  value. `ensureSandboxSettings()` (`src/main/services/agent/sdk-config.ts:766-790`) only merges
  in `sandbox`/`skipWebFetchPreflight` keys and preserves everything else already in the file —
  it does not repair a bad `model`/other field.

I could not verify in code why `settings.json` would end up holding a bad model field in the
first place — flag this as unresolved root cause if the user hits it repeatedly.

## "Fetch Models" fails

**Fetch Models (获取模型)** queries the catalog, not chat. A provider can allow generation but
not list models, or list a model the account cannot run. Verify the intended address with the
provider **before pasting the key**: pasting can start a lookup immediately. Read any gateway
detail after the message. A preset's specific list path overrides the default endpoint below.

Triggered by `fetchModelList` (`src/main/services/ai-sources/model-list.ts:45-138`), which
calls the provider's `/v1/models` (or `/models`) endpoint and classifies the failure
(`src/shared/model-fetch-error.ts`). The renderer shows one of these exact messages
(`src/renderer/utils/model-fetch-error.ts:5-33`, with Settings form variants in
`src/renderer/utils/model-list-failure.ts:11-22`):

| Message shown | Underlying code | Root cause | Fix |
|---|---|---|---|
| "Invalid API Key or no permission" | `MODEL_FETCH_UNAUTHORIZED` (HTTP 401/403) | Wrong/expired key, or key lacks model-list permission | Re-check the key; some gateways issue separate keys per capability |
| "The gateway refused this key" (Settings) | `MODEL_FETCH_UNAUTHORIZED` (HTTP 401/403) | Same refusal as above; the gateway may also restrict the network the request came from | Check the gateway detail and the new-account save rule below |
| "Endpoint not found, check the URL" | `MODEL_FETCH_NOT_FOUND` (HTTP 404) | Wrong base URL, unsupported list endpoint, or `/v1` was appended where it shouldn't be | See the URL-normalization note below |
| "Rate limited or out of quota" | `MODEL_FETCH_RATE_LIMITED` (HTTP 429) | Too many requests, or plan quota exhausted | Wait, or check the provider's dashboard |
| "Request timed out, check the server or proxy" | `MODEL_FETCH_TIMEOUT` | List read did not finish within its deadline (normally 15s, `model-list.ts:22, 66-83`), or the transport reported a timeout/abort | Check proxy/VPN, or the gateway is down |
| "Cannot reach server, check network or proxy" | `MODEL_FETCH_NETWORK` (`TypeError`, ECONNREFUSED/ENOTFOUND/etc.) | DNS failure, connection refused, no network | Verify the URL is reachable at all (e.g. `curl`) |
| "Failed to fetch models" | `MODEL_FETCH_FAILED` (any other error status, refused redirect, empty list, or non-array `data`) | Even if the endpoint returned 200: HTML login page, not an OpenAI-shaped `{data: [...]}`, or the array was empty or had no usable entries | Check gateway detail. If the provider isn't OpenAI-models-API-compatible, the user should pick a model manually via the "custom model ID" toggle instead of Fetch Models |
| "No models are available for this key" | `MODEL_FETCH_EMPTY` (form received success with no models) | The form has no entries to offer | Check the account's catalog and model permissions; use a known working custom ID if appropriate |

A depleted balance will not recover from repeated clicks. For reachability, check host name,
port, DNS, VPN and Halo proxy. A local URL points at the host running Halo, not the phone using
it. Don't include credentials in a reachability check.

**URL-normalization gotcha** (`model-list.ts:45-50`): the fetch logic strips known
suffixes (`/chat/completions`, `/completions`, `/responses`) from whatever URL the
user typed, then appends `/v1` **unless** the URL already ends in a version segment
(`/v\d+$`) or already contains `/v1` or `/api/paas`. A gateway whose base URL already ends in
`/v4` (Zhipu Coding Plan pattern) is a real, previously-hit case — do not tell the user to append
`/v1` to such a URL; that produces `/v4/v1/models` → 404.

The expected path is `/v4/models`. For `/v1/chat`, only `/chat` is stripped, leaving `/v1`
(`src/shared/gateway-address.ts:9-20`). Cross-origin redirects are refused rather than
forwarding the key to another origin. Verify the intended address with the provider before
changing it.

**Can't save in Settings:** wait for a pending lookup. Check the key and that a model is selected
or a nonempty custom ID entered. A gateway's **401/403 list refusal for a new account** blocks
saving a listed model; a network outage alone does not. If the gateway intentionally disallows
listing but supports generation, use **Use custom model ID (使用自定义模型ID)** with a known
working ID. **Apply** commits the typed ID for capability editing. Neither a custom ID nor
updating an existing account fixes a rejected generation key, even if saving now works.

On the welcome screen's Custom API form, a 401/403 list refusal blocks saving even with a named
model. That form can also fail at the list step before Test connection sends a test message
(`CustomApiSetupForm.tsx:119-153, 246-263`).

## "Test connection" fails

Triggered by `validateApiConnection` (`api-validator.service.ts:99-147, 157-268`), which actually spins
up a temporary **Halo SDK** session and sends a one-turn "test" message. Where offered, **Test
connection (测试连接)** uses this engine even if the user's conversation uses another one. It
can consume quota. It does not test an existing conversation's history, group route, tools or
external runtime.

Prefer the reported HTTP status and gateway detail over guesses from wording. Halo uses the
status first; without one it can match error text. A 5xx can also carry a transport error.
User-facing messages (`api-validator-failure.ts:42-83, 107-124`,
`src/renderer/utils/connection-test.ts:17-48`):

| Message shown | Trigger |
|---|---|
| "Invalid API key" | Response/error contains `401`/`Unauthorized` |
| "Access denied - check API key permissions" | `403`/`Forbidden` |
| "Requested model is not available" | Model-not-found wording, including some 400/404/422 responses |
| "API endpoint not found - check URL" | `404`/`Not Found` without a more specific model failure |
| "Rate limited - try again later" | `429`/`rate limit` |
| "Cannot connect to API server - check URL" | `ECONNREFUSED`/`ENOTFOUND`/`ECONNRESET`/`fetch failed` |
| "Connection timeout - server may be slow or unreachable" | `AbortError`, or message contains `aborted`/`timeout`/`timed out` (also the explicit 15s timeout at `api-validator.service.ts:178-184`, unless a retry notice identifies the failure) |
| "No response received from API" | The SDK session produced a successful `result` without an `assistant` message, or the stream ended without a `result` or retry notice — check for a provider that accepts the request but returns something the SDK can't parse |
| "Connection failed" | Unclassified failure, or the temporary session could not be closed |
| "Please select a model before testing the connection" | OpenAI-compat provider with no model chosen (`api-validator.service.ts:136-143`) — Anthropic-shaped providers fall back to a default model instead |

- **401:** check the key belongs to this account and endpoint; replace it only in Settings.
  **403:** check organization, plan and endpoint/model permissions. Without a status,
  `permission_denied`/`Forbidden` takes precedence over `authentication_failed`/`invalid api key`.
- **Model unavailable:** refresh that account's list, compare the exact ID and entitlement,
  and reselect the model. **Endpoint not found:** confirm generation base URL and supported API
  family, not just the list URL. **429:** observe the retry interval or resolve quota.
- **Connection errors:** check DNS, server, port and proxy on the host. Inspect gateway detail
  and service status. A slow gateway or an unclassified error is not proof of a bad credential.
- **No model chosen:** choose the exact ID to test. Settings can stop before the request with
  "Fetch the model list or enter a custom model ID first" (`ProviderSelector.tsx:506-510`).

Test connection failing does **not** block Save — a user can save a broken config and only find
out via this tool or via real chat later. If a user says "I saved it and now chat doesn't work,"
run through this table using the actual error, don't assume it's the same class of problem as a
fetch-models failure (they hit different endpoints and can fail independently).

## Chat produces no reply at all (no error dialog)

If "nothing happens when I send a message" or the wrong model answers:

1. **Check the affected surface.** In an ordinary chat, open the model picker and **Advanced →
   Current engine**. Check the selected account and model or group, not just the Settings
   default. A pin naming a deleted account can fall back to the global account; re-pin a valid
   pair before sending sensitive data. Choosing a model in the ordinary chat UI also updates
   the default for new chats. A digital human has its own **Model** and **Advanced → AI Agent
   Engine** settings. Subtasks may use model assignments. If only an IM reply is missing,
   first check whether the digital human received the message (`message-channels/index.md`).
2. **Check the account.** `getBackendConfig()` (global) and `getBackendConfigForSource()`
   (specific account) in `src/main/services/ai-sources/manager.ts:421-459, 559-595` return
   `null` when:
   - `authType === 'api-key'` and `apiKey` is empty (lines 437-440, 569-572)
   - `authType === 'oauth'` and `accessToken` is empty (lines 441-444, 573-576)
   - The OAuth or delegated source's `provider` has no registered provider instance (lines
     448-453, 579-584) — this can happen if an optional module (`path`-loaded) failed to load;
     check `[AuthLoader]` log lines in the host's startup diagnostics locally for
     “Provider path does not exist” or “Failed to load provider” before replacing a key.
     `[AISourceManager]` reports the `loadError` (`manager.ts:307-319`). Redact paths and
     credentials.

   Halo can report these failures (`src/main/services/agent/helpers.ts:302-323`). Silence alone
   doesn't establish which. Check for credential recovery alerts after moving machines; a
   decryption failure calls for the user to re-enter that credential in Halo. Otherwise check
   login, account status and the catalog (§5).

   If "nothing happens when I send a message" and Test connection was never run, walk the user
   through Test connection first where offered and authorized. It exercises a real network round
   trip but isolates generation from the live chat (§3).

   An empty group needs members. A working fallback need not switch back immediately. A group
   can fail over before usable output reaches the engine, but won't replay a reply already in
   progress. Check what ran before retrying.
3. **Check compatibility before changing keys.** A delegated account needs Claude Code. Codex
   needs a single OpenAI-compatible Chat Completions or Responses account, not a group or
   Anthropic Messages. Choose a compatible account or switch the conversation's engine.
   Changing only the global engine leaves existing conversations on theirs.
4. **If an engine is unavailable**, open **Settings → Advanced → AI Agent Engine** on the host
   desktop. Select a compatible installation explicitly even if a path is already listed, or
   install the recommended version with permission. Legacy automatic Claude Code choices can
   resolve to Halo SDK. If the user explicitly selected Claude Code or Codex and it becomes
   unavailable, Halo keeps that selection rather than silently substituting a bundled engine.
   Use **Continue with Halo SDK** where offered and compatible, or restore the selected
   installation. No restart is normally needed.
5. **Isolate the history.** With permission, try a short text-only message in a fresh chat using
   the same account, model and engine. If only the old chat fails, preserve it and check §1.
   If an engine change reports no readable history to transfer, keep its current engine or start
   a new chat. Don't delete the old one.

For Claude Code only, check **Settings → Advanced → Claude Code compatibility → Config Directory**.
Default location is `resolveClaudeConfigDir()` (`src/main/foundation/config.service.ts:1086-1099`)
→ `app.getPath('userData')/claude-config/settings.json` unless the user changed `agent.configDirMode`
to `cc` (`~/.claude`) or `custom`. Shared or custom settings can supply a conflicting endpoint or
model. Review the effective path and changes with the user; **don't delete `settings.json`** or
reset a shared CLI installation as a routine fix. That can lose unrelated preferences and doesn't
establish why the model failed. If the issue persists, collect the time, engine, affected scope
and redacted error from diagnostics.

## OAuth login seems stuck

- **Claude "waiting for login..."** — finish the browser step. If the window was closed without
  finishing, cancel any pending attempt and restart from clicking the provider card again
  (`useOAuthLogin.ts:108-157`). For **Manual login**, return the provider's authorization code
  to the matching Halo dialog → **Complete Login**. Don't reuse an expired code or a link from
  another attempt.
- **GitHub Copilot / device-code flow stuck** — the user must actually visit the shown
  verification URL and enter the shown code on that page; Halo only polls for completion, it
  cannot detect "I didn't do it yet" vs. "I'm still doing it." Use **Open verification page**.
- **Proxy required** — use **Open proxy settings** on the host. A browser sign-in may also
  require the browser's own proxy. Successful browser access does not prove the host can reach
  the provider.
- **Delegated (Claude Code CLI) never activates** — `DelegatedLoginDialog` polls
  `authDelegatedStatus` every 2s and only proceeds once the *CLI's own* credential store reports
  signed-in (`readCliAuthState`) — a login run in a different terminal/shell that doesn't share
  the CLI's config directory will never be detected. On non-macOS this entire path is absent by
  design, not a bug to work around. Use the connected Claude Code installation and exact command
  in the dialog on the Mac desktop; activation also requires the command to be available.

## "My provider disappeared from the list" / duplicate-looking sources

- **Missing card:** compare the account list with the add options in **Settings → AI Model**.
  An existing preset may no longer be offered below. The welcome screen can omit methods
  available later. Organization-managed sign-in, remote access, OS and build can change the
  choices. Use the host desktop for organization sign-in.
- **Zhipu Coding Plan (and any future multi-account provider)**: one OAuth login can create
  **multiple sources at once**, one per organization/account returned by the provider
  (`manager.ts:1152-1189`, matched by `user.uid` or a verified provider identity).
  This is expected — it is not a bug or a duplicate bug when a single login produces several cards.
  This is for adding personal accounts; targeted reauthentication and organization-managed
  sign-in select one account. Some providers also allow **Add another account**. Check account
  name and organization before changing anything.
- **A builtin gateway's model list looks "reset"**: `syncBuiltinModels()`
  (`manager.ts:1574-1603`, runs once at startup) only refreshes an API-key source's nonempty
  list when every model currently on it is a known builtin id, none was marked user-added and
  the source doesn't use a live catalog (`api-key-catalog.ts:18-25`). It can fill in new builtin
  choices. If a user's custom-fetched list with non-builtin IDs changed unexpectedly, this sync
  is **not** the cause; look elsewhere (e.g. they re-ran Fetch Models).
  A live catalog can change independently; check **Refresh Models** and any replacement notice.
  Cached or built-in lists may remain after a failed refresh. If an ID was withdrawn, choose
  another; if its version changed, reselect it. A visible entry alone doesn't establish access.
- **Deleting the current source**: `deleteSource()` (`manager.ts:754-783`) reassigns `currentId`
  to the first remaining source, or `null` if none are left — the UI has no separate "pick a new
  default" step, it just happens. Deletion also removes that account from groups. Review affected
  chats and digital humans first; don't delete and re-add as a diagnostic shortcut.

## Model capability panel shows a warning

- "No preset found — verify these values match your model" (amber, `ModelConfigPanel.tsx:271-302`):
  informational only. The fallback defaults (`contextWindow: 200_000, maxOutputTokens: 64_000,
  thinking: false`) apply unless superseded and chat is not blocked by the warning. Tell the
  user to fill in real values only if they know them; leaving it alone is safe.
  Provider catalog limits take precedence over defaults and get their own badge. See
  `ai-model-setup/index.md` §5 for precedence and Vision.
- `maxOutputTokens` warning about Claude Code auto-compact truncation
  (`ModelConfigPanel.tsx:407-414`): appears for any value `0 < value <
  RECOMMENDED_MIN_MAX_OUTPUT_TOKENS`. Recommend raising the value, not disabling the warning.
  The threshold is 20,000; stay within the model's real supported limit.
- "Invalid JSON — changes not saved" / "Invalid model capability values — changes not saved"
  in the JSON tab (`ModelConfigPanel.tsx:218-233`): the edit was not applied. Use positive whole
  token counts for `contextWindow` (at most 2,000,000) and `maxOutputTokens` (at most 1,000,000),
  booleans for `vision` and `thinking`, and a nonempty, provider-supported string of at most 64
  characters for `reasoningEffort` (`src/shared/model-capability-overrides.ts:37-81`).
- `Unsupported field(s) ignored: {{fields}}` in the JSON tab (`ModelConfigPanel.tsx:235-247`):
  only `contextWindow`, `maxOutputTokens`, `vision`, `thinking`, `reasoningEffort` are recognized;
  any other key is dropped but reported in this message — it is not an error in the sense of
  losing the whole edit, only those fields. Click outside the editor, review the result and
  save the account, or use **Reset to preset**. After a reset, save and reopen the same model
  to verify the result: an API-key account's last saved override can remain.

## 7. “Why did this cost so much?” / “Where did the cost go?”

First distinguish **context occupancy**, **usage reported by the engine** and the **provider's
bill**. Ask which figure changed and over what time range. Don't spend more by reproducing a
cost spike as the first diagnostic step.

- **A tiny prompt shows a huge token count.** Hover over or click the chat's usage indicator
  where available. **Used / limit** is the latest reported call's input plus cache reads and
  cache creation, divided by the context limit. It excludes output. The model may have received
  history, instructions, tool results and attachments along with “continue”. For example,
  2,000 fresh input tokens plus 78,000 cache reads and no cache writes occupies 80,000 tokens
  (40% of a 200,000 window). It does **not** mean 80,000 newly billed input tokens. Cache
  pricing depends on the provider. Changing the configured window changes the denominator,
  not the provider's rates.
- **The dollar amounts don't add up.** When shown, **Current / total** is the change from the
  previous cumulative cost alongside the reported cumulative amount. Don't sum successive
  totals. A single reply can involve many model calls as tools run; the last call's input and
  output cannot reconstruct all of them. If per-call prompt accounting is missing, there may
  be no gauge. A missing or zero reported cost isn't evidence of free use. Ordinary group chats
  hide the cost line because members can have different prices.
- **Trace the billed account.** Compare the provider dashboard for the same time zone, account,
  organization, model and interval. Check the actual chat or group route where visible, not just
  today's default. Include other group members after failover, separately assigned subagents,
  digital humans' scheduled work, connection tests and the separate image generator. A key may
  also be shared outside Halo. Don't infer past routing from current settings or attribute all
  activity on a shared key to this chat. If the provider doesn't break it down, say what remains
  unknown. Its usage and plan terms settle the charge, not the chat estimate.
- **Reduce the right cost.** If long history dominates, compact or start a focused chat with a
  short handoff. For repeated work, narrow the inputs or review the schedule. For expensive
  subtasks, consider a suitable lower-cost assignment for new tasks. For unexpected failover,
  review every allowed member or choose one exact account/model. These change context, quality,
  continuity or who sees the data; agree on the trade-off before changing anything. For a hard
  spending limit check the provider's budget controls, not Halo's context or output settings.
