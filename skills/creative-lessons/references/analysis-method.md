# Analysis method

Read in Step 4.

## Metric definitions

| Metric | Formula | Notes |
|---|---|---|
| Hook rate | first-view video plays ÷ impressions | Use the platform's own first-view count (Meta: 3-second plays; TikTok: 2-second views). Never compare hook rates across platforms that count differently |
| Hold rate | ThruPlays (or 50% plays) ÷ first-view plays | Say which one you used |
| Completion rate | 100% plays ÷ first-view plays | Only for videos of similar length |
| Link CTR | link clicks ÷ impressions | Prefer link or outbound clicks over all clicks; all clicks include profile and "see more" taps |
| Conversion rate | results ÷ link clicks | Results = the campaign's primary metric |
| Cost per result | spend ÷ results | Only with the same attribution setting |
| CPM | spend ÷ impressions × 1,000 | Context only: a high CPM often reflects audience and placement, not the creative |
| Frequency | impressions ÷ reach | Used in the fatigue check |

## Pooled vs median

- **Pooled** = sum of numerators ÷ sum of denominators across the group (for example total link
  clicks ÷ total impressions). It weights big creatives more.
- **Median** = the middle creative-level value. It shows the typical creative.
- Keep a comparison only when both point the same way. If the pooled metric wins and the median
  loses, one or two large creatives drive the result: run the one-creative test.

## Default thresholds

| Threshold | Default | Why |
|---|---|---|
| Creatives per group | 3 | Fewer is an anecdote |
| Impressions per creative (stop, watch, click) | 5,000 | Below this, rates move a lot by chance |
| Results per group (convert, pay) | 30 | Below this, cost per result is noise |
| Minimum relative difference | 20% | Smaller gaps are rarely stable between rounds |
| Fatigue: CTR drop, first 7 vs last 7 days | 25% with rising frequency | Separates fatigue from normal day-to-day movement |

These are working rules of thumb, not statistical tests. If the team has an analyst or a preferred
method (for example a significance test or a Bayesian comparison), use theirs and say so.

## Worked example

Channel TikTok, objective app installs, 16 videos, 1–30 November.

Attribute: hook type. Groups: "item in hand" (7 creatives) vs "person to camera" (9 creatives).

| Group | Creatives | Spend | Impressions | First-view plays | Pooled hook rate | Median hook rate |
|---|---|---|---|---|---|---|
| Item in hand | 7 | €18,400 | 2,950,000 | 914,500 | 31.0% | 29.5% |
| Person to camera | 9 | €21,100 | 3,400,000 | 646,000 | 19.0% | 20.1% |

1. Thresholds: 7 and 9 creatives (≥3 ✓); smallest creative 41,000 impressions (≥5,000 ✓);
   difference (31.0 − 19.0) ÷ 19.0 = 63% (≥20% ✓); pooled and median agree ✓.
2. One-creative test: remove the best "item in hand" creative (hook rate 44%). The group falls to
   28.2% pooled: still 48% above. ✓
3. Mix test: both groups ran in the same two prospecting ad groups; placements 90%+ in-feed for
   both. ✓
4. Repeat test: holds in 3 of 3 campaigns. ✓ → **Strong**.
5. Check the next stage: link CTR is 1.1% vs 1.0%, so the hook wins attention but does not lose
   clicks. Cost per install €2.90 vs €3.40 with 6,300 and 6,200 installs: also better, but the
   lesson is about the hook, so the stage is **Stop**.

Lesson: "Do show a real item in a hand within the first second of a TikTok video."

## Common traps

- **Survivorship.** Paused or deleted ads are often the losers. If they are missing from the data,
  "what works" looks better than it is. Ask for them.
- **Learning phase.** Ads with very little spend in their first days were not judged fairly.
- **Calendar effects.** A creative that ran only around a payday, a holiday or a sale is compared
  against creatives that did not. Check the dates.
- **Ad name lies.** Code from the creative.
- **Small differences, many attributes.** With 20 attributes, one will look like a winner by chance.
  That is why the thresholds and the repeat test matter.
