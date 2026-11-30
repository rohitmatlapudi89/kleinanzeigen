# Test design

Read in Step 8 (feasibility and scoring) and Step 9 (test design).

## Choosing metrics

| Type | Rule | Example |
|---|---|---|
| Primary | One metric. Closest to the change that still matters to the business. Decides win or loss | Share of listing-page visitors who send a first message |
| Secondary | 2–3 metrics that explain the result | Clicks on the message button; messages per visitor; replies received |
| Guardrail | Metrics that must not get worse | Reported or blocked conversations; listing-page exit rate; page speed |

If the primary metric is far from the change (for example a completed purchase for a button colour
change), the test needs huge traffic. Move the primary metric closer and keep the far one as secondary.

## Sample size (quick estimate)

For a conversion rate, with 80 percent power and a 5 percent two-sided significance level, a common
rule of thumb is:

```
n per variant ≈ 16 × p × (1 − p) ÷ d²
```

- `p` = current conversion rate of the primary metric
- `d` = the absolute change you want to detect = p × minimum detectable effect (relative)

Then:

```
Duration (days) = (n per variant × number of variants) ÷ eligible users per day
```

Round **up to full weeks**, and run at least **2 full weeks** so every weekday is covered twice.

### Worked example

- p = 4.0% (0.04), minimum detectable effect 10% relative → d = 0.004
- n per variant ≈ 16 × 0.04 × 0.96 ÷ 0.004² = 0.6144 ÷ 0.000016 = **38,400**
- Two variants (control + one) = 76,800 users
- 6,000 eligible users per day → 12.8 days → **2 weeks**

If the team's A/B tool has its own calculator, use it and say so. This rule is an estimate for
planning, not for reading results.

### When the test is too long (more than 6 weeks)

Pick one and say which:
1. Run it on a page type with more traffic (all categories instead of one).
2. Choose a primary metric closer to the change.
3. Accept a larger minimum effect: make the change bolder so it can produce one.
4. Do not A/B test: use user tests or session recordings, or ship and monitor if the risk is low.

## Several tests on one page

A page can carry several tests. Plan them in lanes (Step 10):

- **Same lane** when two tests change the same page area or the same step of the flow (for example
  two changes to the message button and what happens after it). They run one after the other,
  because a visitor in both would see a mix that neither test planned.
- **Different lanes** when the tests change different areas (for example the price block and the
  message flow). They can run at the same time.

**Two ways to run lanes at the same time:**

| Option | How | Duration | Use when |
|---|---|---|---|
| Split traffic | Each lane gets a fixed share of visitors (50/50 for two lanes); a visitor is in one lane only | Longer: divide daily users by the share | Results must be clean, or the tests could plausibly affect each other |
| Overlap | Every visitor can be in every lane | As if the test ran alone | Traffic is high, the areas are far apart, and the analyst checks for interaction at the end |

**Duration with a traffic share:**

```
Duration (days) = (n per variant × number of variants) ÷ (eligible users per day × traffic share)
```

Worked example: n per variant 555,700, two variants = 1,111,400 users; 128,600 eligible users a day.
- Overlap (share 100%): 1,111,400 ÷ 128,600 = 8.6 days → **2 weeks**
- Split 50/50: 1,111,400 ÷ 64,300 = 17.3 days → **3 weeks**

Recommend one option and say why. A test that would need more than 6 weeks at its share goes back to
"When the test is too long".

## Effort anchors (1–5)

| Score | Meaning |
|---|---|
| 1 | Copy or colour change in the A/B tool. No developer. Hours |
| 2 | Layout change of existing elements in the A/B tool, simple design. A few days |
| 3 | New component or new design, some developer work, new tracking event |
| 4 | Change to a flow (steps added, removed, reordered), several teams, app release possible |
| 5 | Back-end or logic change (ranking, pricing, payments), legal or trust-and-safety approval |

Add 1 (maximum 5) if it touches the app and needs a release, or needs legal or trust-and-safety sign-off.

## Impact anchors (1–5)

Start from the weekly opportunity in Step 4 (with the "quarter of the gap" assumption).

| Score | Meaning |
|---|---|
| 1 | Small page or segment; secondary metric only |
| 2 | Moderate traffic; effect on the primary metric plausible but small |
| 3 | High-traffic page type or key funnel step; plausible effect on the primary metric |
| 4 | Key step of a main funnel, all devices or the largest device; strong evidence of a large leak |
| 5 | The biggest leak in the main funnel, all users; strong evidence; direct effect on the main business goal |

Write the weekly opportunity next to the score, so the reader can check it.

## Confidence (tie-breaker)

| Level | Evidence |
|---|---|
| High | Own data shows the leak, the page analysis explains it, and a past test or strong outside evidence points the same way |
| Medium | Own data shows the leak and the page analysis explains it |
| Low | Page analysis or outside evidence only, or own data is thin |

## Rules for reading results (for the experiment page)

- Decide the end date before launch. Do not stop early because the result looks good.
- Stop early only if a guardrail breaks badly or something is broken.
- Check for sample ratio mismatch: if the split is 50/50 but the users are not, the test is broken.
- Read segments only if they were planned; unplanned segment wins are new hypotheses, not results.
