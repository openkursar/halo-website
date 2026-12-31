---
title: "AI Browser Automation: browse, fill forms, scrape"
description: Ask Halo to browse, fill forms and export data using your signed-in sessions. Watch the page on your computer or phone and step in for verification.
type: how-to
audience: [office]
related: [features/capabilities, digital-humans/capabilities, developers/digital-humans/production]
---

# AI Browser

::: say
> Open my admin dashboard and export last month's orders

Halo opens your dashboard in its built-in browser, finds the export, downloads the file into the current workspace's `downloads` folder and tells you the file name.

If the dashboard requires a sign-in, [sign in once in Halo's browser](#sign-in-sites).
:::

## Ask Halo to use the browser {#turn-on}

In a workspace conversation, give Halo the address, the task and a stopping point. For example: “Filter the orders page to paid orders from last month. Tell me the count and total, then wait for my approval before exporting.” Under **+ › Capabilities**, **Web Control** is available automatically. There is no switch to turn on.

A Digital Human has its own switch under **Capabilities and settings › Model & Capabilities › AI Browser**. See [Digital Human capabilities and settings](/en/digital-humans/capabilities).

## Open the browser yourself {#open-browser}

<Badge type="info" text="Desktop only" />

To look at a page first, sign in to a site, or share a page with the AI, open the browser yourself:

1. In the conversation header, click **⋯ More › Open browser** ("Built-in AI browser window"). You can also press <Shortcut mac="⌘ T" other="Ctrl T" /> for a new tab; it works even when the canvas is closed.
2. The browser opens in the canvas on the right. The default home page is Bing.
3. Type an address in the address bar ("Enter URL or search Bing...") and press Enter. Text that doesn't look like an address becomes a Bing search; a bare domain gets `https://` added.

The other toolbar controls:

| Control | What it does |
|---|---|
| **Back** / **Forward** / **Reload (Ctrl+R)** / **Home** | Same as in any browser; Reload becomes **Stop** while a page loads |
| **Switch to H5 mobile mode** / **Switch to PC mode** | Reloads the page as the mobile version (iPhone Safari identity, 390 px wide) |
| **Open in external browser** | Opens the current address in your computer's default browser |
| More options (screenshot, zoom, developer tools) | A menu with **Zoom** (50%–200% in 10% steps), **Screenshot** (copies the visible area to the clipboard) and **Developer Tools** |

- Pop-up windows from a page open in the same tab.
- Up to 6 browser pages are kept in memory at once. Older ones are released and reload at their address when you switch back. Pages the AI is using are exempt.
- The web and Android clients don't have **Open browser**. To use a page on the host computer from your phone, ask Halo to open the site, then [view the live page](#remote-view). **Open in new window** opens the address on your device without sharing the host's sign-in.

## Watch the AI and take over {#watch-and-take-over}

When the AI works in a web page, a card appears in the conversation: "AI is operating the browser" while it runs, then "AI browser actions". The card lists each step (navigate, click, fill, analyze page, download and so on) and shows the last 3 when collapsed.

1. Click **Open browser view** on the card, or **Expand canvas** and choose the page tab marked with a dot. It's the same page Halo is using, down to the fields it has filled in. Each conversation remembers its selected page independently. Two conversations acting on the same page can still interfere with each other.
2. Above the page you'll see **AI is operating** or **AI is idle**. Ask Halo to wait at the step you want to handle, or click **Stop generation (Esc)**. Work directly on the page, then send “Verification done, please continue.” Clicking the page doesn't pause the AI.
3. To put the page away, **Collapse canvas**. Closing an AI-opened tab on the computer and confirming **Close page** ends the page and loses unsaved form data. If another conversation is using the page, Halo leaves it open.

### Take over from a phone or the web {#remote-view}

1. In a [remote conversation](/en/features/remote-access), ask Halo to open the site and wait at verification. Choose **Open browser view › View this page**. While you watch, Halo sends low-resolution images of that page, not the whole desktop.
2. Tap, scroll or drag a slider on the page. To type on a phone, tap the website's field first, then the keyboard button **Type on the page**. For a blurry QR code, choose **Show a full-resolution still**. To find a section on a long page, choose **Show the whole page** and, when prompted, tap a spot to jump there. A still doesn't update as the page changes.
3. Return to the conversation and tell Halo to continue. You don't need to keep watching. To close an AI-opened page, use the computer running Halo, not the remote viewer.

**On Halo Server**, if you see “The page is asking you to type something”, check the site under **Will be sent to** and the field labels. If they match, enter the code or other requested value in that dialog and choose **Send to page**, not in the chat. The website receives the value. Pick **Not now** if the address is wrong or you didn't start this action.

## Sites that need sign-in {#sign-in-sites}

The AI won't sign up or get past a sign-in for you. For a site that needs one, sign in once yourself in Halo's browser, then hand the work to the AI.

1. Open the site with **⋯ More › Open browser** and sign in as usual. Captchas, QR-code scans and SMS codes are yours to complete.
2. Go back to the conversation and tell the AI what to do, for example "Open my admin dashboard and export last month's orders".

Every Halo browser page shares one set of sign-ins: your tabs, the pages the AI opens in a conversation, Digital Humans' pages and Digital Humans' sign-in windows. Sign in once and all of them can use it. When the site itself expires the session, sign in again.

In a conversation, the AI can see the tabs you opened yourself as well as its own pages, so you can also ask it to continue in the page you just signed in to. A Digital Human only sees pages it opened, but it uses your sign-ins too.

### Sign in to sites for a Digital Human {#digital-human-sign-in}

When a Digital Human declares the sites it needs, it asks you to sign in to them here:

| Where | What you see |
|---|---|
| Digital Human › **Capabilities and settings** › **Required Logins** | The list of sites. Clicking one opens a separate sign-in window ("Click to open the website and log in via the Halo browser.") |
| The Digital Human's **Work activity** | A notice "Log in to example.com before running" (with the real site name), with **Open to log in** and **Already logged in, don't show again** |
| The **Browser** button in the Digital Human's header | Its sign-in sites, plus an **Enter URL** field and **Open** |

The **Browser** button appears when the Digital Human has sign-in sites or the AI Browser capability on. From a remote client, signing in opens the site in your own browser, and that sign-in is **not** carried over to Halo.

### Clear browser data {#clear-browser-data}

<Badge type="info" text="Desktop only" />

To sign out of every site, or to sign in again with another account:

1. Open **Settings › System › Browser data** and click **Clear browser data**.
2. Confirm in "Clear browser data?". You're done when you see "Browser data cleared.".

::: danger
This clears cookies, site storage and cache for every site in the shared browser. You, the AI and every Digital Human are signed out of those sites, and it can't be undone. Halo's own data is kept. Open pages reload.
:::

## Where downloads go {#downloads}

Files the AI downloads are saved directly, with no Save dialog:

- They go into the `downloads` folder of the conversation's or Digital Human's workspace. In the rare case with no workspace, they go into `halo-ai` inside your system Downloads folder.
- Duplicate names get a new name instead of overwriting. Names the AI would read as instructions, such as `CLAUDE.md`, are saved as `CLAUDE (downloaded).md`.
- On the conversation card the step shows as "Download", and "Waiting for download" while pending. When it's done, the AI tells you the file path and size.

Downloads you start yourself in the browser still show the normal Save dialog.

## What the AI can do {#what-the-ai-can-do}

With Web Control, Halo can:

| Action | Details |
|---|---|
| Open pages | Opens an address as the desktop or mobile (H5) version; waits up to 30 seconds for loading by default |
| Read pages | Reads the page's text and structure, so text-only models work too |
| Take screenshots | The visible area, one element or the full page; images are at most 1568 px on the long side, and reading them needs a model that accepts images |
| Click and type keys | Click, double-click, drag and drop, hover to open menus, press Enter or shortcuts |
| Fill forms | Fills several fields at once and checks what each field actually holds; password fields are reported by length only |
| Upload files | Puts files from your computer into a page's upload field |
| Download files | See [Where downloads go](#downloads) |
| Wait | Waits for some text to appear before going on, 30 seconds by default |
| Run scripts | Runs a snippet of JavaScript in the page (to scroll or pull data, for example) or a prepared script file in the workspace, for up to 120 seconds |
| Manage tabs | Lists, opens, switches and closes tabs (the last one can't be closed) |
| Inspect network and console | Looks at the page's requests and errors to find out why a page isn't working |

What it can't do:

- Native page dialogs (alert, confirm) can't be handled by the AI; you dismiss them.
- Captchas, QR-code scans and SMS codes need you.
- There's no guarantee of getting past a site's bot detection.

Things you can say:

> Search Amazon for mechanical keyboards, filter for the best-rated ones between $50 and $120, and tell me the pros and cons of each.

> Open Hacker News, summarize today's 5 most-commented stories, and give me a digest.

> Open the company ticketing system and fill in today's work log: finished unit tests for the login module.

## Allowed sites {#allowlist}

::: info
A Halo provided by your company may limit which sites the built-in browser can open. The public release has no such limit.
:::

A blocked site shows an "Access Restricted" page. If your build lets you add sites yourself:

1. Click **Allow example.com and retry** on the blocked page (it shows the blocked address), or open **Settings › System › Browser Allowed Sites**.
2. Enter `example.com` or `*.example.com` (a full URL, an IPv4 address or a range such as `10.0.0.0/8` also work), then click **Add**.
3. The site appears under "Added by you"; click **Remove** when you no longer need it. "Built-in sites" are set by your company and can't be changed.

Sites you add only widen what's allowed. If your build doesn't allow additions, the card isn't in Settings; ask the administrator who provides your Halo.

## User-Agent {#user-agent}

<Badge type="info" text="Desktop only" />

The built-in browser identifies itself as desktop Chrome, and as iPhone Safari in H5 mode. If a site needs a specific browser identity, set your own:

1. Open **Settings › System › Browser User-Agent**.
2. Enter a User-Agent string (up to 1024 characters) and click **Save**. It applies to all open browser pages immediately, including Digital Humans' sign-in windows.
3. To go back to the default, clear the field and save.

A custom User-Agent also applies in H5 mode. Some sites tie a sign-in to the browser identity, so you may need to sign in again after changing it.

## Browser actions for Digital Humans {#browser-scripts}

When a Digital Human repeats the same web steps every day, you can turn them into a script so it runs faster and more reliably. See [Production-grade Digital Humans › Browser scripts](/en/developers/digital-humans/production#browser-scripts).

::: done
An "AI browser actions" card appears in the conversation, and **Open browser view** shows the page the AI is using. The AI Browser is working.
:::

## Troubleshooting {#troubleshooting}

### The AI says it can't work in web pages

In a workspace conversation, look for **Web Control** under **+ › Capabilities**. There's no manual switch. For a Digital Human, check its own **AI Browser** permission. If the page opened but requires verification, complete it yourself.

### The AI stops at a sign-in page

You haven't signed in to that site yet, or the session expired. Sign in once yourself as described in [Sites that need sign-in](#sign-in-sites), then ask the AI to try again.

### The page shows "Access Restricted"

Your Halo build limits which sites can be opened. See [Allowed sites](#allowlist).

### Pages don't load on a network that needs a proxy

By default the built-in browser uses the system proxy. To make it use the proxy set in Halo, enter the proxy address under **Settings › System › Proxy**, then turn on **Also apply to AI Browser**.

### I can't see the browser in the web client or on my phone

If you see “This tab has no live page to watch”, return to the conversation and open the [browser view](#remote-view) for the page Halo is using. Choose **Try again** after a slow connection. If the page closed, ask Halo to reopen it. If your connection doesn't offer live viewing, use the computer running Halo.

### I can't find a file the AI downloaded

Look in the current workspace's `downloads` folder; see [Where downloads go](#downloads).

<!-- public:start -->
The AI Browser can still make mistakes on complex pages. If you run into a problem, report it on [GitHub Issues](https://github.com/openkursar/hello-halo/issues).
<!-- public:end -->

## Next steps {#next-steps}

- [Capabilities](/en/features/capabilities): other capabilities Halo uses automatically, such as AI Terminal and Operate Halo
- [Digital Human capabilities and settings](/en/digital-humans/capabilities): turn the AI Browser on or off for a Digital Human and set its required sign-ins
- [Production-grade Digital Humans](/en/developers/digital-humans/production#browser-scripts): turn repeated web steps into scripts
