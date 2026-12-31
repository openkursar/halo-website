# Configuring AI Models — What Actually Happens in Settings → AI Model

Last updated: 2026-12-30

Read this whenever the user asks how to add/switch/fix an AI provider, reports a chat error
("invalid key", "no response", "model not found"), or asks what a model's context window /
vision / thinking support is. Everything below was verified against Halo's source (file paths
cited). If a statement here contradicts observed behavior, trust the observed behavior and
report the discrepancy.

For engines, automatic failover and subtask assignments see §3; for image generation see §5.

## Companion documents

| Document | Read it when |
|---|---|
| `ai-model-setup/troubleshooting.md` | The user reports a specific failure (login stuck, "invalid API key", fetch-models error, chat not responding) — has the exact message-to-cause-to-fix table. Also read for an unexpected model or an unexpected charge (cost checks in §7). |
| `getting-started/index.md` | The user is still on the welcome screen or needs desktop diagnostics |

## 0. The UI path

The global source list lives at **Settings → AI Model** (`t('AI Model')` /
设置 → AI 模型), rendered by `AISourcesSection` at
`src/renderer/components/settings/AISourcesSection.tsx` and reached from
`src/renderer/pages/SettingsPage.tsx:139-140`. There is a separate first-run setup screen
(`src/renderer/components/setup/SetupProviderConfig.tsx`) that a brand-new install shows before
any AI is configured, but by the time a digital human or the main chat is running to answer a
user's question, setup is already done or skipped — always point the user at Settings → AI Model, not the
first-run screen.

Engine installation and defaults live under **Settings → Advanced**.

**If asked to act**, first check the tools actually available. If you have `halo_api_ref`,
inspect **`settings`** for the masked configuration, available providers, engine availability,
model capabilities and assignments. Read the relevant current state before choosing a change.
A list of offered providers is not a list of configured accounts. If the configuration read
reports built-in defaults after a read failure, stop; don't overwrite the user's settings.

- With authorization, use the documented operation to switch a configured source, set its model,
  edit only requested non-secret fields or manage subagent assignments. Enabling task-based
  selection needs its own explicit instruction; creating an assignment doesn't enable it.
- For **just one ordinary conversation**, check **`conversation`** for its metadata and the
  account-and-model pin. Use a verified pair from the current configuration; don't change the
  global default instead. The UI chat picker has a broader effect (§3).
- Re-read the affected selection after a change (§4). If another edit intervened, read again
  rather than overwriting it. Confirm deletion explicitly: it removes the stored credential,
  which you cannot restore. Prefer a switch when that meets the request.
- **There is no tool for the AI itself to add a source.** For new accounts, credentials,
  sign-in, group creation/editing and image account setup, or when no suitable operation is
  available, you tell the user what to click, you do not call an API for them
  (`src/main/http/routes/{ai-sources,config,ai-groups}.routes.meta.ts`). Never ask for
  a key, password, login link, device code or authorization code in chat.

## 1. Concepts — the four things users conflate

1. **A "source"** (`AISource`, `src/shared/types/ai-sources.ts`) is one configured
   provider account — a display name, a provider id, an auth method, and its own model list.
   A user can have many sources (e.g. both a DeepSeek API key and a Claude OAuth login) at once.
   The same model ID on two accounts can mean different permissions, data destinations and bills.
2. **The "current" source** is the single-account default used by the main chat
   (`getCurrentSourceConfig`, `manager.ts:373-375`, a thin pass-through; the actual selection
   logic is `getCurrentSource` in `src/shared/types/ai-sources.ts:675`). An active load-balancing
   group takes precedence over the stored current account; an existing conversation may have
   its own saved choice. The default for new chats is shown by
   a filled checkmark circle on its card (`AISourceCard.tsx:39-55`). Switching it is one
   click on the circle on another source's card (`handleSwitchSource` → `aiSourcesSwitchSource`,
   `AISourcesSection.tsx:391-395, 652-665`), or select a group instead.
3. **A per-app model override** is a *different, narrower* mechanism: an individual digital
   human (automation app) can pin itself to a specific source+model or group instead of following the
   global default (`getBackendConfigForSource` for a single source, `manager.ts:559-598`). That is configured
   on the app itself, not here — see §3 for the app's own settings.
4. **Model capability overrides** (contextWindow / maxOutputTokens / vision / thinking /
   reasoningEffort) are per-(source, model) preferences, not a provider or auth setting — see
   §5. Do not confuse "the model doesn't support vision" (a capability fact) with "the source
   isn't logged in" (an auth fact); they fail differently and are fixed differently.

An **engine** runs the agent and its tools. A user with a GPT model need not install Codex;
using a Claude model does not by itself require Claude Code.

### Auth methods — there are four, not two

| Auth method | `authType` | How it's added | Where the token lives |
|---|---|---|---|
| API key (BYOK) | `api-key` | "Add AI Provider" → pick a builtin gateway or compatible API entry → check the URL → paste key, or use a preset | `config.json` (`aiSources`). **Plain text** with the open-source template; new writes are encrypted at rest only when the build sets `security.credentialAtRestSafe: true` (`src/main/foundation/config-encryption.ts:1-13`, `credential-safety.ts`). Either way it is shown masked (`***`) in the settings API and to you. A masked value is not proof of encryption. |
| OAuth | `oauth` | Click a provider card in the "OAuth Login" row, or a closed-source module card | Same file and same rule as an API key; refreshed automatically where supported (`ensureValidToken`, `manager.ts:1433-1492`) |
| Delegated (CLI) | `delegated` | "Claude Code CLI" card → `DelegatedLoginDialog` → run a shell command → auto-detected | **Not in Halo's account configuration.** The connected Claude Code CLI keeps its own credential; Halo only records that the slot is signed in and which account it holds (`cli-delegated.provider.ts:1-19`, `CliDelegatedProvider.getBackendConfig` sends `key: ''`) |
| External OAuth module | `oauth` | Same UI as OAuth, but the login/token logic is a separate module loaded from a `path` in `product.json`, not builtin code | Same as OAuth |

Delegated is **macOS-only** (`manager.ts:285-290`, gated on `process.platform === 'darwin'`,
`authDelegatedStatus` also checks this at `src/main/ipc/auth.ts:285-302`). On any other OS the
"Claude Code CLI" card must not be offered — it is never registered as a provider.
That restriction is on the desktop login method, not on the Claude Code engine.

## 2. Which providers actually exist in this build — mechanism, not a list

**`product.json` is per-deployment, often gitignored/locally-built, and never something to
assert from memory.** The open-source template (`product.example.json`) ships exactly four
`authProviders` entries (`claude`, `claude-cli`, `custom`, `github-copilot`, zero `preset`
blocks) — but any real install, including internal/enterprise builds, can and does ship a
completely different `authProviders` array (different provider set, different closed-source
`path`-loaded modules, and/or one or more `preset` gateway entries). **Never tell a user which
providers "exist" or "don't exist" — always go by what their Settings → AI Model screen actually
shows them** (ask them, or use AI Browser to look, if you need to know).

Check the available provider list first if exposed; don't echo private gateway addresses.

What's constant across every build is the *mechanism* that turns that array into UI
(`AISourcesSection.tsx`):

1. On mount, `api.authGetProviders()` fetches the live `authProviders` array (enabled entries
   for this platform) and keeps every entry except `type === 'custom'`
   (`AISourcesSection.tsx:329-342`) — `custom` is excluded here
   because it's rendered separately via the generic "Add AI Provider" flow (step 4 below), not as
   its own card.
2. At render time this pool is split into two rows purely by whether an entry has a `preset`
   block, with different rules for sources already added (`AISourcesSection.tsx:601-623`):
   - **"Preset API" row (预设API)**: entries *with* `preset` (fixed gateway URL, API-key-only —
     `PresetApiConfig`, `ai-sources.ts:1068-1080`) and not yet added (matched by
     `isPreset === true` and `sameGatewayAddress` in `preset-entry.ts:7-9`). Once connected,
     look for the account above instead of expecting a second copy of its add card.
   - **"OAuth Login" row (OAuth登录)**: entries *without* `preset`. Already-added providers
     (matched by `source.provider === provider.type`) can offer **Add another account**;
     a managed organization card can replace a login.
3. Inside the OAuth Login row, one further special case: if an entry's `type` equals the
   delegated-CLI provider id, its card opens `DelegatedLoginDialog` instead of the generic OAuth
   flow (`AISourcesSection.tsx:605-617`) — it is hidden remotely and once added. Other provider
   cards call `startLogin`.
   A `path`-loaded closed-source OAuth module renders identically to a builtin OAuth provider;
   if its module file is missing on disk it simply fails to register
   (`auth-loader.ts:63-107, 138-146` → `loadError`, no crash) — a "missing" provider is not
   necessarily a config error to chase. The card can still appear: `getEnabledAuthProviderConfigs`
   checks configuration and platform, not registration (`auth-loader.ts:173-187`).
4. **"Add AI Provider" button (添加AI提供商)** — independent of `product.json` entirely. It opens the generic
   `ProviderSelector`, whose dropdown is the full hardcoded `BUILTIN_PROVIDERS` catalog of
   `authType: 'api-key'` gateways (`getApiKeyProviders()`, `src/shared/constants/providers.ts`)
   including "OpenAI API" and "Claude (Anthropic) API" for compatible endpoints not in that list.
   This path is always available regardless of what `product.json` contains.

**Why the Preset API row matters even though the open-source default has none of it**: a locked-
URL, API-key-only preset gateway is a common shape for an internal/enterprise deployment, and for
a user on that kind of build it *is* the entire configuration flow — pick the one preset card,
check the fixed URL, paste a key, check the model, click **Add** (no URL to enter, no provider
choice). If the user's screen shows a "Preset API"
section, treat that card's flow as their fast path rather than steering them toward the generic
"Add AI Provider" dropdown. To change it later expand the account → **Edit → Update**.

## 3. Configuring a source, step by step

### API key / BYOK / Custom API (the common case)

1. Settings → AI Model → **Add AI Provider**.
2. Pick a provider from the dropdown (or leave it as a generic Claude/OpenAI-compatible entry
   for an arbitrary endpoint), or use a specific gateway card if one is already listed.
   The generic default is OpenAI API; choose Claude (Anthropic) API for an Anthropic Messages endpoint.
3. Fill in: Display Name, API URL, API Key. **Check the API URL before pasting the key.**
   Choose a recognizable display name. For a custom gateway enter its trusted base URL including
   the scheme (builtin gateways prefill their own URL; the field stays editable). Preset API
   fixes the address. Pasting a key can start a model lookup immediately. Never send a key to
   an unverified proxy. Recheck the model after any endpoint change.
4. Let the list load or click **Fetch Models (获取模型)** (`handleFetchModels` →
   `api.fetchModels(apiKey, apiUrl, modelsPath)` → `fetchModelList`,
   `src/main/services/ai-sources/model-list.ts:37-75`) to populate the
   model dropdown from the provider's real `/v1/models` (or `/models`) endpoint, or pick a model
   manually via the "custom model ID" toggle. A preset can specify a different list path.
   For **Use custom model ID (使用自定义模型ID)**, enter the exact ID served by the gateway.
   Use **Apply** to configure that ID's capabilities.
5. Optionally click **Test connection (测试连接)** where offered (`handleTestConnection` → `api.validateApi(...)` →
   `validateApiConnection`, `src/main/services/api-validator.service.ts:99-146, 222-251`) — this sends one real "test"
   message through the actual Halo SDK pipeline and reports success/failure with a reason.
   It may consume quota.
6. Click **Save** (**Add** for a preset, **Update** when editing). This requires a non-empty API key and a resolved model
   (`ProviderSelector.tsx:382-399`) — Save does **not** require Test connection to have passed.
   A pending lookup can delay saving; a model-list permission refusal for a new account can
   block saving a listed model. See `ai-model-setup/troubleshooting.md` before using a manual ID.

### OAuth (Claude / GitHub Copilot / a closed-source module)

1. Settings → AI Model → click the provider's card in the OAuth Login row.
2. Follow the displayed flow. Either a browser window opens for direct login, or (GitHub Copilot)
   a device code is shown to enter on the provider's verification page, even on another device
   (`AISourcesSection.tsx:583-594` for the generic device-code UI). For **Manual login** the
   direction reverses: paste the provider's authorization code into the matching Halo dialog →
   **Complete Login** (`OAuthRedirectLogin.tsx:48-135` for Claude's two login options).
3. Halo polls/completes automatically after authorization; once done check which account appeared
   and which default is selected. One login can return several organizations. A new account can
   become current; signing in again can keep the existing selection (`manager.ts:1235-1243`).

For **organization sign-in**, if offered, use the organization's card on the host desktop.
Check which services it connects; a successful organization sign-in need not supply a model.
Manage that identity through its card, not a duplicate API-key account.

### Delegated (Claude Code CLI, macOS only)

First connect Claude Code (see engine setup below).

1. Settings → AI Model → "Claude Code CLI" card → opens `DelegatedLoginDialog`.
2. The dialog shows a shell command and offers "Run in Halo terminal" or "Copy command" — the
   user (or the AI, in a terminal it controls, with authorization) runs it. The user completes
   the CLI's own browser login.
3. The dialog polls every 2s (`POLL_INTERVAL_MS`, `DelegatedLoginDialog.tsx:37`) and
   auto-creates the source the moment the CLI reports signed-in — no separate Save step.

### Switching the active source or model

- Click the radio circle on any source card to make it current (`AISourceCard.tsx:43-55`).
  This selects the default for **new chats**. You can select a group instead.
- To change the model within an already-added API key source, reopen it (edit) and reselect from the
  model dropdown, or use "Fetch Models" again to refresh the list.
  Adding a key account selects it; editing one selects it too unless a group is active, in which
  case the group stays selected. In an OAuth account editor the model dropdown only selects
  which model's settings to edit; use the chat picker to change the model in use.
- **One ordinary chat:** open the model picker by the composer. Pick an account and model, or a
  group → **Choose automatically (自动选择)**. This pins the chat **and updates the default for
  new chats**. To change only this chat, prefer a conversation pin (§0). After a picker change,
  Settings can reselect the old group or an account that still has the old model. Reselecting
  the same OAuth or delegated account won't restore its previous model. Choosing that model
  in another chat also pins that chat, so do this only if that's what the user wants.
  Picking a single account leaves group routing. Other chats with saved choices keep them.
- **A digital human:** in its chat picker choose **Change in its settings (在它的设置中修改)** →
  **Model**. Choose an account/model or group, or **Follow global** to remove the override.
  This affects its other channels too, including IM replies and scheduled work. **Author
  recommends** is advice, not a binding.

### Switching the engine

**Halo SDK** is the built-in default. Keep it for ordinary use or when many digital humans run
together. **Claude Code** and **Codex** require compatible installations on the host.
**DeepSeek dsh**, where available, is geared toward DeepSeek models.

- **Default:** **Settings → Advanced → AI Agent Engine (设置 → 高级 → AI Agent 引擎)**. The
  default applies to new conversations and tasks. It does not move existing conversations or
  running work.
- **Set up Claude Code or Codex:** in that section on the host desktop, open the engine. Use
  **Scan for installations (扫描已安装版本)** or choose a trusted local installation, then
  explicitly select a compatible version. Otherwise use **Install recommended version (安装推荐版本)**
  if the user approves the download. Check **Selected** and the default after setup. A discovered
  path alone is not a selection. A browser or phone cannot install it on the host.
- **One ordinary conversation:** open its model picker → **Advanced (高级)**. Read **Current
  engine**, select the engine, then **Change engine (切换引擎)**. This does **not** change the
  global engine. If a switch is pending, **Keep using…** cancels it.
- **One digital human:** its settings → **Advanced → AI Agent Engine**. Confirm the change for
  its chats, team work and scheduled runs. **Default for new sessions** leaves existing sessions
  on their current engines.

A deliberate change takes over at the next idle turn. Halo can hand over readable history,
goals and task context, not the previous engine's entire internal state. Long histories can be
shortened. Running multiple engines costs more memory.

**Compatibility:** the CLI-delegated account requires Claude Code. Codex (also labeled **Codex
SDK**) needs a **single** OpenAI-compatible Chat Completions or Responses account. It cannot
use a group or a Claude/Anthropic Messages account. Check the account protocol, not the model's
name. If both the target account and engine must change, choose a compatible combination before
retrying.

### Automatic choice: failover or task matching?

Use the arrow **More ways to add (更多添加方式)** beside **Add AI Provider** in Settings → AI Model.

- **Create Load-Balancing Group (创建负载均衡组)** for continuity. Name it, **Add model** for
  each allowed account/model and order the members. **Quick add from accounts** uses each
  account's selected model; review the resulting list. Under **More settings**, **Use in order
  (优先使用)** prefers the top entry; **Spread across accounts (分散使用)** starts different chats
  on different accounts. Click **Create**, then select the group where needed. A single member
  gives no backup. Failover can replace a failed request before usable content reaches the engine.
  It won't replay a reply already underway on another member. If interrupted, check for completed
  actions before retrying. A working chat can stay on a fallback after the first choice recovers.
  Failover can change cost, answers and which provider receives the conversation. Editing a group
  affects all its users from their next request.
- **Configure model assignments (配置模型分配)** for different kinds of work. Configure a tier
  or **Add custom assignment**, describe its purpose (for example, “review a long report”), and
  bind a model or group. **Default selection** starts at **Inherit parent Agent**. After
  configuring at least one target, **AI selects by task (AI 按任务选择)** lets the agent choose by
  purpose. A user can name an assignment in the task. This affects new subagents, not the main
  agent or existing tasks. Clearing the last target restores inheritance.

For an exact-model request select a single model, not a group, including in a subtask assignment.
Neither strategy is a price ceiling. Confirm allowed accounts before routing private data.
For a one-off independent review by two models, see `work/index.md` → Work with a team.
Changing assignments doesn't start a review.

## 4. Verification — how to know it worked

Check the saved configuration if available (§0). For visual verification, ask the user (or,
if you have AI Browser access to the running Halo window, use it) to confirm:

1. **The source card is highlighted with a filled checkmark** — that means it is `currentId`
   (`AISourcesSection.tsx:652`, `AISourceCard.tsx:39-55`). If a group is active, look for the
   selected group card instead. A newly-added key source is set current automatically in Settings;
   `upsertDelegatedSource` calls `setCurrentSource` but preserves an active group. Check rather
   than assuming a login changed the default. The checkmark confirms the default only. Verify the
   intended chat's pin, digital human's choice or assignment separately. A group name doesn't
   identify the member that answered.
2. **"Test connection" returns "Connection successful"** (`validateApiConnection` success path,
   `api-validator.service.ts:222-251`) — this is the strongest signal in the editor because it actually round-
   trips a real request through the Halo SDK, not just a saved-config check. It doesn't test an
   external engine, group, tools or the user's existing conversation.
3. **A normal chat message gets a real reply.** With permission, try a short text-only turn on
   the intended account, model and engine. Don't trigger an automation with side effects as a
   test. If the source is missing its required credential,
   `getBackendConfig()` returns `null` (missing key/token) and the chat pipeline has nothing to
   call for that source (`manager.ts:421-453, 559-583`). This can produce an explicit error
   (`src/main/services/agent/helpers.ts:303-323`); silence alone doesn't prove a credential
   problem. Report what you verified, not a successful conversation if all you checked was a
   saved default.

## 5. Model capability overrides (contextWindow / vision / thinking / maxOutputTokens)

Shown via the expandable panel under a selected model in `ProviderSelector`
(`ModelConfigPanel.tsx`). Resolution order, highest priority first
(`model-capabilities.service.ts:53-104`): **valid user override → `[1m]` model-id suffix
(contextWindow only) → account catalog data → exact preset match → prefix-pattern match → built-in default**
(`contextWindow: 200_000, maxOutputTokens: 64_000, thinking: false`, vision resolved separately
— `DEFAULT_CAPABILITY`, `model-capabilities.service.ts:29-33`).

In **Model Configuration (模型配置)**, also available in the OAuth account editor, use **Visual**
or edit **JSON**, click outside to apply, then save the account. Overrides belong to this account
and model ID. Editing limits cannot buy capacity. The catalog can supply token limits.
**Vision** resolves separately: user override → account's declared image support → model-ID
heuristic. Enabling it cannot give a text-only endpoint vision.
**Thinking** and **Reasoning Effort** are separate; the latter is a model default a conversation
can override. Use only levels accepted by the provider.

- If neither a preset nor catalog token limits exist for a model, the panel auto-expands with an amber warning
  ("No preset found — verify these values match your model",
  `ModelConfigPanel.tsx:157-165, 298-300`) — this is informational, not an error; the fallback defaults
  above still apply and the warning doesn't block chat.
- `maxOutputTokens` set very low (below 20,000 but > 0) shows a separate amber warning about Claude Code
  auto-compact truncation (`ModelConfigPanel.tsx:407-414`) — tell the user to raise it rather
  than silently leaving it. Stay within the model's supported limit.
- "Reset to preset" clears the override in the editor, reverting to catalog/preset/default
  (`ModelConfigPanel.tsx:251-256, 508-516`, only shown when an override exists).
  Save, then reopen the same account and model to verify it. On an API-key account, the last
  saved override can remain because the editor omits an empty override table.
- A model id ending in `[1m]` (e.g. `claude-sonnet-4[1m]`) is the user's explicit 1M-context
  opt-in; the resolved `contextWindow` is raised to at least 1,000,000 unless the user has explicitly
  overridden `contextWindow` themselves (`model-capabilities.service.ts:93-104`). Never suggest
  removing the `[1m]` suffix to "fix" a context error unless the user wants to opt out of 1M
  billing.
  Check the endpoint's support and pricing; the provider determines actual charges.

With `halo_api_ref` → `settings`, distinguish a **preset** lookup (an unknown ID can return
no preset) from **resolution** with the actual account's catalog data and overrides. Resolving
just a name does not check the provider's entitlement or the active account's effective limits.

**Image generation (图片生成)** is a separate section in **Settings → AI Model**, with its own
default. Select an eligible ChatGPT or OpenAI Images account, or add an image-only account with
its base URL, key and image model. Changing the chat model or Vision does not select an image
generator. Check which account will receive reference images and incur charges before generating.

## 6. Do NOT ask / do NOT tell the user

- **Do not ask which "wire format" or `apiType` to use** (`chat_completions` / `responses` /
  `anthropic_passthrough` / `kiro`). It is resolved automatically from the provider's builtin
  catalog entry, the saved account or the preset config — there is no UI field for it
  (`ProviderSelector.tsx` — confirmed no `apiType` selector exists;
  `resolvedApiType` at line 250). Choose the matching provider/API family instead.
- **Do not tell the user to paste a credential for a `path`-loaded closed-source OAuth
  module** (an OAuth Login card loaded from a `path` in this deployment's
  `product.json`) — these are OAuth-only cards; if one is missing from the row, check the build,
  platform and organization sign-in (§2). A missing module file can leave the card visible but
  unable to sign in, and no credential field would fix that. Never ask for a key for any OAuth-only card.
- **Do not promise "Preset API" gateways exist** unless you've confirmed the running
  `product.json` actually has an enabled `preset` block for this platform — the open-source default has none.
- **Do not gate Save on Test connection passing.** They are independent; a user can save an
  unverified key and only discover a problem later in chat or via troubleshooting.md.
- **Do not offer the Delegated (Claude Code CLI) option on Windows/Linux** — it is not
  registered there at all, not just hidden.
- **Do not conflate a model capability warning (amber, "no preset found") with an auth error**
  — the former never blocks chat; the latter (missing key/token) does.
