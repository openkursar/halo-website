---
title: Generate and edit images
description: Use ChatGPT or an OpenAI Images-compatible account, choose an image default separate from chat and find new versions in your workspace.
type: how-to
audience: [beginner, office, developer]
related: [features/image-input, features/models]
---

# Generate and edit images

To create a poster or replace the background in a product photo, choose an image account in **Settings › AI Model › Image generation**, then ask in chat. To read a screenshot or analyze a photo, see [Send images](/en/features/image-input#images). You don't need an image generation account for that.

## Choose an image account {#setup}

Images and chat have separate defaults. Switching chat models doesn't change your image account.

![New image-only account form with fields for the base URL, API key and image model](/images/features/image-generation/settings.en.webp)

- **Already signed in to ChatGPT?** Expand **Image generation** to see your ChatGPT accounts. Halo automatically uses a sole choice if you haven't selected a different default before. If several appear, select one. Access and quota depend on your account.
- **Already have an API account that supports OpenAI Images?** Click **Add image source**, select it under **OpenAI Images account**, enter the **Image model** ID from your provider and click **Save**.
- **Using a separate key for images?** Click **Add image source**, choose **New image-only account** and enter a name, **OpenAI Images base URL** (for example, `https://api.openai.com/v1`), **API Key** and **Image model**. Save and check that the account is selected. Enter keys only in Settings. Changing the URL requires re-entering the key.

A compatible chat API alone isn't enough. For edits, check that the provider supports image editing as well as generation.

## Revise a first draft {#edit}

::: say
> Generate one landscape background for a book club poster. Show an open book and a cup of tea by a window at dusk. Leave the left half clear for a headline I'll add later. No text.
:::

Look in `generated-images/` under the current working directory. To revise the picture, identify the file you want to use:

::: say
> Use the image you just made as a reference. Change only the cup to dark blue. Keep the book's position, lighting and space on the left as close as possible. Save a new version.
:::

Each generation saves a new file without overwriting the original. You can also attach your own original **in the message requesting the edit**, or name a file in the current workspace. In a different conversation, give the filename of the version to edit. If an attachment is no longer available, attach the original again.

## Limits and cost {#limits}

- Each call produces one image. Use up to four PNG, JPEG or WebP references totaling at most 20 MiB. Convert a GIF to a still image first. You can request an orientation or dimensions; supported sizes depend on the provider.
- The image provider receives the image prompt and references. Each generation or edit may use image quota or incur a separate charge in addition to chat usage. Try one image before requesting a batch.
- Halo won't switch accounts if the selected one stops working. Reconnect it or pick another under **Image generation**. If a request was interrupted and the result is uncertain, check the output folder and provider usage before retrying. Removing an image source doesn't sign you out of chat.
