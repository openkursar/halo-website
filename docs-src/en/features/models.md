---
title: "Models and accounts: switch models, Deep Thinking"
description: "Manage models and accounts in Halo: several sign-ins side by side, API keys and custom endpoints, and a model and Deep Thinking level per conversation."
type: how-to
audience: [office, developer]
prerequisites: [getting-started/setup-ai]
related: [getting-started/setup-ai, getting-started/api-keys, features/agent-engines, advanced/gateway-and-proxy]
---

# Models and accounts

::: say
> Make the DeepSeek model I already added the default for new chats.

Halo can switch between configured sources. Existing chats with pinned models may keep their own selection. Check the model name beside the composer to see what this conversation will use next.

Regular workspace chats can use **Operate Halo** as needed. There's no switch to turn on. The source must already be in **Settings › AI Model**. Add accounts and enter API keys yourself in Settings. Never paste keys into chat.
:::

## Before you start {#before-you-start}

- Connecting a model for the first time and not sure which option to pick? Start with the choice table in [Connect an AI model](/en/getting-started/setup-ai#which-option).
- Everything on this page lives in **Settings › AI Model**. Clicking "Manage AI Provider" or "Configure AI Source" from the model name next to the composer opens it too.

| Goal | Where to go |
|---|---|
| Switch this chat's model or engine | [Model card beside the composer](#model-per-conversation); expand [Advanced](/en/features/agent-engines#conversation-engine) for engines |
| Use a backup when quota runs out or spread usage across chats | Down arrow beside **Add AI Provider** › [Create Load-Balancing Group](/en/features/load-balancing) |
| Use different models for extraction and review | Same down arrow › [Configure model assignments](/en/features/multi-model) |
| Choose an account for artwork | **Settings › AI Model › [Image generation](/en/features/image-generation)** |

## AI sources and sign-in options {#sources}

Halo treats each signed-in account and each API key as one **AI source**. **Settings › AI Model** lists all of them; the source selected with the radio button is the default.

| Source type | Where to add it | What the expanded card offers |
|---|---|---|
| Signed-in account (Claude, ChatGPT, GitHub Copilot, Tencent, Kiro) | The "OAuth Login" group below the list | **Edit** (opens "Edit Account"), **Logout** |
| API key (Custom API) | **Add AI Provider** | **Edit**, **Delete** (check affected load-balancing groups before confirming) |
| Claude Code CLI (macOS only) | **Claude Code CLI** in "OAuth Login" | **Remove** only |

- Adding a source makes it current. Editing an existing API account leaves a selected load-balancing group in place.
- Deleting the current source makes the first remaining source current.
- **Logout** has no confirmation, and Halo also tries to sign the account out on the provider's side.

![Settings › AI Model: two API key sources, "DeepSeek (personal)" and the selected "Claude API (work)", then Add AI Provider and the sign-in options under OAuth Login](/images/features/models/accounts.en.webp)

::: info Your options may differ
The sign-in options depend on the Halo build you use. A Halo provided by your company may show different sign-in options, such as a "Preset API" group. Go by what your screen shows.
:::

## Use several accounts side by side {#accounts}

You can sign in to several accounts of the same service, for example a personal Claude account and a team Claude account. Each account is its own source: you can name each one and switch between them in any conversation.

### Add another account {#add-account}

1. Open **Settings › AI Model** and find the service you already signed in to under "OAuth Login". Once one account exists, that row's description changes to "Add another account".
2. Click it and complete the sign-in. The steps are the same as the first time; see [Connect an AI model](/en/getting-started/setup-ai#sign-in).
3. When the sign-in finishes, a new card appears in the list, showing the account name.

Claude Code CLI allows one source only; it doesn't support several accounts.

### Rename an account {#rename-account}

1. Click **Edit** on the account card to open "Edit Account".
2. Type a name you'll recognize, such as "Work", in **Display Name**. The name can't be empty.
3. Click **Save**.

"Edit Account" can't change the credentials, endpoint or model list. Its **Model** dropdown only chooses which model's settings to adjust: "The model in use does not change." To change models, use the [model card next to the composer](#model-per-conversation).

### Sign in again with the same account

When a sign-in expires, or you want to update an account's model list, click the same service under "OAuth Login" and sign in with **the same account** again. Halo updates the existing card instead of adding a duplicate.

## Use an API key and a custom endpoint {#custom-api}

When your company or a model provider gives you an API key (and maybe an address), connect it with **Custom API**. No key yet? See [Get an API key](/en/getting-started/api-keys).

1. Open **Settings › AI Model** and click **Add AI Provider**.
2. Under **Provider**, pick whose key it is. The default is **OpenAI API**. Type a name in "Search providers..."; the "Recommended" group comes first.
3. Change the **Display Name** if you like. Paste the key into **API Key**. **Get API Key** opens the provider's page for getting a key.
4. **API URL** is filled with the official address. If you use a company gateway or proxy, replace it with the address you were given.
5. Click **Fetch Models**. When you see "Found N models", pick one under **Model**. Model not in the list? Click **Use custom model ID**, type the model ID, then click **Apply**.
6. To check the connection first, click **Test connection** and wait for "Connection successful". You can also save without testing.
7. Click **Save**. When you edit an existing source, the button reads **Update**.

**Which format to choose**: the provider you pick sets the request format. There is no separate format switch.

| What you have | Choose as provider |
|---|---|
| A key from one provider (DeepSeek, Kimi, Zhipu and so on) | That provider's name in the list. See the table in [Get an API key](/en/getting-started/api-keys#providers) |
| An address and a key, format unknown | **OpenAI API** ("Official and all compatible providers"), with the address in **API URL** |
| The provider says explicitly it uses the Anthropic (Claude) format | **Claude (Anthropic) API** |

For company gateways, proxies and preset providers, see [Model gateway and proxy](/en/advanced/gateway-and-proxy).

## Choose the model for each conversation {#model-per-conversation}

The model card sits in the composer, next to **Send**, and shows the model the current conversation uses. Each conversation can use a different model.

![The model card open next to the composer: the model name Claude Sonnet 4.5 and its account at the top, the Deep Thinking slider set to High below](/images/features/models/model-card.en.webp)

1. In a conversation, click the model name next to the composer. The card shows the model and account (tooltip "Switch model"), plus **Context window** and **Image input** ("Supported" or "Not supported") when Halo knows them.
2. Click the model name to open the model list. The list is grouped by source, each group titled "source name · account", and the current source has a dot labelled "Active".
3. Click the model you want.

The model you pick is **pinned to this conversation** and also becomes **the default for new conversations**. Other existing conversations keep the model pinned to them.

- If the pinned account is removed, the conversation falls back to the current default source.
- With no source at all, the card shows "Configure AI Source". With sources but no model chosen, it shows "No model selected" and "Select Model".
- On a phone (the Android app, or a browser window narrower than 640 px), the list is the "Select Model" bottom sheet. You can also open it from the header **More › Model**.

::: done
The card shows the model you just picked, and your next message is answered by it.
:::

![Switching accounts and models in the composer's model list](/images/features/models/model-switch.en.webp)

## Deep Thinking {#deep-thinking}

**Deep Thinking** sets how long the model thinks before it answers. Higher levels usually give more careful answers, but they are slower and use more tokens. The slider sits at the bottom of the model card, with the current level on its right.

| Slider level | What it means |
|---|---|
| Off | Requests no reasoning. Models that can't turn it off may use their lowest level. |
| Low · Medium | Tasks you can easily check, like extracting fields or reformatting text |
| High | The slider's default |
| Extra High · Max | Complex analysis or weighing conflicting evidence |

- The level is saved with the current conversation. The last level you picked seeds **new conversations** on this device.
- A chat's choice takes precedence over **Reasoning Effort** in Model Configuration. Available levels depend on the model, account and [engine](/en/features/agent-engines). The slider isn't an exact scale across providers. For example, two models set to Max may each run at a different supported ceiling.

## Per-model settings {#model-settings}

Each model under each account can be tuned on its own. Expand **Model Configuration** in the **Add AI Provider** / **Edit Provider** form, or in "Edit Account" for a signed-in account. When Halo knows nothing about the model, this section opens by itself.

| Setting | What it does | Range and hints |
|---|---|---|
| **Context Window** | How many tokens the model can see at once | 1–2,000,000 |
| **Max Output Tokens** | The most tokens one reply can contain | 1–1,000,000; below 20,000 you get a warning about the auto-compact summary |
| **Vision** | Whether the model reads images directly | When off, images are turned into text by on-device OCR |
| **Thinking** | Whether the model supports reasoning | Match the provider's documentation. Checking the box can't add a capability to a model. |
| **Reasoning Effort** | How long this model thinks when the conversation has no Deep Thinking level of its own | **Default**, Off, Minimal, Low, Medium, High, Extra High, Max |

- The **Visual** tab is a form. The **JSON** tab lets you edit the values directly; changes apply when you click outside the editor.
- The footer shows where the values come from: a built-in preset, the provider's model catalog, or "No preset found — verify these values match your model". For a model Halo doesn't recognize, it assumes a 200K context and 64K output.
- A model ID ending in `[1m]` gets a 1-million-token context window.
- **Reset to preset** clears your changes.
- Turn **Vision** on only if the model really reads images. For more on images, see [Files and images](/en/features/image-input).

## Refresh the model list {#refresh-models}

When a provider releases new models, the lists for signed-in accounts update on their own: Halo checks when it starts, when the window comes back to the front, when the computer wakes from sleep, and when you open a model list. To update right away, click ↻ **Refresh Models** at the bottom of the model list and wait for "Models refreshed successfully."

OpenAI-compatible API-key accounts using a live catalog also refresh. This doesn't cover Anthropic-format accounts, deployment-managed accounts or providers still using a built-in list. Halo keeps model IDs you entered yourself. To check what a provider currently lists, click **Edit** on the source, then **Fetch Models**.

## Remaining quota {#quota}

<Badge type="info" text="Desktop only" />

Some providers report how much quota an account has left. With such an account, a small ring appears next to **Send**, to the left of the model card. Hover over it or tap it for details: **Total quota**, **Used**, the amount remaining, **Time until reset:** and a **Manage quota** link.

- The ring turns amber when less than 25 % is left.
- If the last refresh failed, you see "Data may be outdated".
- Providers that don't report quota show no ring. The browser and Android clients of Remote Access don't show it either.

## A Digital Human's own model {#digital-human-model}

Each Digital Human has its own model setting, changed in its [Capabilities and settings](/en/digital-humans/capabilities) › **Model & Capabilities**. The default is **Follow global**. You can give it a model of its own and go back with **Reset to global**. A model recommended in the Digital Human package is marked "Author recommends".

- In a Digital Human's chat, the model card is read-only: it shows the model this Digital Human uses and **Change in its settings**.
- The card only lets you adjust **Deep Thinking**, and that level is "Also used for its IM replies and scheduled runs."
- If the account a Digital Human was set to use is removed, it follows the global choice.

## Claude Code CLI sign-in {#claude-code-cli}

<Badge type="info" text="Desktop only" />

If the regular Claude sign-in stops working, you can sign in through a connected installation of the official Claude Code CLI. The CLI signs in, stores its own credential and sends the requests itself; Halo keeps no token.

Requirements:

- macOS only, and only from **Settings › AI Model**; it isn't offered during first-run setup. On other systems you see "Delegated sign-in is only available on macOS in this version."
- [Connect or install Claude Code](/en/features/agent-engines#install) in **Settings › Advanced › AI Agent Engine** first. Chats using this account must use the Claude Code engine.
- One per computer.

1. Open **Settings › AI Model** and click **Claude Code CLI** under "OAuth Login". The "Sign in with Claude Code CLI" dialog opens.
2. Click **Run in Halo terminal** (a workspace must be open), or click **Copy command** and run it in your own terminal.
3. Finish the sign-in in the terminal. The dialog notices and creates the source once the sign-in completes.

This source's card has **Remove** only, no **Edit**. Its models come from the built-in Claude subscription list.

## Where keys are stored {#credentials}

Everywhere in Halo's interface, API keys and tokens show as `***`. **Edit** also shows the key masked; saving without changing it keeps the original key.

In the public Halo build, these credentials are stored **in plain text** on your computer in `~/.halo/config.json`. With **Developer Mode** on, the request log also records full keys. See [Security, privacy and data flow](/en/advanced/security#credentials).

## Troubleshooting {#troubleshooting}

### An error appears when fetching models or saving

What each message means and what to do is in [Connect an AI model](/en/getting-started/setup-ai#troubleshooting). **Settings › AI Model** shows the same messages as first-run setup.

### Fetching models says "Endpoint not found, check the URL"

- The provider for a third-party or company gateway is set to **Claude (Anthropic) API**. Unless the gateway says explicitly it uses the Anthropic format, choose **OpenAI API** instead.
- Write the **API URL** up to the version, for example `https://example.com/v1`. If the address already has a version (such as Zhipu's `/api/paas/v4`), don't add `/v1`.

### I picked a model in "Edit Account", but the conversation still uses the old one

The **Model** dropdown in "Edit Account" only chooses which model's settings to adjust; it doesn't switch models. Switch in the conversation's [model card](#model-per-conversation).

### I clicked "Refresh Models" and the new model still isn't there

Check that your provider has enabled the model for this account. For an API-key source, click **Edit**, then **Fetch Models**. If the gateway doesn't list models, click **Use custom model ID**, enter the ID and click **Apply** before testing.

### "A different account was authorized. Add it as a new account instead."

While signing in again to one account, you signed in with a different one. To keep that account too, add it separately with "Add another account".

### "CLI-delegated sources run on the Claude Code engine…"

This account needs Claude Code. Click the model name beside the composer, choose **Claude Code** under **Advanced › Conversation engine**, then click **Change engine**. Alternatively, pick another account. No restart is needed.

### The remaining-quota ring doesn't show

It only appears for providers that report quota, and only in the desktop app. See [Remaining quota](#quota).

## Next steps {#next-steps}

- [Get an API key](/en/getting-started/api-keys): where each provider issues keys and which name to pick in Halo.
- [Agent engines](/en/features/agent-engines): the engine affects Deep Thinking, Claude Code CLI sign-in and more.
- [Model gateway and proxy](/en/advanced/gateway-and-proxy): for a company model gateway or a network proxy.
