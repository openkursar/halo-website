---
title: "Quick start: your first task in Halo"
description: "Give Halo a task in one sentence and watch it make a real file. Along the way, learn to add instructions, stop a reply and answer Halo's questions."
type: tutorial
audience: [beginner]
prerequisites: [getting-started/setup-ai]
related: [getting-started/app-tour, features/office-documents, features/image-input]
---

# Your first task

::: say
> Turn these meeting notes into a one-page Word checklist. Save it as Open House.docx in this workspace. Sort by deadline, include the owner and task, and mark missing details as TBD. Notes: Alex to confirm the venue by Friday. Sam to send invites by Wednesday. We also need someone to run check-in.

You don’t need sample files or a copy of Word. Open the result in Halo to see who needs to act first and which job still needs an owner.
:::

## Before you start {#before-you-start}

Look beside the send button. If it says **Configure AI Source** instead of a model name, click it to [connect an AI model](/en/getting-started/setup-ai). You can reach the home screen even if you skipped setup.

## 1. Where you start {#start}

Once a model is connected, you're in the **Halo Workspace**: the default workspace that comes with Halo, ready to use without choosing a folder. In the middle of the screen are "What do you want to do today?" and the message box, which says "Say something to Halo...".

Below the box are five buttons: **Continue recent task**, **Generate code**, **Create digital human**, **Analyze document** and **Mount knowledge base**. A button only puts a sentence into the message box; it doesn't send it, so you can edit before sending. (**Continue recent task** opens the task panel instead.)

![The Halo Workspace start screen: "What do you want to do today?" and the message box in the middle, with five buttons below: Continue recent task, Generate code, Create digital human, Analyze document, Mount knowledge base](/images/getting-started/first-chat/home.en.webp)

## 2. Give Halo your first task {#ask}

Paste the request above, including the meeting notes, and press <kbd>Enter</kbd> to send (<kbd>Shift</kbd> + <kbd>Enter</kbd> adds a new line). You can specify the file name, format and what to check in plain language. Prefer a different task? Try one of these:

| What you want | You could say |
|---|---|
| Rewrite some text (takes seconds) | Rewrite this as a formal business email: Hey Sam, can you look at the contract and get back to me soon |
| Write a document | Write our Q4 work plan as a Word document: goals, key projects, timeline and support needed |
| Make a presentation | Make me a 5-slide PowerPoint presenting next quarter's team plan, in a clean style |
| Tidy up a spreadsheet | Summarize this spreadsheet by department and save the result as a new Excel file |

For the spreadsheet, click **＋** to the left of the message box, choose **Files and folders**, attach the file, then send. In the desktop app, Halo reads the file in place. Content it reads can be sent to your model provider, so use a non-sensitive example.

As it works, Halo shows its thinking and the tools it uses. For bigger jobs it also lists a task plan and checks items off one by one.

## 3. Open the file Halo made {#open-the-file}

Files Halo makes are in the **Files** panel on the right. If the panel is closed, click the folder icon at the top right of the window ("Open workspace resources").

Click **Open House.docx**. Wednesday’s invitations should come before Friday’s venue booking, and the owner and deadline for check-in should both say “TBD”. If Halo only gave you a checklist in chat, reply: “Save the checklist as Open House.docx in this workspace and tell me where you saved it.”

“NEW” and “MOD” mark new and modified files. Office files created by a program may have neither label, so look for the file by name.

- **Click** a file to preview it in the canvas on the right. Word, Excel, PDF, images and web pages preview there; PowerPoint can't be previewed yet, so the canvas says "Presentation preview is not supported yet" and you click **Open in external application**.
- **Double-click** a file to open it with an app on your computer, such as PowerPoint, Keynote or LibreOffice.
- **Right-click** a file › **Show in Folder** to see where it is on your computer.

![A conversation where Halo has written a Q4 work plan in Word; the .docx is marked NEW in the Files panel and previewed in the canvas in the middle](/images/getting-started/first-chat/first-result.en.webp)

## 4. Add instructions, or stop it {#steer}

- **Add instructions**: just send another message, such as "Make the titles dark blue". Halo reads it as soon as it finishes its current step; you don't have to wait for the whole reply.
- **Stop**: click the red square where the send button was ("Stop generation (Esc)"), or press <kbd>Esc</kbd>. If the ＋ panel is open, the first <kbd>Esc</kbd> closes the panel.
- **The reply was cut off**: when you see "Model response interrupted", click **Continue** and Halo carries on.

## 5. Answer Halo's questions {#answer-questions}

When Halo needs a decision from you, such as which style to use or who to send something to, it shows a question card in the conversation. Pick one or more options, or click "Other..." to type your own answer, then click "Submit".

![A question card in the conversation, titled "Waiting for your response", with a few options, "Other..." and a Submit button](/images/getting-started/first-chat/question-card.en.webp)

## 6. Not sure how? Ask Halo {#ask-halo}

Halo reads these official docs to answer questions about itself. For example, ask:

> How do I connect a Feishu bot?

> How do I get a Digital Human to post a daily report to our group at 9 every weekday?

It walks you through the steps from the docs, and does the parts it can for you.

::: done
Try one last change: “Sam will handle check-in and prepare the sign-in sheet by Thursday. Update the same file and sort it again.” Reopen the checklist and check that the three rows now run Wednesday, Thursday, Friday.
:::

## Troubleshooting {#troubleshooting}

### You get a red error and no reply

This is usually the model account or the network: quota used up, an invalid key, or an expired sign-in. Look up the exact message in [Error messages](/en/troubleshooting/common-errors).

### You sent an image and the model can't see images

If you see "Current model has no vision — images will be read via local OCR (text only)", Halo reads the text in the image on your computer; you don't need to do anything. For the AI to actually "see" the image, click the model name next to the message box and switch to a model with image input. More in [Files and images](/en/features/image-input).

### You can't find the Files panel

Click the folder icon at the top right ("Open workspace resources"), then switch to **Files**.

## Next steps {#next-steps}

- [A tour of Halo](/en/getting-started/app-tour): the left rail, the conversation view and the task panel in two minutes.
- [Create a Digital Human](/en/digital-humans/create): let Halo work on its own, on a schedule.
- [Office documents](/en/features/office-documents): more requests and tips for Word, Excel, PowerPoint and PDF.
