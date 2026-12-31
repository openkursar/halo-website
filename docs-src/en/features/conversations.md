---
title: "Conversations: manage, steer and reference replies"
description: Create, pin, rename and delete conversations in Halo, choose the send key, add to or stop a running reply, read a reply, quote passages and set a goal.
type: how-to
audience: [beginner]
related: [features/image-input, features/models, features/capabilities, features/tasks]
---

# Conversations

::: say
> Rename this conversation to "Q3 review", then delete last week's test conversation.

Halo renames it and deletes the other one, and the list on the left updates. Halo deletes an idle conversation without asking for confirmation. You can't undo this.

Workspace conversations use **Operate Halo** as needed. No switch is required. If more than one conversation might match, ask Halo to list titles and dates first.
:::

A conversation is the running record of one piece of work. Halo bases every reply on what was said in the current conversation, so give separate tasks separate conversations: if you discuss an email and then an annual report in the same one, the two topics tend to blur.

## Start a new conversation {#new-conversation}

1. Click **Conversation** in the left rail, then **New conversation** at the top of the conversation list. Or press <Shortcut mac="⌘ K" other="Ctrl K" /> and choose **New Conversation** under **Quick actions**.
2. "What do you want to do today?" appears with the composer and a few buttons such as **Generate code** and **Analyze document**. Those two buttons fill in a prompt without sending it. **Continue recent task** opens the [task panel](/en/features/tasks) instead.
3. Type what you want done and press <kbd>Enter</kbd>.

A new conversation is titled with the date and time. Once you send the first message, its first 50 characters become the title, unless you've already renamed it.

## Organize the conversation list {#conversation-list}

The sidebar groups conversations by source. Click a heading to collapse it. Pin frequent conversations at the top or group related ones by project:

| Section | What's in it |
|---|---|
| **Pinned** | Conversations you pinned, in a list that scrolls independently |
| **Categories** | Your own groups, visible after you create the first one |
| **Teams** | Tasks grouped by team. Click a task for its conversation or the team avatar to open the team |
| **Digital Humans** | Conversations with this workspace's Digital Humans, grouped by Digital Human |
| **Conversations** | Your direct conversations with Halo |

Hover over a row and two buttons appear on its right:

- **Pin** / **Unpin**: pin the conversation, or unpin it.
- **More** › **Rename**: rename it in place. <kbd>Enter</kbd> saves, <kbd>Esc</kbd> cancels.
- **More** › **Delete**: delete the conversation.

::: danger Deleting a workspace conversation is not confirmed and cannot be undone
Clicking **Delete** immediately removes an idle workspace conversation. If a task is running, stop it or wait for it to finish. If the conversation is busy, try again shortly. A Digital Human's conversation asks "Delete this conversation?" first, and its default conversation offers **Clear chat** instead, also with a confirmation.
:::

The small dot in front of each row shows its state without opening it:

| Dot | Meaning |
|---|---|
| Blue | Generating |
| Amber | Waiting for your answer or decision |
| Green | Finished, not yet seen |
| Red | Error |
| No dot | Idle |

Conversations that are running or waiting for you, across all workspaces, are also gathered in the [task panel](/en/features/tasks).

To switch engines without starting over, click the model name by the composer, expand **Advanced**, choose a **Conversation engine** and click **Change engine**. The current engine finishes any work in progress. Send a message once it's idle and the new engine picks up the history and goal. Changing the global default leaves existing conversations alone. See [Agent engines](/en/features/agent-engines).

Drag the list's right edge to make it wider or narrower. While the canvas is open, the list shrinks to a strip of small icons; hover one to see its name. On phones and narrow screens, the list is behind the **Conversation history** button in the header.

### Group conversations by project {#categories}

Suppose you planned a launch with Halo, asked a Digital Human to draft the announcement and gave a team the final checks. Keep all three together without moving files or merging histories. Categories change only your sidebar. They don't share messages between participants.

1. On the planning conversation, choose **More › Move to category › New category**, enter “Fall launch” and click **Create and move**.
2. Drag the other two rows onto “Fall launch” or choose it under **Move to category**. Each row belongs to one category. Pinned conversations stay in **Pinned** until you unpin them.
3. For a longer list, click **Manage categories** beside **Categories**, then **Organize conversations in bulk**. Before you create your first category, the button is beside **Conversations**. Search by title, source or category, select the rows, click **Move to category** and pick a destination. Use **Load more team tasks** to reach older tasks.
4. Rename and reorder categories in **Manage categories**. Clear any search before reordering. To take one conversation out, use **More › Remove from current category**. **Delete category** keeps all the conversations in it.

To tidy up without deleting a team task, choose **More › Hide from sidebar**. The task stays in the team. Expand that team, click **Hidden tasks**, then **Restore** to bring it back. Answer any pending question before hiding a task.

## Find an earlier conversation {#search}

The conversation list has no search box. To find an earlier conversation, or a sentence in one, use global search:

1. Press <Shortcut mac="⌘ K" other="Ctrl K" />, or click the **Search** icon on the right of the header.
2. Type a keyword. The top of the results jumps straight to matching conversations, Digital Humans, tasks and knowledge bases.
3. To search message text, pick a scope: **Current conversation**, **Current workspace** or **All workspaces**.
4. Click a result. Halo jumps to that message and highlights the matches. Use ↑ (earlier) and ↓ (more recent) on the floating bar to step through results, and <kbd>Esc</kbd> to close it.

| Shortcut | Searches |
|---|---|
| <Shortcut mac="⌘ K" other="Ctrl K" /> | Opens or closes global search |
| <Shortcut mac="⌘ F" other="Ctrl F" /> | The current conversation (desktop app only; in a browser the browser keeps it) |
| <Shortcut mac="⌘ ⇧ F" other="Ctrl Shift F" /> | The current workspace |

### Find something you asked {#find-my-messages}

Remember typing “budget excludes tax” but don't want every reply that quoted it? Look for short marks down the right side of a long conversation. Hover to preview your messages. Click a single-message mark to jump straight there, or a grouped mark to open a list. On a narrow screen or with fewer marks, use the list icon.

When there are more messages than marks, the list includes **Find my messages**. Type “excludes tax”, use ↑ ↓ to select a match and press <kbd>Enter</kbd> to jump. For something Halo said, or earlier history that hasn't loaded, search **Current conversation** as described above.

## Send messages and choose the send key {#send-key}

By default, <kbd>Enter</kbd> sends and <kbd>Shift</kbd> + <kbd>Enter</kbd> starts a new line. To swap them, open **Settings › Appearance › Send Key** and choose **Ctrl+Enter**: <kbd>Enter</kbd> then adds a line and <kbd>Ctrl</kbd> + <kbd>Enter</kbd> sends.

- On macOS, Ctrl+Enter mode really means the <kbd>Control</kbd> key. <kbd>⌘</kbd> + <kbd>Enter</kbd> doesn't send from the composer.
- On touch devices narrower than 768 px, <kbd>Enter</kbd> always adds a line; send with the button.
- Pressing <kbd>Enter</kbd> while picking a Chinese, Japanese or Korean input-method candidate never sends.
- Unsent drafts are kept per conversation, so they're still there when you come back from another one. They aren't kept after you quit Halo.
- If a send fails, the text, images and references go back into the composer.

Next to the composer you'll also find these, each with its own page:

- **+** ("Add files, context and capabilities"): attach files and images, see [Files and images](/en/features/image-input); check [Capabilities](/en/features/capabilities) to see what's available. Halo uses Web Control and Operate Halo automatically as needed.
- **Knowledge**: load knowledge bases into this conversation, see [Knowledge Base](/en/features/knowledge-base).
- The model name left of Send: change this conversation's model and set **Deep Thinking**, see [Models and accounts](/en/features/models).

## Keep adding while Halo works {#queue}

You can keep typing and sending while Halo works. You don't have to wait for the reply to finish. The Send button reads "Add to queue" during this time.

1. Write your addition, such as "make the headings dark blue", and send it.
2. The message appears under the running reply, marked **Queued**.
3. Halo reads it as soon as it finishes its current step. The mark changes to **Appended**, and Halo carries on with the new instruction.

- In an ordinary conversation, additions can include text, references and images. While a reply runs, **+** lists only capabilities. Paste a screenshot or drag it into the composer instead.
- If an addition fails to send, check the composer. If you've already started a new draft, the returned message appears separately above it. Finish your draft, click **Restore**, check the message and send it again.
- A queued message can't be edited or withdrawn.
- If you press Stop before Halo reads it, the message is marked **Stopped, not handled** and never runs.

## Stop and continue {#stop}

- **Stop**: click the square button next to Send ("Stop generation (Esc)"), or press <kbd>Esc</kbd> in the composer. The running reply and any queued messages stop.
- **Continue**: if a reply breaks off unexpectedly, a "Model response interrupted" card appears. Click **Continue** and Halo picks up where it left off (it sends the message `continue`).

<kbd>Esc</kbd> works in order: if the + panel is open, the first press closes it; in goal mode, the first press leaves goal mode; the next press stops the reply.

“Stopped.” or “Interrupted.” below an earlier reply means the text above it is progress so far. If you see “Reached the step limit.”, send another message to continue. The limit is **Settings › Advanced › Max Turns per Message**: default 999, range 10–9999.

## Answer Halo's questions {#question-card}

When Halo needs a decision from you, such as which style to use or who to send something to, it pauses and shows a question card at the bottom of the reply, with 1–4 questions. The card reads “Waiting for your response” and the conversation's dot turns amber.

1. For each question, pick one or more options. If none fits, click **Other...** and type your own answer.
2. Once every question is answered, click **Submit**. If submission fails, retry on the card.

## Point at Digital Humans, files and conversations with @ {#mentions}

Type **@** at the start or after a space to open a menu with three groups:

| Group | Picking an entry |
|---|---|
| **Digital humans** | Opens your latest conversation with that Digital Human, or starts one if you have none (see [Chat with a Digital Human](#digital-human-chat)) |
| **Conversations** | Inserts a link to that conversation, which Halo then reads (see [Conversations that work together](/en/features/cross-conversation)) |
| **Files** | Inserts the path of that file or folder in the workspace |

- A bare @ shows 4 rows per group; keep typing to filter ("Type to see more").
- Use ↑ ↓ to move, <kbd>Enter</kbd> or <kbd>Tab</kbd> to pick, <kbd>Esc</kbd> to close.
- While Halo works, the **Digital humans** group is hidden; you can still reference files and conversations.
- **Reference a conversation** and **Chat with a digital human** under **+ › Context** open the same menu.

## Commands and skills with / {#slash-menu}

Type **/** at the start of a message to list the available commands: **Skill** entries first, then **Built-in** commands. Picking one puts it in the composer for you to finish and send.

- The list comes from the current AI engine and your enabled skills; Halo adds no commands of its own in the chat window. The Codex and DeepSeek engines report no commands, so no menu appears.
- Halo commands such as `/halo-stop` and `/halo-clear` work only in message channels such as WeCom and Feishu; see [Commands and shortcuts](/en/features/commands).

## Read a reply {#reading-replies}

Every reply can be unfolded to show what Halo did:

| What you see | What it is |
|---|---|
| **Work process** above the reply | Shows the current action while Halo works. Afterwards, expand it for steps and elapsed time. Expand grouped actions to see which files Halo read or commands it ran. For longer histories, click **Show N earlier entries** |
| **View** on a step | Check its input and result, such as file contents, search matches or an error. Choose **Show raw JSON** to check the exact arguments sent to the tool |
| **Task plan** | The checklist Halo writes for bigger tasks, with completed, in-progress and pending counts. Only the latest plan is shown, and you can't tick items yourself |
| A grey number at the bottom right of the reply (such as 12K) | The context size the model saw for this reply. Hover to see "Token usage": Used / limit, Input, Output and more |
| “Context compacted” or “Context compacted automatically” | The conversation got long, so the engine summarized older context to make room. The earlier messages stay in the transcript for you to scroll back to |
| A retry card, such as "Could not reach the model service" or "The model service is limiting requests" | A model request failed and Halo is counting down to retry, showing which attempt this is. **Stop** on the card gives up |
| A red "Something went wrong" | The reply failed. Look up the exact message in [Error messages](/en/troubleshooting/common-errors) |

- The token tooltip warns "Approaching context limit" at 80 % and "Context will be automatically compressed soon" at 95 %.
- A workspace file path in a reply, such as `src/app.ts:12`, can be clicked to open the file in the canvas at that line. Tables can be opened with **Open in canvas**.
- **Copy message** at the bottom right of a reply copies its raw Markdown. It's the only action on a message: sent messages can't be edited, resent or regenerated. To ask differently, send another message.
- Your own long messages fold; click **Show all** to expand. When you've scrolled up, **Back to latest** takes you to the bottom.

## Reference passages in a reply {#references}

To have Halo work on one specific passage, you don't need to copy and paste it. Point at it instead:

1. Select text in a **finished** reply, or in the canvas: a file, a preview, a diff or terminal output.
2. Two buttons appear next to the selection:
   - **Comment**: write what you want done with this passage ("Comment for the AI…", up to 4,000 characters) and press <kbd>Enter</kbd> to add it.
   - **Add to chat**: reference the passage without a note.
3. References appear as chips above the text box, such as "3 comments" or "2 selections". Open a chip to review it, or click × to remove the whole group (you can undo).
4. Add a few words if you like, then send. A message can also be references only, with no text.

- A message can carry up to 50 references; attached files and folders count too.
- References are numbered in the order you add them, and Halo receives them in that order.
- Long excerpts are shortened: 2,000 characters for files and diffs, 20,000 for terminal output and chat passages.
- In a sent message, click a reference to jump back to its source; Halo tells you if the source has changed.
- Only replies in the main chat can be selected, not the team view or run details.

## Set a goal for a conversation {#goal}

Goals work in workspace conversations using **Halo SDK**, the default engine. If an older conversation uses a different engine, [switch engines](/en/features/agent-engines) under **Advanced** in the model menu.

A goal stays in view and survives context compaction, so Halo can keep working toward it.

![The Goal chip in the composer and the prompt to describe the outcome you want](/images/features/conversations/goal-mode.en.webp)

1. Click **+** in the composer and choose **Set a goal** under **Context**. The composer enters goal mode and shows a **Goal** chip.
2. Describe the outcome you want. Lines starting with `-`, `*`, `1.` or `[ ]` become "done when" criteria; the other lines are the goal itself.
3. Press your send key to set the goal and start. Here's an example:

```text
Reconcile this month's expenses for Finance.
- Match each expense to a receipt and list missing receipts separately
- Group by department and check totals against the source records
- Save as Expenses.xlsx without changing the originals
```

A goal bar appears above the composer showing "Pursuing goal", "Goal achieved" or "Goal abandoned", where you can edit the goal, start a **New goal** or **Clear goal**. Halo may also update, complete or abandon the goal itself. An ordinary follow-up like “sort by amount” joins the queue without replacing the goal. To change the criteria, open the editor from the goal bar and click **Save goal** after editing. To resume a finished goal, choose **Reopen goal**.

Press <kbd>Esc</kbd>, or Backspace in an empty box, to leave goal mode and keep what you typed. Digital Human conversations have no goal.

## Chat with a Digital Human {#digital-human-chat}

You can hand a piece of work to one of your Digital Humans right from the conversation view:

1. Type **@** in the composer and pick a Digital Human, or click **+ › Context › Chat with a digital human**.
2. A chip with its name appears at the left of the composer (hover to see "Chatting with …"), and Halo opens your latest conversation with it, creating one if needed. Your messages now go to that Digital Human.
3. To switch, click the chip and pick someone else. To go back to Halo, click the × next to it ("Switch back to Halo"). You can't switch while a reply is running.

To return to an older conversation, click it in the **Digital Humans** section of the conversation list; the **+** next to each Digital Human there starts a new conversation with it.

How a Digital Human's conversation differs from an ordinary one:

| | Ordinary conversation | Digital Human conversation |
|---|---|---|
| **Capabilities** list in +, the **Knowledge** button, **Goal** | Yes | No; the Digital Human's tools and knowledge bases are set in its own settings |
| **Conversations** group in @ | Yes | Only if that Digital Human has **Conversation Collaboration** on |
| Replies signed by | Halo | The Digital Human's name |
| Clearing the history | Delete the conversation | **Clear chat** at the bottom of the transcript, after a confirmation |
| Messages it sends on its own | — | Marked "Sent proactively" |

Reminders are set only in a Digital Human's conversation: tell it "Remind me to hand in the weekly report at 9 tomorrow morning." Ordinary conversations have no reminders. See [Reminders](/en/digital-humans/reminders).

::: done
Your new conversation shows up in the list on the left with your first message as its title, and anything you added while Halo worked is marked "Appended", which means Halo has read it.
:::

## Troubleshooting {#troubleshooting}

### I deleted a conversation by mistake

A deleted workspace conversation can't be recovered. Pin the conversations that matter so they sit in **Pinned**, away from the rest.

### I can't find an earlier conversation in the list

The list has no search. Press <Shortcut mac="⌘ K" other="Ctrl K" /> and search message text in **All workspaces**. The conversation may also be in another workspace; see [Workspaces](/en/features/spaces).

### ⌘ Enter doesn't send on my Mac

Ctrl+Enter mode means <kbd>Control</kbd> + <kbd>Enter</kbd>. You can also switch back to **Enter** in **Settings › Appearance › Send Key**.

### Esc doesn't stop the reply

<kbd>Esc</kbd> works only while the cursor is in the composer. With the + panel open or in goal mode, the first <kbd>Esc</kbd> closes the panel or leaves goal mode, and the second one stops. You can also click the stop button.

### Typing / shows no menu

There's no command menu on the Codex or DeepSeek engine. Also, / must be the first character of the message, with no space after it.

### There's no "Set a goal" under +

The current engine isn't Halo SDK, or you're in a Digital Human's conversation. See [Set a goal for a conversation](#goal).

### I can't add an image to a queued message

The file picker under **+** is hidden while Halo works. In a workspace conversation, paste the image or drag it into the composer. If the current view doesn't support images in additions, send it when the reply finishes.

### Selecting text in a reply shows no Comment button

You can't reference a reply until it has finished, so wait for it to end. Content in the team view and in run details can't be referenced either.

## Next steps {#next-steps}

- [The task panel](/en/features/tasks): with several conversations open, see in one place which are running and which are waiting for you.
- [Conversations that work together](/en/features/cross-conversation): have one conversation ask another for progress, or hand it a conclusion.
- [Models and accounts](/en/features/models): change a conversation's model and set Deep Thinking.
