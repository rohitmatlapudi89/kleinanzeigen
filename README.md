# Kleinanzeigen Marketing Skills

Eleven Claude skills for the Kleinanzeigen marketing team. Each one takes a job the team does every
week, or every day, and turns it into a set of clear steps Claude follows the same way every time:
pull the data, do the analysis, draft the output, stop for a yes before anything leaves the team.

They are plain Markdown files. Read them, change them, add your own rules. Nothing here is a black box.

---

## The skills

### Campaigns and creative

| Skill | What it does |
|---|---|
| [`campaign-adaptation`](skills/campaign-adaptation/SKILL.md) | Takes a brand campaign's master package from the lead creative agency and breaks it down into every asset the channels need, in one named folder with an asset index and partner handovers. Runs the four skills below. |
| [`campaign-ad-copy-adaptation`](skills/campaign-ad-copy-adaptation/SKILL.md) | Fits the approved copy into every placement's character limits: search ads, captions, supers, subtitles, push, email. |
| [`campaign-video-cutdowns`](skills/campaign-video-cutdowns/SKILL.md) | Turns the master film into bumpers, 15/20/30-second cuts, vertical and square reframes and silent versions, planned as edit decision lists first. |
| [`campaign-display-resizes`](skills/campaign-display-resizes/SKILL.md) | Redesigns the key visual for every display, programmatic, social, out-of-home and performance size, by layout family. |
| [`campaign-themed-page-adaptation`](skills/campaign-themed-page-adaptation/SKILL.md) | Builds page packages for themed pages and campaign landing pages: modules, copy, SEO fields, image crops, tracking. |
| [`creative-lessons`](skills/creative-lessons/SKILL.md) | Turns recent ad performance into data-backed lessons for the creative team, checks them against the lessons log, and builds the feedback deck. |
| [`audience-focus-group`](skills/audience-focus-group/SKILL.md) | Runs a synthetic focus group of buyers, sellers, lapsed users and professional sellers to rank 2–5 variants of an ad, concept or design before launch. |

### Creators

| Skill | What it does |
|---|---|
| [`creator-campaign-outreach`](skills/creator-campaign-outreach/SKILL.md) | Runs a creator campaign from brief to paid amplification: database check, search, deep research, scored shortlist, personal pitches, terms, briefs, content review, Spark Ads and partnership ads, results. |
| [`creator-inbox`](skills/creator-inbox/SKILL.md) | Works through the creator mailbox: sorts replies from inbound pitches, updates the tracker, drafts answers, researches new creators and matches them to a campaign. |

### Conversion

| Skill | What it does |
|---|---|
| [`cro-experiment-planner`](skills/cro-experiment-planner/SKILL.md) | Finds where buyers and sellers drop off, checks past experiments, inspects the pages, ranks test ideas by effort and impact, and builds the experiment pages, mockups and A/B Test Kit. |

### Team rhythm

| Skill | What it does |
|---|---|
| [`monday-team-review`](skills/monday-team-review/SKILL.md) | Builds the Monday report: KPI scorecard, what moved and why, spend and pacing, campaigns, tests, agencies, risks, decisions needed and this week's priorities. Carries last week's actions forward. |

---

## How they fit together

```mermaid
flowchart LR
    subgraph Make
        FG[audience-focus-group] --> CA[campaign-adaptation]
        CA --> COPY[campaign-ad-copy-adaptation]
        CA --> VID[campaign-video-cutdowns]
        CA --> DISP[campaign-display-resizes]
        CA --> PAGES[campaign-themed-page-adaptation]
        CO[creator-campaign-outreach] <--> CI[creator-inbox]
    end
    subgraph Learn
        CL[creative-lessons]
        CRO[cro-experiment-planner]
    end
    CA -- live assets --> CL
    CO -- creator results --> CL
    CL -- lessons log --> FG
    CRO -- experiment log --> MTR[monday-team-review]
    CL -- lessons log --> MTR
    CA -- asset index --> MTR
```

Several skills keep a log that the next run reads: the **lessons log** (`creative-lessons`), the
**experiment log** (`cro-experiment-planner`), the **creator database and tracker** (the two creator
skills) and the **review log** (`monday-team-review`). The longer the team uses them, the better the
starting point of every run.

---

## Install

### In Claude (claude.ai and the desktop app)

Every skill is ready to upload as a ZIP file in the [`downloads`](downloads) folder.

1. Ask your Claude admin to switch on skills for your organisation, if they are not on yet.
2. Open the [`downloads`](downloads) folder above, click the skill you want, then click the
   **download** button (the arrow on the right).
3. In Claude, go to **Customize → Skills** and upload the ZIP file. Do not unzip it first.
4. Repeat for each skill you want.

Admins can also provision skills for the whole organisation, so every team member has them without
uploading anything. See Anthropic's help pages: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)
and [Provision and manage skills for your organization](https://support.claude.com/en/articles/13119606-provision-and-manage-skills-for-your-organization).

`campaign-adaptation` calls its four `campaign-` sub-skills, so install all five together.
`creator-campaign-outreach` and `creator-inbox` work best as a pair.

### In Claude Code

Copy the folders from `skills/` into `.claude/skills/` in your project, or into `~/.claude/skills/` to
have them everywhere.

---

## Set up before the first run

Every skill names the tools and files it needs as placeholders in double curly brackets, for example
`{{CREATOR_TRACKER}}` or `{{SPEC_SHEET}}`. Each placeholder has a fallback, so a skill still runs when
something is not connected yet; it asks for the missing piece or tells you what it could not do.

Replace the placeholders once, in each `SKILL.md`, with your own tools and files. The ones that come
up most:

| Placeholder | What to put there |
|---|---|
| `{{FILE_STORAGE}}` | Where outputs are saved: a Google Drive or SharePoint folder |
| `{{KPI_SOURCE}}`, `{{ANALYTICS}}`, `{{AD_PLATFORMS}}` | Your dashboards and the connectors that reach them |
| `{{TARGETS}}` | The sheet with targets and budgets |
| `{{PROJECT_TOOL}}` | Where campaigns and tasks are tracked |
| `{{TEAM_CHANNEL}}` | The team's Slack or Teams channel |
| `{{SPEC_SHEET}}` | The media agency's current spec sheet |
| `{{VIDEO_TOOL}}`, `{{DESIGN_TOOL}}` | The video and design tools Claude can reach |
| `{{CREATOR_DB}}`, `{{CREATOR_TRACKER}}`, `{{CAMPAIGN_SHEET}}` | The creator sheets |
| `{{CREATOR_TOOL}}` | A creator search and analytics tool |
| `{{EMAIL_TOOL}}`, `{{CREATOR_INBOX}}` | The mailbox or CRM for creator emails |
| `{{PAYMENT_POLICY}}`, `{{NEGOTIATION_RULES}}`, `{{RATE_CARD}}` | What may be offered to creators, and benchmarks |

The partners in `campaign-adaptation` (lead creative agency, media, themed pages, social, performance,
CRM) are in one table at the top of that skill. Keep it current.

---

## Rules every skill follows

- **A yes before anything leaves the team.** Emails, posts, uploads to ad platforms or the CMS, and
  messages to agencies are drafted and shown first. Nothing is published, boosted or paid by a skill.
- **A yes before changing what exists.** New files are created freely; existing logs, sheets and
  files are changed only after you approve the exact changes.
- **Numbers come from your data.** Missing numbers are marked missing, causes without evidence are
  marked "likely" or "unknown", and nothing is invented.
- **The idea belongs to the lead creative agency.** Adaptations change length, size and format, not
  the campaign. Anything that would change it is flagged for the agency.
- **German first.** Copy, pitches and personas are in German by default, in the brand's form of
  address. Reports follow the language you write in.

---

## Repository layout

```
downloads/           one ready-to-upload ZIP file per skill
skills/
  <skill-name>/
    SKILL.md          the skill: when to use it, the steps, the rules
    references/       detail the skill reads at a given step (criteria, templates, checklists)
```

---

## Changing a skill

- Edit the `SKILL.md` or a file in `references/`, then upload the skill again as a ZIP. To make the
  ZIP, right-click the skill's folder and choose **Compress** (Mac) or **Send to → Compressed (zipped)
  folder** (Windows). Put the new ZIP in `downloads` so everyone gets the latest version.
- Keep the header at the top of `SKILL.md` to `name`, `description` and `metadata`; Claude reads the
  `description` to decide when to use the skill, so keep it specific.
- `creator-criteria.md` exists in both creator skills. Change both copies together.
- Raise the `version` in the header when you change a skill, so everyone knows which one they have.
