---
title: "AI Terminal: a real terminal you share with the AI"
description: Log in over SSH and hand over to Halo, run long jobs, use interactive tools and manage terminal processes in the canvas on macOS, Windows and Linux x64.
type: how-to
audience: [developer]
platforms: [macos, windows, linux]
related: [features/capabilities, features/ai-browser, getting-started/install]
---

# AI Terminal

::: say
> SSH into the test server and check the logs. Wait for me to enter the password. Only check errors from the last half hour and don't change any settings.

Halo opens a terminal. Click **Open terminal** to see its commands in the canvas, sign in yourself and let Halo continue. Keep passwords and key passphrases out of chat.
:::

## Before you start {#before-you-start}

AI Terminal keeps the login, current directory and running programs in place. Use it for SSH, database shells, Python REPLs, interactive installers, other AI command-line tools, long builds or deployments.

| I want to… | Use |
|---|---|
| Run `git status` or `npm install` and see the result | Just ask. Halo can run a one-off command without opening the canvas |
| Log in to a server, then let the AI carry on | AI Terminal; see [Log in to a server, then hand over](#ssh) |
| Start a job and check back later | AI Terminal; see [Run long tasks](#long-tasks) |
| Work step by step in an interactive tool | Ask Halo to keep using the same AI Terminal |

## Ask Halo to open a terminal {#turn-on}

In a workspace conversation, try “Open Python in AI Terminal and wait for me to enter the first block of code.” On supported platforms, **AI Terminal** appears under **+ › Capabilities**. Halo uses it automatically when needed. There's no switch to turn on.

- A Digital Human has its own switch under **Capabilities and settings › Model & Capabilities › AI Terminal** for shell commands and interactive terminals. See [Digital Human capabilities and settings](/en/digital-humans/capabilities).
- [Permission Control](/en/digital-humans/permissions) also applies to guests contacting a Digital Human through WeCom, Feishu or another chat app.

## Open a terminal yourself {#open-terminal}

1. Click **⋯ More › Open terminal** (“Current workspace directory”) in the conversation header. In a narrow window, use the header's overflow menu.
2. The terminal opens in the canvas in the current workspace's folder.
3. Enter commands as usual. When you're ready to hand over, tell Halo which terminal to use, what to do and where to stop.

After Halo uses a terminal, the conversation card shows “Started a terminal session”, the command it typed or “Read terminal output”. Click **Open terminal** on the card to return to that terminal.

## Share one terminal with the AI {#shared-session}

You and the AI see the same screen and can both type into it.

- **Take over**: ask Halo to wait, then type in the terminal. Paste with <kbd>Ctrl</kbd> + <kbd>V</kbd> on Windows and Linux. While the terminal has focus, <kbd>Ctrl</kbd> + <kbd>C</kbd> goes to the terminal and usually interrupts the running command.
- **Check activity**: a terminal the AI has used has a dot on its tab and a line saying **AI is operating** or **AI is idle**. Idle means the AI isn't interacting with the terminal right now. A build or download may still be running.
- **Share output**: select some terminal output and click **Add to chat**. It goes into the composer as a reference. See [Reference passages in a reply](/en/features/conversations#references).
- **Scope**: the AI can use terminals in the current workspace, including ones you opened. Up to 12 terminals can run at once.
- **Scroll back**: the terminal follows Halo's light or dark theme, with 13 px text and 10,000 lines of scrollback. Collapse the canvas or switch tabs and the terminal replays recent output in color when you return.

### What the AI can do with a terminal {#ai-tools}

| AI action | What it means |
|---|---|
| Open a terminal | Optionally with a starting folder and title; defaults to the current workspace's folder |
| List terminals | See this workspace's terminals, who opened each and how long each has been idle |
| Type and wait | Press Enter and read the output once it settles |
| Read output | Read new output, the current screen or the history |
| Search the history | Find text such as an error in the output history |
| Wait for text | For example “build finished”; up to 10 minutes per wait |
| Close a terminal | End that terminal's process |

Each read gives the AI at most 2,000 lines or 50 KB of output. Halo injects nothing into your shell prompt.

::: danger Check which account you're using
The AI uses the account you've signed in with. Halo doesn't ask you to confirm each command. See [Tool permissions](/en/advanced/security#tool-permissions). Use a read-only account to check logs when possible. Sign out when you're done instead of leaving an authenticated shell open for later tasks.
:::

## Log in to a server, then hand over {#ssh}

1. Ask Halo to open a terminal or choose **⋯ More › Open terminal**. For several machines, open one terminal per machine.
2. Run `ssh` yourself, for example `ssh deploy@example.com`. Verify the host, then type the password or key passphrase at the terminal prompt. On Windows, the default shell is PowerShell and you can use the system OpenSSH client.
3. Once the server prompt appears, return to chat: “In the test server terminal I just signed in to, list the last half hour's errors in order, grouping duplicates. Don't restart any services.” Halo continues in that session.
4. When you've checked the results and no foreground job needs to keep running, type `exit` in the remote shell to sign out.

## Run long tasks {#long-tasks}

1. Try “Run a full build in AI Terminal and tell me the result. If it fails, find the first error.”
2. Halo can wait for output or come back to read it later. You can keep adding instructions or switch conversations.
3. When you return, click **Expand canvas** and look for a terminal tab with a dot. Check the command's result rather than relying on the dot. Ask Halo to search the same terminal for errors if needed.

| When you… | The terminal |
|---|---|
| Switch models, collapse the canvas or change conversations | Keeps running |
| Switch workspaces | Keeps running, with its tab in the original workspace |
| Quit or restart Halo | Ends and isn't restored |

## Close a terminal tab {#close-tab}

**To leave a process running, collapse the canvas instead of closing the tab.** Here's what happens when you close one tab with ×, a middle-click, <Shortcut mac="⌘ W" other="Ctrl W" /> or the context menu:

| Terminal | On closing the tab |
|---|---|
| Already ended | The tab just closes |
| Opened by you, never used by the AI, still running | The terminal ends with the tab without asking |
| Opened or used by the AI, still running | Halo asks “End this terminal?”. **End and close** terminates the process. **Cancel** keeps the tab and process |

When closing several tabs at once, if the selection includes both ordinary tabs and tabs the AI is using, Halo keeps the AI tabs and closes the rest. **That ends terminals you opened that the AI never used.** If only AI tabs remain, Halo asks before you **End all**. Deleting a workspace ends its terminals without asking about each one.

## Terminals run in a separate process {#separate-process}

Terminals share a separate background process that starts the first time you use a terminal. A slow shell startup doesn't freeze the main window. Halo paces updates when a command floods the screen with output.

If that background process crashes, every running terminal ends. Opening a new terminal starts a fresh process without reviving the old terminals.

## Platforms and shells {#platforms}

What matters is **the computer running Halo**, not the device you're connecting from.

| Platform | Default shell |
|---|---|
| macOS | Your login shell, usually zsh; `/bin/bash` if none is set |
| Windows | PowerShell |
| Linux x64 | The shell specified by `SHELL`, or `/bin/bash` if unset |
| Other Linux architectures | AI Terminal unavailable |

- **Windows doesn't need Git Bash**: AI Terminal opens PowerShell by default. For the Claude Code engine's separate command environment, see [Install Halo › Set up the command environment](/en/getting-started/install#git-bash).
- **Remote Access and phones**: open terminals and type into them via [Remote Access](/en/features/remote-access) or the Android app. Narrow screens have a key bar with Esc, Tab, Ctrl+C and the arrow keys.

::: done Done
Click **Open terminal** on the conversation card. If you see the command and its output, you're in the same terminal as Halo.
:::

## Troubleshooting {#troubleshooting}

### AI Terminal isn't in the composer's +

Check the host's [platform](#platforms). For a Digital Human, check **Capabilities and settings › Model & Capabilities**. To open a terminal yourself, use **More** in the conversation header.

### Halo ran a command but no terminal tab appeared

One-off commands can run without a tab. To take over, ask Halo to use “an AI Terminal I can see”. If a previous command may already have taken effect, check the result before repeating anything.

### The AI says the terminal limit is reached

Up to 12 terminals can run at once. If you see `Terminal session limit reached (12). Close a session first.`, check the canvas in each workspace and close terminal tabs whose processes can safely end.

### The terminal shows “Session ended (output no longer available)”

Halo restarted or the terminals' background process crashed. Choose **⋯ More › Open terminal** or ask Halo to open a fresh one.

### A terminal kept running after I closed several tabs

The bulk action may have kept tabs the AI uses. Close that specific terminal tab and confirm **End and close** to stop it.

### Does AI Terminal work on Windows without Git Bash?

Yes. It uses PowerShell by default. See [Platforms and shells](#platforms).

## Next steps {#next-steps}

- [Capabilities](/en/features/capabilities): see what Halo uses automatically
- [AI Browser](/en/features/ai-browser): work on the same page as the AI
- [Remote Access](/en/features/remote-access): use terminals from a browser or phone
