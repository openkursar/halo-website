# Getting Started — Install, First Run, Updates, and Where Files Live

Last updated: 2026-12-30

Read this whenever the user is installing Halo, stuck on first launch, asking whether Halo
auto-updates, or asking where its config/logs/database files are on disk. This topic has no
companion documents — everything is in this file.

These are **host desktop** steps. On a phone or another computer accessing a running Halo,
the files, processes and installed engines are on the host; see `remote-access/index.md`.
For first launch use §1, installation §2, updates §3, moving or finding data §4, diagnostics
§5 and §7, Claude CLI compatibility §6. For a model error see `ai-model-setup/troubleshooting.md`.

For a question about **this install**, if available, consult `halo_api_ref('settings')` for the
running version, providers offered by this build, masked configuration or credential failures,
whichever is relevant. Offered providers are not configured accounts. If `configEpoch` is `-1`,
you're looking at defaults, not the user's saved settings. Never echo internal endpoints, ask
for credentials in chat or assume you can write global config. If those reads aren't available,
ask what the user sees. Get permission before interrupting work or changing the installation.

## 1. Concept: one first-run wizard, and no guided tour

Halo shows a single first-run wizard before Home (`src/renderer/pages/SetupPage.tsx`):

1. **Windows only, when no Git Bash is found**: **First-time setup required** comes first
   (`src/renderer/pages/GitBashSetupPage.tsx`) with **Auto download and install** (recommended,
   about 50 MB) or **Skip, install manually later**, then **Continue** (§2).
2. **Preferences** (`src/renderer/components/setup/PreferencesStep.tsx`): **Language** and
   **Theme**, then **Continue** ("Step 1 of 2"). Shown only while `config.isFirstLaunch === true`.
3. **Welcome to Halo** / "Select a method to start" (`src/renderer/components/setup/LoginSelector.tsx`).
   The methods are the build's `product.json` `authProviders`, in order: the recommended one as the
   large button, the rest under **Or choose another method**, then **Custom API** (the user's own
   key) where offered. Entries flagged `setupHidden` are left out here but stay available in **Settings › AI
   Model** — the public template hides **Claude Code CLI** this way. Claude, Tencent, Kiro,
   ChatGPT and GitHub Copilot are examples, not a promised list or order. Builds can differ; go by the user's
   screen.
   If none is recommended, the first managed login gets the large button. In Chinese look for
   **或选择其他方式** and **自定义 API**. An organization sign-in may connect several services
   without adding a model. Check what was actually connected.
4. **Skip for now** (暂时跳过, "Configure your AI later in Settings"): `handleSkipModelConfig()` sets
   `{isFirstLaunch: false, modelConfigSkipped: true}` and opens Home with no AI source. The wizard
   does not come back on the next launch; chat works once a source is added in **Settings › AI
   Model** (设置 → AI 模型).

For a preset gateway use its fixed address and enter the key in Halo. For **Custom API**, choose
the provider, check the prefilled or custom URL, enter the key and review the model. Where the
form says **Optional**, leaving the ID blank tries the endpoint's first listed model unless the
preset names a default in that list. Enter the exact ID if a particular model matters or the
endpoint cannot list models. **Test connection** sends a real, potentially billable request.
Choose **Save and enter** (保存并进入). Verify the selected model with a short text message, not
by reaching Home. **Halo SDK** is the default engine; there's no need to install Claude Code or
Codex to start. See `ai-model-setup/index.md`.

The routing check (`src/renderer/stores/app.store.ts:359,423`) is
`isFirstLaunch || (!hasAnyAISource(aiSources) && !modelConfigSkipped)` → show Setup.
`isFirstLaunch` is cleared when the first source is saved (`components/setup/saveFirstRunSource.ts:46`,
`src/main/services/ai-sources/manager.ts:1243`), when a source is chosen in Settings
(`components/settings/AISourcesSection.tsx:430-432`, which also clears `modelConfigSkipped`), or
by Skip — not by merely viewing the page. An existing user who removes every AI source (and never
skipped) gets the sign-in screen again at the next launch, without the Preferences step
(`SetupPage.tsx:22-25,38-39`). Also check whether they opened another build or OS profile before assuming data loss.
Organization sign-in also clears `isFirstLaunch` and sets `modelConfigSkipped` if there's no model yet
(`SetupPage.tsx:79-92`).

**There is no guided tour.** The old 3-step spotlight tour (`halo-space` → `send-message`
→ `view-artifact`, `src/renderer/stores/onboarding.store.ts`) is dormant: nothing calls
`startOnboarding()` (`onboarding.store.ts:62`), so the demo artifact and demo conversation it used
to write never appear. `config.onboarding.completed` still exists but changes nothing the user
sees. Do not tell a user to expect a tour, and do not treat its absence as a fault.

### Data directory: dev vs. production, and per-build isolation

`getHaloDir()` (`src/main/foundation/config.service.ts:1034-1056`) resolves in this order:
1. `HALO_DATA_DIR` env var (explicit override, including test/CI).
2. **Unpackaged (dev) run** → `~/.{dataFolderName}-dev` (normally `~/.halo-dev`).
3. **Packaged (production)** → `~/.{dataFolderName}`, where `dataFolderName` comes from the
   build's `product.json` (public default: `halo`, i.e. `~/.halo`). A build with a different
   `dataFolderName` gets a fully separate data directory — this is how differently-branded builds
   avoid colliding on one machine; it is not something an end user configures.

## 2. Installation

- **Platforms**: macOS `dmg` + `zip` for arm64 and x64; Windows `nsis` installer, **x64 only**;
  Linux `AppImage`, **x64 only** in the default targets (`package.json` build targets, lines 345-435).
  There is no Windows-on-ARM target. A Linux arm64 build script (`package.json:37`) isn't proof
  a release offers that download. Check the actual assets for the user's build. On macOS choose
  arm64 for Apple silicon or x64 for Intel; copy Halo from the DMG to Applications or unpack the
  matching ZIP. On Linux allow execution for the trusted AppImage and open it.
- **macOS: official builds are Developer ID signed, notarized and stapled.** The tracked
  `package.json` keeps `hardenedRuntime: false, gatekeeperAssess: false, notarize: false`
  (lines 350-354) so anyone can build without Apple credentials; the release build turns signing
  and notarization on at build time (`docs/mac-signing-and-notarization.md`). Someone installing
  the official download normally sees only the "downloaded from the Internet — are you sure you want
  to open it?" prompt. A "cannot verify the developer" / "unidentified developer" block can mean a
  self-built or unofficial copy: ask where it came from and point to the official download first;
  the standard bypass (Control-click → Open, or System Settings → Privacy & Security → Open Anyway)
  is only for copies the user trusts. Get a fresh official copy if in doubt; only consider a
  bypass where offered for an independently verified copy and where policy permits.
- **Windows: the installer is not code-signed** ("Windows builds carry no code signature",
  `src/main/services/updater/DESIGN.md` §3), so Microsoft Defender SmartScreen may show "Windows
  protected your PC" on first run. Check the origin and publisher under **More info**. Only for
  a verified, trusted copy where policy permits: **More info → Run anyway** continues. That is expected for the
  official installer, not a sign of a broken download. The warning alone doesn't establish that
  the download is safe. Don't disable security protections.
- **Windows installer**: `oneClick: false`, lets the user change the install directory, and
  **does not delete app data on uninstall** (`deleteAppDataOnUninstall: false`,
  `package.json:417-423`) — reinstalling after uninstalling preserves `~/.halo` (or the OS
  equivalent) config/spaces/database. Reinstalling isn't a factory reset.
- **Windows also needs Git Bash** for the underlying Claude Code CLI to function.
  A saved working path may already resolve it. Other shell commands may also depend on Git Bash.
  `detectGitBash()` (`src/main/services/git-bash/detection.ts:42-98`) checks, in order: an env
  var override, an app-local install under `userData/git-bash/bin/bash.exe`, common system paths
  (`Program Files\Git`, etc.), then `PATH`, then a usable bundled copy. If none is found, the first-run page from §1 appears
  (`needsSetup: true`); if the user skips it, a **mock bash mode** is used instead of blocking the
  app — so a missing Git Bash degrades Claude Code CLI functionality on Windows but never hard-
  blocks Halo from launching. A Git Bash installed later is picked up automatically at the next
  check, even after a skip (`resolveGitBashAvailability()`, `detection.ts:123-169`).
  If download fails, use **Retry** or **Download and install manually**. For a nonstandard
  installation, check whether an existing `CLAUDE_CODE_GIT_BASH_PATH` points to a working
  `bash.exe`; don't change system settings without permission.

## 3. Auto-update

Open **Settings → About → Check for updates** (设置 → 关于 → 检查更新) on the host. Check the
installed version here after applying an update. A failed check isn't **Already up to date**.

- **Mechanism**: the module `src/main/services/updater/` (`index.ts` schedules; `legacy.ts` drives
  `electron-updater`). Checking and downloading are supported on every OS and do not require OS
  code-signing — **do not tell a user that one platform does not auto-update**. The feed comes
  from the build's `product.json` (`updateConfig`). One platform difference is how Windows
  *applies* an update: the installer path by default, or a faster "staged" path that a build can
  enable (`updateConfig.windowsMode: "staged"` plus `manifestPublicKey`; `updater/DESIGN.md` §2) —
  the public `product.example.json` does not enable it.
  On macOS a download isn't ready to apply until the OS verifies its signature (`legacy.ts:30-41`).
- **Schedule**: checks 5 s after launch, then every hour, and 3 s after resume from sleep;
  automatic checks are throttled to at most one per 5 minutes. **About › Check for updates**
  bypasses the throttle (`index.ts:50-59,291-302`). **Disabled entirely in dev builds.**
  There's also no automatic update without a usable, enabled feed (`index.ts:134-156`); an
  omitted `updateConfig` uses the default GitHub provider (`legacy.ts:70-89`).
- **Behavior**: `autoDownload: true` — updates download silently in the background with no
  prompt. Only *applying* needs action: the user clicks the button in the update toast, or, on the
  installer path, it installs the next time the app quits (`autoInstallOnAppQuit`, turned off on
  the staged path). On the Windows installer path the button is **Install now** and the NSIS
  installer runs; macOS, Linux and staged Windows show **Restart now** and swap the build in place.
  Save work first. Closing a window may leave Halo running in the tray.
- **Toast** (`src/renderer/components/updater/UpdateNotification.tsx`): "New version Halo
  {version} available", the release notes as a markdown list, and **Remind me later**, which
  snoozes that version for 6 hours (`src/renderer/services/update-snooze.ts:11`). A release marked
  `mandatory` in its feed shows "This update is required and cannot be postponed", with no
  snooze and no close.
- **Failure fallback**: if a download/install error occurs after an update was already announced,
  the toast changes to "Could not update automatically — you can download this version manually"
  with **Go to download**, rather than leaving a stuck progress bar — same on every platform.
  Match the build and architecture. Don't remove user data to fix a download.

## 4. Where files live

| What | Path | Source |
|---|---|---|
| Main config | `{haloDir}/config.json` | `getConfigPath()`, `config.service.ts` |
| Spaces | `{haloDir}/spaces/` | `getSpacesDir()` |
| SQLite database | `{haloDir}/halo.db` | `src/main/platform/store/index.ts:53,69-70` |
| Claude CLI-compatible config and native session files | `{userData}/claude-config/` by default (Halo-isolated mode) | `resolveClaudeConfigDir()`, `config.service.ts:1086-1099` — see §6 |
| Personal skills | `~/.agents/skills/` globally, `.agents/skills/` in the project; legacy `.claude/skills/` also searched | `src/main/services/skills/paths.ts` |
| Logs | OS default Electron log location (`~/Library/Logs/Halo/` on macOS; `%USERPROFILE%\AppData\Roaming\Halo\logs` on Windows) for the default packaged build unless overridden (§5) | `src/main/index.ts:9-16`, via `electron-log`'s own default resolution; `foundation/logging/log-isolation.ts` for exceptions |

`{haloDir}` is normally `~/.halo-dev` (dev) or `~/.{dataFolderName}` (production, §1) — not the same as
`{userData}`, which is Electron's own per-app-name directory and is what `claude-config` sits
under by default. Don't infer the app data path from `HALO_DATA_DIR`. Use the actual name and case.

| Standard desktop build | macOS | Windows | Linux |
|---|---|---|---|
| `{haloDir}` | `~/.halo` | `%USERPROFILE%\.halo` | `~/.halo` |
| `{userData}` | `~/Library/Application Support/halo` | `%APPDATA%\halo` | `~/.config/halo` (or the configured XDG location) |

`{haloDir}/spaces-index.json` registers spaces. Managed spaces keep their records and conversations
under `{haloDir}/spaces/`; working files may be elsewhere (`space.service.ts`).

### Moving Halo to another computer

There is no export/import of a whole install; moving means copying folders. Point the user to the
docs page "换电脑迁移 Halo" / "Move Halo to a New Computer" and keep to these facts:

1. Quit Halo on the old computer first (tray icon → **Quit Halo**).
   Use the same build variant and an equal or newer compatible version on the new computer;
   quit Halo there too. A live database copy can be inconsistent. Back up existing destination
   work separately; copying folders is not a merge.
2. Copy **both** `{haloDir}` (config, spaces and conversations, `halo.db`, knowledge bases) and
   `{userData}` (`claude-config`, the browser profile). Without `{userData}`, old conversations still
   display, but a visible transcript doesn't guarantee native resume. For example, Claude Code
   resume looks up `{userData}/claude-config/projects/<working-dir>/<session-id>.jsonl` by default.
   A missing file can mean a fresh session or a failed resume (`session-manager.ts`,
   `migrateSessionIfNeeded`). Also copy any project folders used as space working directories,
   linked files, hidden metadata, global skills and any custom config directory. Keep the
   original intact until verified.
3. **Same OS, same user name, same project paths.** `spaces-index.json` and each space's
   `.halo/meta.json` store absolute paths, so a space whose registered data path does not exist on the new machine shows
   as missing (`isMissing`, `space.service.ts`). Do not suggest hand-editing those files.
   A separate working folder can also be unavailable. Reconnect drives or restore expected paths,
   including drive letters.
4. API keys, email and IM credentials travel in `config.json` (plaintext on the open-source build),
   so warn the user to keep the copy private. Protected credentials may be machine-bound. Sign-ins
   that may **not** travel: websites logged in to the built-in browser (cookies can be bound to
   the machine) and the Claude Code CLI-delegated source on macOS (its credentials live in the
   system keychain). Expect to sign in again. Check external engine installations too.
5. Do not run both computers with the same setup: one WeCom bot is active on one device at a time,
   a Feishu bot splits messages between both connections, and the permanent remote-access address
   follows `deviceIdentity` in `config.json` to the new machine.
   This is the permanent Cloudflare address, not a temporary URL or relay pairing (§5 of
   `remote-access/index.md`). Scheduled work may run twice. Start only the new host. Verify a space
   opens its real files, an old conversation can continue, and the intended model, digital humans,
   IM channels and remote connection work. Check for prior side effects before testing automation.
6. To move a single digital human instead: digital human → **More** (更多) → **Share** (分享) →
   **Export** (导出) a `.dhpkg`, then on the new computer **My Digital Humans** (我的数字人) →
   **Create Digital Human** (创建数字人) → **Import** (导入). The package carries the spec and its
   bundled skills — not conversations, memory, knowledge base contents or IM channel bindings.
   Review the target's accounts, permissions and triggers before use.

**Config writes are atomic and crash-safe**: `saveConfig()` writes to `config.json.tmp` then
renames over the real file — never a "half-written config" state. If `config.json` is corrupt at
startup, Halo does **not** try to overwrite it — it runs on in-memory defaults and leaves the
broken file on disk untouched, so a corrupted config is recoverable/inspectable rather than
silently destroyed.
Preserve it; don't assume changes will persist while the file remains unreadable
(`config.service.ts:1680-1716`). Check the build and data root before diagnosing corruption.

**Database corruption can also trigger automatic recovery**: if `halo.db` fails to open with a corruption error
(`SQLITE_CORRUPT`, "database disk image is malformed", etc.), Halo tries to rename it (and its `-wal`/
`-shm` siblings) with a `.corrupt.{timestamp}` suffix and create a fresh database automatically
(`src/main/platform/store/database-manager.ts`, `openDatabase()`). That doesn't guarantee startup
or recover the missing records. Preserve the files and backups. Disk-full and permission failures
are separate. **Data is from a newer version** (数据来自更新的版本) means the installed app cannot
read the upgraded data. Install a compatible newer version; don't delete the database or downgrade it.

## 5. Health checks & diagnostics (Settings → System → System Diagnostics)

Use **Settings → System → Log Files → Open Folder** (设置 → 系统 → 日志文件 → 打开文件夹)
on the desktop. Use **Crash Reports** for a process crash. Typical logs are under
`~/Library/Logs/<app>/` on macOS and `logs/` under app data on Windows and Linux. A custom
`HALO_DATA_DIR` puts logs in its `logs/` subfolder. Prefer the button over guessing a variant name.

- **Startup health checks are deliberately disabled**, not a bug: the orchestrator's own code
  comment states *"Startup checks disabled — waste CPU/time for diagnostics that don't trigger
  recovery. Issues are caught naturally when they matter"*
  (`src/main/services/health/orchestrator.ts:109-115`). Health monitoring is event-driven at
  runtime, plus whatever the user triggers manually from Settings — **don't tell a user Halo
  scans for problems automatically on every launch; it doesn't, by design.**
- **Manual "Run Diagnostics"** (运行诊断) collects: config summary (provider, whether an API key is present,
  MCP server count), process/orphan status, recent errors, and system info (memory/uptime) —
  sanitized before display/export (`src/main/services/health/diagnostics/collector.ts`).
- **Recovery buttons** map to fixed escalation tiers: **Reset AI Engine** (no confirmation needed,
  can auto-trigger after 3 consecutive agent/session errors) and **Restart App** (requires confirmation,
  can prompt after 5 consecutive errors) — both exposed in
  Settings → System, and both correspond 1:1 to backend recovery strategies S2/S3
  (`src/main/services/health/recovery-manager/strategies.ts:16-83,94-108`).
  The event listener resets stale error counters after 60 s; don't promise an exact countdown.
  A reset can interrupt sessions; a restart affects the whole host and is never forced by this
  escalation (`orchestrator.ts:183-203`). Protect active work and get permission first. Neither
  action repairs rejected credentials.
- **Copy Report / Export Report** buttons give two forms of the sanitized diagnostic report described
  above — this is the artifact to ask for when debugging a report from a user, rather than asking
  them to describe symptoms from memory.
  Copy gives formatted text; Export saves JSON (`diagnostics/reporter.ts`, `SystemSection.tsx`).
  Ask only for the relevant excerpt. Have the user review and redact private details first, even
  on a sanitized report.

## 6. Claude CLI coexistence (`configDirMode`)

Settings → Advanced → "Claude Code compatibility" (`src/renderer/components/settings/CLIConfigSection.tsx`)
lets a user choose where Halo reads Claude CLI config (skills, settings, MCP) from:

| Mode | Path | Notes |
|---|---|---|
| `halo` (default) | `{userData}/claude-config/` | Isolated from any standalone Claude Code CLI install — recommended |
| `cc` | `~/.claude` | Shares config with a standalone Claude CLI install — the UI itself labels this **"High Risk" / "Not Recommended"** and warns that a custom API key/endpoint in the standalone CLI's config **takes priority over Halo's own model selection and can break chat** |
| `custom` | user-specified path | |

Under **Config Directory** (设置 → 高级 → Claude Code 兼容性 → 配置目录) the choices are **Halo
Default**, **Claude CLI Default** and **Custom Path**, respectively. Check **Current effective
path** before copying files. This controls CLI-compatible configuration, not which engine or model
is selected or where all personal skills live (§4). After **Apply**, restart affected active
conversations as directed.

There is also an active, guided **migration tool** (not just a path comparison): "Migrate Skills
from Claude CLI" scans `~/.claude/skills/` and "Migrate MCP Servers from Claude CLI" scans
`~/.claude.json`, each with per-item conflict resolution (skip / overwrite for both, rename for
conflicting skills only) before importing into Halo. Skills go to `~/.agents/skills/`. Overwriting a same-name
MCP server replaces its connection and credentials (`src/main/ipc/cli-config.ts:305-320`).
For a one-time copy, keep the isolated default. Choose **Scan**, review conflicts, skip or
explicitly approve overwrites, or rename a conflicting skill where offered. Choose **Migrate**
and check per-item outcomes. Importing configuration doesn't grant every digital human access.
See `skills-and-mcp/index.md` for what happens to skills/MCP servers once installed.

## 7. Diagnostics — common first-run problems

| Symptom | Cause | What actually happens |
|---|---|---|
| macOS says the app is from an "unidentified developer" / "cannot verify the developer" | Unexpected for the official download: official builds are notarized (§2) | Ask where the copy came from and suggest the official download; the Control-click → Open bypass is only for a copy the user trusts and has verified, where policy permits |
| Windows: "Windows protected your PC" when running the installer | The official installer is not code-signed (§2) | Expected — check origin and publisher under **More info**; **More info → Run anyway** only for a verified copy if allowed. The warning alone doesn't mean a corrupted download |
| App reaches Home with no AI provider configured, chat doesn't work | User clicked **Skip for now** on the sign-in screen, or organization sign-in didn't add a model | Not a crash — `modelConfigSkipped` is a legitimate state; add a source in **Settings › AI Model** whenever ready |
| Windows: Claude Code CLI features misbehave | Git Bash not found and setup was skipped | Falls back to a mock-bash mode rather than blocking the app (§2) — the real fix is installing/pointing Halo at a real Git Bash, not restarting |
| Local server / remote access seems to bind an unexpected port | The HTTP server auto-retries on `EADDRINUSE` by trying the next port | This is silent and automatic (`src/main/http/server.ts:136-148,467-470`) — not an error state; see `remote-access/index.md` §7 for the exact retry mechanics. Use the displayed address |
| `config.json` seems to have "reverted" to defaults after a crash | If the file was corrupted, Halo refused to overwrite it and ran on in-memory defaults instead (§4) | The original corrupted file is still on disk, untouched — recoverable by inspecting it, not silently lost. Check the data root, preserve the original and distinguish this from individual credentials failing to decrypt |
| App still opens after what looked like a database problem | Recognized `halo.db` corruption can trigger quarantine and automatic rebuilding (§4) | Expect a fresh, empty database in that case — the corrupted file is renamed with a `.corrupt.{timestamp}` suffix, not deleted. Preserve backups |
| Sign-in screen reappears on a later launch | No AI source is left and Skip was never used — the routing check in §1 | Sign in again, or **Skip for now**; the Preferences step does not repeat. `config.onboarding.completed` plays no part — there is no tour |

## 8. Never ask / never tell the user

- **Don't say one platform does not auto-update** (e.g. "Mac doesn't auto-check because it isn't
  signed"). Checking and downloading are supported on every platform (§3); the feed is a build
  setting, and the way Windows applies a downloaded update can differ.
- **Don't tell a macOS user that a Gatekeeper "unidentified developer" warning is normal for
  Halo,** or a Windows user that SmartScreen means the download is broken. Official macOS builds
  are notarized; the Windows installer is unsigned (§2).
- **Don't promise a guided tour or demo conversation after setup.** Halo does not start one (§1).
- **Don't tell a user Halo scans for problems automatically at startup.** It explicitly does not,
  by design (§5) — diagnostics are manual (Settings → System → System Diagnostics) or event-driven at
  runtime, never a startup scan.
- **Don't ask the user to manually back up or move `config.json`/`halo.db` before troubleshooting.**
  Both have automatic corruption safeguards built in (§4) — manual file surgery is rarely necessary
  and risks losing the "recoverable, untouched" corrupted file that would otherwise help diagnose
  the actual cause. Preserve the originals and backups; don't start by replacing or deleting them.
  Never ask for a raw config or backup in chat.
- **Don't suggest switching Claude CLI config mode to `cc` (shared with a standalone CLI
  install) to "simplify things."** The UI itself flags this as high-risk because a standalone
  CLI's own API key/endpoint config can silently override Halo's model selection (§6) — only
  suggest it if the user explicitly wants config sharing and understands that risk.
- **Don't treat a missing Git Bash on Windows as a hard blocker requiring immediate action.**
  Halo degrades gracefully (mock-bash mode) rather than failing to launch (§2) — surface it as a
  "some Claude Code CLI features may not work" note, not an emergency.
  Other shell commands may also be affected.
- **Don't assume `{haloDir}` and `{userData}` (where `claude-config` lives) are the same
  directory.** They resolve independently (§1, §4) — conflating them will give a user the wrong
  path when they're looking for config vs. CLI files. Check personal skills separately (§4).
