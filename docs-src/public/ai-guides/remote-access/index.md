# Remote Access — HTTP API, Auth, and the Internet Tunnel

Last updated: 2026-12-30

Read this whenever the user wants to control Halo from another device, asks about the HTTP/API
surface, wants an internet-reachable URL (not just LAN), or reports remote access failing to
enable/connect. This topic has no companion documents — everything is in this file.

**Choose the route before asking anyone to enable access.** Remote control can read and write
files and run commands on the host. Keep passwords, pairing codes, session tokens and QR codes
out of chat. Never enable a public route just to diagnose a local issue.

| User's goal | Start here |
|---|---|
| Use desktop Halo from a phone or another computer on the same network | §2 — LAN Address, not localhost |
| Connect from outside the network, pair a phone, or change an address | §2 then §5 — relay and public tunnels differ |
| Inspect connected devices or cut off access | §§2 and 6 — active connections vs paired computers |
| Integrate a script with a running Halo | §4 — remote HTTP and WebSocket API |
| Ask Halo itself to inspect settings or manage digital humans | §4a — no Remote Access needed |
| Deploy headless Halo Server | §3 — different port and password setup |
| Connection, login or tunnel failed | §7 — distinguish reachability, authorization and service errors |

## 1. Concept: three layers, one shared credential

- **HTTP/WebSocket server** — Express 5 on plain Node `http` (no TLS anywhere in
  `src/main/http/server.ts` — confirmed by `import { createServer } from 'http'`, no
  `https`/cert code). WebSocket mounted at `/ws` on the same server
  (`src/main/http/websocket.ts:6,230-231`).
- **Auth subsystem** — a single shared password/PIN, not per-user accounts
  (`src/main/http/auth/*.ts`).
- **Optional internet tunnel** — Cloudflare Tunnel (`cloudflared` package, spawned as a child
  process), for reaching Halo from outside the LAN without port-forwarding
  (`src/main/services/remote/tunnel.ts`). That's the community default; builds configured for
  Halo Relay use it instead (`src/main/services/remote/providers.ts:165-175`).

All three are controlled from **Settings → Remote Access** (`RemoteAccessSection.tsx`), and direct
remote-control API access — local or Cloudflare-tunneled — uses the exact same bearer token/password.
There is no separate "internet" password. The host must stay awake with Halo running. Relay pairing
and remote login are different steps: the relay uses a session after login (§4), not the password
as the bearer on every request. Team invitations have their own limited scope.

**Do not confuse this with `ai-terminal`/SSH** — Remote Access is Halo's own HTTP+WebSocket API
for driving Halo itself from another device/script; it has nothing to do with SSH sessions the
agent might open as part of a task. For SSH see `ai-terminal/index.md`.

**Do not confuse it with your own `halo_api_ref` access either** (Operate Halo, §4a). That is a
separate loopback listener with its own per-space token; it works whether or not Remote Access is
on, and never needs the access password.

## 2. Configuration — shortest path

1. Open **Settings → Remote Access** (设置 → 远程访问) on the host.
2. Read the security warning first — it is not boilerplate: *"After enabling remote access,
   anyone with the password can fully control your computer (read/write files, execute
   commands). Do not share the access password with untrusted people."*
   (`RemoteAccessSection.tsx:272`). This is accurate — the bearer token grants access to the
   file system (via Artifacts endpoints), a real shell (via Terminal endpoints on supported hosts), and the full
   agent chat interface, not a read-only view. Continue only if the user accepts that level of control.
3. Toggle **Enable Remote Access** (启用远程访问) on. This calls `enableRemoteAccess()`
   (`src/main/services/remote/service.ts:137-193`), which starts the HTTP server on the configured port
   (default **3456** — from the persisted config default, `config.service.ts:1133`; a
   different constant `DEFAULT_PORT = 3847` also exists in `server.ts:52` but is dead code under
   normal app flow since `service.ts` always resolves the port from config first) and generates
   or reuses a persisted access password. Use the displayed port if it differs (§7).
4. Note the **Local Address** (`http://localhost:<port>`) and **LAN Address**
   (`http://<lan-ip>:<port>`) shown, or the **Access Password** if a device needs to type it in
   manually. Both have Copy buttons.
   Test **Local Address** on the host. On another device on the same trusted network open
   **LAN Address**, including the port. `localhost` on a phone means the phone. Use **Show** or
   **Copy** for the **Access Password** (访问密码) on the host, enter it on the intended device
   and verify the intended space opens. LAN HTTP and WebSocket traffic are unencrypted. No tunnel,
   QR code or router port forwarding is needed on the LAN. Don't expose the port directly to the internet.
5. For internet access beyond the LAN, use the **Internet Access** (互联网访问) section (§5) — this
   is a separate, optional step. This whole section is hidden entirely when the build's
   `security.tunnelSafe` policy disables it (`RemoteAccessSection.tsx:101,427`) — if it's missing,
   check whether the build disallows it before assuming it's a bug.
   **Turn Off** there stops internet access but leaves LAN access available. Disabling Remote
   Access stops both.

### Access password

- Auto-generated: 12 characters, guaranteed one uppercase/lowercase/digit/special char, charset
  excludes visually-ambiguous characters (`I`/`O`/`l`/`o`/`0`/`1`)
  (`src/main/http/auth/token-store.ts:17-67`). The specials include `#`, `&`, `+` and `%`, so a
  password passed as `?token=` must be URL-encoded.
  Prefer the header (§4); URLs can leak in logs and history.
- **Changing it**: **Access Password** (访问密码) › **Edit** (编辑), type the new one, **Save**
  (保存). Policy: 8–64 characters, must include upper+lower+digit (special char optional — the
  code comment explicitly notes this is to keep it typeable on mobile keyboards)
  (`src/shared/auth/password-policy.ts:16-54`). There is **no Regenerate button**:
  `regeneratePassword()` (`service.ts:498-515`) is reachable over IPC but no screen calls it, so
  don't send the user looking for one. There is no expiry/auto-rotation either; a password is
  durable until the user changes it.
- **What a change does**: the new password applies at once — HTTP requests with the old one get
  `401`, active remote-control WebSockets are disconnected and relay browser sessions invalidated
  (`service.ts:473-485`, `websocket.ts:875-882`). Reconnect trusted clients with the new password.
  A restart isn't needed. If a password may have leaked, changing a public address alone is not
  enough. For immediate containment disable Remote Access.
- Persisted in `config.json` under `remoteAccess.password`; masked like other credentials and
  encrypted at rest only if the build's `credentialAtRestSafe` flag is on — plain text otherwise,
  as on the open-source build (same mechanism as email credentials, see `email-setup/index.md` §2
  "Credential storage"). Protect both the settings and backups.
- If the stored password can't be decoded on enable (corrupted/key-mismatch), Halo does **not**
  silently issue a new one — it disables remote access, clears that credential and throws `CredentialRestoreError`
  (code `CREDENTIAL_RESTORE_FAILED`), requiring the user to re-enable and re-pair every device
  (`service.ts:144-193`). Here “re-pair” means reconnect with the newly generated password
  (`RemoteAccessSection.tsx:199-202`); relay pairing is separate (§5).

## 3. Headless "Server Mode" — a third, separate deployment context

Everything above describes the desktop Electron app with Remote Access toggled on. There is also
a **headless server mode**, gated by `HALO_SERVER_MODE=1` (or `true`)
(`src/main/foundation/runtime-mode.ts:16-19`), where Halo boots with no Electron window and
serves the Remote Access HTTP+WebSocket stack — used for container/server deployments, not
desktop use. Don't conflate this with "regular Halo with Remote Access on":
- **Different default port: 8080**, not 3456 — `getServerPort()` reads `PORT`, then
  `HALO_SERVER_PORT`, falling back to `8080` (`runtime-mode.ts:25-29`). `bootServerMode()` passes
  this straight into `enableRemoteAccess(port)`, overriding the normal persisted-config default
  (`src/main/bootstrap/server-mode.ts:129-130,157`; `service.ts:137-157`).
- **Password comes from `HALO_REMOTE_PASSWORD`** when supplied, overriding the persisted password.
  Without a usable saved value or valid override, startup fails. The legacy default `halo123` and
  the example placeholder are rejected, not fallbacks (`src/main/foundation/env-config.ts:31-63`).
  Anyone deploying headless without a saved password must set this env var explicitly — never tell a
  user the old default is safe to leave as-is. Server boot rejects fewer than four characters but
  doesn't enforce the full desktop password policy. The built-in browser login page and the Android
  connect screen refuse anything under 8 characters (`server.ts:668`, `ServerConnect.tsx:404`,
  `ACCESS_CODE_MIN_SUBMIT_LENGTH`), so tell the user to set a unique 8–64 character password
  meeting §2 through the deployment's secret settings before first launch. Don't put it in a
  Dockerfile, image or chat.
- This mode is for scripted/automated deployment, not something a desktop end user toggles from
  Settings — don't suggest `HALO_SERVER_MODE` to a user who's just trying to reach their desktop
  Halo from a phone; that's the ordinary Settings → Remote Access flow in §2.
- **Deployment files live in the repository** under `deploy/server/` (`Dockerfile`,
  `docker-entrypoint.sh`, `docker-compose.yml`); `npm run build:server`
  (`scripts/build-server-halo.sh`) writes the Linux app bundle into `deploy/server/bundle/`, then
  `docker build -t halo-server deploy/server`. This workflow doesn't require a published image or a separate deploy
  repository — don't send users looking for one. The docs site's "Halo Server" section has the
  full walkthrough.
  Provide a trusted HTTPS entry point across untrusted networks.

## 4. The HTTP/WebSocket surface

For developers connecting **their own clients**: business endpoints under `/api/*` normally
require the bearer token (`Authorization: Bearer <credential>`) or a `?token=` query param.
`POST /api/remote/login` and `GET /api/remote/status` (liveness probe) are public — both in
`src/main/http/server.ts:257-269`.
`GET /api/security/policy` is also public (renderer-safe policy slice, `middleware.ts:45-52`).

- **Direct login** (including Cloudflare): submit JSON `{"token":"<access password>"}` to
  `POST /api/remote/login` (validates a submitted token and answers
  `{success:true}` — it sets no cookie and creates no session; every later protected request still carries the
  bearer token, `src/main/http/auth/middleware.ts:159-203`). The token is the access password.
- **Relay login**: use the selected computer's browser entry and preserve its route prefix. Login
  checks the same password but returns a `session` (`middleware.ts:178-192`). Use that session
  for subsequent relay API and WebSocket authentication, not the raw password or pairing code.
  If disconnected, reconnect to the device and sign in again.

Most JSON bodies are capped at 100 KB (`express.json()` default, `server.ts:213-216`); chat and some
other operations have separate limits (`chat-body.ts`, `skills-body.ts`).
Artifact download links skip the token on purpose: `POST /api/artifacts/download-ticket` (bearer
required) returns a ticket bound to one file for two minutes, and `GET /api/artifacts/file/:ticket`
serves that file to whoever holds it, so a link handed to a phone's browser never carries the
token (`src/main/http/auth/download-ticket.ts`). Treat the link itself as private.

Route groups (each in its own file under `src/main/http/routes/`), roughly in the order a client
would use them:
- **`agent.routes.ts`** — the core chat surface: `POST /api/agent/message` sends a message to a
  conversation; `inject-message` adds to a running turn; `stop` and `answer-question` control an
  in-flight run; `GET /api/agent/sessions` lists active sessions. `approve`/`reject` still exist
  but are no-ops that always answer `{success:true}` — tools are auto-allowed by default for the owner
  (`src/main/controllers/agent.controller.ts:155-167`), so never present them as a way to approve
  anything. `POST /api/agent/message`'s actual body fields (`toAgentRequest()`,
  `agent.controller.ts:43-74`): required `spaceId`, `conversationId`, `message` (a string);
  optional `expectedTurnId`, `resumeSessionId`, `images`, `thinkingEnabled`, `reasoningEffort`, `knowledgeBaseId`
  (routes the turn through a bound knowledge base), `goal`, `canvasContext`, `references`; any
  other field is dropped. There is **no `aiBrowserEnabled` field** — if you see it referenced
  elsewhere, don't send it. Response is `{success:true}` on success or `{success:false, error}` —
  no `data` payload; the reply arrives over the WebSocket.
  Parsing a field doesn't guarantee permission to use it (§4a). Success acknowledges submission,
  not completion. Subscribe first; after a disconnect, check history before retrying so you don't
  start a second run.
- **`space.routes.ts`** — spaces and conversations CRUD, including message history.
- **`apps.routes.ts`** — the largest route file: install/list/manage digital
  humans, chat with an app, IM-channel sessions, escalation responses, spec import/export,
  permission grant/revoke, schedule frequency, pause/resume/trigger.
- **`team.routes.ts`, `task.routes.ts`, `git.routes.ts`, `code-review.routes.ts`** — teams and
  their runs, background tasks, and the git/code-review views of a workspace.
- **`artifact.routes.ts`** — file browser/editor over a space's working directory (read, write,
  rename, move, delete, download), guarded by the symlink-resolving path checks in
  `routes/_path-guard.ts` (`validateFilePath`): writes must stay inside a space directory
  (`isPathAllowed`), and reads may also reach the knowledge base and the team folders
  (`isReadPathAllowed`).
- **`terminal.routes.ts`** — remote shell takeover (create/input/resize/kill/replay). The file's
  own header comment is explicit that this adds no *new* privilege beyond what the bearer token
  already grants via the agent, and that remote callers cannot choose an arbitrary shell binary
  (`terminal.routes.ts:6-13,44-45`). Returns `403` on platforms where terminal isn't available.
- **`config.routes.ts`, `ai-sources.routes.ts`** — read/write app config and AI provider setup.
- **`im.routes.ts`, `notify.routes.ts`** — IM channel and notify-channel status/testing (see
  `message-channels/index.md` and `email-setup/index.md` for what these actually configure).
- **`store.routes.ts`, `tlon.routes.ts`, `system.routes.ts`** — app store operations, knowledge
  base ("Tlon") management, version/analytics.
- **Webhook ingress at `/hooks`** (not under `/api`) is a distinct trust boundary — its own 256KB
  body-size limit and per-hook HMAC auth owned by the automation runtime's webhook subscription
  source, mounted ahead of all `/api` auth (`server.ts:54-118`). This exists for external callers
  (e.g. third-party services posting events), not for remote-control clients. A hook whose
  subscription has no secret accepts any caller — say so whenever you help set one up.
  Configure a secret before exposing a hook. Receipt alone doesn't prove the automation finished.

WebSocket (`/ws`) message types: `auth`, `subscribe`, `unsubscribe`, `ping`, plus terminal
streaming (`terminal-input`, `terminal-resize`, `terminal-attach`, `terminal-detach`,
`terminal-ack`) and live browser frames. Subscribing, terminal access and live browser access
require the connection to have already authenticated (`websocket.ts:529-765`). Authenticate and
`subscribe` for the intended conversation **before** submitting work. For remote-control clients
(`websocket.ts:795-824`), status events (turn start/complete/error, pending
questions) reach every authenticated client; detailed conversation events only reach clients
that sent `subscribe` for that conversation. The same socket also accepts team invite
credentials from other Halo instances (cross-computer teams: `auth:challenge`, `federation`
frames); those sessions see only their own team and have nothing to do with the access password.

There is no OpenAPI/Swagger file. The docs site's developer reference (`/docs/developers/api/`,
see `index.md`) is generated from the route metadata for each release and covers the documented
operations, auth, errors and WebSocket events — point developers there; don't invent endpoints.
For working examples and live events see `/docs/developers/quickstart.html` and
`/docs/developers/api/websocket.html` (English under `/docs/en/`). Don't treat every implementation
route as a supported developer operation.

### 4a. Operate Halo: your own, narrower API

Check the actual tools and granted scope. In a normal space conversation **+ → Capabilities**
(能力) can list abilities used automatically; don't ask the user to flip a switch on an informational
row. For a digital human, Operate Halo (操作 Halo) is built in for the owner's own work, not a
permission to turn on. Guests, outside requests and temporary collaborators may lack it.

If available, use `halo_api_ref('settings')` for the running version, security policy (including
`tunnelSafe`), masked config or credential failures. Saved settings aren't proof a host is
reachable or a tunnel is running. Use the desktop for live status, enabling access, changing
passwords and pairing. For another task choose its group, e.g. `workspace` or `digital-human`.
Read current state first, act only with authorization, then verify the result. If unavailable,
guide the user in Settings. Never switch to Remote Access to get around a refusal.

When Operate Halo (操作 Halo) is available, use the session's supplied `HALO_API_URL`, `HALO_API_TOKEN` and
`HALO_SPACE_ID` (`src/main/services/agent/sdk-config.ts:856-864,1046-1066`). That is **not** the Remote
Access server:

- A separate listener on `127.0.0.1` (from port 4791 up), started on demand, with no WebSocket
  (`src/main/http/self-api/server.ts`). It runs whether or not Remote Access is on, and is not
  reachable from other devices. Don't guess a port.
- Its regular token is per space and only accepted in the `Authorization` header; it is not the access
  password, and you must never ask the user for either. Temporary grants can be narrower.
- Only the operations listed by `halo_api_ref` are open: an unexposed operation answers `403`
  `halo.self_api.not_exposed`, an unknown path `404` `halo.self_api.unknown_endpoint`
  (`self-api/middleware.ts`). Body fields that only Halo's own screens may send — what the user
  has on screen (`canvasContext`, `references`), a turn `goal`, a team member's
  `delegatedPolicy` — are refused with `400` and a reason (`self-api/withheld-fields.ts`).
  A temporary grant can also deny access to an otherwise open operation.
  Config credentials are masked as `***` before either listener responds (`foundation/config-encryption.ts`), but
  this listener also replaces secret-shaped values with `[redacted]` — including values in
  a digital human's `userConfig`, MCP `env`/`headers`, tokens and webhook URLs
  (`self-api/redact.ts`). This can replace even a `***` mask. Don't assume equivalent redaction
  on the Remote Access server; it can return those app settings as stored.

## 5. Internet Access (Tunnel)

With Remote Access enabled choose **Internet Access → Turn On** (互联网访问 → 开启). Follow the
labels shown. If policy hides the section, don't suggest installing a tunnel client or changing
security settings to reveal it.

### Relay Address (中继地址)

Open the displayed address on the phone or use **Scan to Access** (扫码访问). The QR opens the
relay browser entry, available even during pairing; it never contains the access password or a
device grant. If the desktop shows **Relay pairing code** (中继配对码), open **My Devices → Add
Device** (我的设备 → 添加设备) on the phone, enter the current code before it expires and choose
**Pair** (配对). Select the online computer and sign in when prompted. Already paired? Select it
rather than adding it again (`DeviceManagerPage.tsx`, `service.ts:427-445`).

The gateway address stays stable across restarts. The relay directory lists computers, not a
history of browsers signed into one computer. Where **Remove** is available, removing a pairing
requires a new code to pair again. Confirm the intended device before removing it. **Change
address** is not a relay control.

### Permanent Address or Public Address

This route uses Cloudflare Tunnel (`cloudflared`), not a Halo-run relay. Two modes:
- **Named tunnel** (permanent hostname) — obtained once from an issuer service via the device's
  own persistent identity, then reused on later starts (grant cached locally). The tunnel still
  needs internet. If the edge rejects the saved credentials Halo can request a fresh grant once
  (`providers.ts:124-145`). Credentials are written to `{haloDir}/tunnel/credentials.json` and
  `config.yml`, both mode `0600` (`tunnel.ts:119-152`). The credentials file is sensitive.
  Normally `{haloDir}` is `~/.{dataFolderName}` (see `getting-started/index.md` §1).
  `dataFolderName` is a build-time value from `product.json`
  (`getDataFolderName()`, `src/main/foundation/product-config.ts:678-680`), `halo` in the
  open-source template — resolve it before quoting a literal path to the user.
- **Quick tunnel** (random `*.trycloudflare.com`) — automatic fallback when the issuer is
  unreachable, rate-limited, or rejects the device.
  It can change on restart; check the current address before debugging an old bookmark.
  A temporary address isn't a failed login.

**"Change address"** revokes the current permanent hostname at the issuer and requests a new one — the old
address is immediately dead and cannot be reclaimed once revoked (`resetTunnelAddress()`,
`service.ts:338-371`). Confirm that loss before **Confirm and change address**, then update
bookmarks and integrations. Don't use this to fix an ordinary connection error. Wait for a
running tunnel before using the QR or copied HTTPS address; an address can appear during startup.

For Cloudflare, the QR code shown in Settings only appears once a tunnel is actually
running (never for LAN-only), because a LAN URL would silently fail off-network — this is a
deliberate UI choice, not a missing feature (`generateQRCode()`, `service.ts:421-449`). It
encodes the public tunnel URL. Although the function can optionally append `?token=` for one-tap
auto-login, Settings requests the address alone (`RemoteAccessSection.tsx:175`), not automatic
password login.

Cloudflare's edge terminates TLS on the public hostname, so tunneled traffic is encrypted between
the remote client and Cloudflare — but the local hop from `cloudflared` to Halo's own HTTP server
is still plain HTTP (§1). LAN-only access (no tunnel) is unencrypted end-to-end.

## 6. Verification

- `GET /api/remote/status` (no auth needed on a direct connection) returns `success: true` with
  `{active, clients, version}` under `data` — use `data.active: true` to
  confirm the server itself is up.
  `data.version` is a fixed value, not the installed app version (`server.ts:260-266`).
- **Active connections** (当前连接) → **Refresh** lists authenticated, open remote-control
  WebSockets, with source information such as direct, local/proxy or Halo Relay. A browser tab
  isn't necessarily a unique device. The public `data.clients` is broader (`getClientCount()`,
  `websocket.ts:860-873`), counting sockets including pending handshakes and team connections.
  The live roster is **not** a persisted list of paired devices with names/history. Don't tell a user they can "see all
  devices that have ever connected" — that view doesn't exist; it only shows current, live
  connections.
  Distinguish the separate relay directory of paired computers (§5).
- Successful direct login via `POST /api/remote/login` (or the WebSocket `auth` message) is the
  functional definition of "the password works" — a `200`/successful auth response is sufficient
  proof; no separate "test connection" button exists for Remote Access itself (unlike the
  notify-channel Email/WeCom Test buttons).
  That verifies the credential, not the whole trip. Relay WebSocket auth verifies the session,
  not the password. Open the intended space from the intended device or check a protected read
  in the script. To prove internet access, test off the LAN.

## 7. Diagnostics

| Symptom | Cause | Response / source |
|---|---|---|
| `401 {error:'No authorization token'}` | Request to `/api/*` sent with no usable token | Check the Authorization header, not the password text (`src/main/http/auth/middleware.ts:81-89,112-115`) |
| `401 {error:'Invalid token'}` | Wrong password/token or invalidated relay session | Verify the target computer and direct vs relay credentials (§4); sign in again after a password change (`middleware.ts:135-140,202`) |
| `429`, header `Retry-After`, `{error:'Too many failed attempts...', code:'LOCKED'}` | Per-IP (5 fails/5 min → 15 min lock) or per-credential (10 fails/60 min → 30 min lock) lockout tripped | `src/main/http/auth/rate-limit.ts:17-26,81-105`; `middleware.ts:164-175,215-238`. Applies only to `POST /api/remote/login` and WebSocket `auth`, not to ordinary bearer requests. Stop retries, honor `Retry-After` and check saved credentials or unexpected attempts |
| Desktop notification "Remote access locked" / "Remote access: suspicious activity" | Lockout just triggered (target-lockout vs IP-lockout respectively) | `src/main/http/auth/alert.ts:19-39` |
| Toggle-on fails with a decode/credential error | Stored password blob is corrupted or the encryption key changed | `CredentialRestoreError`, code `CREDENTIAL_RESTORE_FAILED` — user must re-enable and re-pair every device (§2) |
| App silently binds a different port than expected | Configured port was already in use; Halo checks up to 20 sequential ports **including** the starting port | Use the displayed address. A bind-time `EADDRINUSE` race starts a new search from the next port (`src/main/http/server.ts:136-148,467-470`) |
| Enable fails outright with "no available port" | All 20 candidates in the search were unavailable | `Error('Unable to find available port near ${startPort}')`, `server.ts:148`. Resolve the conflict before trying again |
| Remote client can't reach the LAN address at all, no error shown anywhere | Likely a firewall silently dropping inbound connections | **Not detected by Halo** — the server just binds and listens; there is no client-visible error for this case, don't imply one exists |
| Local Address works, LAN Address times out | Wrong IP/port, guest Wi-Fi isolation, VPN routing or a firewall silently dropping inbound connections | Verify displayed IP and port, same network and host firewall rules. **Not detected by Halo** — don't disable the firewall as a test |
| `403 {error:'Terminal is not available on this host'}` | Platform doesn't support the terminal feature | `terminal.routes.ts:19-24`. Check the host, not the phone: macOS, Windows and Linux x64 are supported (`services/ai-terminal/available.ts:12`) |
| `403 {error:'Access denied'}` on an Artifacts call | Path resolves outside the allowed directories (symlink or `..` traversal): a space directory for writes; also the knowledge base and team folders for reads | `validateFilePath` in `routes/_path-guard.ts` |
| Relay code expired, pairing uncertain, device offline | Stale code, incomplete pairing or host unavailable | Refresh **My Devices** before repeating a pairing. Use the latest code. Check the host is awake, internet access on and relay connected. If Halo explicitly reports incomplete pairing, remove only that pairing with consent and enable the tunnel again |
| `503 Relay disconnected` at login | Relay could not issue a session | Reconnect to the selected device and sign in again (`middleware.ts:181-188`) |
| Permanent address unavailable: "the issuing service was unreachable" | Network issue reaching the issuer, or offline | `issuer-client.ts:66-70`. Check host internet and whether a temporary address was supplied (§5) |
| Permanent address unavailable: "Your network reached today's limit..." | Issuer rate-limited this network (daily quota) | `issuer-client.ts:74-77` (HTTP 429 from issuer). Distinguish from login lockout; check for quick fallback (`providers.ts:145-151`) |
| Permanent address unavailable: device identity rejected | Issuer returned 403 for this device identity | `issuer-client.ts:79-83`. Check whether the quick tunnel started instead (`providers.ts:145-151`) |
| Tunnel shows "disconnected unexpectedly" mid-session | The `cloudflared` child process died | `tunnel.ts:491` — Halo does not auto-restart it silently; the UI surfaces the error. Check connectivity, turn the tunnel back on and verify the current address |
| Entire Internet Access section missing from Settings | Build's `security.tunnelSafe` policy disables the tunnel feature entirely | Check policy (§4a); `RemoteAccessSection.tsx:101,427`, enforced again server-side (`tunnel.ts:163,284`) and at the IPC boundary (`src/main/ipc/remote.ts:82,167`) — not a bug |

## 8. Never ask the user

- **Don't offer to "set up HTTPS/TLS" for local/LAN Remote Access.** The server is plain HTTP by
  design; there is no built-in TLS configuration surface for it. If the user is worried
  about exposure beyond their own LAN, point them at the Tunnel (§5) offered by their build,
  where Cloudflare's edge provides TLS in Cloudflare mode — not at a local certificate setup that doesn't exist.
- **Don't quote 3847 as the default port.** That constant is unused under normal desktop setup; the
  real, user-facing desktop default is 3456 (§2). Use the actual address shown. Headless deployment differs (§3).
- **Don't offer per-device accounts, usernames, or multi-user login.** Auth is a single shared
  password for the whole install (§2) — there is no user/account concept to configure for direct
  remote control. Relay pairing doesn't replace it.
- **Don't promise a persistent "device management" screen** for direct access (rename/revoke individual paired
  devices). The host shows live connections (§6); the relay can separately list and remove paired computers
  where offered (§5). To invalidate old remote logins change the shared password (§2).
- **Don't imply mDNS/Bonjour auto-discovery exists.** No such code exists anywhere in
  `src/main/services/remote/` or `src/main/http/` — pairing is manual: copy the address or scan
  the QR code shown in Settings where available.
- **Don't tell the user Halo will warn them if a firewall is blocking the connection.** It won't
  — there is no detection for this case (§7); troubleshoot it as a networking question, not a
  Halo bug.
- **Don't ask for the access password to use `halo_api_ref`, and don't tell the user to turn on
  Remote Access for it.** Operate Halo has its own token and listener (§4a).
