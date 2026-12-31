---
title: "Halo use cases: prompts to try at work or school"
description: "Try prompts for meeting minutes, price comparisons, expense reports, research and code review. See what to provide and how to check the result."
type: how-to
audience: [office]
related: [getting-started/first-chat, digital-humans/create, digital-humans/collaboration]
---

# Use cases

## Before you start {#before-you-start}

[Connect a model](/en/getting-started/setup-ai), then try this prompt. You don't need any files:

> Sort these meeting notes into decisions, action items and open questions: On Tuesday we agreed to move the launch to Friday. Sam will update the invitations by Wednesday. We haven't settled on a venue. Someone needs to call the hotel. Mark missing owners and deadlines as “TBD.”

Check the result: Sam owns the invitations, but **nobody has agreed to call the hotel**. If that looks right, substitute your own notes. On desktop, drag files into the message box or choose **+ › Files and folders**.

For each example, start with the left column and copy the prompt on the right. Use a workspace conversation unless the example says otherwise. A [Digital Human](/en/digital-humans/overview) can handle recurring tasks.

## Office admin {#office}

| Start here | Prompt |
|---|---|
| [Meeting minutes](/en/features/office-documents#make-a-document) · Attach your notes | Turn these notes into a Word document. List decisions first, then make a table of action items, owners and deadlines. Mark missing details as TBD rather than assigning work to anyone. |
| [Staff notice](/en/getting-started/first-chat) · No files needed | We're holding a building-wide fire drill next Wednesday at 3 pm. Everyone should meet in the south courtyard. Draft a formal notice under 200 words. Lead with the time and meeting point. Don't send it. |
| [Weekly reminder](/en/digital-humans/reminders) · Open a Digital Human's own chat | Remind me every Friday at 4 pm to submit my weekly report. Tell me the date and time of the next reminder. |

## Marketing and operations {#marketing}

| Start here | Prompt |
|---|---|
| [Compare plans](/en/features/ai-browser) · Paste three pricing page URLs | Visit these sites and make an Excel workbook with the plan, currency, monthly price, annual total, source URL and date checked. Write “Contact sales” rather than zero for unpublished prices. |
| [Daily brief](/en/digital-humans/create) · Attach a list of industry sites | Create a Digital Human that checks these sites at 9 am Monday through Friday for stories published the previous day. Include up to five stories with dates and original links. List sites you couldn't reach. For now, show the brief only in Work activity. |
| [Product launch](/en/digital-humans/collaboration) · Attach the product brief | Put together a team. Have one person identify selling points, another draft a launch post and a third check every number and feature against the brief. Give me the draft and any unverified claims. Don't publish it. |
| [Post to a group](/en/digital-humans/channels#push) · Check the first brief, enable **IM Push** for the Digital Human and make sure it can reach the group | Update the Digital Human we just created. Starting with the next run, also post its brief to the Marketing group. If more than one group matches, ask me to choose. Don't send anything now. |

## Sales and customers {#sales}

| Start here | Prompt |
|---|---|
| [Follow-up emails](/en/getting-started/first-chat) · Attach visit notes | Draft a separate follow-up email for each customer. Summarize their needs and next steps. Keep customers' details separate and don't promise prices or delivery dates that aren't in the notes. Don't send the emails. |
| [Product questions](/en/features/knowledge-base#use-in-conversation) · Select your product library under **Knowledge** | According to the manual, which ports does the flagship model have? List the model, ports and source. Show each version separately. |
| [Group Q&A](/en/digital-humans/wecom-bot) · Connect a WeCom bot, select the product library under the Digital Human's **Knowledge**, then @mention the bot in the group | Which ports does the flagship model have? Cite the relevant section of the manual. |

## Finance and data {#finance}

| Start here | Prompt |
|---|---|
| [Combine expense reports](/en/features/office-documents) · Attach the folder of spreadsheets | Combine the expense rows in a new Excel workbook. Keep the source filename, exclude subtotal and total rows, flag possible duplicates and summarize by department and currency. Reconcile each file's totals before and after the merge. Report discrepancies and leave the originals alone. |
| [Read a contract](/en/features/office-documents) · Attach the PDF | List payment terms, penalties and the expiry date. Quote the relevant clause and page number for each. If a date depends on acceptance, give the rule rather than guessing the date. |
| [Check for invoices](/en/features/email#process-mail-on-a-schedule) · Set up a mailbox in **Settings › Message Channels** and attach your supplier list | Create a Digital Human with email access. Every day at 6 pm, check the last 24 hours of email for invoices from these suppliers. List senders, subjects and attachment names. Don't forward or delete anything. |

## Students and research {#students}

| Start here | Prompt |
|---|---|
| [Read a paper](/en/features/office-documents) · Attach the paper | Summarize the research question, methods, findings and limitations. Cite the relevant sections. Explain three key concepts with examples and distinguish your examples from the authors' findings. |
| [Class presentation](/en/getting-started/first-chat) · Attach your notes | Make an eight-slide PowerPoint presentation on photosynthesis from my notes. Cover one idea per slide and end with two review questions. |
| [Course library](/en/features/knowledge-base#operate-halo) · Attach your course folder | Create a knowledge base called “Course notes” and add the course materials from this folder. List any files you couldn't add and explain why. |

## Developers {#developers}

[Open the repository root as a workspace](/en/guide/from-claude-code#open-repo). Save any work in progress before asking Halo to edit files.

| Start here | Prompt |
|---|---|
| [Fix a startup error](/en/features/code-review) · Paste the startup command and error log with secrets removed | Reproduce this error, identify the cause, make the smallest fix and run the relevant tests. Tell me which tests passed and which you couldn't run. Don't commit. |
| [Review changes](/en/features/code-review#ai-review) · Leave the changes in your working tree | Review staged and unstaged changes without editing files. Rank user-facing problems by severity. Include the file location, what triggers each problem and how to verify it. |
| [Explore a project](/en/guide/from-claude-code) · No files needed | Read the project without changing it. Trace one request from entry point to response to explain how the main folders and modules fit together. Include the startup command and where you found it. |

## Writing a useful prompt {#tips}

Specify the source material, the audience, the result and how to check it. Say when to stop and ask you. For example, after combining expense reports, follow up with:

> Which files didn't balance? For those files only, show the original total, the total after the merge and the difference. Don't edit the workbook yet.

## Next steps {#next-steps}

- [Your first task](/en/getting-started/first-chat): follow a task from start to finish.
- [Create a Digital Human](/en/digital-humans/create): put a recurring task on a schedule.

<!-- public:start -->
For more examples of recurring work, see [AI digital workers](/en/seo/ai-digital-worker).
<!-- public:end -->
