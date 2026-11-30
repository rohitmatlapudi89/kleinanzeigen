# Output templates

Read in Steps 8 to 11. If the team has its own templates, use theirs and map these fields onto them.

## 1. Test candidates (Step 8.5)

Title: `Test candidates – [scope] – [date]`

Top of the file, three lines: scope, data period, and the number of candidates per page with how
many are Quick wins.

**One section per page.** Each section starts with one line on the page (page type, device, weekly
users, the main leak), then a table with one row per test candidate:

| Column | Example |
|---|---|
| ID | IDEA-01 |
| Change (one line) | Quick question chips above the "Message" button on mobile |
| Page area | Message flow |
| Shares the area with | IDEA-03 (runs before or after it) |
| Leak it addresses | 58% of buyers who tap "Message" do not send |
| Weekly opportunity | ~1,300 messages (quarter of the gap) |
| Hypothesis (short) | Ready-made first questions lower the effort → more first messages |
| Primary metric | First-message rate |
| Guardrail | Seller reply rate; reported conversations |
| Impact (1–5) | 4 |
| Effort (1–5) | 2 |
| Group | Quick win |
| Confidence | Medium |
| Duration estimate | 2 weeks on full page traffic |
| Evidence | Funnel report Nov; screenshots S-02, S-05; no past test on this element |
| Outside evidence | [link], [date]: may not transfer because [reason] |
| Shortlist | (left empty for the CRO manager: yes / no / change) |

Below the tables: an effort (x) vs impact (y) chart with every candidate's ID, coloured by page, and
the four group labels. Then a short "Ideas left out" list with reasons (already on the page, on the
don't-repeat list, not testable, page under test, needs another team first).

## 2. Experiment page (Step 9)

Title: `[Test ID] – [test name]`

```
Status: Ready for design | Owner: [name] | Date: [date]

1. Current state
   Screenshots: [mobile] [desktop]  URL(s): [...]
   What users see and do: [2–3 sentences]

2. Data
   Funnel step and rates: [...]
   Segments: [...]
   Leak and weekly opportunity: [...]
   Sources and dates: [...]

3. Past tests
   [ID, what, result, what it means for this test]

4. Hypothesis
   [full format from Step 8.1]

5. Test design
   Control: [element by element]
   Variant B: [element by element; only what changes]
   (Variant C if any)
   Who is in the test: [devices, pages, categories, logged in/out, new/returning]
   Split: [50/50]
   Primary metric: [...]
   Secondary metrics: [...]
   Guardrails: [...] and the threshold that stops the test
   Minimum detectable effect: [x% relative]
   Sample per variant: [n] (method: [rule of thumb / tool calculator])
   Duration: [n weeks], start [date] end [date]
   Tracking needed before launch: [events and where they fire]

6. QA checklist
   [ ] Mobile: iOS Safari, Android Chrome   [ ] Desktop: Chrome, Safari, Firefox, Edge
   [ ] 3 categories checked   [ ] Logged in and logged out
   [ ] Tracking events fire in both variants   [ ] No flicker on load
   [ ] New element readable by screen reader; contrast passes

7. Risks and dependencies
   [legal / trust and safety / brand / other teams / other tests]

8. Outside evidence
   [source link, date, result, may not transfer because ...]

9. Mockups
   [link to before-and-after artifact]
```

## 3. A/B Test Kit (Step 10)

Title: `A/B Test Kit – [date]`

| ID | Test | Page type | Page area | Lane | URL(s) | Hypothesis (one line) | Primary metric | Guardrail | Min. effect | Sample / variant | Traffic share | Duration | Start week | End week | Effort | Impact | Priority | Experiment page | Mockup | Owner | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| T-01 | Quick question chips, mobile | Listing detail | Message flow | A | [link] | Ready-made first questions → more first messages | First-message rate | Seller reply rate | +3% | 555,700 | 50% | 3 weeks | 1 | 3 | 2 | 4 | 1 | [link] | [link] | [name] | Ready for design |
| T-02 | Distance next to "Pickup only" | Listing detail | Above the fold | B | [link] | Buyers see how far it is → more first messages from nearby buyers | First-message rate | Page exit rate | +3% | 555,700 | 50% | 3 weeks | 1 | 3 | 3 | 4 | 2 | [link] | [link] | [name] | Ready for design |
| T-03 | Write first, log in after | Listing detail | Message flow | A | [link] | Message kept through log-in → more logged-out buyers send | First-message rate | Spam reports | +3% | 555,700 | 50% | 3 weeks | 4 | 6 | 4 | 5 | 3 | [link] | [link] | [name] | Needs product review |

Below the table:

- **Running plan** (Step 10): the lanes, the traffic option chosen (split or overlap) with both
  durations, and a week-by-week timeline:

```
Week          1   2   3   4   5   6
Lane A        [ T-01 ......][ T-03 ......]
Lane B        [ T-02 ......][ T-04 ......]
```

- **Needed from the team**: design, development, tracking, approvals, per test.
- **Open questions**.

## 4. Experiment log (Step 11)

One row per test. Rows are never deleted.

| Column | Example |
|---|---|
| ID | T-01 |
| Test name | Fixed message button, mobile |
| Page / page type | Listing detail, mobile web |
| Hypothesis | (full or short) |
| Primary metric | First-message rate |
| Guardrails | Reported conversations |
| Status | Planned / Running / Won / Lost / Flat / Stopped |
| Start – end | — |
| Sample per variant | — |
| Result (primary) | e.g. +4.1% (95% interval +1.2% to +7.0%) |
| Segment results | — |
| Decision | Ship / Iterate / Drop |
| Learning (one sentence) | — |
| Links | Experiment page, mockup, test tool |
| Source run | Experiment ideas – [scope] – [date] |
