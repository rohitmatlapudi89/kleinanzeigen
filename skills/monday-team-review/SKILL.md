---
name: monday-team-review
description: Builds the marketing team's Monday review report for the week just ended, KPI scorecard against target, last week and last year, what moved and why, spend and pacing, campaigns and launches, tests and learnings, agency deliverables, risks, decisions needed and this week's priorities, from the team's data sources, project tool and last week's actions, then drafts the team post. Use whenever someone asks for the Monday report, the weekly team review, the weekly marketing update, a week-in-review, a weekly KPI or performance summary for the team or the CMO, or prep for the Monday meeting.
metadata:
  owner: Marketing team
  install: Upload this folder as a skill in Claude (Team or Enterprise plan)
  version: "1.0"
---

# Monday Team Review

Builds one report that the whole marketing team reads before the Monday meeting. It answers five
questions, in this order:

1. How did last week go against target?
2. What moved, and why?
3. Where does the work stand (campaigns, tests, agencies)?
4. What needs a decision?
5. What are this week's priorities?

The report carries last week's actions forward, so each Monday starts by checking what the team said
it would do.

## Set-up

Fill this once when installing the skill. The skill reads it every run. Anything left as a
placeholder is asked for at the start of the run.

### Sources

| Placeholder | What it is | If not connected |
|---|---|---|
| `{{KPI_SOURCE}}` | The dashboard or warehouse with the team's KPIs | Ask for an export with the KPI table below |
| `{{AD_PLATFORMS}}` | Spend and results per channel (ad platform connectors or the media agency's report) | Ask for the media agency's weekly report |
| `{{ANALYTICS}}` | Web and app analytics | Use `{{KPI_SOURCE}}` only |
| `{{BRAND_TRACKER}}` | Brand awareness and consideration, if tracked weekly | Leave the brand section out and say so |
| `{{TARGETS}}` | The sheet with weekly or monthly targets and budget per channel | Ask for it; without it, compare with last week and last year only |
| `{{PROJECT_TOOL}}` | Where campaigns and tasks are tracked (for example Asana, Jira, monday.com) | Ask each workstream owner for a 3-line update |
| `{{UPDATE_FORM}}` | Where workstream owners leave their weekly update, if the team uses one | Use `{{PROJECT_TOOL}}` |
| `{{EXPERIMENT_LOG}}` | The experiment log (from `cro-experiment-planner`) | Leave tests out and say so |
| `{{LESSONS_LOG}}` | The creative lessons log (from `creative-lessons`) | Leave creative lessons out |
| `{{ASSET_INDEX}}` | Asset indexes from `campaign-adaptation` | Use `{{PROJECT_TOOL}}` |
| `{{FILE_STORAGE}}` | Where the report and the review log are saved | Deliver the report as a file in the chat |
| `{{TEAM_CHANNEL}}` | The team's channel for the Monday post | Give the post as text to copy |
| `{{REPORT_TEMPLATE}}` | The team's own report template, if one exists | Use `references/report-template.md` |
| `{{REVIEW_LOG}}` | The running log of actions and decisions, one row per item | Create it on the first run |

### KPIs

One row per KPI the team reports. Keep it to 6–10; more is a dashboard, not a review.

| KPI | Definition | Source | Target source | Owner | Good direction | Side |
|---|---|---|---|---|---|---|
| `{{KPI_1}}` | `{{DEFINITION}}` | `{{SOURCE}}` | `{{TARGETS}}` | `{{OWNER}}` | up / down | buyer / seller / pro / all |
| `{{KPI_2}}` | | | | | | |
| `{{KPI_3}}` | | | | | | |
| `{{KPI_4}}` | | | | | | |
| `{{KPI_5}}` | | | | | | |
| `{{KPI_6}}` | | | | | | |

KPIs teams like this usually report: new listings posted, first messages sent (buyer contacts), new
and returning active users, app installs, new registrations, professional seller sign-ups or
enquiries, marketing spend, cost per new listing or install, share of traffic from paid vs organic,
brand awareness or consideration. Pick those that match the team's goals.

### Workstreams and people

| Workstream | Owner | Where their update comes from |
|---|---|---|
| `{{WORKSTREAM_1}}` (for example brand and campaigns) | `{{OWNER}}` | `{{PROJECT_TOOL}}` / `{{UPDATE_FORM}}` |
| `{{WORKSTREAM_2}}` (for example performance and media) | `{{OWNER}}` | |
| `{{WORKSTREAM_3}}` (for example CRM) | `{{OWNER}}` | |
| `{{WORKSTREAM_4}}` (for example content, SEO and themed pages) | `{{OWNER}}` | |
| `{{WORKSTREAM_5}}` (for example social and community) | `{{OWNER}}` | |
| `{{WORKSTREAM_6}}` (for example professional sellers / B2B) | `{{OWNER}}` | |

### Rules the team sets

| Setting | Default |
|---|---|
| Week | Monday 00:00 to Sunday 23:59, Europe/Berlin |
| Status colours | Green: at or above 98% of target. Amber: 90–98%. Red: below 90%. For "good direction: down" KPIs, the reverse |
| Big movement | A change of 10% or more against last week or the same week last year |
| Post to `{{TEAM_CHANNEL}}` without asking | No (`{{AUTO_POST}}`) |
| Report length | Page 1 readable in 2 minutes; detail after it |
| Language | `{{REPORT_LANGUAGE}}` (German or English) |

## Rules that hold in every run

- **Numbers come from the sources, never from memory or guesses.** If a number is missing, the cell
  says "missing" and the data notes say why.
- **Causes need evidence.** Write "likely cause" with the data that points to it, or "cause unknown:
  ask `{{OWNER}}`". Never present a guess as the reason.
- **No blame.** Write about work and numbers, not about people. A late item has an owner and a next
  step, not a culprit.
- **Fresh data is provisional.** Conversions in ad platforms and analytics keep arriving for days.
  Mark last week's numbers from those sources as "provisional" and say how much they usually change.
- **Nothing outside the team.** The report and the post stay inside the team. Never send them to
  agencies or other teams.
- **A yes before posting**, unless `{{AUTO_POST}}` is set to yes. Saving the report as a new file
  needs no yes. Editing the review log needs no yes for adding rows; changing or closing someone
  else's row needs one.

## If the run started on its own

Run every step. Write "no update received" for any workstream without an update; do not chase people.
Save the report, and post only if `{{AUTO_POST}}` is yes; otherwise save the post as a draft next to
the report.

---

## Step 1. Set the week and check the calendar

- The week under review is the last full week (Monday to Sunday) before the run.
- Comparison weeks: the week before, and the same calendar week last year (ISO week number).
- Check what makes the comparison unfair and note it in the data notes:
  - public holidays in Germany, national or in big states (a holiday in Bavaria or North
    Rhine-Westphalia moves national numbers)
  - school holidays, which differ by state
  - Easter, Christmas and other moving dates that fell in a different week last year
  - big campaign launches, TV flights, price or offer changes, product releases, outages
- Ask the user (or read `{{PROJECT_TOOL}}`) for anything else that happened, if not already known.

## Step 2. Pull the numbers

For every KPI in the set-up table, pull:

- last week's value
- last week's target (from `{{TARGETS}}`; weekly target, or monthly target split by the share of
  days or by the plan's own weekly split)
- the week before
- the same week last year
- the last 8 weeks, for the trend line
- month to date and the month's target, for pacing

Also pull **spend per channel** (from `{{AD_PLATFORMS}}`) against budget, and **results per
channel** for the main paid KPIs.

**Check the data before using it:**
- Totals per source match the dashboard's own totals.
- No KPI shows zero or a sudden step that looks like a tracking break. If one does, flag it at the top
  of the report and do not explain it as performance.
- Definitions have not changed since last week. If they have, say so.

## Step 3. Score the week

For each KPI: compute vs target (%), vs last week (%), vs last year (%), and give the status colour
from the team's rules.

Pick the **3 biggest movements** that matter: red KPIs first, then any big movement (10% or more)
against last week or last year, then the largest absolute change in a main KPI.

For each, **find the driver**. Break the movement down in this order and stop where it explains most
of the change:

1. Channel (paid search, paid social, video and TV, programmatic, organic search, direct, CRM, app)
2. Side (buyers, sellers, professional sellers)
3. Platform (app iOS, app Android, mobile web, desktop)
4. Category (top categories)
5. Region or city, if relevant

Write the driver as one sentence with numbers: "New listings −8% vs last week. 70% of the drop is
Android app; the app release on Tuesday coincides with a fall in listing completions from 61% to 54%.
Likely cause: the release. Ask: `{{OWNER}}`."

## Step 4. Collect the work updates

From `{{PROJECT_TOOL}}`, `{{UPDATE_FORM}}`, `{{EXPERIMENT_LOG}}`, `{{LESSONS_LOG}}` and
`{{ASSET_INDEX}}`, collect for each workstream:

- **Shipped last week:** launches, sends, pages, assets delivered.
- **Coming this week:** launches and deadlines in the next 7 days.
- **Status of live campaigns:** on track, at risk, late, with the reason for anything not on track.
- **Tests:** started, running, ended last week, with results of ended tests.
- **New creative lessons** added last week.
- **Agencies:** deliverables due last week (delivered or late), deliverables due this week, and what
  agencies are waiting for from the team.

Keep each item to one line. If a workstream has no update, write "no update received".

## Step 5. Check last week's actions

Open `{{REVIEW_LOG}}`. For every open action and decision from previous weeks:

- mark it **done**, **in progress** (with a new date) or **overdue** (with the owner)
- carry overdue items to the top of this week's "Decisions and actions" section

Actions open for three weeks or more are listed separately as "stuck", so the team can drop them or
give them help.

## Step 6. Find risks and decisions

**Risks:** anything that may miss a target, a launch date or a budget in the next 2–4 weeks. Each has:
what, likely effect (in KPI terms where possible), owner, next step.

Common sources: a red KPI with no clear cause, spend pacing over or under by more than 10% of the
month's budget, a late agency deliverable before a launch, a test that conflicts with a campaign, a
tracking issue.

**Decisions needed:** questions only the head of marketing or the team lead can settle. Each has the
question, the options with their numbers, a recommendation, and the deadline.

## Step 7. Write this week's priorities

For each workstream, at most 3 priorities for this week, taken from the coming-this-week list, the
risks and the open actions. Then one line for the team as a whole: the one thing that matters most
this week.

## Step 8. Write the report

Use `{{REPORT_TEMPLATE}}` if the team has one. Otherwise use `references/report-template.md`. In
short:

- **Page 1:** the week in three lines, the KPI scorecard, the three movements, decisions needed, the
  top priority.
- **Then:** spend and pacing, campaigns and launches, tests and learnings, agencies, risks, priorities
  by workstream, last week's actions.
- **Appendix:** data notes, definitions, 8-week trend charts.

Writing rules:
- Lead with the answer in every section; detail after.
- Numbers with their comparison every time ("+4% vs target", not "+4%").
- Short lines. No adjectives where a number can do the job.
- One chart per KPI at most; trend lines for 8 weeks, bars for channel splits.

## Step 9. Check the report

- Every number traces to a source; totals add up across tables.
- Every red KPI has a driver or "cause unknown: ask".
- Every risk and every action has an owner and a date.
- Provisional numbers are marked.
- Page 1 fits on one screen.

## Step 10. Deliver

1. Save the report in `{{FILE_STORAGE}}` as `Monday review – week <ISO week> <year>`.
2. Add this week's new actions and decisions to `{{REVIEW_LOG}}` (owner, due date, status open).
3. Draft the post for `{{TEAM_CHANNEL}}`:

```
Monday review, week [n]
[The week in one sentence.]
🟢 [n] 🟡 [n] 🔴 [n] KPIs
Biggest move: [one line with number and driver]
Needs a decision: [one line, or "none"]
Top priority this week: [one line]
Report: [link]
```

4. Post it if `{{AUTO_POST}}` is yes; otherwise show it and ask for a yes.
5. In chat, give the user the link, the three-line summary and anything that blocked the report
   (missing data, missing updates).
