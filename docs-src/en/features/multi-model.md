---
title: Multi-model collaboration with model assignments
description: Assign different models to extraction, review and analysis. Name an assignment in chat or let Halo choose by task.
type: how-to
audience: [office, developer]
prerequisites: [features/models]
related: [features/parallel-work, features/load-balancing]
---

# Multi-model collaboration

When comparing quotes, one model can extract the figures while another independently checks taxes and delivery terms. The AI in your chat combines the results. **Model assignments** determine which model a new subagent (a helper taking part of the job) can use. Your main chat keeps its model.

## Assign two kinds of work {#configure}

1. [Add your accounts](/en/features/models#accounts) in **Settings › AI Model**. Click the down arrow beside **Add AI Provider** and select **Configure model assignments**.
2. Click **Configure** beside **Small**. Under **Suitable tasks**, enter “Extract the original wording, amount, currency and page number from each quote. Don't convert currencies.” Under **Account and model**, choose a fast, inexpensive model and click **Save**.
3. Click **Add custom assignment**. Name it “Quote review”, enter “Independently verify tax-inclusive prices, billing periods, renewal costs and exceptions”, select another model suited to analysis and click **Create**.
4. Under **Default selection**, keep **Inherit parent Agent** to name assignments as needed, or choose **AI selects by task** to let the AI use your descriptions. Click **Done**.

Small, Medium and Large are labels, not fixed models or price tiers. Configure only the ones you need. Task-based selection needs at least one configured target. A [load-balancing group](/en/features/load-balancing) is also a valid target, but the model answering may change. For an exact model, select the account and model directly.

## Ask for an independent check {#example}

Put two quotes in your workspace and try this:

::: say
> Have two helpers read both quotes independently. Use Small to extract the original figures and Quote review to recalculate the first-year total from the originals. Combine their results in one table with page numbers and flag any discrepancies. Don't contact the suppliers.
:::

Both helpers can check the source material. Ask them to work in sequence only when one needs the other's result. To change the main chat's model instead, use the [model card](/en/features/models#model-per-conversation). For a backup when quota runs out, use [load balancing](/en/features/load-balancing).

## Cost, access and troubleshooting {#limits}

- Saving an assignment doesn't launch a helper or guarantee savings. Each helper's input and output can incur charges. If both read the entire document, both use quota. Subtask content goes to the selected account's provider. Check which providers may receive confidential material first.
- Helpers inherit their parent's engine and permission limits. Halo adapts the parent's reasoning preference to the target. An assignment can't grant access or switch engines. Codex needs a single OpenAI-compatible account. A Claude Code CLI account needs the Claude Code engine.
- If an account, model or group is unavailable, return to **Configure model assignments › Edit** and pick a valid target. A helper bound to a specific target won't silently substitute your global account.
- **Clear configuration** removes a built-in tier's target. **Delete** removes a custom assignment. Existing tasks keep running on their original models. Removing the last target restores **Inherit parent Agent**.
