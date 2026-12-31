---
title: "CLI tools: let Halo use local programs"
description: Install a command-line tool from the Store, import a .hcli package or register a local program. Check its source, resolve conflicts and manage updates.
type: how-to
audience: [office]
related: [features/skills, features/mcp, features/ai-terminal]
---

# CLI tools

If you have a command-line image converter, add it to Halo and try this:

> Use img-convert to convert the first image in Samples to WebP. Save it in Previews, keep the original and tell me both file sizes.

Replace `img-convert` with your tool’s command name. Halo runs the program on the computer hosting Halo. You don’t have to type commands or open [AI Terminal](/en/features/ai-terminal). If all you need is a set of instructions the AI can follow, use a [skill](/en/features/skills) instead.

Start in **Digital Humans › Capability library › Command-line tools**. If you see only **Add**, [add your own program or package](#local). The Store option appears only when a tool catalog is configured.

![An empty command-line tool list with an Add button for local tools](/images/features/cli-tools/library.en.webp)

## Install from the Store {#store}

1. Open **Store › Command-line tools**, or go to **Digital Humans › Capability library › Command-line tools** and click **Install from Marketplace**. The Store category is only shown where supported.
2. Open a tool and review **Commands** and **Technical details**. Check **Side effects** and **Sign-in**: could the program change files or contact another service? Does it require a login? “Not declared” doesn’t mean risk-free.
3. If you trust the source and understand what the tool does, click **Install**. Once it says **Installed**, open it in the library and read the **Usage guide**. If there’s no guide, the AI can consult the program’s own help.

**Not available for this device** means there’s no compatible version for the host computer. If this window doesn’t support managing tools, use the desktop app on that computer.

## Add your own tool {#local}

In the desktop app, open **Digital Humans › Capability library › Command-line tools › Add**. Choose based on what you have.

### A program that already runs on your computer {#program}

1. Click **Add a program on this computer** and select an executable. Scripts ending in `.js`, `.mjs` or `.cjs` can use Halo’s bundled Node.js. Check the path and how the program will run.
2. Enter a **Command name** and **Display name**. Start the command with a lowercase letter or digit. You can also use `.`, `-` and `_`. The limit is 64 characters, and `halo-` is reserved. Pick a different name if an installed tool already uses it.
3. In **Description (optional)**, say when to use it, for example “Batch-convert local PNG and JPEG images to WebP.” Click **Add program**.

Halo records the location. It doesn’t copy the program or manage its dependencies. If the file moves, goes missing or changes, check the file and its source, restore it to its original location if needed, then click **Re-confirm** in the tool details.

### A Halo tool package {#package}

Click **Import a tool package** and select a `.hcli` file. The preview doesn’t run anything from the package. Review the name, version, commands and included AI skill. Only click **Trust and import** if you trust the source.

- If a command has the same name as an existing program on your computer, Halo tasks use the package’s command first.
- A package can’t replace a tool from another source. If you’ve imported the same version with different contents, ask the publisher for a new version.

## Try and manage a tool {#manage}

First ask the AI to read the help and explain what the tool can do. If it needs a login, follow the tool’s own instructions rather than sending a password in chat. Try one sample and check both the output and the original before processing an entire batch.

Search by name in **Capability library › Command-line tools** and open a card to see its commands and status:

- **Disable** pauses use and **Enable** restores it. Disabling a tool in Halo doesn’t uninstall a program from your computer.
- If a catalog is configured, return to the list and click **Refresh** to check for updates. If an update fails, the installed copy stays in place. Check the details for the reason. Tools marked **Revoked** or withdrawn from the Store can no longer run.
- You can disable built-in tools but can’t delete them. For other tools, choose **More › Delete** on the card in the list or **Delete** at the bottom of the details page. Confirm **Remove**. Halo removes the tool package and its skill. For a local program, it only removes the registration. Your original file stays put.

## Next steps {#next-steps}

- [Skills](/en/features/skills): turn a tested process into reusable instructions
- [MCP servers](/en/features/mcp): connect tools provided by an external service
