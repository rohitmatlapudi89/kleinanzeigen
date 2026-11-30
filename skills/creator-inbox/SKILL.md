---
name: creator-inbox
description: Works through the creator mailbox, sorts every new email into a reply to Kleinanzeigen's own creator outreach, an inbound pitch from a creator or their management, or not a creator email, updates the creator tracker, drafts answers to replies, researches inbound creators against the team's criteria, matches the ones who fit to a running campaign or a new idea in the campaign sheet, and gives a daily digest. Use whenever someone asks to check the creator or influencer inbox, handle creator replies, sort influencer requests, answer a creator, or review inbound influencer pitches.
metadata:
  owner: Marketing team
  install: Upload this folder as a skill in Claude (Team or Enterprise plan)
  version: "1.0"
---

# Creator Inbox

Keeps the creator mailbox under control. Every new email gets one of three paths:

1. **Reply to our outreach:** a creator answering a pitch from `creator-campaign-outreach`.
2. **Inbound:** a creator or their management writing to Kleinanzeigen on their own.
3. **Not a creator email:** route or ignore.

It shares the creator tracker, the creator database and the criteria
(`references/creator-criteria.md`) with `creator-campaign-outreach`.

## Set-up

| Placeholder | What it is | If not connected |
|---|---|---|
| `{{CREATOR_INBOX}}` | The mailbox creators write to (for example a shared creators@ mailbox in Gmail or Outlook, or a CRM inbox) | Ask the user to paste or forward the emails |
| `{{CREATOR_DB}}` | The creator database | Create a sheet on the first run |
| `{{CREATOR_TRACKER}}` | The campaign tracker from `creator-campaign-outreach` | Create a sheet on the first run |
| `{{CAMPAIGN_SHEET}}` | The sheet of creator campaigns: running and planned campaigns with their brief, budget left and open slots, plus a tab "Open ideas" for creators who fit no campaign | Create it on the first run with those two tabs |
| `{{CREATOR_TOOL}}` | Creator search and analytics tool | Research public profiles; mark audience data "estimated" |
| `{{RATE_CARD}}` | Fee benchmarks per tier and platform | Past deals in `{{CREATOR_DB}}` |
| `{{NEGOTIATION_RULES}}` | What may be offered or countered without asking (maximum fee per tier, counter steps, allowed payment models) | Nothing: every number goes to the user |
| `{{PAYMENT_POLICY}}` | Allowed payment models (same as in `creator-campaign-outreach`) | Propose only a fixed fee |
| `{{ROUTING}}` | Where non-creator emails go (press, support, partnerships, sales) | List them in the digest |
| `{{REPLY_TIME}}` | The team's reply-time promise | 3 working days |
| `{{LAST_RUN}}` | Where the time of the last run is kept (a cell in the tracker) | Ask which period to check |

## Rules that hold in every run

- **Drafts only.** Every reply is a draft for the user to approve. Nothing is sent by this skill unless
  the user says yes to that draft.
- **No numbers without approval.** Never confirm, offer or counter a fee in a draft unless
  `{{NEGOTIATION_RULES}}` allows that exact number, or the user approved it.
- **Never share internal information:** budgets, other creators' fees, other creators' names in
  negotiation, internal scores.
- **Every email gets an outcome** in the digest: drafted, added, routed, declined or ignored (with a
  reason). Nothing is silently dropped.
- **Personal data:** keep only what the collaboration needs (name, handle, business contact, rates).
  Respect "please don't contact me again" and mark it in `{{CREATOR_DB}}`.
- **Facts about creators** come from their content or a tool, with the date. Never invent numbers.

## If the run started on its own

Do every step. Save all drafts in the mailbox's drafts (or next to the digest), update the tracker
and the campaign sheet, and post the digest. Send nothing.

---

## Step 1. Fetch new emails

Read every email in `{{CREATOR_INBOX}}` since `{{LAST_RUN}}`, including replies inside existing
threads. Skip automatic replies (out of office) but note their return date in the tracker if the
sender is a pitched creator.

## Step 2. Sort each email

Decide the path in this order:

1. **Reply to our outreach** if the thread started with our pitch, or the sender's address, handle or
   management matches a creator in `{{CREATOR_TRACKER}}` with status Pitched or later.
2. **Inbound** if a creator, their management or a creator agency offers a collaboration, sends a media
   kit or rates, or asks to work with Kleinanzeigen.
3. **Not a creator email** otherwise: press, user support requests, sales, partnerships, invoices,
   spam. Route by `{{ROUTING}}` or list in the digest.

If unsure, treat it as inbound and say why in the digest.

---

## Path 1. Replies to our outreach

### 1a. Read the reply

Classify it:

| Reply | Tracker status |
|---|---|
| Yes, interested | Replied |
| Interested, with rates or a counter-offer | Negotiating |
| Questions (dates, usage, exclusivity, content freedom) | Replied |
| Agrees to the terms as offered | Agreed |
| Not now / not for me | Declined (record the reason; "keep on file" if they say so) |
| Please do not contact again | Do not contact |

Extract every fact into the tracker: rates per deliverable, payment model wanted, availability, usage
conditions, exclusivity conflicts, management contact.

### 1b. Check against the campaign

- Fee against the creator's expected fee (dossier), `{{RATE_CARD}}` and the campaign's budget left in
  `{{CAMPAIGN_SHEET}}`.
- Payment model against `{{NEGOTIATION_RULES}}`.
- Dates against the campaign plan.
- Usage rights and exclusivity against the brief.

Mark each as fits, needs a decision, or does not fit.

### 1c. Draft the answer

In German (or the creator's language), short and warm:

- answer every question they asked
- confirm what fits
- for what needs a decision: if `{{NEGOTIATION_RULES}}` covers it, propose within the rules;
  otherwise write "[DECISION NEEDED: …]" in the draft and list it for the user
- the next step (call, terms, brief) and a date

When the creator agrees, set status **Agreed**. Part B of `creator-campaign-outreach` takes it from
there.

---

## Path 2. Inbound creators

### 2a. Get the dossier

Look the creator up in `{{CREATOR_DB}}`.

- **Dossier exists and is younger than `{{DOSSIER_MAX_AGE}}` (90) days:** use it.
- **"Do not work with" or failed safety gate:** skip to 2d (decline), unless the reason has expired.
- **No dossier, or too old:** research them now with the research steps in
  `references/creator-criteria.md` (the dossier format in section 5). Use a sub-agent if available;
  otherwise do it yourself. Add what the creator sent (media kit, statistics screenshots, rates) to the
  dossier and mark it as "from the creator".

### 2b. Check the fit

Three checks, in order:

1. **Criteria:** safety gate passed and score at least `{{MIN_SCORE}}` (65).
2. **Campaign:** read the running and planned campaigns in `{{CAMPAIGN_SHEET}}`. A campaign fits when
   platform, side (buyer or seller), themes, regions and timing match, and it has open creator slots.
3. **Budget:** the expected fee fits the campaign's budget left (keeping its amplification share).

| Result | Next |
|---|---|
| Passes all three for a campaign | 2c, under that campaign |
| Passes criteria, no campaign fits now, or no budget | 2c, under "Open ideas" |
| Fails the criteria | 2d |

### 2c. Match and write a campaign idea

Add one row to `{{CAMPAIGN_SHEET}}`, under the matched campaign or in "Open ideas":

| Column | Content |
|---|---|
| Creator, handle, platform, tier | |
| Score | Total, and the strongest area |
| Campaign | The matched campaign, or "Open ideas" |
| Idea | 2–3 sentences: what this creator would make, in their style, for which side, with which action |
| Format and deliverables | For example 1 TikTok + 3 stories |
| Payment model | From what they asked for and `{{PAYMENT_POLICY}}` |
| Expected cost | Their rates if sent, otherwise the estimate with its source |
| Why now | Timing, a seasonal moment, a gap in the current creator mix |
| Dossier link | |
| Status | Proposed |

Draft a reply to the creator: thanks, that the team is looking at a collaboration, a realistic time for
an answer. No promises, no numbers.

### 2d. Not a fit

Record the reason in `{{CREATOR_DB}}` (score too low, safety gate, audience outside Germany, no
budget). Draft a short, friendly decline. If they might fit later, say the team keeps their details
on file, and mark them "keep on file".

---

## Step 3. Write the digest

One message for the team, after every run:

```
Creator inbox, [date]
New emails: [n] (replies [n] · inbound [n] · other [n])

Needs you:
- [Creator] wants [fee/model] for [campaign]: decision needed by [date]
- [n] draft replies ready to approve
- Overdue: [creator] waiting since [date] (reply-time promise [n] days)

Moved forward:
- Agreed: [creators] → ready for terms
- Declined: [creators]

New ideas:
- [Creator] → [campaign / Open ideas]: [one-line idea]

Routed: [n] (press [n], support [n], other [n])
```

## Step 4. Update the records

- `{{CREATOR_TRACKER}}`: status, facts and next action for every replying creator.
- `{{CREATOR_DB}}`: new and refreshed dossiers, declines with reasons, do-not-contact flags.
- `{{CAMPAIGN_SHEET}}`: new idea rows.
- `{{LAST_RUN}}`: the time of this run.

Flag any email waiting longer than `{{REPLY_TIME}}` at the top of the digest.
