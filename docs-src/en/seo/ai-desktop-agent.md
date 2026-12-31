---
title: AI desktop agent for files, websites and terminals
description: "Use Halo to organize files, work in a browser and create Office documents. Find out what happens on your computer and what goes to your model provider."
type: landing
audience: [beginner, office]
edition: public
related: [guide/what-is-halo, getting-started/install, features/ai-browser]
---

# AI desktop agent

Suppose you have a folder full of PDFs to organize. Drag the folder into Halo and ask where each file should go. Check the proposed list, then ask Halo to copy the files into monthly folders. You can do it all in one conversation and open the results on your computer.

Halo is an open-source AI desktop agent for macOS, Windows and Linux. It can also work in a browser and run commands.

## What it can do on your computer {#what-it-does}

| Task | How to start |
|---|---|
| Work with local files | Choose **+ › Files and folders** on desktop or drag files into the message box. Say where to save the results and whether to keep the originals. |
| Use a website | Ask [AI Browser](/en/features/ai-browser) to open a site, click a link, fill in a form or download a file. If necessary, sign in yourself in Halo's browser. |
| Share a terminal | Ask Halo to open AI Terminal. You can sign in over SSH yourself, then hand over troubleshooting. Available on macOS, Windows and Linux x64. |
| Create documents | Specify Word, Excel, PowerPoint or PDF. See [Office documents](/en/features/office-documents). |
| Look up information | Select a knowledge base under **Knowledge** in the message box and ask for an answer with citations. |
| Extract text from images | Ask for on-device text recognition on English or Simplified Chinese images. Extraction uses no model tokens. Summarizing the text still uses the model. |
| Schedule reports | Ask Halo to [create a Digital Human](/en/digital-humans/create). Test the report before setting up delivery by WeCom, Feishu or email. |

In a workspace conversation, **+ › Capabilities** lists what's available. The AI can use Web Control, Team Collaboration, AI Terminal, Text Recognition and Operate Halo as needed. You don't have to switch them on individually. Digital Humans have their own [capability settings](/en/features/capabilities).

## Just say what you want {#just-ask}

Drag in the folder you want to organize and try this:

> Group the PDFs in this folder by the month they were last modified. Show the original filename and proposed destination for each file. Flag duplicate names. Don't change anything yet.

When you're happy with the list, follow up:

> Copy the files as proposed into a new folder called Monthly Archive. Keep the originals. Skip any name conflicts and tell me how many files you copied and skipped.

You can add instructions while Halo works or click **Stop** to interrupt it. Stopping doesn't undo completed actions.

## Good to know {#good-to-know}

- **Local storage doesn't mean offline processing.** Halo stores conversations and settings on your computer. If you use a cloud model, its provider may receive file contents, page text and command output as part of the conversation. Check what you're allowed to share before using sensitive material.
- **The AI can edit files directly.** Don't expect a prompt before every action. Back up important files and try a few copies first. See [Security and permissions](/en/advanced/security).

## FAQ {#faq}

### How is an AI desktop agent different from a web AI chat?

In the PDF example, Halo can create folders on your computer, copy the files and check the results. You don't have to follow a list of instructions yourself.

### Is Halo free?

Halo is free and open source under the MIT license. Model costs depend on your account or API provider.

### Do I need to know how to code?

No. Describe the material, the result and what to leave untouched. If the task calls for a script, Halo can write and run it.

## Next steps {#next-steps}

- [Install Halo](/en/getting-started/install): download and set up the app
- [Your first task](/en/getting-started/first-chat): work through an example
- [What is Halo?](/en/guide/what-is-halo): workspaces, Digital Humans and teams
- [AI Browser](/en/features/ai-browser): work with websites in Halo
