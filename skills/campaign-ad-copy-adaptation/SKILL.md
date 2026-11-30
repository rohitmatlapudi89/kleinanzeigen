---
name: campaign-ad-copy-adaptation
description: Turns a campaign's approved copy deck into every line a channel needs, Google Search and Performance Max headlines and descriptions, YouTube and social captions, video supers and subtitles, banner and poster lines, push, email and in-app copy, within each placement's character limits, in German, with counts, variants and a proof check. Use whenever someone needs ad copy, headlines, captions, supers, subtitles, push or email lines adapted from a campaign, shorter versions of a claim or line, copy that fits character limits, or is called by campaign-adaptation with a copy job brief.
metadata:
  owner: Marketing team
  install: Upload this folder as a skill in Claude (Team or Enterprise plan)
  version: "1.0"
---

# Ad Copy Adaptation

Makes the campaign's approved words fit every placement. Approved lines are used as they are wherever
they fit. Shorter versions keep the meaning. New lines are proposals for the lead agency, never final.

Copy is done first in a campaign adaptation: supers, headlines and CTAs feed the video cuts and the
resizes.

## Connections

| Placeholder | What it is for | If not connected |
|---|---|---|
| `{{FILE_STORAGE}}` | Reading the copy deck and saving the copy sheets | Ask for uploads; deliver files for download |
| `{{SPEC_SHEET}}` | Current character limits per placement | Use the defaults below, marked "confirm with media agency" |
| `{{SEO_TOOL}}` | Keyword data for search copy | Mark search lines "keyword check" |

## Rules

- **Approved lines first.** Use the copy deck's lines word for word wherever they fit.
- **Shorten, do not rewrite.** Cut words; keep the meaning, the tone and the claim. A line with a new
  meaning, a new promise or a new joke is a proposal marked **Needs lead agency**.
- **The claim is never changed.** If it does not fit a placement, leave it out of that line and keep it
  on the visual or end card.
- **Claims must be true.** Any number, price, offer or condition comes from the brief or the package,
  with its conditions. Never invent one.
- **German first.** Write in the campaign's language, in the form of address the guidelines use (du or
  Sie), and follow the guidelines on gender-inclusive forms.

## Inputs

- the copy deck: claim, campaign lines, headlines, body copy, CTAs, legal lines
- the campaign core (idea, key message, side: buyer, seller, both) and the guidelines' tone rules
- the placements to write for, with limits
- versions (buyer or seller side, cities, categories) and number of variants
- the video script, if supers and subtitles are needed
- naming rule and target folder

## Default limits

Use `{{SPEC_SHEET}}` when available. Otherwise:

| Placement | Element | Limit (characters, spaces included) |
|---|---|---|
| Google Search (responsive search ad) | Headlines | up to 15 × 30 |
| | Descriptions | up to 4 × 90 |
| | Display path | 2 × 15 |
| Performance Max, Demand Gen | Headlines / long headline / descriptions | 30 / 90 / 90 (confirm per format) |
| Meta | Primary text | keep the message in the first 125 characters (the rest is hidden behind "more") |
| | Headline | about 40 |
| TikTok | Ad text | up to 100 |
| Video supers | Per super | 6 words or fewer, on screen long enough to read twice |
| Subtitles | Per line | 2 lines of up to 37 characters |
| Banner headline | Strip sizes / rectangles | about 25 / about 40 |
| Poster (OOH) | Headline | 7 words or fewer |
| Push | Title / body | about 40 / about 100 (what shows depends on the device) |
| Email | Subject / preview text | about 45 / about 90 |

German words run long. Check every line in the narrowest layout it will appear in, and plan line
breaks for compound words.

## Step 1. Build the copy bank

Put every approved line from the copy deck in one table:

| ID | Line | Type (claim, headline, body, CTA, legal) | Message | Side | Characters |
|---|---|---|---|---|---|

Count characters exactly (spaces included; ä, ö, ü and ß count as one). Use code to count when it is
available.

## Step 2. Write per placement

For each placement and version:

1. Pick the approved lines that fit as they are.
2. For a slot that no approved line fits, shorten the closest approved line. Record which line it came
   from.
3. Only when neither works, write a new line, mark it **Needs lead agency**, and keep it out of final
   assets until approved.

**Google Search:** cover different angles across the headlines so every combination reads well: the
claim, a buyer benefit, a seller benefit, trust and safety, the action (CTA), the brand name. Pin the
claim or brand to position 1 only if the brand requires it. Make descriptions complete sentences that
work in any order.

**Social captions:** the first line carries the message; it must work alone. Write for the platform's
tone without leaving the campaign's tone.

**Video supers and subtitles:** subtitles are the spoken words, verbatim, split at natural pauses,
timed to the voice-over. Supers come from the copy bank. Give each a time in and out against the edit
decision list.

**Variants for testing:** change one thing per variant (the angle, the CTA, or the opening words) so the
result shows what worked.

## Step 3. Proof

Check every line:

- spelling, grammar, umlauts, hyphenation
- German typography: quotation marks „…", the right dash, numbers (1.234,56 €), dates (24.12.2026)
- the form of address and the gender-inclusive form, consistent everywhere
- character count within the limit, in the narrowest layout
- every claim, number and offer matches the brief, with its conditions
- the brand name written as the guidelines write it

## Step 4. Deliver the copy sheets

One sheet per channel in the target folder, with these columns:

| Asset ID | Placement | Element | Version | Line | Characters | Limit | Source line ID | Status (Approved line / Shortened / Needs lead agency) |
|---|---|---|---|---|---|---|---|---|

Return a short report: lines written per channel, how many are approved as they are, shortened, or
need the lead agency, and the list of proposals for the agency.
