---
name: creative-lessons
description: Turns recent ad performance into structured, data-backed creative lessons for the design team, checks them against the team's lessons log, and builds the feedback deck. Use whenever someone asks what worked or did not work in recent creatives, wants performance feedback for the creative or design team, is preparing round 2 of a campaign or a new creative brief, wants to update the creative lessons log, or asks for a creative performance review, creative learnings, hook analysis or ad creative report, even if they do not say "lessons".
metadata:
  owner: Marketing team
  install: Upload this folder as a skill in Claude (Team or Enterprise plan)
  version: "1.0"
---

# Creative Lessons

## What this skill does

It closes the loop between the marketers who run the ads and the creative team who make them.
Today the brief goes one way (marketing to design) and the feedback rarely comes back, or comes
back as loose comments. This skill:

1. Agrees the scope with the person who runs it.
2. Pulls performance data and the creatives themselves for the chosen channels and dates.
3. Breaks every creative into its attributes (format, hook, message, CTA and more).
4. Finds the patterns the data supports: what works and what does not.
5. Checks each lesson against the team's lessons log and resolves clashes.
6. Builds a deck for the design team: overview, one slide per lesson, summary, data appendix.
7. Collects the creative team's feedback and writes the agreed lessons to the log.

The output is a set of **instructions a designer can act on in the next round**, each backed by
numbers, not a performance report.

## Rules that hold in every run

- **Read only in ad platforms.** Never change a campaign, ad, budget or creative in any ad account.
- **A yes before editing an existing file.** Creating a new file (a new lessons log, the deck, a
  data sheet) needs no yes. Changing the existing lessons log, or any existing sheet, needs the
  user's yes on the exact changes, shown first.
- **Nothing is sent outside the team without a yes.** Draft messages to the creative team or an
  agency; do not send them.
- **Every lesson shows its evidence.** No lesson without the numbers, the number of creatives and
  the spend behind it. If the data does not support a lesson, call it a hypothesis to test.
- **Compare like with like.** Never compare creatives across different objectives (an awareness
  ad judged on cost per conversion is a wrong lesson), and keep channels apart unless a pattern
  holds in each channel on its own.
- **Say what you could not see.** Missing assets, missing metrics and data that does not
  reconcile go in the overview and the appendix, not hidden.
- **Language.** Write in the language the user writes in. Keep metric names in English
  (CTR, CPA) unless the team's template uses others.

## If the run started on its own

When no one is there to answer (a scheduled run or one started by another tool):
use the defaults in Step 1, state every default on the overview slide, run Steps 2 to 6 in full,
and for Step 5 **draft** the log changes as a separate file instead of editing the log.
Stop before Step 7.

---

## Step 1. Agree the scope

Ask everything in **one message**, as a short numbered list, with the default shown for each
question so the user can answer "defaults are fine". Do not ask for anything you can find in the
data yourself.

| # | Question | Default if not answered |
|---|---|---|
| 1 | Which channels? (for example Meta, TikTok, YouTube, Google Demand Gen or Performance Max, Pinterest) | Every channel with per-ad data you can reach |
| 2 | Which dates? | The last 30 days. Fewer than 14 days rarely gives enough data: say so if asked for less |
| 3 | What was each campaign meant to do, and which metric shows it? (for example app installs, new listings posted, first message to a seller, registrations, reach) | Read it from the campaign objective in the platform; ask if it is not clear |
| 4 | Include or leave out any campaigns? (tests, always-on, brand, retargeting) | Include all with spend in the period |
| 5 | Who reads the lessons? (in-house design team, an agency, both) | The in-house creative team |
| 6 | Where is the lessons log, if one exists? | None: create a new one in Step 5 |
| 7 | Is there an approved deck template or format for creative feedback? | None: use the default format in Step 6 |
| 8 | What is the next brief or round about, if known? | Not known: rank lessons by evidence only |
| 9 | Change any analysis threshold? (see Step 4) | Use the defaults |

**Why question 3 matters most:** a lesson is only true for the objective it was measured against.
A video that wins on reach may lose on new listings. Write down one **primary metric** per
campaign objective and use only that to call a winner.

**Why question 8 matters:** lessons that touch the next brief go first in the deck.

Write the agreed scope as a short block and show it before Step 2:

```
Scope
Channels: Meta, TikTok
Dates: 1–30 Nov 2026
Objectives and primary metrics: App installs → cost per install; Seller acquisition → cost per first listing
Excluded: brand awareness campaign "Winter-Brand" (no conversion goal)
Readers: in-house creative team
Lessons log: [link] / none
Deck format: default
Next brief: Q1 seller campaign
Thresholds: default
```

---

## Step 2. Fetch the data and the creatives

### 2.1 Where to get it, in this order

1. A connected ad-platform tool in Claude (a connector or integration for Meta, Google, TikTok and
   so on), or a reporting tool the team has connected (for example a data connector or a
   reporting sheet).
2. An export the user uploads (CSV or spreadsheet), one per channel.
3. If neither exists, stop and tell the user exactly which export to download, with the column
   list below. Do not guess numbers.

### 2.2 Fields to collect, per ad (one row per ad, totalled over the period)

**Identity:** channel, campaign name and ID, ad set or ad group, ad name and ID, creative ID,
start and end date, objective.

**Delivery and cost:** spend, currency, impressions, reach, frequency, placement (where available).

**Clicks:** clicks (all), link clicks or outbound clicks, landing page views if tracked.

**Results:** the primary metric for the objective (conversions, installs, listings, leads),
and its attribution setting (for example 7-day click, 1-day view).

**Video, if the ad is a video:** video plays at 2 or 3 seconds (the platform's own first-view
metric), plays at 25, 50, 75 and 100 percent, ThruPlays or the platform's equivalent, average
watch time, video length.

**The creative itself:** the image or video file, or a thumbnail and a link to the video; primary
text; headline; description; CTA button; landing URL; any on-screen text.

If daily rows are available, also fetch spend, impressions, clicks and results **per ad per day**:
you need them for the fatigue check in Step 4.6.

### 2.3 Check the data before using it

Run these checks and write the results in a **data notes** list (it goes in the appendix):

- **Totals reconcile.** Spend and results summed across ads match the channel total for the period
  within 2 percent. If not, find the gap (paused ads, deleted ads, date mismatch) and note it.
- **One currency.** Convert if needed and say which rate and date.
- **One attribution setting per channel.** If campaigns use different settings, note it and do not
  compare their results directly.
- **Same creative, many ads.** When one creative runs in several ads or ad sets, keep the ad-level
  rows for the appendix but analyse at **creative level** (sum spend, impressions, results across
  its ads). Otherwise one creative counts as several and inflates a pattern.
- **Missing assets.** List each creative you could not see. You cannot code what you cannot see.
- **Tiny ads.** Ads below the minimum impressions in Step 4.2 stay in the appendix but are left
  out of pattern finding.

---

## Step 3. Break each creative into its attributes

Code every creative against the attribute list in `references/attribute-taxonomy.md`. Read that
file now. It gives each attribute, its allowed values and how to decide.

How to code:

1. **Code from the creative itself**, not from the ad name. Ad names are often wrong or out of date.
   Use the name only to confirm.
2. **Videos:** look at the first frames (the hook), the middle and the end card. If you cannot see
   the video, use the thumbnail, on-screen text and any transcript, and mark the attributes you
   could not check as `unclear`. Never guess a hook.
3. **One value per attribute** where the taxonomy says so; use `mixed` only where it allows it.
4. **Use `unclear` freely.** A wrong code is worse than a missing one: it creates false patterns.
5. Put the result in one table: one row per creative, one column per attribute, plus the
   performance columns from Step 2.

**Checkpoint.** Show the user 5 coded creatives (a mix of formats) and the attribute list. Ask:
"Is this how your team would describe these? Correct anything that is off." Apply corrections to
every creative, not only the 5, then continue. Skip this checkpoint in a run that started on its own.

**Why:** the coding is the base of every lesson. Ten minutes of checking here saves a deck full of
lessons built on a misread hook.

---

## Step 4. Find what works and what does not

Read `references/analysis-method.md` now. It holds the metric definitions, the thresholds and a
worked example. In summary:

### 4.1 Use the right metric for each stage

| Stage | Question | Metric |
|---|---|---|
| Stop | Did people stop scrolling? | Hook rate = first-view video plays ÷ impressions (video only) |
| Watch | Did they keep watching? | Hold rate = ThruPlays (or 50% plays) ÷ first-view plays |
| Click | Did they act on the ad? | Link CTR = link clicks ÷ impressions |
| Convert | Did the click lead to the result? | Conversion rate = results ÷ link clicks |
| Pay | What did one result cost? | Cost per result = spend ÷ results |

A creative can win at one stage and lose at another. Say which stage a lesson is about.
A hook lesson uses hook rate; a message lesson usually uses CTR and cost per result.

### 4.2 Default thresholds (change them only if the user asked in Step 1)

- At least **3 creatives** in each group being compared.
- At least **5,000 impressions** per creative for stop, watch and click metrics.
- At least **30 results** in each group for any claim about cost per result or conversion rate.
- A difference of at least **20 percent** (relative) between groups.

### 4.3 Compare attribute values

For each attribute, inside one channel and one objective at a time:

1. Group the creatives by attribute value (for example hook type = person to camera vs text only).
2. For each group, compute: number of creatives, spend, impressions, results, the **pooled** metric
   (sum of the top ÷ sum of the bottom across the group) and the **median** of the creative-level
   metric.
3. Keep a comparison only when it passes every threshold in 4.2 **and** the pooled metric and the
   median point the same way.

### 4.4 Test every candidate lesson before you keep it

- **One-creative test.** Remove the single best creative in the winning group. If the difference
  falls below 20 percent, the "pattern" is one creative. Report it as a creative to study, not a lesson.
- **Mix test.** Check whether the groups differ in something else: placement, audience
  (prospecting vs retargeting), campaign, dates, spend level. If videos ran mostly in retargeting
  and statics in prospecting, the comparison measures the audience, not the format. Compare inside
  the matching slice, or drop the lesson.
- **Spend test.** Ad platforms give more money to the ads their system prefers. A creative with
  little spend was not really tested. Say so where it matters.
- **Repeat test.** Does the pattern hold in more than one campaign? In more than one channel?

### 4.5 Rate the confidence of each lesson

| Rating | Meaning |
|---|---|
| **Strong** | Passes every test in 4.2 and 4.4 and holds in 2 or more campaigns |
| **Medium** | Passes every test but appears in one campaign only |
| **To test** | Points one way but misses a threshold. Not a lesson yet: a hypothesis for the next round |

### 4.6 Check fatigue (only with daily data)

For creatives that ran 14 days or more: compare link CTR in the first 7 days with the last 7 days,
alongside frequency. A drop of 25 percent or more while frequency rises suggests fatigue. A pattern
across creatives (for example "statics tire after about 10 days on Meta") is a lesson about
refresh timing.

### 4.7 Write each lesson as an instruction

Each lesson has these parts, always:

```
Lesson [n]: [Do / Avoid] [specific creative instruction]
Stage: Stop / Watch / Click / Convert / Pay
Evidence: [metric] [value A] vs [value B] ([+/- x%]); [n] vs [n] creatives; [spend] vs [spend]; [campaigns]
Confidence: Strong / Medium / To test
Applies to: [channel], [format], [objective], [audience if relevant]
Best example: [creative ID + thumbnail]   Weakest example: [creative ID + thumbnail]
Try next: [one concrete idea for the next round]
```

Example:

```
Lesson 2: Do show a real item in a hand within the first second of a TikTok video.
Stage: Stop
Evidence: hook rate 31% vs 19% (+63%); 7 vs 9 creatives; €18,400 vs €21,100; 3 campaigns
Confidence: Strong
Applies to: TikTok, video, app installs, prospecting
Best example: TT-0412   Weakest example: TT-0388
Try next: test the same opening with a seller's voice-over instead of music
```

Write "Do show a real item in a hand", not "Product-in-hand hooks over-index on thumbstop".
The reader is a designer, not an analyst.

**How many lessons:** 3 to 8 main lessons. Rank them by confidence first, then by relevance to the
next brief (Step 1, question 8), then by spend affected. Lessons rated "To test" go in a separate
list, not among the main lessons.

**Include what does not work.** "Avoid" lessons are as useful as "Do" lessons and are more often
missing.

If a channel has fewer than 6 creatives that pass the minimums, do not look for patterns in it.
Give a short note per creative instead and say why.

---

## Step 5. Check the lessons against the lessons log

### 5.1 Find or create the log

- If the user named a log in Step 1, read it.
- If there is none, create a new one with the columns in `references/lessons-log.md` and add every
  Strong and Medium lesson. No yes needed: it is a new file. Then go to Step 6.

### 5.2 Match each new lesson to the log

For each new lesson, find log entries with the **same attribute** and an **overlapping scope**
(channel, format, objective, audience). Then sort it into one of four outcomes:

| Outcome | What it means | What to do in the log |
|---|---|---|
| **Confirms** | Same direction, same scope | Update "Last confirmed" and evidence; raise confidence if now in 2+ campaigns |
| **New** | No matching entry | Add as a new entry |
| **Refines** | Same direction, but the new data shows it holds only in a narrower (or wider) scope | Change the scope; keep the ID |
| **Clashes** | Opposite direction, overlapping scope | Resolve with 5.3 |

### 5.3 Resolve a clash, in this order

1. **Is the scope really the same?** Check channel, format, objective, audience, season and
   category. If they differ, both lessons can be true: narrow each one's scope and keep both.
2. **Which evidence is stronger?** Compare the number of creatives, spend, results and confidence
   rating. Clearly stronger evidence wins.
3. **Which is newer?** If the evidence is about equal, the newer lesson wins: platforms and audience
   habits change. The old entry becomes "Superseded by [ID]". Never delete it.
4. **Still unclear?** Mark both "Contested" and add a head-to-head test to the "To test" list for the
   next round, so the next run can settle it.

### 5.4 Show the changes and get a yes

Show the proposed log changes as one table: ID, outcome, old text, new text, reason. Ask for a yes.
Apply only what the user approves. If the run started on its own, save this table as a new file
("Proposed log changes, [date]") and do not edit the log.

---

## Step 6. Build the deck for the design team

### 6.1 Use the approved format if one exists

If the team has an approved template or format (Step 1, question 7), use it exactly and map the
content into it. Say in one line what did not fit.

### 6.2 Otherwise use this default format

Read `references/deck-format.md` for the slide-by-slide layout. In short:

1. **Overview** (1 slide): scope (channels, dates, campaigns, spend, number of creatives), the
   lessons in one line each, how to read the confidence ratings, and anything you could not see.
2. **Main lessons** (one slide each): the lesson as a headline instruction, one simple chart
   (group A vs group B on the lesson's metric), best and weakest example side by side, evidence,
   confidence, scope, "Try next", and the log outcome (New / Confirms / Refines / Clash resolved).
3. **Summary** (1 slide): a table of all lessons, plus the "To test" list as ideas for the next round.
4. **Appendix** (as many slides as needed): creative-level table (attributes + metrics), the
   attribute comparison tables, data notes, metric definitions, thresholds used.

### 6.3 Make the file

- Make the deck in the format the team uses: a PowerPoint file, or Google Slides if it is connected.
  If unsure, make a PowerPoint file; it opens in both.
- Name it: `Creative lessons – [channels] – [start date]–[end date]`.
- Show creatives as images, never as IDs alone. Designers remember what they saw.
- One message per slide. If a slide needs a second chart, it is two lessons.
- Keep the appendix tables complete. They are what makes the lessons trustworthy.

---

## Step 7. Share for feedback and close the loop

1. **Draft** a short message to the creative team (do not send it). It says: what the deck covers,
   the 2 or 3 lessons that matter most for the next brief, and three questions:
   - Which lesson do you disagree with, and why?
   - What context did the data miss (production limits, brand rules, a creative that ran late)?
   - What do you want us to test next round?
2. When feedback comes back, update the lessons: change wording, narrow scopes, or move a lesson to
   "To test" if the team gives a good reason the data cannot see. Note the source as
   "Creative team feedback, [date]" in the log.
3. Show the final log changes and get a yes before editing the log (Step 5.4).
4. End with a short handover: the deck link, the log link, the "To test" list, and the data that
   was missing, so the next run is better.

---

## Edge cases

| Situation | What to do |
|---|---|
| Only one or two creatives in a channel | No patterns. Short notes per creative, and say how many creatives a pattern needs |
| Objectives mixed inside one campaign | Split by ad set objective; if impossible, analyse stop and click metrics only |
| No conversion tracking (brand campaigns) | Use stop, watch and click metrics; say that the lessons are about attention, not results |
| Video files not reachable | Code from thumbnail and text; mark hook attributes `unclear`; list the videos in data notes |
| The same creative in several languages or cities | Treat the language or city as an attribute; compare inside it |
| The user asks for "all channels, last year" | Warn that older creatives reflect older platform behaviour; offer a recent window plus a separate long-term view |
| A lesson contradicts brand guidelines | Keep the data, flag the conflict on the slide, and leave the call to the team |

## Files in this skill

- `references/attribute-taxonomy.md`: every creative attribute, its values and how to code it. Read in Step 3.
- `references/analysis-method.md`: metric definitions, thresholds and a worked example. Read in Step 4.
- `references/lessons-log.md`: the log's columns, statuses and an example row. Read in Step 5.
- `references/deck-format.md`: the default slide-by-slide layout. Read in Step 6 when no template exists.
