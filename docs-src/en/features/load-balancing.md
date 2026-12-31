---
title: Load balancing and automatic model fallback
description: Put accounts and models in a group, choose a backup order or spread new chats across accounts, and check which model took over.
type: how-to
audience: [office, developer, admin]
prerequisites: [features/models]
related: [features/multi-model, features/agent-engines]
---

# Load balancing

Want to write reports on a subscription with a metered API as backup for rate limits, exhausted quota or outages? Put both accounts in a **load-balancing group**. Pick the group once in chat. One member answers each request. To have two models review a report independently and compare notes, use [multi-model collaboration](/en/features/multi-model) instead.

## Set up a backup {#create}

1. [Add your accounts](/en/features/models#accounts) in **Settings › AI Model**. Check that each provider may handle the material. When Halo switches models, the conversation goes to the provider handling the request. Prices and answers can change.
2. Click the down arrow beside **Add AI Provider** and choose **Create Load-Balancing Group**. Give the group a name like “Reports · subscription first”.
3. Click **Add model**, check the models under each account, then click **Add**. Alternatively, **Quick add from accounts** takes the currently selected model from each account. Remove any you don't want to use.
4. Use the arrows to move the subscription model above the metered one. Under **More settings › How Halo chooses**, keep **Use in order** and click **Create**.
5. In chat, click the model name beside the composer, open the model list, expand the group and select it. This pins the group to the conversation and makes it the default for new chats. To change only the default, select the radio button beside the group in Settings.

![Model order, image input warning and Use in order under More settings](/images/features/load-balancing/group.en.webp)

## Choose a strategy {#strategy}

| Goal | Strategy | What happens |
|---|---|---|
| Prefer one model | **Use in order** (default) | Halo tries members from the top down. It won't interrupt a working conversation just because the first choice is back. |
| Share usage across projects | **Spread across accounts** | Different new chats start on different accounts. A working chat stays on its model rather than rotating with every message. |

A Digital Human can also select a group in its [model settings](/en/features/models#digital-human-model). Edits affect every conversation and Digital Human using the group, starting with the next request.

## See which model answered {#status}

Check the switch notice and the model card in chat. If a provider runs out of quota, rate-limits you or fails before delivering usable output, Halo can try another member. Once a member delivers usable output, the group won't replay that request on another model, even if the connection drops. Before asking it to continue, check what already happened, especially for actions you don't want repeated, like sending mail or placing an order.

Expand the group in **Settings › AI Model** to check each member. After fixing an account or topping up, click **Try again now** if it appears beside that member. If no member can answer, check the accounts or pick another model manually.

## Limits and cost {#limits}

- Up to 20 groups, 10 account/model pairs per group and 60 characters per group name. Several models on one account may share a quota. A group of one has no backup.
- The smallest context and output limits among usable members apply. Image input requires support from every member. Check the group card before sending long documents or screenshots.
- **Codex** can't use a group. Accounts signed in through Claude Code CLI can't join one. See [Agent engines](/en/features/agent-engines).
- The group doesn't pool quotas or guarantee the lowest price. Each provider bills its requests, potentially including retries. Chats using a load-balancing group omit the single-model cost estimate. Check each account's bill for actual charges.
- Removing an account removes it from its groups. Add a member to an empty group before using it. Deleting a group keeps its accounts; chats and Digital Humans using it revert to your default model.
