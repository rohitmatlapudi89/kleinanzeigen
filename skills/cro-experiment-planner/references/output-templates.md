# Output templates

Read in Steps 8 to 11. If the team has its own templates, use theirs and map these fields onto them.

## 1. Ranked list (Step 8.4)

Title: `Experiment ideas – [scope] – [date]`

Top of the file, three lines: scope, data period, number of ideas and how many are Quick wins.

| Column | Example |
|---|---|
| ID | IDEA-07 |
| Idea (one line) | Fixed "Message seller" button on mobile listing pages |
| Page / page type | Listing detail, mobile web |
| Leak it addresses | Message rate 6.0% mobile vs 8.0% desktop |
| Weekly opportunity | ~600 messages (quarter of the gap) |
| Hypothesis (short) | Main action always in reach → more first messages |
| Primary metric | First-message rate |
| Guardrail | Reported conversations |
| Impact (1–5) | 4 |
| Effort (1–5) | 2 |
| Group | Quick win |
| Confidence | Medium |
| Duration estimate | 2 weeks |
| Evidence | Funnel report Nov; screenshots S-03, S-04; no past test on this element |
| Outside evidence | [link], [date]: may not transfer because [reason] |
| Your call | (left empty for the user: go / change / drop) |

Below the table: an effort (x) vs impact (y) chart with each idea's ID, and the four group labels.
Then a short "Ideas left out" list with reasons (not testable, on the don't-repeat list, page under test).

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

| ID | Test | Page type | URL(s) | Hypothesis (one line) | Primary metric | Guardrail | Min. effect | Sample / variant | Duration | Effort | Impact | Priority | Experiment page | Mockup | Owner | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| T-01 | Fixed message button, mobile | Listing detail | [link] | Main action always in reach → more first messages | First-message rate | Reported conversations | +5% | 100,300 | 2 weeks | 2 | 4 | 1 | [link] | [link] | [name] | Ready for design |

Below the table:

- **Running order**: which tests can run together (no shared pages or audiences) and which must wait.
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
