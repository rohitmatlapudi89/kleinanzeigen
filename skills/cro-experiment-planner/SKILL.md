---
name: cro-experiment-planner
description: Finds where users drop off, reviews past experiments, inspects the pages, and proposes several A/B test candidates per page for the CRO manager to shortlist, then builds an experiment page and before-and-after mockup for every shortlisted test and an A/B Test Kit with a running plan for tests that share a page. Use whenever someone asks for new A/B test or experiment ideas, wants to improve conversion on a page, page type, funnel or category, asks why a funnel step leaks, wants a CRO or CX backlog or test roadmap, wants to prioritise experiments by effort and impact, or needs an experiment brief or test plan, even if they do not say "CRO".
metadata:
  owner: Marketing team
  install: Upload this folder as a skill in Claude (Team or Enterprise plan)
  version: "1.1"
---

# CRO Experiment Planner

## What this skill does

It gives a CRO manager a structured way to find and launch the next experiments. Ideas today come
from gut feel, a competitor's site or a case study that may not transfer. This skill starts from the
team's own data, checks what was already tried, looks at the real pages, and only then proposes tests.
Ideas from outside are used as inspiration, never as proof.

**The skill's main output is a set of test candidates the CRO manager shortlists.** A page usually
has several things worth testing, so the skill proposes several tests per page, and the CRO manager
picks which ones go ahead. The skill never picks for them.

Two parts, with the CRO manager's shortlist in between:

- **Part A, find and propose** (Steps 1–8): data → past experiments → drop-offs → pages to work on →
  page capture → page analysis → test candidates, several per page, for the CRO manager to shortlist.
- **Part B, build the shortlisted tests** (Steps 9–11), only for the tests the CRO manager picked:
  one experiment page and one mockup per test → A/B Test Kit with a running plan for tests that share
  a page → experiment log.

## Rules that hold in every run

- **Read only.** Never change the website, the app, the A/B testing tool, tag manager or analytics
  settings. Never start, stop or edit a live test.
- **A yes before editing an existing file.** New files (the shortlist, experiment pages, mockups, the
  kit) need no yes. Adding rows to the existing experiment log needs a yes on the exact rows.
- **Nothing goes outside the team without a yes.** Draft messages to designers, developers or
  agencies; do not send them.
- **Every idea traces to evidence.** Each hypothesis names the data point, page observation or past
  result it rests on. An idea with no evidence is labelled "Opinion" and ranked last.
- **What worked elsewhere is not proof.** Public case studies and other sites are inspiration. Say
  why an outside result may not transfer (different users, category, device mix, traffic source).
- **No logging in with credentials.** For pages behind a login, ask the user for screenshots.
- **No personal data in outputs.** Use aggregates. Do not copy user names, messages, listing owners'
  details or email addresses from pages or tools into any output; blur or crop them in screenshots.
- **Language.** Write in the language the user writes in.

## If the run started on its own

When no one is there to answer: treat the run as "free to run" with the defaults in Step 1, do
Steps 1–8, save the test candidates as a new file, and stop. Part B never starts without the CRO
manager's shortlist.

---

# Part A. Find and rank

## Step 1. Agree the scope

Ask in **one message**, as a numbered list, with defaults shown so the user can answer "defaults are fine".

| # | Question | Default if not answered |
|---|---|---|
| 1 | Any focus areas (a funnel, page type, category, device, audience), or free to run? | Free to run |
| 2 | Web, app or both? | Web (mobile and desktop) |
| 3 | Which conversions count? Name the primary one per funnel (for example: buyer sends a first message to a seller; seller publishes a listing; registration) | Ask: this cannot be defaulted |
| 4 | Where are the reports? (analytics tool, dashboard, exported sheets) | The connected analytics tool, if any; otherwise ask for exports |
| 5 | Where is the log of past experiments? | None: start a new one in Step 11 |
| 6 | Which A/B testing tool, and what can it change? (copy and layout only, or flows too) | Unknown: mark effort as an estimate |
| 7 | Any tests running now or planned? Any pages that must not be touched (legal, trust and safety, a release freeze)? | None known: check the log |
| 8 | Dates to analyse? | Last 28 days vs the 28 days before |
| 9 | How many test candidates do you want to review? | 8–12 in total, at least 3 per page worked on |

Write the agreed scope as a short block and show it before Step 2.

---

## Step 2. Read the conversion data

### 2.1 Get the data

In this order: a connected analytics or dashboard tool → exports the user uploads → if neither
exists, stop and list the exact reports needed (2.2). Do not estimate numbers.

### 2.2 Build the funnel by page type

Map the site into page types first, then build each funnel step by step. A two-sided marketplace has
at least two funnels. The page types below are the standard ones; adjust them to the team's own definitions.

| Funnel | Steps |
|---|---|
| Buyer | Entry (home, category, city page, search result from a search engine) → search results or category list → listing detail page → action (message the seller, save to watchlist, buy with payment and shipping) → message sent / purchase completed |
| Seller | Entry → "post a listing" start → category chosen → photos added → details and price → published → first message received |
| Account | Login or registration start → completed |
| Professional seller | Professional info pages → enquiry or sign-up |

For each step collect: users or sessions, step conversion rate (to the next step), exit rate,
and, if available, errors, time on step, and behaviour signals (rage clicks, dead clicks,
scroll depth) from a session-analytics tool.

### 2.3 Cut it by segment

Repeat the funnel by: **device** (mobile web, desktop, app), **traffic source** (search, paid, direct,
social, email/push), **category** (the top categories by traffic), **new vs returning**, and
**logged in vs logged out**. Only keep a cut if each segment has enough volume to read (default:
1,000 users on the step in the period).

### 2.4 Compare periods

Compare with the previous period and the same period last year if available. Flag any step whose
conversion moved by 10 percent or more (relative). Before calling it friction, check for tracking
changes, releases and seasonality, and ask the user if unsure.

---

## Step 3. Read the past experiments

Read the experiment log. For each past test note: page, change, hypothesis, result (win / loss /
flat / stopped), effect size, dates, segment results, and any learning written down.

Build three short lists:

- **Don't repeat**: tested and lost or flat, on the same page and audience. An idea here needs a
  clear reason why this time is different.
- **Build on**: won, or won in one segment. Extend it to other pages, categories or devices.
- **Running or planned**: tests that would collide with a new one on the same page or audience.

If there is no log, say so and ask the user for the tests they remember from the last 12 months.

---

## Step 4. Find the friction and size it

### 4.1 Find the leaks

A leak is a step whose conversion is low **compared with something**: another device, another
category, another traffic source, the previous period, or a similar step elsewhere in the funnel.
"Low" with no comparison is not a finding.

### 4.2 Size each leak

For each leak, compute the opportunity:

```
Extra conversions per week = users on the step per week × (comparison rate − current rate) × downstream rate to the primary conversion
```

Example: 120,000 mobile users per week reach the listing detail page; 6.0% send a
message on mobile vs 8.0% on desktop; message is the primary conversion (downstream rate 1).
Closing a quarter of the gap: 120,000 × (0.02 × 0.25) = **600 extra messages a week**.

Use "closing a quarter of the gap" as the default assumption and say so. Nobody closes all of it.

### 4.3 Check in with the user

Show the top 5–8 leaks, sized, as a short table (step, segment, current rate, comparison, weekly
opportunity, evidence). Ask: "Are these the right areas, or do you want to focus elsewhere? Is there
anything here we already know the reason for?" Use the answer to set the shortlist. In a run that
started on its own, continue with the top leaks.

---

## Step 5. Shortlist the pages

Pick 3 to 5 pages or page types to work on. Score each candidate:

| Criterion | Question |
|---|---|
| Size | How large is the weekly opportunity from Step 4? |
| Testability | Is there enough traffic to run a test in 4 weeks or less? (Step 8 formula) |
| Free to test | No running test, no freeze, no "don't touch" rule? |
| Fit | Does it match the focus areas from Step 1? |
| Fresh | Not on the "don't repeat" list without a new reason? |

Drop any page that fails "Free to test". Say which pages were dropped and why.

A page is a place to look for tests, not one test. Expect several test candidates per page in Step 8.

---

## Step 6. Capture the pages

For each shortlisted page, capture what the user actually sees:

- **Devices:** mobile (390 px wide) and desktop (1440 px wide). The app if it is in scope (the user
  provides screenshots).
- **Views:** above the fold, full page, and key states: empty results, error messages, filters open,
  form validation, logged out vs logged in (logged in from the user's screenshots only).
- **Two or three examples per page type**, from different categories (for example a furniture listing,
  a car listing, a fashion listing), because templates behave differently with different content.

How: use a browser tool if one is connected to Claude (for example Claude in Chrome) to open the
public pages and take screenshots. If none is connected, ask the user to upload screenshots and list
exactly which ones.

Record for each screenshot: URL, device and width, date and time, state, and whether a test variant
might be showing (some pages show different versions to different users). Crop or blur personal data.

**Cookie and consent layers:** decline optional cookies (use the privacy settings, never "accept
all"). Record what the layer covers on a first visit; that is a finding for Step 7.

**List what each page already does.** Before Step 7, write a short inventory per page: the main
action and where it sits (for example a fixed button), trust signals, prices and delivery labels,
recommendations, ad slots, log-in prompts. Check every idea in Step 8 against it, so the skill never
proposes something the page already has.

---

## Step 7. Analyse the pages

Read `references/page-analysis-checklist.md` now. For each page:

1. **Go through the checklist** (clarity, relevance, friction, trust, distraction, motivation,
   mobile, accessibility, speed). Note every issue with the screenshot it appears in.
2. **Match each issue to the data.** An issue that explains a leak from Step 4 is strong. An issue
   with no data behind it is weak: keep it, but say so.
3. **Check outside evidence.** Search public sources for experiments on the same kind of change
   (public experiment libraries, UX research publications, published case studies). For each one
   record: source link, date, what was tested, result, and **why it may or may not transfer** here.
   Use it to shape ideas, never as proof.
4. **Check page speed** with a public tool (for example PageSpeed Insights) for the mobile version of
   each page type. Slow steps are friction too.

Output per page: a list of **improvement areas**, at least 3 per page where the page allows, each
with: what you saw (screenshot ref), the **page area** it sits in (for example "above the fold",
"message flow", "recommendations"), the data that supports it, outside evidence if any, and how sure
you are (high / medium / low). Each improvement area can become its own test.

---

## Step 8. Write the test candidates for the CRO manager

### 8.1 One hypothesis per improvement area

Every improvement area from Step 7 gets its own hypothesis, so one page usually gives several test
candidates. Check each against the page inventory from Step 6 and the "don't repeat" list from
Step 3 before writing it.

Use this exact format:

```
Because we saw [data + observation],
we believe that [specific change] on [page / page type] for [audience / device]
will [increase / decrease] [primary metric],
because [the user behaviour reason].
We will know when [primary metric] changes by at least [minimum detectable effect]
without hurting [guardrail metric].
```

Example:

```
Because we saw that 6.0% of mobile visitors to listing pages send a message vs 8.0% on desktop,
and that on mobile the message button sits below the photos and description, out of view,
we believe that a fixed "Message seller" button on mobile listing pages for all visitors
will increase the share of visitors who send a first message,
because the main action will always be in reach.
We will know when message rate rises by at least 5% (relative)
without raising reported or blocked conversations.
```

### 8.2 Check it can be tested

For each hypothesis, estimate the sample size and duration with `references/test-design.md`
(formula and worked example there). If a test needs more than 6 weeks, change it: test on a bigger
page type, choose a metric closer to the change, or accept a larger minimum effect. Say which.

### 8.3 Score effort and impact

Score each idea 1 to 5 on both, with the anchors in `references/test-design.md`:

- **Impact** = how many users it reaches × how big the effect could be × how close the metric is to
  the business goal. Use the opportunity from Step 4.
- **Effort** = design + build + tracking + approvals (legal, trust and safety, brand).
- **Confidence** (tie-breaker, high / medium / low) = strength of the evidence.

Place each idea in one of four groups:

| | Low effort (1–2) | High effort (3–5) |
|---|---|---|
| **High impact (4–5)** | **Quick win**: do first | **Big bet**: plan carefully |
| **Low impact (1–3)** | **Fill-in**: when there is capacity | **Avoid**: drop unless strategic |

### 8.4 Mark tests that share a page area

Tests on the same page can all go ahead, but two tests that change the same page area or the same
step of the flow cannot run on the same users at the same time. Give each candidate its **page
area** from Step 7 and mark candidates that share one, so the CRO manager sees which tests would run
one after the other (Step 10 plans this).

### 8.5 Show the test candidates for the CRO manager to shortlist

Make a new file (a sheet or document) using the "Test candidates" template in
`references/output-templates.md`:

- **Grouped by page**, so the CRO manager sees every test proposed for each page together.
- Inside each page, sorted Quick wins → Big bets → Fill-ins → Avoid, then by confidence.
- One row per test candidate: the change in one line, the short hypothesis, page area, primary metric,
  weekly opportunity, impact, effort, group, confidence, duration, and an empty "Shortlist" column.
- A simple effort-vs-impact chart with every candidate on it.
- A short list of ideas left out and why (already on the page, on the "don't repeat" list, not
  testable, needs another team first).

Then stop and ask:
"Which tests do you want on the shortlist? Pick as many as you like, including several on the same
page. You can also change a score, merge or split ideas, or ask me to look again at a page."

**Do not choose for the CRO manager.** Wait for their shortlist. If they ask for more candidates,
change scores or merge ideas: update the file and ask again. When they give the shortlist: go to
Part B with every test on it, and only those.

---

# Part B. Build the shortlisted tests

## Step 9. Build the experiment pages and the mockups

For **each test on the shortlist**, make one experiment page (a document) with the "Experiment page"
template in `references/output-templates.md`. Three shortlisted tests on one page means three
experiment pages. Each contains:

1. **Current state**: screenshots (mobile and desktop), what the user sees and does, URL(s).
2. **Data**: funnel numbers, segment cuts, the leak and its weekly opportunity, sources and dates.
3. **Past tests**: related entries from the log and what they mean for this one.
4. **Hypothesis**: from Step 8, final wording.
5. **Test design**: variants (control and each variant, described element by element), who is in the
   test, traffic split, primary metric, secondary metrics, guardrail metrics, minimum detectable
   effect, sample size per variant, expected duration, when to stop (no early stopping on a good day;
   fixed end date unless a guardrail breaks), tracking needed (events that must exist before launch).
6. **QA checklist**: devices and browsers, categories, logged-in and logged-out, the tracking events
   firing, no flicker, accessibility of the new element.
7. **Risks and dependencies**: legal, trust and safety, brand, other teams, other tests.
8. **Outside evidence**: sources from Step 7, with the "may not transfer because" note.
9. **Mockups**: links to the before-and-after mockups.

### Mockups

Build the mockups as a **Claude artifact** (an HTML page; if the account offers a design artifact
type, use that). Use **one artifact per page**: one "before" screen, then one "after" screen for each
shortlisted test on that page, side by side, so the CRO manager can compare every test on the page
in one view. For each test:

- Show **before** and **after**, mobile first, desktop below if the change differs. Add a screen for
  the next state when the change is about what happens after a tap (for example a message box).
- "Before" redraws the relevant section of the page from the screenshot. "After" changes only what
  the variant changes. Everything else stays identical, so the difference is obvious.
- Mark the changed element with a clear outline and a one-line label.
- Use the page's real colours, type sizes and spacing as seen in the screenshots.
- Put a line at the top: "Mockup for discussion. Not the live design."
- Use placeholder content (a sample listing, price and city). No real user data.

---

## Step 10. Make the A/B Test Kit

Make one summary (a sheet or a table in a document) with the "A/B Test Kit" template in
`references/output-templates.md`: one row per shortlisted test with ID, name, page type, page area,
lane, URLs, one-line hypothesis, primary metric, guardrail, minimum effect, sample per variant,
traffic share, duration, start and end week, effort, impact, priority, experiment page link, mockup
link, owner, status ("Ready for design" by default).

### The running plan

Plan when each test runs, with the rules in `references/test-design.md` ("Several tests on one
page"):

1. **Lanes.** Put tests that change the same page area or the same step of the flow in one **lane**.
   Tests in a lane run one after the other, highest priority first.
2. **Lanes side by side.** Different lanes on the same page can run at the same time. Show both
   options with their durations and recommend one:
   - **Split traffic:** each lane gets its share of visitors (for example 50/50); results stay clean,
     each test takes longer.
   - **Overlap:** every visitor can be in every lane; faster, but the analyst must check that the
     tests do not affect each other.
3. **Durations.** Work out each test's duration from its traffic share, not the page's full traffic.
4. **Timeline.** Show the result as a week-by-week plan: one row per lane, each test as a block with
   start and end week. Tests on different pages run in parallel unless they share users in the same
   journey (for example search results and the listing page): then treat them as one page.

Then draft (do not send) a short handover message for the people who build tests: what is in the
kit, what is needed from them, and open questions.

---

## Step 11. Update the experiment log

Add each approved test to the experiment log as **Planned**, with the fields in
`references/output-templates.md` ("Experiment log"). Show the rows first and get a yes before
editing an existing log. If there is no log, create one (no yes needed).

### When a test finishes (if the user brings results later)

Record: dates run, sample per variant, result per metric with the confidence interval or
significance the testing tool reports, segment results, decision (ship / iterate / drop), and the
learning in one sentence. A loss or a flat result is a learning too; write what it rules out.
Feed the learning into the next run's Step 3.

---

## Edge cases

| Situation | What to do |
|---|---|
| No analytics access and no exports | Stop after Step 1; list the exact reports needed |
| Too little traffic for any test in 6 weeks | Recommend other methods: user tests, session recordings, a survey on the page, or a bolder change with a larger effect; say why |
| The leak is a tracking error | Report it as the first finding; do not build tests on broken data |
| Page is behind a login | Ask for screenshots; do not log in |
| The idea touches trust and safety, payments or legal text | Mark effort high and list the approval needed |
| The app is in scope | Note that app tests often need a release; add that to effort |
| The user asks for a test on a page already under test | Point to the running test; propose a slot after it ends |
| An idea is already live on the page | Leave it out of the candidates; list it under "ideas left out" with the screenshot that shows it |
| Two shortlisted tests change the same element | Same lane, run one after the other; or ask the CRO manager whether to merge them into one test with two variants |
| The user wants ideas with no data ("just brainstorm") | Allowed: label every idea "Opinion", rank by effort only, and list the data that would raise confidence |

## Files in this skill

- `references/page-analysis-checklist.md`: what to look for on each page type. Read in Step 7.
- `references/test-design.md`: sample size, duration, effort and impact anchors, metric choice. Read in Step 8 and Step 9.
- `references/output-templates.md`: the test candidates, experiment page, A/B Test Kit and experiment log templates. Read in Steps 8 to 11.
