# Cold-Reach

<p align="center">
  <b>Personalized Instagram outreach for finding leads and starting sales conversations.</b><br>
  <sub>Research businesses · Prepare tailored DMs · Approve every send · Track replies</sub>
</p>

<p align="center">
  <b>This Skill only for Meta Muse</b><br>
  <sub>No ChatGPT • No Claude</sub>
</p>

<p align="center">
  <a href="Skill.md"><img alt="Outreach skill" src="https://img.shields.io/badge/skill-Cold--Reach-2563eb?style=flat-square"></a>
  <img alt="Instagram outreach" src="https://img.shields.io/badge/channel-Instagram-e1306c?style=flat-square">
  <img alt="Approval required" src="https://img.shields.io/badge/sends-user%20approved-16a34a?style=flat-square">
  <img alt="Lead tracking" src="https://img.shields.io/badge/tracking-Google%20Sheets-0f9d58?style=flat-square">
</p>

<p align="center">
  <a href="#quick-start"><b>Quick start</b></a> ·
  <a href="#what-you-get"><b>Features</b></a> ·
  <a href="#daily-workflow"><b>Workflow</b></a> ·
  <a href="#tracking"><b>Tracking</b></a> ·
  <a href="#faq"><b>FAQ</b></a>
</p>

**Cold-Reach is an AI outreach skill for finding relevant business leads on Instagram and turning personalized conversations into sales opportunities.** It guides an agent through prospect research, tailored messages, user approval, reply checks and optional Google Sheets tracking.

The creator reports testing this approach for lead generation and sales. Results depend on the offer, audience and execution. No conversion rate or revenue benchmark is published here.

<table>
  <tr>
    <td align="center" width="25%">🔎<br><b>Find prospects</b><br><sub>Match your target businesses</sub></td>
    <td align="center" width="25%">✍️<br><b>Personalize DMs</b><br><sub>Use a verified observation</sub></td>
    <td align="center" width="25%">✅<br><b>Approve sends</b><br><sub>Review every message</sub></td>
    <td align="center" width="25%">📊<br><b>Track progress</b><br><sub>Optional Google Sheet</sub></td>
  </tr>
</table>

| Goal | Start here |
|---|---|
| Set up the skill | [Quick start](#quick-start) |
| Understand the daily process | [Daily workflow](#daily-workflow) |
| Review the message format | [Example outreach](#example-outreach) |
| Track sent messages and replies | [Tracking](#tracking) |
| Check limits and approval rules | [Responsible outreach](#responsible-outreach) |

---

## Quick start

1. Open [Skill.md](Skill.md) and download it.
2. Add the file to an AI agent that can read instructions and has authorized access to the Instagram tools needed for research and messaging.
3. Tell the agent to **install Cold-Reach-Instagram**.
4. Answer the setup questions and review the first batch before approving any sends.

The agent asks what you offer, how many businesses to contact daily and who you want to reach. It then collects the Instagram account, message language, preparation time and whether you want a Google Sheet.

> Example prompt: “Install Cold-Reach-Instagram. Help me find local businesses that could benefit from my service. Prepare messages for review.”

### Connector requirements

| Capability | Purpose |
|---|---|
| Instagram research | Find business profiles and inspect recent content |
| Instagram messaging | Read replies and send approved DMs |
| Google Sheets | Maintain the optional outreach tracker |
| Scheduling | Prepare a daily batch when requested |

The connector paths in `Skill.md` refer to its original environment. Other agents need equivalent authorized tools. The repository contains the instructions, and does not include an Instagram API, messaging service or scheduler.

---

## What you get

| Feature | Description |
|---|---|
| 🎯 **Targeted research** | Filter prospects by business type, location, size and your exclusions. |
| 🔎 **Profile review** | Check recent business content and identify a specific need your offer can address. |
| ✍️ **Personalized messages** | Draft one DM per business in your chosen language, with a low-pressure next step. |
| 🗂️ **Duplicate prevention** | Keep a registry of drafted, approved, sent and replied prospects. |
| ✅ **Approval before sending** | Send only the exact messages and recipients you approve. |
| 💬 **Reply handling** | Flag buying interest, pricing questions and meeting requests for your attention. |
| 📊 **Optional tracking** | Record sent messages, replies, offers, status and next steps in Google Sheets. |
| ⏰ **Daily preparation** | Schedule research and drafts at your chosen time when a scheduler is available. |

---

## Daily workflow

1. **Check replies first.** Surface any business that asks about price, requests a call or shows buying interest.
2. **Find candidates.** Build a pool larger than the daily send count and exclude previously contacted businesses.
3. **Verify fit.** Review each profile and recent content. Skip private or personal accounts, inactive pages, large chains and businesses outside your target.
4. **Draft messages.** Use one verified observation, one relevant offer and a simple question or demo invitation.
5. **Review the batch.** See the ranked prospects, evidence, drafts and reserves. Reply with `ok all` or `ok 1, 3, 5`, or request edits.
6. **Send and record.** After approval and any connector-required confirmation, send the approved messages and update the registry and optional tracker.

For a target of 10 sends, the skill suggests researching around 25 candidates and keeping the extras as reserves. This is an example planning ratio.

### Example outreach

Illustrative message for a business that actually has no online booking link, after checking its profile:

> Hi! I noticed your page asks customers to book by DM. I build simple booking pages for local studios. Would you like to see a quick example?

The agent should adapt the message to the verified business and your actual offer. Avoid invented observations, guaranteed results and unsolicited prices in the first message.

---

## Tracking

If enabled, the Google Sheet has one row per business that actually received a DM. Drafts and reserves stay in the separate prospect registry.

| Column | Purpose |
|---|---|
| Date Sent | When the first DM was sent |
| Username / Profile Link | Identify the business |
| Business Type / City | Record verified targeting details |
| Offer Sent (First DM) | Preserve the initial message |
| Replied? / Reply Summary | Track the response |
| Offer / Price Sent | Record a later approved offer |
| Status / Next Step | Track the sales conversation |
| Last Updated | Show when the row changed |

The skill also includes a row number. Read the sheet before updating it, change only affected rows and verify the changes.

## Handling interested leads

When a prospect asks about pricing, a call or a meeting, the agent should stop and report the conversation to you in a separate **⚠️ IMPORTANT** message. Review the business's needs before approving a final offer with scope, price, inclusions and next steps.

Other replies can be summarized with a suggested response for your approval. Follow-ups to non-responders require your approval of the follow-up approach.

---

## Responsible outreach

- Start conservatively. The skill recommends at most 10 approved sends per day during the first week. This is a suggested ceiling, and Instagram may restrict accounts at lower volumes.
- Never send without explicit approval of the exact recipients and text.
- Stop contacting the affected provider scope when a rate limit or restriction appears. Do not bypass it.
- Respect opt-outs, platform rules and applicable privacy and marketing laws.
- Keep prospect information secure and avoid contacting the same business twice.
- A daily schedule prepares batches and checks replies. It sends nothing automatically.

---

## FAQ

### Is Cold-Reach a standalone application?

No. It is a Markdown skill for an agent with the appropriate authorized connectors. See [Connector requirements](#connector-requirements).

### Does it guarantee leads or revenue?

No. The creator reports testing the approach, but outcomes depend on targeting, offer quality and replies. No measured conversion figures are included in this repository.

### Can I use it without Google Sheets?

Yes. The tracker is optional. The agent still needs a persistent registry to avoid duplicate outreach.

### Can it send messages automatically?

Each send requires your approval. Scheduled runs prepare drafts and check replies without sending messages.

### Can I use another language?

Yes. Choose the language or dialect during setup. Messages should use that choice and be personalized for each business.

---

## Project files

```text
Cold-Reach/
├── README.md   Project overview and setup
└── Skill.md    Outreach instructions for the agent
```

## Contributing

Open an issue or pull request with a clear description of the improvement. Please remove private conversations, credentials and personal data from examples.

## Project

Maintained in the [Entkan-Ai/Cold-Reach](https://github.com/Entkan-Ai/Cold-Reach) repository.
