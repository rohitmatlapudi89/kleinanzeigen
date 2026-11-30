---
name: creator-campaign-outreach
description: Runs a Kleinanzeigen creator or influencer campaign from brief to paid amplification, takes the brief, checks the creator database, finds and researches new creators against fixed criteria, builds a scored shortlist, writes a personal pitch for each creator, sends the approved emails, then (once creators agree) handles terms, the creator brief, content review, go-live, paid amplification and results. Use whenever someone wants to run an influencer or creator campaign, find creators or influencers for a campaign, build a creator shortlist, write creator pitches or outreach emails, brief creators, or boost creator content with Spark Ads or partnership ads.
metadata:
  owner: Marketing team
  install: Upload this folder as a skill in Claude (Team or Enterprise plan)
  version: "1.0"
---

# Creator Campaign Outreach

Runs a creator campaign in two parts:

- **Part A, outreach** (Steps 1–7): brief → database check → search → deep research → final shortlist
  → pitches → sending.
- **Part B, from yes to amplification** (Steps 8–13): terms → creator brief → content review →
  go-live → paid amplification → results.

Replies from creators, and creators who write to Kleinanzeigen on their own, are handled by
`creator-inbox`. Both skills share the creator tracker and the creator database, and use the same
criteria (`references/creator-criteria.md`).

## Set-up

Fill once when installing. Anything left as a placeholder is asked for when a run needs it.

| Placeholder | What it is | If not connected |
|---|---|---|
| `{{CREATOR_DB}}` | The database of creators researched or worked with before (a sheet or a CRM) | Create a sheet on the first run |
| `{{CREATOR_TRACKER}}` | The campaign tracker: one row per creator per campaign, with status | Create a sheet on the first run |
| `{{CREATOR_TOOL}}` | A creator search and analytics tool with a connector (for example Modash, HypeAuditor, Upfluence, CreatorIQ, or TikTok's creator marketplace) | Search public profiles and platform search; mark audience data "estimated" |
| `{{EMAIL_TOOL}}` | The mailbox or CRM that sends outreach (for example a shared creators@ mailbox in Gmail or Outlook, or HubSpot) | Deliver the emails as drafts to copy |
| `{{SENDER}}` | The sender name, role and signature | Ask |
| `{{RATE_CARD}}` | The team's fee benchmarks per tier and platform | Use fees from past deals in `{{CREATOR_DB}}`; otherwise ask the creator for their rates |
| `{{PAYMENT_POLICY}}` | Allowed payment models and how a shopping budget is paid (see Step 6) | Offer only a fixed fee and ask finance before offering anything else |
| `{{CONTRACT_TEMPLATE}}` | The creator agreement | Write the agreed terms as a summary for legal |
| `{{BRAND_GUIDELINES}}` | Brand and tone rules, logo, claim | Ask |
| `{{MEDIA_PARTNER}}` | Who runs paid amplification (in-house or the media agency) | The team |
| `{{TRACKING}}` | Rules for tracked links and codes | Leave `{{TRACKED_LINK}}` in briefs |

## Rules that hold in every run

- **A yes before anything goes out.** Every email is shown and approved before it is sent. Nothing is
  posted, boosted or paid by this skill.
- **No promise of money without approval.** A fee, budget or bonus appears in a message only when the
  user has approved that number for that creator.
- **Advertising is labelled.** Every paid or gifted collaboration is marked as advertising in the post
  ("Werbung" or "Anzeige", and the platform's paid-partnership label), as German law requires. This is
  in every brief and every agreement.
- **Only business contact routes.** Use the business email on the profile, the creator's management, or
  the platform's creator marketplace. Never guess private addresses or scrape personal data.
  Store only what the campaign needs. Respect "no further contact" and record it in `{{CREATOR_DB}}`.
- **Facts about creators come from their public content or a tool**, with the date. Never invent a
  follower count, an audience share or a fee.
- **German first.** Pitches and briefs are written in German unless the creator works in another
  language. Use the form of address that fits creator culture and the brand guidelines (usually du).

---

# Part A. Outreach

## Step 1. Take the brief

Ask in **one message**, with defaults shown:

| # | Question | Default |
|---|---|---|
| 1 | What is the campaign? Goal, key message, link to the brand campaign if any | Ask: no default |
| 2 | Buyer side, seller side, both, or professional sellers? | Ask |
| 3 | Which action should viewers take? (download the app, post a first listing, search a category, visit a themed page) | Ask |
| 4 | Platforms? (TikTok, Instagram, YouTube and Shorts, Pinterest, others) | TikTok and Instagram |
| 5 | Categories or themes? (furniture and flat, fashion, family, cars, collecting, DIY, local) | From the message |
| 6 | Total budget, and how much of it is held for paid amplification? | Ask. Suggest holding 30–50% for amplification |
| 7 | How many creators, and which tiers? | 8–12; mostly micro, 1–2 mid |
| 8 | Deliverables per creator? (videos, stories, posts, a series) | 1 video + 3 stories |
| 9 | Timing: outreach, content, live dates, amplification window? | Ask |
| 10 | Usage rights needed for amplification: platforms and duration? | Paid use on Meta and TikTok for 3 months |
| 11 | Regions or cities to cover? | Germany-wide |
| 12 | Creators to include or exclude by name? | None |

Write the agreed brief in one block (`brief`) and show it before searching.

## Step 2. Check the creator database

Search `{{CREATOR_DB}}` for creators who fit the brief's platforms, themes and side:

- **Worked with before:** results, how easy they were to work with, fee, whether to rebook.
- **Researched before, not booked:** their dossier and score, and why they were not booked.
- **Do not contact:** anyone marked "no further contact" or failed the safety gate. Leave them out.

Refresh any dossier older than `{{DOSSIER_MAX_AGE}}` (90) days in Step 4.

## Step 3. Find new creators

Search with `{{CREATOR_TOOL}}` if connected; otherwise use platform search and public profiles.

**Search terms**, in German and by theme (pick the brief's): Kleinanzeigen, eBay Kleinanzeigen,
Second Hand, Flohmarkt, Thrifting, Flip, Upcycling, DIY, Möbel, erste Wohnung, Umzug, sparen,
Budget, Mama/Papa-Alltag, Kinderzimmer, Auto, Fahrrad, Sammeln, Vintage, nachhaltig, plus city
names for local creators.

**Filters:** platform, country Germany (audience share at least `{{MIN_DE_SHARE}}`), tier, language
German, active in the last 4 weeks.

Build a **long list** of 3–4 times the number of creators needed. For each: handle, platform,
followers, tier, one line on content, link, and a quick fit note. Remove anyone in "do not contact".

Then a **first cut**: apply the safety gate quickly (profile and recent posts) and the fit area of the
score. Keep the best 2 times the number needed for deep research.

## Step 4. Research each creator in depth

Use `references/creator-criteria.md`. Every creator gets a full **dossier** (section 5 of that file).

**With sub-agents:** start one research sub-agent per 3–5 creators, all at once. Give each the
research brief below.

**Without sub-agents:** do the same steps yourself, one creator at a time, and save each dossier
before starting the next.

```
RESEARCH BRIEF
You are researching creators for a Kleinanzeigen campaign.
Campaign: [brief in 3 lines: message, side, action, platforms]
Creators: [handles and links]
Criteria: [paste references/creator-criteria.md]

For each creator:
1. Read the last 20 posts on each platform in the brief (30 days for daily posters). Record views, likes, comments, shares, saves where visible.
2. Compute median views, reach rate, engagement rate (say which base), posting rhythm, sponsored share, and how sponsored posts perform against organic.
3. Get audience country, age, gender from [CREATOR_TOOL] if available; otherwise estimate from language and comments and mark "estimated".
4. Read comments on 5 posts: real community or not?
5. Search their content for "Kleinanzeigen" and "eBay Kleinanzeigen".
6. List paid partnerships of the last 12 months; flag competitors.
7. Run the safety gate. Stop at the first fail and record why.
8. Pick their 3 best posts and say why they work.
9. Score each area and in total.
10. Write one campaign angle: what this creator could make for Kleinanzeigen, in their style.
11. Find the business contact route.
Return one dossier per creator in the dossier format. Facts only from what you saw, with links. Never invent a number.
```

Save each dossier to `{{CREATOR_DB}}` with the date.

## Step 5. Build the final shortlist

Rank by score among those who passed the safety gate. Then balance the list:

- the tier mix from the brief
- coverage of the brief's themes and regions
- buyer and seller voices if the brief covers both
- no two creators with nearly the same audience
- expected fees fit the budget, with the amplification share held back

Show the shortlist as a table: creator, platform, tier, followers, median views, engagement rate, score,
expected fee (with source), campaign angle, contact route. Add 3–4 reserves.

Ask the user to approve, remove or add. Add approved creators to `{{CREATOR_TRACKER}}` with status
**Shortlisted**.

## Step 6. Write the pitches

One personal email per creator, in German, under 200 words:

1. **Why them:** one specific detail from their content (a post, a series, a way of telling stories).
   Never a generic compliment.
2. **The idea:** the campaign in two sentences, and their angle from the dossier.
3. **What we would ask for:** deliverables and timing.
4. **How we work together:** ask for their model and rates, and name the options from
   `{{PAYMENT_POLICY}}` (below).
5. **Usage:** that the content may also run as paid ads from their account or ours, for a stated period.
6. **Next step:** a short reply or a 15-minute call.
7. Signature from `{{SENDER}}`.

Subject line: short, personal, no clickbait. For example: "Kleinanzeigen x [Name]: deine Flohmarkt-Serie".

**Payment models to offer** (only those allowed in `{{PAYMENT_POLICY}}`):

| Model | How it works on Kleinanzeigen |
|---|---|
| Fixed fee | A fee per deliverable or per package |
| Fee + shopping budget | Kleinanzeigen gives the creator a budget to buy real items from real sellers on the platform, and the buying becomes the content (for example "furnish my flat for €300"). The creator keeps the items. Finance sets how the budget is paid (upfront or against receipts) |
| Fee + selling story | The creator sells their own things on Kleinanzeigen and documents it; a fee for the content, the sales income is theirs |
| Performance bonus | Base fee plus a bonus per install or first listing through a tracked link or code (`{{TRACKING}}`) |
| Usage-rights fee | A separate fee for paid use of the content (platforms and duration) |
| Ambassador | A retainer for a series over several months |

Product barter does not fit a marketplace, because there is no own product to send. The shopping
budget takes its place.

**Follow-up:** draft one follow-up per creator, to send after `{{FOLLOW_UP_DAYS}}` (5) working days
without a reply. Shorter, one new detail, no pressure.

Show all pitches and follow-ups for approval, side by side with each creator's dossier summary.

## Step 7. Send

After the user approves:

1. Send each email from `{{EMAIL_TOOL}}` as `{{SENDER}}`, one by one (never one email to many creators,
   never in copy). Use the management contact where the profile says so.
2. Log each send in `{{CREATOR_TRACKER}}`: date, contact used, status **Pitched**, follow-up date.
3. If `{{EMAIL_TOOL}}` is not connected, deliver the emails as drafts and ask the user to confirm when
   they are sent.

Replies are handled by `creator-inbox`. Send the follow-ups on their date after the user's yes, unless
the creator has replied.

---

# Part B. From yes to paid amplification

Start Part B for a creator when `{{CREATOR_TRACKER}}` shows them as **Agreed** (set by `creator-inbox`
or by the user).

## Step 8. Settle the terms

Write a terms summary per creator and fill `{{CONTRACT_TEMPLATE}}`:

- deliverables, platforms, number of posts and stories, formats
- dates: script or idea, draft, live, amplification window
- fee, payment model and payment dates (as approved)
- review rounds (default 2) and what may be changed in review (facts, labelling, brand safety; not the
  creator's voice)
- **advertising label** on every post and story
- **usage rights:** paid use on which platforms, for how long, from whose account; the codes or
  permissions needed for amplification
- exclusivity: no competing marketplace for `{{EXCLUSIVITY_MONTHS}}` months
- what happens if a post underperforms or is taken down

Send the terms to the user (and legal, if `{{CONTRACT_TEMPLATE}}` requires it) for approval before
anything goes to the creator. Status: **Contracted** once signed.

## Step 9. Brief the creator

One brief per creator, in German, at most 2 pages:

1. The campaign in 3 sentences, and the side (buyer or seller)
2. Their idea and angle, as agreed
3. The one thing viewers should take away, and the one action (with `{{TRACKED_LINK}}` or code)
4. Must-haves: advertising label, the action, Kleinanzeigen named and shown in the app, the brand
   rules that apply to creators from `{{BRAND_GUIDELINES}}`
5. Please avoid: claims about safety, prices or fees that are not in the brief; competitors; real
   users' personal details or listings without their consent
6. Freedom: their voice, their format, their humour. Give a reason for every rule, so the rules are
   easy to keep
7. Dates, deliverables, how to send drafts
8. Amplification: which content may be used as ads, and what codes or permissions to send after posting

Status: **Briefed**.

## Step 10. Review the content

For each draft:

- Advertising label present and clear
- The message and the action match the brief; nothing promised that is not true
- Kleinanzeigen shown correctly (name, app, features)
- No personal data of real buyers or sellers visible (names, faces without consent, addresses, phone
  numbers, chat contents)
- Safety: nothing that teaches risky behaviour (for example paying outside the platform's protected
  payment)
- Quality: hook in the first 2 seconds, sound, subtitles

Give feedback in one list per draft, short and specific. Ask only for changes the terms allow.
Status: **Content approved**.

## Step 11. Go live and watch

Record each post's link and live time in `{{CREATOR_TRACKER}}`. After 48–72 hours, collect organic
results: views, reach rate, engagement rate, saves and shares, comments (sentiment and questions),
link clicks or code uses. Status: **Live**.

## Step 12. Amplify the best content

1. **Pick:** rank live posts by their organic results against the creator's own median (a post at
   2 times their median is a strong signal) and by comment quality. Pick the top posts for the
   amplification budget.
2. **Collect permissions:** the creator's authorisation code for TikTok Spark Ads, or the partnership
   ad permission on Instagram and Facebook, within the agreed usage rights.
3. **Plan:** for `{{MEDIA_PARTNER}}`, one line per post: post, platform, budget, audience (buyer or
   seller side, regions, interests), duration (inside the usage-rights period), objective, tracked link.
4. **Hand over:** draft the plan as a handover for `{{MEDIA_PARTNER}}`. Do not set up ads yourself.

Status: **Amplified**.

## Step 13. Report and learn

At the end of the amplification window:

- results per creator and per post: organic and paid views, engagement, clicks, installs or listings
  (from `{{TRACKING}}`), cost per result for the paid part
- what worked: formats, hooks, angles, tiers, payment models
- update each creator in `{{CREATOR_DB}}`: results, ease of working together, fee paid, rebook yes or no
- add creative lessons to the lessons log if the team uses `creative-lessons`

Status: **Reported**.

## Tracker statuses

Shortlisted → Pitched → Replied → Negotiating → Agreed → Contracted → Briefed → Content approved →
Live → Amplified → Reported. Side exits: Declined, No reply (after the follow-up), Not a fit,
Do not contact.

## Tracker columns

Creator · Handle · Platform · Tier · Score · Campaign · Status · Contact route · Pitched on ·
Follow-up on · Payment model · Agreed fee · Shopping budget · Bonus · Deliverables · Live dates ·
Usage rights (platforms, until) · Amplification code received · Post links · Organic results ·
Paid results · Notes
