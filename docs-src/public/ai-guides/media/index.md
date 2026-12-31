# Images, video and audio: choose the right operation

Decide whether the user needs **text**, **visual evidence**, **a new image** or **a time in a recording**. These require different capabilities. Check the actual tool description and session inputs before promising a result. A connected service with the same name can take precedence over a built-in tool.

## Read an existing image

- For literal text in a scan or screenshot, use OCR if available. Check ambiguous characters against the original, especially names, dates and amounts. Mark uncertain text rather than completing it from context.
- For layout, a chart or the meaning of a photo, inspect the image with a vision-capable model. OCR alone doesn't show relationships, color or position. For an attachment the model can't see, explain what was available and ask for a supported input only if needed. Model configuration: `ai-model-setup/index.md`.

## Generate or edit an image

A model that can **see** isn't necessarily the account that **generates**. For the built-in tool check **Settings → AI Model → Image generation (设置 → AI 模型 → 图片生成)**. Sign in to ChatGPT or use **Add image source** for an OpenAI Images endpoint. Use an eligible connected account or an image-only account; credentials belong in Settings. Select the image default separately from chat. If the selected account is unavailable, reconnect it or choose another. Removing an image source doesn't disconnect chat accounts.

“Yesterday you could read my screenshot; why can't you draw today?” Check whether the current session exposes an image-generation tool (including discovery), then distinguish a missing image source from a rejected request or exhausted quota using the actual error. If this session has no permission to inspect image accounts, ask only what the image source card shows, not for the key. Changing the chat model's vision setting won't connect an image provider.

For an authorized edit, pass the original workspace image or a current-message reference such as `attachment:1` (first image, not a previous turn). The built-in `image_generate` accepts up to four references and uses image quota for one output per call. Don't use a generation as a connectivity test. Verify the saved file and report its location. If an attempt fails or the result is uncertain, check for an output before considering another charge; don't automatically retry.

## Find an event in local video or audio

Example: “In demo.mp4, find the first flicker and show what changed.” Work on the accessible local file. Keep the range narrow: selected frames or sound can reach the model. Local decoding doesn't mean the whole analysis stays offline.

1. Check what this session receives: frames, sound, both or timing only. Use `inspect_media` to locate candidate changes. It measures visual change and sound energy, not meaning. A static picture can look frozen. One inspection covers up to 90 seconds or 4,096 frames. Follow `nextStart` for longer recordings; overlap boundaries when necessary.
2. If frames are available, verify candidates with `read_media` in `frames` mode around the timestamp. Omit `interval` for consecutive frames and follow the returned cursor (up to five frames per page). A sparse `overview` can miss a flash. Compare before, during and after, cropping to the affected region if helpful.
3. If sound is available, use `audio` or `both` for the relevant passage. Follow the cursor for more than 30 seconds of sound. Check the selected track. Without audio input, report timing only, not speech or music. If listening is essential, ask before trying an alternative unless the user already requested it. Never upload the file elsewhere just to get a transcript.
4. Report the timestamp, observation and covered range. “First confirmed in the sampled passage” is different from “first in the file.” A silence detector doesn't establish who spoke; a change score doesn't establish a flicker. If file access is restricted, respect that restriction.
