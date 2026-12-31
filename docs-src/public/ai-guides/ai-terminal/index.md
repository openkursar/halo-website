# AI Terminal — A Persistent Terminal Shared with the User

Last updated: 2026-12-30

Read this when the user asks what the AI Terminal (AI 终端) is, how to turn it on, how to log in to a
server and hand over to the AI, why a terminal kept running after its tab closed, or why there is
no terminal on their machine. This topic has no companion documents.
For what happens when they close a tab rather than hide the canvas, see §4.

Use it for SSH, a REPL, an interactive prompt or a shell the user wants to watch or take over.
For ordinary commands, including long non-interactive jobs, prefer Bash when available. For a job
already started in Bash, use `TaskOutput` when available or check its logs; a new terminal won't
attach to it.

## 1. What it is

- **Real interactive pty sessions** that the agent drives through the `terminal_*` tools
  (`terminal_create`, `terminal_write`, `terminal_read`, `terminal_search`, `terminal_wait_for`,
  `terminal_list`, `terminal_kill`) and that the user sees live in the canvas and can type into —
  full human takeover (`src/main/services/ai-terminal/DESIGN.md`). Don't type over the user.
  Ctrl+C reaches the pty unless the user has text selected on Windows or Linux: then it copies
  and clears the selection, and the next Ctrl+C reaches the pty (`src/renderer/lib/terminal-keys.ts`).
- **Sessions live at process scope**, not conversation scope: they survive model switches,
  conversation rebuilds and hiding the canvas, and all end when Halo quits. Closing a terminal
  tab is different (§4).
- **Up to 12 live sessions** at once (`MAX_SESSIONS`, `src/worker/pty-host/index.ts`).
- **Space-scoped for the agent:** the tools only see terminals of the current space.
  Another conversation in that space can use the same session, including its remote connection.
- **Platforms:** macOS, Windows and Linux x64 (`isTerminalAvailable()`). Check the host running
  Halo, not the phone viewing it or the remote SSH server. On other Linux architectures the
  feature is absent — do not walk the user through enabling it.
- **Shell:** macOS and Linux use `$SHELL` (or `/bin/bash`); Windows uses PowerShell on purpose, so
  `ssh` resolves to Windows' built-in OpenSSH (`shell.ts`, DESIGN §4).

## 2. Turning it on

- **Let the agent use terminals:** on supported hosts this is automatic in space conversations.
  The composer's **+** menu may list **AI Terminal** (AI 终端) without a switch. Use the available
  `terminal_*` tools or discover `ai-terminal` with `ToolSearch` if offered. The `terminal`
  group of `halo_api_ref` directs you to these tools, not raw terminal endpoints: writing bytes
  alone doesn't tell you when to read the result. If excluded or unavailable, report that
  constraint instead of claiming you cannot use terminals at all. Don't ask for a composer toggle.
- **The user opens one first:** **More** (更多) at the top → **Open terminal**
  (打开终端), which opens a terminal in the current space's directory. A terminal the user opened
  can then be driven by the agent in that space. Use `terminal_list` to identify it by title,
  owner, state and directory. Don't assume the newest session is the right one.
- **The agent opens one first:** `terminal_create` defaults to the space's working directory.
  Give it a clear title and reuse the returned session ID.
- **Digital humans** need the **AI Terminal** capability allowed in their settings.
  Check **Settings → Model & Capabilities → AI Terminal** (设置 → 模型与能力 → AI 终端).
  It covers shell commands run through the shared terminal as well as interactive sessions.
  If available, consult `halo_api_ref` → `digital-human` to check the intended installation's
  current permissions. Change `ai-terminal` only with authorization, then read back the setting
  and check tool availability on the next turn. Platform and caller restrictions still apply.

## 3. The SSH hand-over pattern

Agree on the target host and intended work. Have the user verify any unfamiliar host key before
entering credentials.

1. Ask the user to log in themselves (in a terminal you created, or one they opened): `ssh
   user@host`, then they type the password or passphrase.
2. **Do not read the screen while credentials are being typed**; wait for a shell prompt with
   `terminal_wait_for`, then take over.
   Don't read history during entry either. Wait for a known success prompt: a wait can return
   early on input, interruption or exit; check the reason.
   If uncertain, wait for the user to confirm they're done, not another screen read.
3. Several machines → one terminal each.

Passwords, passphrases and one-time codes go directly into the terminal. Do not ask the user to
paste secrets into chat so you can type them.
Don't echo credentials back from a terminal transcript or assume the terminal can't display them.

Once handed back, use `terminal_read` with `mode: "screen"` to resynchronize. Verify the host,
account and directory before changing anything. Check again after a disconnect: a returned
prompt may be local.

### Driving a live session

| Situation | Action |
|---|---|
| Run a command | `terminal_write` submits the input for you. Omit the trailing newline. A timeout (seconds) does not stop the command. |
| Interactive menu | Use `submit: false` for raw keys, e.g. `"\u001b[B"` for Down. Check the highlight, then send `input: ""` with `submit: true` to confirm an authorized choice. |
| Awaiting continuation | An open quote or here-document will consume the next command. Finish it intentionally, or cancel with `input: "\u0003", submit: false` when safe. |
| Still running | Wait for specific new text with `terminal_wait_for` (seconds). Use `terminal_read` in `new` mode for incremental output, `screen` for a redrawn prompt or progress bar. |
| Need earlier output | `terminal_search` accepts a regular expression. `terminal_read` in `scrollback` mode pages from the end with `lines` and `offset`. History is bounded; save large logs to a file when appropriate. |
| Need proof of success | Quiet output isn't completion. Check the result and exit code if reported. In a POSIX shell, after the prompt returns, `echo $?` must be the very next command to show the previous status. |

## 4. How it looks in the app

- When the agent uses a terminal, a card appears in the conversation with **Open terminal**, which
  opens the terminal tab in the canvas. The button can be hidden where there's no canvas.
- Running sessions the agent touched show as tabs in the space's canvas, not in a background list.
- **Hide the canvas to keep working.** Closing the tab of a running terminal the AI has used
  asks for confirmation: **End and close** (结束并关闭) ends the process. Choose **Cancel**
  (取消) to keep it.
  A running terminal the user opened and the AI never touched ends with its tab.
- Closing several tabs together normally preserves AI work when other tabs are included. If only
  AI work remains, Halo asks before ending it all. Check `terminal_list` rather than guessing
  which sessions remain.
- Through remote access the user can view and type into terminals as well (`remote-access/index.md`).

## 5. Do not ask / do not assume

- **Do not assume a terminal survives an app restart** — it does not.
  Removing the space also ends its local terminals. This doesn't prove a remote or detached job
  stopped; check its actual state before restarting it.
- **Do not treat it as sandboxed.** `terminal_write` runs arbitrary commands with the same trust as
  the shell tool; on important servers, say what you are about to run.
  Terminal access alone isn't authorization to change a server or inspect unrelated history.
- **Do not open a new terminal per command.** Reuse the session; the session limit is 12.
  `terminal_kill` ends a whole session, unlike Ctrl+C for the foreground command. End only an
  identified session the user authorized you to stop, then verify its state with `terminal_list`.
- **Do not offer the AI Terminal on non-x64 Linux**, and do not tell Windows users to switch it to Git Bash
  for SSH — PowerShell is the deliberate default for that reason.
