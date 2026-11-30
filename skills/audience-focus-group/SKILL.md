---
name: audience-focus-group
description: Runs a synthetic focus group of Kleinanzeigen's audiences (buyers, sellers, lapsed and non-users, professional sellers) to test and rank 2–5 variants of a campaign, brand concept or design before launch, then writes a report and a dashboard. Use whenever someone wants to pre-test or compare TV or online video scripts, out-of-home posters, social ads, key visuals, claims, brand or feature concepts, app store pages, landing pages, emails or push messages, wants quick audience input or direction, asks which version will work better with buyers or sellers, or wants to pick a winning variant, even if they do not say "focus group".
metadata:
  owner: Marketing team
  install: Upload this folder as a skill in Claude (Team or Enterprise plan)
  version: "1.0"
---

# Audience Focus Group

Runs a synthetic focus group of the audiences a Kleinanzeigen campaign is meant to reach, on 2–5
variants. It returns a winner for each audience segment, the reasons behind it in the audience's own
words, and fixes for the losing variants, as a Doc and a Dashboard. It gives quick direction early,
before money goes into production or media.

It works for any kind of stimulus: TV and online video scripts, out-of-home and digital out-of-home
posters, social ads, key visuals, claims and headlines, brand or positioning concepts, feature
concepts, app store pages, landing pages, emails and push messages.

**Method.** Maier et al. 2025, "LLMs Reproduce Human Purchase Intent via Semantic Similarity
Elicitation of Likert Ratings" (arXiv 2510.08338), tested against 57 consumer surveys with 9,300 human
responses. Three findings shape this skill:

1. Personas must react in their own words. Asking an AI persona for a number directly gives flat,
   middle-of-the-scale answers.
2. A separate step maps each written reaction onto five fixed anchor sentences. This gives a realistic
   spread of scores.
3. Personas need concrete demographics and attitudes. Without them, every persona likes everything.

The results rank options against each other. They are not a forecast of installs, listings or sales.
Say this in every report.

## What is different about Kleinanzeigen

A Kleinanzeigen campaign has two audiences that want different things, and this changes the whole run:

- **Buyers** want to find something good, near them or shipped, at a good price, from someone they
  can trust.
- **Sellers** want to get rid of something quickly, for a fair price, with little effort and no hassle.
- **Professional sellers** (dealers, estate agents, service providers) want reach and enquiries.
- **Non-users and lapsed users** are where growth comes from, and they are the most sceptical.

So: always ask which side a variant speaks to (Step 1), build segments from both sides where the
campaign touches both (Step 3), and use measures that fit the action the variant asks for (buy-side
intent, sell-side intent, enquiry) instead of a generic "would you buy this".

## Roles

- **Lead:** you, in the user's chat. You run the brief, follow-up questions, blueprint, checks,
  analysis and report. You never play personas and never score reactions.
- **Moderators:** sub-agents. One per segment, or one per 25–50 personas when a segment is bigger.
  Each turns its slice of the blueprint into personas, then interviews each persona about every variant.
  Moderators write words only, never numbers.
- **Scorer:** a sub-agent that receives reactions with names, segments and profiles removed. It scores
  each reaction against the anchor sentences. One scorer per ~200 reactions.

A sub-agent is a worker, not a persona. Never start one sub-agent per persona.

**If no sub-agent tool is available:** do the moderator work yourself, one segment at a time. Finish
every interview before you score anything. Then score from the stripped list (Step 7), never from the
persona cards.

## Modes

- `/audience-focus-group`: new run, Steps 1–10.
- `/audience-focus-group resume`: read `state.md` in the latest run folder and continue from the next
  unfinished step.
- `/audience-focus-group rescore`: take a saved `reactions.json`, ask which measures to add or change,
  and run Steps 7–10.

## Run folder

Create one folder per run, named `YYYY-MM-DD-<campaign-slug>/`. Save these files as you go:
`brief.md`, `blueprint.md`, `stimuli.md`, `panel.json`, `reactions.json`, `scores.json`,
`analysis.md`, `state.md`. Update `state.md` after every step with the step number and anything
needed to continue, such as which batches are done.

## Language

- **Personas speak German** by default, in everyday spoken German that fits their age and region.
  A persona may use English words where people really do ("Deal", "nice"). Some personas may have
  another first language; let that show naturally, without caricature.
- **The report** is written in the language the user writes in. Quotes stay in the persona's language;
  if the report is not in German, add a translation under each quote.
- **The stimulus cards** stay in the language of the real campaign. Do not translate the copy being
  tested; translate only your context line if needed.

---

## Steps

### 1. Read the brief

The brief needs four things:

- **Audience:** plain text, a persona document, segment definitions or a research summary.
  If the user has none, offer the starting segments in `references/segments.md`.
- **2–5 variants:** copy, images, scripts, storyboards or key frames, concept boards, screens.
- **The question:** what the user wants to know (which one makes sellers list, which one fits the
  brand best, which claim is clearest, or their own wording).
- **The side:** does each variant speak to buyers, sellers, both, or professional sellers?
  If not stated, infer it from the variant and confirm in Step 3.

Also collect facts the personas would see or need: an offer and its conditions (for example reduced
shipping, a free feature), the category, the city, the date of a seasonal moment.

If any required part is missing, ask for it. If a variant is a video file, say you cannot watch video
and ask for the script, storyboard or 4–8 key frames with the voice-over and on-screen text.
If a variant is an out-of-home poster, ask for the image and where it will hang.

### 2. Ask the follow-up questions

Ask in one go, using the ask-user tool if available. Skip any question the brief already answers.
If the user does not answer, use the default and list every default at the top of the report.

1. **Market:** all of Germany, or specific cities or regions? Big city, small town and rural mix?
   Default: Germany-wide, with a realistic mix of big cities, towns and rural areas.
2. **Where they will see it:** TV ad break, YouTube pre-roll, TikTok or Instagram feed, a poster at
   a station, a push message, an email, the app store page, a landing page after an ad click.
   Default: the channel each variant was made for.
3. **The decision:** pick one winner, drop the weak ones, or improve one variant. Default: pick a winner.
4. **Measures:** see "Measures and anchor sentences". Default by type of variant:
   - Buyer-side campaign: `use_intent` + `relevance`
   - Seller-side campaign: `sell_intent` + `relevance`
   - Brand campaign or brand concept: `brand_fit` + `appeal` + `relevance`
   - Claims and headlines: `clarity` + `believability`
   - Feature or offer concept: `appeal` + `clarity` + the matching intent
   - Professional sellers: `enquiry_intent` + `relevance`
   - Any campaign about safety, payment or shipping: add `trust`
5. **Segments and weights:** which segments, and equal weight or weighted by their share of the
   business? Default: the segments agreed in Step 3, equal weight.
6. **Panel size per segment.** Default: 40. Recommend 100–200 personas in total. More adds little,
   because every persona comes from the same model.
7. **Benchmark:** a past campaign with a known real result (for example the better of two ads in a
   past A/B test), added as a control. Recommended.
8. **Off-limits:** claims, competitors, topics or categories to avoid. Default: none.

### 3. Blueprint and plan, then wait for "go"

Write the blueprint as one table, one row per segment, with these columns:

Segment · Side (buyer / seller / both / pro / non-user) · People · Ages · Where (city size, region) ·
Income · Life stage · Use of Kleinanzeigen (never / lapsed / occasional / regular) · Other
marketplaces and apps used · Categories they care about · Attitudes (second-hand, haggling, safety,
effort) · Language

Blueprint rules:

- Spread every attribute the way the real audience is spread. Do not cluster everyone in the middle.
  Use the user's own data on the audience where they give it; it always wins over defaults.
- **Every segment includes a realistic share of people who do not care**: at least 20–30%, unless the
  user says otherwise. On Kleinanzeigen that means people who rarely buy second-hand, find selling a
  hassle, or worry about scams. AI personas skew positive without them.
- **Include both sides** when the campaign touches both, even if the variants speak mostly to one:
  a seller ad also has to make sense to buyers who see it.
- No real people, celebrities, creators or public figures as personas.

Under the table, show the plan:

- the variants (A, B, C…), the side each speaks to, and the measures with their anchors
- the number of moderators and scorers
- a rough time estimate

Then stop and wait for "go". If the run is unattended, proceed with the defaults and say that you did.

### 4. Stimulus cards

Turn each variant into a neutral card, labelled only A, B, C… Nothing on the card should hint at
which one is preferred, which is newer, or who made it. Each card has:

- **One context line** from follow-up 2, written for how the medium is really seen. Examples:
  - Feed: "You are scrolling Instagram on the sofa in the evening and this ad appears."
  - TV: "You are watching a film on TV; this is one of six ads in the break."
  - Out-of-home: "You walk past this poster on the platform while waiting for your train. You see it
    for a few seconds."
  - Push: "Your phone shows this notification from the Kleinanzeigen app."
  - Concept: "Here is an idea for a new service. Read it as if you heard about it from a friend."
- **The content itself:** copy as written, images attached, video as script plus key-frame
  descriptions, voice-over and on-screen text, poster as image or exact description.
- **Facts the persona would see:** offer, price, conditions.

For out-of-home and TV, the short exposure matters: tell moderators that personas react to what
they would notice in a few seconds, not to a careful reading.

Save the cards to `stimuli.md`.

### 5. Interviews: start the moderator sub-agents

Split the panel into batches of at most 50 personas, never mixing segments in a batch. Start one
moderator per batch, all in the same turn so they run in parallel. Give each moderator the
**Moderator brief** below, filled in with:

- its blueprint slice
- its persona ID range, for example `sel-001`…`sel-040`
- the stimulus cards
- the measures, so it knows what the interview is about, but never the anchor sentences

**Viewing order:** rotate the order so each variant is seen first equally often. Persona number *n*
starts at variant (n mod k) + 1, then continues in sequence. Put this rule in the brief.

Merge what the moderators return into `panel.json` (persona cards) and `reactions.json`.

### 6. Check the reactions

Check each item below. Re-run any failing batch once, and tell that moderator what was wrong.

- Every persona has a reaction to every variant.
- The persona mix matches the blueprint: ages, places, incomes, use of Kleinanzeigen, and the share who
  do not care.
- No numbers or ratings appear inside the reactions.
- The batch does not sound copy-pasted. Warning signs: more than a third of reactions open the same
  way, nearly all are positive, or every persona mentions the same detail.
- The personas sound like the people described: a 68-year-old in a village and a 22-year-old student
  in Leipzig should not use the same words.

If a batch still fails after the re-run, keep it but flag it in the report.

### 7. Scoring: start the scorer sub-agent(s)

Build the scoring list:

1. For each reaction, keep only `reaction_id` and `text`. The text is the three answers joined.
2. Remove persona names, segments and profiles.
3. Shuffle the list across segments and variants.
4. Split it into batches of about 200 and start one scorer per batch, in parallel.

Give each scorer the **Scorer brief** below, with the chosen measures and their anchors. The anchors
stay in English or German to match the reactions: if the reactions are in German, use the German
anchors from `references/measures.md`. Save the results to `scores.json`.

For each reaction and measure:

- **Score** = Σ level × points ÷ 100 (a value from 1 to 5).
- **Top-2 share** = points on 4 + points on 5.

### 8. Analyse

Work these out for each measure, for each variant in each segment:

- the average score
- the average top-2 share
- the spread across 1–5 (the averaged points)

Then:

- **Overall:** weight segments as agreed in Step 2 and rank the variants.
- **Too close to call:** if two variants are within 0.2 on the main measure, say so. Do not name a
  winner between them.
- **Segment winners:** note where a segment's winner differs from the overall winner, especially
  between buyers and sellers, and between users and non-users. These are often the most useful findings.
- **Side check:** for a variant aimed at one side, did the other side understand it and not reject it?
- **Themes:** read the reactions and code the positives and objections for each variant into 3–6
  themes each, with counts. Typical Kleinanzeigen themes to look for: effort, price and haggling, trust
  and scams, shipping vs pickup, sustainability, nostalgia for the old name, humour landing or not.
  Pick 2–3 short, vivid quotes per theme, with persona ID and segment.
- **Fixes:** for each losing variant, give concrete changes tied to its top objections.
- **Benchmark:** if one was included, did the panel rank it the way reality did? If not, say the
  results need caution.

Save everything to `analysis.md`.

### 9. Write the outputs

**Doc:** use the session's document artifact type if listed; otherwise a .docx or Markdown file.
Sections:

1. **Verdict:** overall winner, the winner in each segment, and confidence, in three lines.
2. **What we tested:** the variant cards, the audience, the blueprint, the measures, panel size and
   every default used.
3. **Results by segment:** a variant × segment table of average scores, plus top-2 shares.
4. **Buyers vs sellers:** where the two sides agree and where they split.
5. **Why:** for each variant, the top positives and objections, with quotes.
6. **Fixes:** for each losing variant.
7. **Benchmark check:** if a benchmark was included.
8. **Limits:** synthetic panel; ranks options, does not forecast; next step is to test the winner with
   real people (a small panel survey, a social A/B test or user interviews) before big production or
   media spend.

**Dashboard:** use the session's dashboard or data artifact type if listed; otherwise a
self-contained HTML page. It contains:

- a variant × segment heatmap, switchable by measure
- the 1–5 spread for each variant
- a buyers vs sellers view
- a quote explorer filtered by variant, segment, side and score
- theme counts

### 10. Wrap up

In chat, give:

- the three-line verdict
- links to the Doc and the Dashboard
- 2–3 concrete next steps, for example "Shorten B's poster line to five words for out-of-home and
  retest with lapsed sellers"

Mark `state.md` as complete.

---

## Moderator brief

Send this to each moderator, filling in the brackets.

```
You are a focus-group moderator. You will create [N] people living in Germany from the blueprint below and interview each of them, one at a time, about [k] variants of a Kleinanzeigen campaign or concept.

BLUEPRINT SLICE
[segment row(s) from blueprint.md]

PERSONA IDS: [prefix]-001 to [prefix]-[N]
LANGUAGE: [language, default German]

PART 1: WRITE THE PEOPLE
Write one card per person: id, first name, age, place (city or town, and region), income band, household and life stage, job, how they use Kleinanzeigen (never / lapsed / occasional / regular; buying, selling or both), other marketplaces or apps they use, categories they care about, two attitudes (for example about second-hand, haggling, safety, effort), media habits, and one quirk that makes them individual.
Together the cards must match the blueprint's spread exactly, including the people who do not care. No real or famous people.

PART 2: INTERVIEW EACH PERSON
Show each person the variants in this order: person number n starts at variant ((n mod [k]) + 1), then continues in sequence.
Read the context line on each card and react as the person would in that moment (a poster seen for a few seconds gets a quick reaction, not a careful reading).
For each variant, answer as that person, in their own voice and language, 2–4 sentences each:
  1. first_reaction: what goes through their head when they see it
  2. stood_out: what they liked, disliked or did not understand
  3. next_step: what they would actually do next (ignore it, scroll past, open the app, search for something, post something they want to get rid of, tell someone, look it up later…)

RULES
- Interview each person separately. They never see others' answers.
- Stay in their shoes: their budget, their habits, their experience with buying and selling second-hand, the way they speak.
- Never give a number, a score or a rating. Words only.
- Indifference is honest and common. "I'd scroll past" is a valid answer.
- Doubt is honest and common too: worries about scams, no-shows, haggling or the effort of taking photos belong in the answers when they fit the person.
- Do not mention AI or research. Do not compare to the other personas.

VARIANTS
[stimulus cards]

RETURN only this JSON:
{"personas":[{card}...],
 "reactions":[{"reaction_id":"[prefix]-001-A","persona_id":"[prefix]-001","variant":"A","seen_position":1,"first_reaction":"...","stood_out":"...","next_step":"..."}...],
 "notes":"any persona you could not play convincingly"}
```

## Scorer brief

```
You are scoring written reactions to advertising and concepts. You do not know who wrote them, and that is deliberate.

For each reaction and each measure below, split 100 points across levels 1–5 according to how closely the reaction matches each level's anchor sentence. Put most points on the closest level and spread the rest by how uncertain the reaction is. A clear reaction might be 80/15/5; a mixed one might be 10/40/40/10.

Judge only what the reaction says or clearly implies. Do not reward nice writing. Do not assume an intent the person did not express. If a reaction is too vague to score on a measure, put 100 on level 3 and set "vague": true.

MEASURES AND ANCHORS
[chosen measures, in the language of the reactions]

REACTIONS
[{"reaction_id":"...","text":"..."}...]

RETURN only this JSON:
[{"reaction_id":"...","measure":"sell_intent","points":[p1,p2,p3,p4,p5],"vague":false}...]
(each points array sums to 100)
```

## Measures and anchor sentences

The full list, in English and German, is in `references/measures.md`. Read it in Step 2 and Step 7.
Available measures: `use_intent`, `sell_intent`, `enquiry_intent`, `click`, `relevance`, `clarity`,
`brand_fit`, `appeal`, `believability`, `trust`.

If the user gives their own question, write five anchors in the same style: plain first-person
sentences running from a clear "no" through a middle "not sure" to a clear "yes", in English and
German. Show them to the user in Step 3.

## Ground rules

- Call it a synthetic focus group everywhere. Never present results as real consumer research.
- Never claim statistical significance. Use "too close to call" instead.
- Never invent a benchmark result or audience data. Use only what the user gives.
- Personas are composites. Never base one on a real user, a real listing or a real conversation, and
  never put real user data into a persona.
- If a step fails twice, say what failed and what you will try next, then carry on with what works.

## Files in this skill

- `references/segments.md`: starting segments for buyers, sellers, non-users and professional sellers,
  with blueprint hints. Read in Step 1 when the user has no audience definition, and in Step 3.
- `references/measures.md`: every measure with its five anchor sentences in English and German.
  Read in Step 2 and Step 7.
