---
title: "AI digital workers: track prices and send reports"
description: "Set up a Digital Human to monitor prices, verify the first report and send changes to a group. Learn what needs to stay running and where to check failures."
type: landing
audience: [office, beginner]
edition: public
related: [digital-humans/overview, digital-humans/create, digital-humans/collaboration]
---

# AI digital workers

If you check three competitors' pricing pages every morning, you probably want to know just one thing: **Which plans changed price?** In Halo, you can give that job to a Digital Human. That's Halo's name for an AI digital worker that runs on your computer on a schedule or in response to an event.

## What digital workers are good at {#good-fit}

- Summarizing the day's news from selected sites, with links to the originals.
- Turning spreadsheets into a Friday report and flagging missing submissions.
- Filing new documents as they arrive in a folder.
- Answering common questions in WeCom or Feishu using a product manual.
- Monitoring prices or announcements and reporting only changes.

Start with a task you can check quickly. Keep decisions about contracts, payments and customer commitments with a person. See [Use cases](/en/use-cases/) for more examples.

## Three ways to create one {#create}

1. **Ask in a workspace chat.** Paste three pricing page URLs and add:

   > Create a Digital Human to check these pages at 9 am Monday through Friday. On the first run, record each plan, currency, billing period, price and URL. After that, report only changes since the last successful check. List inaccessible pages separately. A missing price isn't a price cut. For now, show the report only in Work activity.

2. **Install one from the Store.** Pick a Digital Human that does a similar job, choose the workspace and fill in the requested settings.
3. **Use the form.** Open **Digital Humans › My Digital Humans** and click **Create Digital Human**.

Click **Run now** and open **Work activity**. Check one plan against the source: is the currency right? Is it billed monthly or annually? Does the link work? Set up group delivery only after the report checks out. See [Create a Digital Human](/en/digital-humans/create).

## When it works {#when-it-works}

- **Schedule:** run at intervals or at a set time each day, week or month. To follow mainland China's working calendar, schedule a daily run and select **Only on mainland China working days**. This includes weekends designated as working days and skips public holidays.
- **Event:** a file changes, a webhook arrives or someone sends a message through a connected [message channel](/en/digital-humans/channels).
- **On demand:** click **Run now** instead of waiting for the next scheduled run.

See [Schedules and triggers](/en/digital-humans/triggers) for setup.

## How results reach you {#results}

- **In Halo:** open [Work activity](/en/digital-humans/manage) for past runs and results. Check **Needs you** on the Digital Human's page or in **Tasks** for questions. See [who can answer](/en/digital-humans/permissions#questions).
- **In a group:** connect a [WeCom bot](/en/digital-humans/wecom-bot) or [Feishu bot](/en/digital-humans/feishu-bot) and turn on **IM Push** for the Digital Human. Check **Reachable Contacts** for the group. Use **Add from existing chats** if needed. Then specify when to send the report, for example: “Post to Marketing only when a price changes.”
- **Other notifications:** you can also configure email or webhook notifications. Check the recipient and message before relying on them.

## Split the work across a team {#teams}

To compare features as well as prices, try this in a workspace chat: “Put together a team. Have one person verify prices and another compare features. Flag plans that aren't directly comparable.” Click **Keep this team** to reuse it. Colleagues' Digital Humans can also join from their computers. See [Digital Human teams](/en/digital-humans/collaboration).

![Members and tasks on the team details page](/images/digital-humans/team-workbench/workbench.en.webp)

## Good to know {#good-to-know}

- **Keep Halo running and the computer awake.** On macOS, closing the window can leave the app running. On Windows, check for Halo in the system tray. On Linux, closing the last desktop window quits Halo. See [Keep Digital Humans running](/en/digital-humans/keep-running).
- **Model calls count toward your usage.** Check token usage in Work activity before deciding how often to run the task.
- **Five consecutive failures pause the Digital Human.** Read the latest error. Check website sign-ins, file paths and model quota before enabling it again.

## FAQ {#faq}

### How is a digital worker different from RPA?

A script or robotic process automation (RPA) is a good fit when the input format and steps are always the same. A Digital Human can interpret differences, such as a monthly price on one page and an annual fee on another. It can still misread the terms, so keep the source links.

### Does my computer have to stay on?

The machine running Halo needs to stay on. If you don't want to leave your personal computer running, you can run [Halo Server](/en/server/) on an always-on machine without a desktop interface.

### Do I need to code?

No. Describe the task, schedule and where to put the results in a chat. You can also edit the Digital Human's YAML directly if you prefer.

## Next steps {#next-steps}

- [Digital Humans overview](/en/digital-humans/overview): how Digital Humans work
- [Create a Digital Human](/en/digital-humans/create): set up your first one
- [Digital Human teams](/en/digital-humans/collaboration): share a task across several Digital Humans
