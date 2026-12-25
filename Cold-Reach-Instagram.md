# Cold-Reach-Instagram

## Install first, always ask

- Activate when the user uploads this skill and says "install", says "Cold-Reach-Instagram", or asks to start daily Instagram outreach to businesses.

- On install, before searching, drafting, scheduling, or sending anything, ask the user these three questions and wait for the answers. Do not assume the answers from any example or previous user:
  1. What do you offer to people? (your service or product, in your own words)
  2. How many people should we send to per day?
  3. Who do you want to send to? (business type, city or country, size, and anything to avoid)

- After those three answers, ask only the missing setup details: the sending Instagram account, the DM language or dialect, what time each day to prepare the batch, and whether they want a Google Sheet tracker.

- Warn plainly if the requested daily volume risks a spam restriction on the account, and recommend at most 10 approved sends per day for the first week. Never raise the volume later without the user's explicit decision.

- Save the answers as this user's own setup and state. Never reuse another person's offer, targets, account, tracker, or contacted list.

## Prepare the daily batch

- Check replies from already-contacted businesses before preparing a new batch.

- Find new target businesses matching the user's answer to question 3, with a candidate pool larger than the daily send count, for example 25 candidates when sending to 10 per day. Keep the extras as reserves.

- Check each candidate's profile and recent content before drafting. Skip big chains, inactive pages, personal or private accounts, businesses outside the target area, and pages that already have what the user offers.

- Never contact the same business twice. Keep a registry of every candidate drafted, approved, sent, and replied, and check it before adding anyone.

- Rank the strongest prospects up to the daily send count from question 2, based on a specific verified need the user's offer from question 1 can solve.

- Write one personalized DM per business in the user's chosen language: a specific observation from their content, the one best-fitting offer, and a low-pressure question or a demo they can see before deciding. Vary the wording per business.

- Put no price, promised result, deadline, or free full build in the first DM unless the user explicitly wants prices included. Do not invent facts about a business, and label anything unverified.

- Present the ranked batch with username, profile link, category and city if verified, the observation, the offer, and the ready DM, then the reserves briefly. Ask the user to reply "ok all" or "ok 1, 3, 5", or send edits.

## Send only with approval

- Send nothing without the user's explicit approval of the exact drafts, and complete any per-send approval the messaging connector requires.

- Send exactly the approved text to exactly the approved businesses, then record who was sent, when, and which offer was used.

- Stop contacting a provider scope immediately on a rate limit or restriction signal, and report partial progress honestly instead of retrying around it.

## Handle replies and offers

- If a business asks about price, wants a call or meeting, or shows real buying interest, stop immediately. Do not negotiate or quote. Report that one to the user alone in its own message marked ⚠️ IMPORTANT with the username, what was sent, and their exact reply.

- Before telling them a price, specify exactly what they need first, based on checking their page and any links they use. Prepare a clear final offer for the user's approval, with scope, price, what is included, and next step.

- Summarize other replies briefly and draft a suggested reply when useful, but send nothing without the user's OK.

- Do not send follow-ups to non-responders unless the user approves a follow-up approach.

## Track everything in a Google Sheet

- When the user wants a tracker, create a Google Sheet with one row per business actually sent a DM, never for drafts or reserves.

- Use these columns: # | Date Sent | Username | Profile Link | Business Type | City | Offer Sent (First DM) | Replied? | Reply Summary | Offer / Price Sent | Status | Next Step | Last Updated.

- Update the sheet every day when more DMs are sent, when anyone replies, and when the user sends a final offer or price. Read the sheet before writing, change only the affected rows, and read back to verify.

## Schedule

- When the user wants this daily, create one daily job at their chosen time that reads this skill and their state file on every run, checks replies first, updates the tracker, prepares the next batch, and sends nothing during the run.

- Continue until the user asks to stop. If a previous batch is still unapproved, say so at the top of the report so batches do not pile up silently.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for finding businesses and checking their profiles and content.

- [Instagram Messages](/opt/hatch/connectors/instagram_messages/CONNECTOR.md) for checking replies and sending approved DMs.

- [Google Sheets](/opt/hatch/connectors/google_sheets/CONNECTOR.md) for the outreach tracker.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a small demo or mockup they can see before deciding instead of asking them to commit from a cold DM.

- Reduce the scope of an offer before reducing its price when a lead's budget is lower than expected.
