# Creator criteria and scoring

Used by `creator-campaign-outreach` and `creator-inbox`. Both skills hold the same copy of this file;
change both together.

The team sets the thresholds marked `{{...}}`. Defaults are in brackets.

## 1. Safety gate (pass or fail, checked first)

A creator who fails any line is out, whatever the score. Record the reason.

| Check | How | Fails when |
|---|---|---|
| Brand safety | Read the last 50 posts and the comments; search the name with "Skandal", "Abmahnung", "Fake", "Betrug" | Hate, discrimination, misinformation, violence, adult content, scams, open legal disputes about advertising |
| Advertising labelling | Look at past paid posts | Paid posts not marked as advertising ("Werbung", "Anzeige" or the platform's paid-partnership label) |
| Fake reach | Follower growth curve (tool or snapshots), comment quality, likes-to-comments ratio | Sudden follower jumps with no viral post; comments that are generic, emoji-only or in languages the audience does not speak; engagement far above or below the tier norm |
| Competitor ties | Paid posts in the last `{{EXCLUSIVITY_MONTHS}}` (6) months | A current or recent paid partnership with a competing marketplace or classifieds app |
| Age | Profile, content | Under 18, or an audience made up mainly of under-16s (unless the campaign is approved for that) |
| Topic exclusions | `{{EXCLUDED_TOPICS}}` | Content on topics the team excludes |

## 2. Score (100 points)

| Area | Points | What earns them |
|---|---|---|
| **Fit** | 30 | Content themes match the campaign: second-hand finds, thrifting, flipping, upcycling and DIY, furnishing and moving, budget living, parenting, cars and bikes, collecting, sustainability, local life. **Bonus:** already uses Kleinanzeigen without being paid (search their posts and captions for "Kleinanzeigen" and "eBay Kleinanzeigen") |
| **Audience** | 25 | Share of audience in Germany at least `{{MIN_DE_SHARE}}` (70%); age and gender match the campaign's side (buyer or seller); comments show a real community (questions, stories, people tagging friends) |
| **Performance** | 20 | Median views of the last 20 posts against followers (reach rate); engagement rate against the tier norm; sponsored posts perform at least `{{SPONSORED_RATIO}}` (60%) of their organic median |
| **Content quality** | 15 | Strong first 2 seconds; clear storytelling; good sound and picture; a personal voice; native to the platform (not repurposed) |
| **Cost efficiency** | 10 | Expected fee against median views, compared with `{{RATE_CARD}}` |

**Shortlist** at `{{MIN_SCORE}}` (65) points or more. **Strong** at `{{STRONG_SCORE}}` (80) or more.

## 3. How to measure

- **Use medians, not averages.** One viral post distorts an average. Median views over the last 20
  posts (or 30 days for daily posters).
- **Engagement rate** = (likes + comments + shares + saves) ÷ views for video-first platforms (TikTok,
  Reels, Shorts); ÷ followers for feed posts. Say which you used.
- **Reach rate** = median views ÷ followers.
- **Posting rhythm:** posts per week over the last 8 weeks. Inactive for 4 weeks or more: note it.
- **Sponsored share:** paid posts ÷ all posts in the last 3 months. More than `{{MAX_SPONSORED_SHARE}}`
  (30%) suggests ad fatigue.
- **Audience data** (country, age, gender) comes from `{{CREATOR_TOOL}}` or the creator's own
  statistics screenshots. Without either, estimate from language and comments, and mark it "estimated".

## 4. Tiers

| Tier | Followers |
|---|---|
| Nano | under 10,000 |
| Micro | 10,000 – 100,000 |
| Mid | 100,000 – 500,000 |
| Macro | 500,000 – 1,000,000 |
| Mega | over 1,000,000 |

Mix tiers to the brief: a few mid or macro creators for reach, more micro creators for trust and
community, nano creators for local and category depth.

## 5. Creator dossier

Every researched creator gets one dossier with these fields. Store it in `{{CREATOR_DB}}` with the
date; a dossier older than `{{DOSSIER_MAX_AGE}}` (90) days is refreshed before use.

| Field | Content |
|---|---|
| Name, handle, platforms, links | |
| Contact route | Business email from the profile, management or agency, or platform marketplace |
| Followers per platform, tier | |
| Audience | Country, age, gender (source: tool, creator stats, or estimated) |
| Performance | Median views, reach rate, engagement rate, posting rhythm, sponsored share and how sponsored posts perform |
| Content | Main themes, formats, tone, language, 3 best posts with links and why they work |
| Kleinanzeigen link | Has mentioned or used Kleinanzeigen? Links |
| Brand history | Paid partnerships in the last 12 months, competitors among them |
| Safety gate | Pass or fail, with notes |
| Score | Per area and total |
| Fee estimate | From `{{CREATOR_TOOL}}`, past deals in `{{CREATOR_DB}}`, or `{{RATE_CARD}}`; mark the source |
| Campaign angle | One line: what this creator could make for Kleinanzeigen |
| Researched on | Date |
