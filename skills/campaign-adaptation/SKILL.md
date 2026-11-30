---
name: campaign-adaptation
description: Takes a Kleinanzeigen brand campaign's master package from the lead creative agency (films, scripts, key visuals, copy deck, guidelines) and breaks it down into every asset the channels need, video cut-downs, display and social resizes, search and social copy, themed pages, by running the campaign-video-cutdowns, campaign-display-resizes, campaign-ad-copy-adaptation and campaign-themed-page-adaptation skills, then delivers everything in one named folder with an asset index and partner handovers. Use whenever someone wants to roll out, adapt, version, cascade or "make the assets for" a campaign, needs cut-downs, resizes or channel versions of a master film or key visual, prepares deliverables for media, programmatic, Google, social, out-of-home, themed pages or performance ads, or asks what assets a campaign needs per channel.
metadata:
  owner: Marketing team
  install: Upload this folder as a skill in Claude (Team or Enterprise plan), together with its four sub-skills
  version: "1.0"
---

# Campaign Adaptation

Turns one campaign into all of its channel assets. The lead creative agency makes the idea and the
master package. This skill takes that package and produces the adaptations every channel needs, in
one folder, named and indexed, ready for review and for the partners who run the media.

It plans the work, then hands each kind of asset to a sub-skill:

| Sub-skill | Makes |
|---|---|
| `campaign-ad-copy-adaptation` | Headlines, descriptions, social captions, supers, push and email lines, in every length a placement needs |
| `campaign-video-cutdowns` | Shorter cuts and new aspect ratios of the master film: bumpers, 15 s, 20 s, vertical, silent versions with subtitles |
| `campaign-display-resizes` | Key visuals redesigned for every display, programmatic, social, out-of-home and performance size |
| `campaign-themed-page-adaptation` | Campaign landing pages and themed pages: structure, copy, SEO fields, image crops |

## Who does what

The skill works inside Kleinanzeigen's partner set-up. Keep this table current; the skill reads it to
decide who receives which handover.

| Role | Partner | What this skill gives them |
|---|---|---|
| Lead creative agency | The Goodwins | The review gallery; every point where an adaptation needs a creative decision |
| Media and programmatic (The Trade Desk, Google) | EssenceMediacom | Trafficking sheet: asset IDs, specs, click-through URLs, flight dates |
| Themed pages and magazine | Moccu | Page packages from `campaign-themed-page-adaptation` |
| Social | {{SOCIAL_PARTNER}} | Social cuts, resizes and captions |
| Performance and retargeting | {{PERFORMANCE_PARTNER}} | Performance variants and their copy |
| CRM (email, push, in-app) | {{CRM_PARTNER}} | Email, push and in-app lines and visuals |
| Brand and legal approval | {{APPROVER}} | The review gallery and the open-questions list |

**The idea belongs to the lead creative agency.** An adaptation changes length, size, format and copy
length. It never changes the idea, the claim, the tone or the look. Anything that would (a new line,
a new scene, a new visual that is not in the package) is marked **Needs lead agency** and goes to The
Goodwins before it is built.

## Connections

The tools are set per team. Replace each placeholder when the skill is installed. If a tool is not
connected, the skill uses the fallback and says so in the delivery note.

| Placeholder | What it is for | If not connected |
|---|---|---|
| `{{FILE_STORAGE}}` | Where the master package is and where the output folder goes (for example Google Drive, SharePoint, Box) | Ask for the package as uploads; deliver files for download and the review gallery as a Claude artifact |
| `{{VIDEO_TOOL}}` | Cutting and reframing video (an editing tool with a connector, or a code environment with ffmpeg) | Deliver the edit decision lists for an editor |
| `{{DESIGN_TOOL}}` | Building resizes from layered files (for example Figma, Canva, Adobe Express with a connector) | Deliver layout specs per size, and drafts where the session can render images |
| `{{CMS}}` | The system the themed pages live in | Deliver page packages as documents |
| `{{SPEC_SHEET}}` | The media agency's current spec sheet | Use each sub-skill's default specs and mark them "confirm with media agency" |
| `{{TRACKING}}` | Click-through URL and UTM rules | Leave `{{CLICK_URL}}` in the trafficking sheet |

## Rules that hold in every run

- **Nothing goes live.** Never upload to an ad platform, The Trade Desk, a social account or the CMS.
  Never publish, never send to a partner. Deliver files and drafts; people send them.
- **A yes before overwriting.** Creating the output folder and new files needs no yes. Overwriting or
  moving a file that already exists needs one.
- **Never edit the master package.** Read it; copy what you need into the output folder.
- **Rights first.** Talent, music, footage and photo rights can be limited by channel, territory,
  duration and length of cut. Check them in Step 1. An asset with unclear rights is built but marked
  **Rights to confirm** and not handed to media.
- **Mandatories on every asset.** Logo, claim and any legal line the package requires appear on every
  asset where the format allows, as the guidelines say.
- **German first.** Copy is written in the campaign's language (German unless the brief says
  otherwise), in the form of address the brand guidelines use. Proofread every word on every asset.
- **Every asset has one row in the asset index.** If it is not in the index, it is not delivered.

---

## Step 1. Read the master package

Ask where the package is (a folder in `{{FILE_STORAGE}}`, or uploads). Read everything and write a
**master inventory** (`00_Brief/master-inventory.md`):

| Type | Look for | Note for each |
|---|---|---|
| Films | Master film(s), existing versions, raw footage or selects, project files | Length, ratio, resolution, whether textless and music-only versions exist |
| Scripts and boards | Scripts, storyboards, shot lists, edit decision lists | Timecodes, voice-over, supers |
| Key visuals | Final artwork and layered source files | Layered or flat, ratios available, resolution |
| Copy | Copy deck, claim, headlines, body copy, CTAs | Approved lines, lengths |
| Guidelines | Campaign and brand guidelines | Logo use, colours, type, tone, form of address, do and don't |
| Mandatories | Legal lines, offer conditions, partner logos | Where they must appear |
| Audio | Music, voice-over, sound design, stems | Separate stems or mixed only |
| Rights | Talent, music, footage, photo usage | Channels, territory, duration, cut limits, end date |
| Media plan | Placements, flight dates, budgets per channel (if included) | — |

Then list what is **missing** and what each gap blocks, for example: "No textless master: subtitle
and super changes need a re-render by the agency", "Key visual only as flat JPG: resizes can be
cropped, not recomposed", "No vertical footage: 9:16 needs reframing, which loses the sides of
wide shots".

## Step 2. Write the campaign core

Every asset must carry the same campaign. Write one page (`00_Brief/campaign-core.md`):

- **The idea** in one sentence.
- **The claim** and the campaign line(s), exactly as approved.
- **The key message** and what the audience should do (buyer side, seller side, both).
- **Hero moments:** the 3–5 shots or visuals that carry the idea, with timecodes or file names.
  These are what a 6-second cut or a small banner keeps.
- **Mandatories:** logo, claim, legal lines, end card.
- **Tone and look:** five rules from the guidelines (for example colour use, type, how people are
  shown, humour).
- **Do not:** what the guidelines forbid.

Show it to the user: "Is this the campaign as the agency means it?" Correct it before going on.
This page is the test for every asset in Step 7.

## Step 3. Ask what to make

Ask in **one message**. Show the channel menu below with the formats each usually needs, and ask the
user to tick what they want. Do not start planning until this is answered.

**Channel menu**

| Channel | Usual adaptations | Sub-skills |
|---|---|---|
| TV and connected TV (The Trade Desk) | 30 s, 20 s, 15 s cuts; 16:9 | campaign-video-cutdowns |
| YouTube and online video (Google) | 6 s bumper, 15 s, 20 s, longer skippable; 16:9, 9:16 (Shorts), 1:1 | campaign-video-cutdowns, campaign-ad-copy-adaptation |
| Programmatic display and video (The Trade Desk) | Standard display sizes, online video cuts | campaign-display-resizes, campaign-video-cutdowns |
| Google Search, Demand Gen, Performance Max | Headlines and descriptions; image sets in several ratios; video cuts | campaign-ad-copy-adaptation, campaign-display-resizes, campaign-video-cutdowns |
| Social (Meta, TikTok, Pinterest, others) | 9:16, 4:5, 1:1 video cuts and statics; captions | campaign-video-cutdowns, campaign-display-resizes, campaign-ad-copy-adaptation |
| Out-of-home and digital out-of-home | Poster formats, screen formats, short loops | campaign-display-resizes, campaign-video-cutdowns |
| Themed pages and magazine | Campaign landing page, themed pages, teasers | campaign-themed-page-adaptation, campaign-display-resizes |
| Performance and retargeting | Variant sets per audience, category or city | campaign-display-resizes, campaign-ad-copy-adaptation |
| CRM (email, push, in-app) | Email headers, push lines, in-app banners | campaign-ad-copy-adaptation, campaign-display-resizes |
| Professional sellers (B2B) | LinkedIn and trade formats | all, as needed |

**Questions**

1. Which channels and placements? (tick from the menu, or "follow the media plan" if one is in the package)
2. Versions: buyer side, seller side, categories, cities or regions? Each version multiplies the assets.
3. How many variants per placement for testing? Default: 1 (2–3 for performance and social).
4. Languages? Default: German only.
5. Flight dates and the deadline for delivery?
6. Who approves (brand, legal, lead agency) and in which order?
7. Where should the output folder go? Default: next to the master package in `{{FILE_STORAGE}}`.
8. Is there a current spec sheet from the media agency? Default: the sub-skills' default specs,
   marked "confirm with media agency".

## Step 4. Build the adaptation plan

Make the plan as a sheet (`00_Brief/adaptation-plan`): **one row per asset to deliver**.

| Column | Example |
|---|---|
| Asset ID | KA_Brand26_YT_Bumper_06s_16x9_Seller_DE (see naming in Step 5) |
| Channel / placement | YouTube, bumper |
| Format | Video, 6 s, 16:9 |
| Version | Seller side |
| Source | Master film 30 s, hero moments 2 and 4 |
| Spec | Length, ratio, resolution, file size, safe zones (from `{{SPEC_SHEET}}` or sub-skill default) |
| Copy | Supers and CTA from campaign-ad-copy-adaptation |
| Sub-skill | campaign-video-cutdowns |
| Flags | Needs lead agency / Rights to confirm / Source missing |
| Partner | EssenceMediacom |
| Due | date |
| Status | Planned |

Under the table, give:

- **Totals:** assets per channel and per sub-skill.
- **Flags:** every row the master cannot support as it is, and what it needs (a re-render, a vertical
  shoot, a decision from The Goodwins).
- **Order of work:** copy first, because supers, headlines and CTAs feed the cuts and the resizes;
  then video and visuals in parallel; then themed pages, which use both.

Stop and wait for the user's go. Change the plan as they ask.

## Step 5. Set up the folder and the names

Create the output folder in `{{FILE_STORAGE}}`:

```
<Campaign> – Adaptations – <YYYY-MM-DD>/
  00_Brief/          master-inventory, campaign-core, adaptation-plan, open-questions
  01_Copy/           copy decks per channel
  02_Video/          one folder per channel, then per cut
  03_Display/        programmatic and Google display
  04_Social/         one folder per platform
  05_OOH/            out-of-home and digital out-of-home
  06_Themed pages/   one folder per page
  07_Performance/    variant sets
  08_CRM/            email, push, in-app
  09_Review/         review gallery, QA report, feedback log
  10_Handover/       trafficking sheet and one note per partner
  Asset index        (sheet)
```

Leave out folders for channels not in the plan.

**File names:** `KA_<Campaign>_<Channel>_<Format>_<Size or length>_<Ratio>_<Version>_<Language>_v<n>`

Example: `KA_Brand26_YT_Bumper_06s_16x9_Seller_DE_v1.mp4`

Use short, fixed codes and list them at the top of the asset index (YT, TTD, GADS, META, TT, PIN,
OOH, DOOH, WEB, CRM). If the team already has a naming convention, use theirs.

**Asset index:** one row per file with asset ID, file name, folder link, channel, placement, format,
size or length, version, language, copy used, source, status (Draft / In review / Approved / Rights to
confirm), and reviewer notes.

## Step 6. Run the sub-skills

For each sub-skill, write a **job brief** and hand it over. The job brief contains:

- the campaign core (Step 2)
- the rows of the adaptation plan for that sub-skill, with specs
- the source files and their locations
- the naming rule and the target folder
- the copy from `campaign-ad-copy-adaptation` (for video and visuals)
- the flags that apply

Run them in the order from Step 4. Where sub-agents are available, run video, display and themed pages
in parallel once copy is done. Where they are not, run them one after another.

Each sub-skill returns its files and a short report: what it made, what it could not make and why.
Update the asset index from each report.

## Step 7. Check every asset

Check each asset against four lists. Record pass or fail per asset in `09_Review/qa-report`.

**Spec**
- Dimensions, length, ratio, frame rate, file type and file size match the spec.
- Text and logo inside the safe zone of the placement.

**Campaign**
- Carries the idea and at least one hero moment from the campaign core.
- Claim and campaign line exactly as approved; nothing reworded without a "Needs lead agency" flag.
- Look and tone follow the five rules in the campaign core.

**Mandatories and rights**
- Logo, end card and legal lines present where required.
- Rights allow this channel, territory, length and flight dates.

**Language and access**
- Every word proofread: spelling, umlauts, hyphenation in narrow layouts, the brand's form of address.
- Videos for sound-off placements have burned-in subtitles.
- Text contrast is readable on the background.

Fix what fails. What cannot be fixed without a creative decision goes to the open-questions list
with the asset ID.

## Step 8. Review with the team

Build a **review gallery**: one page showing every asset as a thumbnail (videos as poster frame with
length), grouped by channel, with its asset ID, spec, copy and status. Save it in `09_Review/`
and, in a chat without file storage, publish it as a Claude artifact so reviewers can open it.

Ask the user who should review (brand, legal, The Goodwins) and draft the review request (do not send
it). When feedback comes back, log each comment in `09_Review/feedback-log` with the asset ID, change
the assets, and raise the version number (`v2`). Repeat until approved.

## Step 9. Deliver and hand over

1. Set approved assets to **Approved** in the asset index.
2. Write the **trafficking sheet** (`10_Handover/trafficking`) for the media partners: asset ID, file
   name, link, placement, spec, flight dates, click-through URL (`{{CLICK_URL}}` with the tracking
   rules from `{{TRACKING}}`), and notes.
3. Write **one handover note per partner** from the "Who does what" table: which assets are theirs,
   where they are, what is still open. Draft only; do not send.
4. Give the user the delivery summary in chat: the folder link, the asset index link, the review
   gallery link, counts by channel and status, and the open questions.

---

## Edge cases

| Situation | What to do |
|---|---|
| The package has no media plan | Ask the user to pick from the channel menu; suggest the usual set for a brand launch: TV/CTV, YouTube, programmatic, social, out-of-home |
| A placement needs a length the film cannot carry (a 6 s cut of a story film) | Build it around one hero moment plus claim and logo; mark it for the lead agency to approve |
| Only flat key visuals, no layered files | Crop and extend background where possible; mark recomposed sizes "Source missing" and ask the agency for layered files |
| The user wants a new line or scene | Draft it as a proposal, flagged "Needs lead agency"; do not build it into final assets until approved |
| Rights end before the flight ends | Mark affected assets "Rights to confirm" and put the end date in the handover note |
| Several cities or categories | Build one master version first, get it approved, then make the versions from it |
| A run is interrupted | Read the asset index and the adaptation plan; continue with rows not yet "Draft" or later |
