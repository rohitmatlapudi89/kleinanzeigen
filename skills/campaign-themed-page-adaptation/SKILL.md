---
name: campaign-themed-page-adaptation
description: Turns a campaign into ready-to-build page packages for Kleinanzeigen's themed pages, campaign landing pages, updates to existing themed pages, magazine articles and teasers, with module structure, copy per module, SEO fields, image crops per breakpoint, tracking and accessibility notes, and a handover for the team that builds the pages. Use whenever someone needs a campaign landing page, a themed page, a magazine or guide article, page copy or SEO fields for a campaign, or is called by campaign-adaptation with a themed-pages job brief.
metadata:
  owner: Marketing team
  install: Upload this folder as a skill in Claude (Team or Enterprise plan)
  version: "1.0"
---

# Themed Page Adaptation

Brings a campaign onto Kleinanzeigen's own pages: the campaign landing page, the themed pages, the
magazine and guides. The output is a page package per page that the team building the pages
(Moccu) can put into the CMS without guessing.

## Connections

| Placeholder | What it is for | If not connected |
|---|---|---|
| `{{CMS}}` | The system the themed pages live in | Deliver page packages as documents |
| `{{CMS_MODULES}}` | The list of page modules the CMS offers | Use the default modules below, marked "map to CMS module" |
| `{{FILE_STORAGE}}` | Reading the package and saving the page packages | Ask for uploads; deliver files for download |
| `{{SEO_TOOL}}` | Search volumes and rankings | Mark keyword choices "keyword check" |
| `{{TRACKING}}` | Event and URL tracking rules | Leave `{{EVENT_NAME}}` placeholders |

## Rules

- **Never publish.** Never change a live page or enter anything in the CMS. Deliver packages.
- **Never change the idea.** Copy comes from the copy bank (`campaign-ad-copy-adaptation`); new lines are
  proposals marked **Needs lead agency**.
- **Every promise on the page is true** and matches the offer and its conditions in the brief.
- **One page, one job.** Each page has one main action (for example open the app, post a listing,
  search a category). Every module supports it.

## Inputs

- the campaign core and the copy bank
- the pages to make or update, with their URLs if they exist
- the main action and the audience side (buyer, seller, both, professional sellers) for each page
- images and videos from the package or from `campaign-display-resizes` and `campaign-video-cutdowns`
- naming rule and target folder

## Step 1. Agree the page list

For each page, write one line: page type (campaign landing page, existing themed page to update,
magazine article, guide, teaser on another page), URL (existing or proposed), audience side, main
action, and the channel that brings people there (TV, social, search, CRM). Ask the user to confirm.

## Step 2. Read what exists

For pages that already exist, open the public page and list its modules, headings, main action, and
internal links. Note what the campaign changes and what stays. For a new page, look at one or two
existing themed pages to match their structure and module style.

## Step 3. Plan the structure

Choose modules in this order and drop those the page does not need. Map each to `{{CMS_MODULES}}`
when known.

| # | Module | Job |
|---|---|---|
| 1 | Hero | Key visual, claim, one line on what the page offers, main CTA |
| 2 | Campaign film | The film or a cut, with subtitles, poster frame, no autoplay with sound |
| 3 | Benefits | 2–4 reasons, short headline and one sentence each, matched to the audience side |
| 4 | How it works | 3–4 steps to the main action |
| 5 | Trust and safety | What protects buyers and sellers, linked to the safety pages |
| 6 | Entry points | Links into categories, cities or searches that fit the campaign |
| 7 | Stories or examples | Content from the campaign (people, finds, items) |
| 8 | FAQ | Questions people really ask about the offer or the topic, with short answers |
| 9 | App download | Store badges and a QR code for desktop visitors |
| 10 | Legal | Offer conditions and mandatory lines |

## Step 4. Write the page

For each module: heading, body copy, CTA label and link target, from the copy bank. Then the SEO fields:

| Field | Rule |
|---|---|
| Title tag | About 60 characters or fewer; main topic first; brand at the end |
| Meta description | About 155 characters or fewer; the offer and the action |
| H1 | One per page; can differ from the title tag |
| URL slug | Short, lower case, German words, hyphens, no umlauts (ae, oe, ue, ss) |
| Heading order | H2 per module, H3 inside; no skipped levels |
| Internal links | To the categories, cities and help pages the page mentions |
| Image alt text | Says what the image shows and why it is there; empty for decoration |

Use `{{SEO_TOOL}}` to check the main topic's search terms when connected; otherwise mark the title,
H1 and slug "keyword check".

For a magazine article or guide, write the full text with an intro that answers the reader's
question in the first two sentences, subheadings every 3–4 paragraphs, and the campaign's main
action placed where it helps the reader, not only at the end.

## Step 5. List the images and tracking

**Images:** one row per image: module, source file, crop for desktop (for example 16:9) and mobile
(for example 4:5 or 1:1), focal point, alt text. Send new crops to `campaign-display-resizes` as a job.

**Tracking:** one row per CTA and link: label, target URL, event name (`{{EVENT_NAME}}` per the
`{{TRACKING}}` rules), and the campaign parameters for incoming traffic.

## Step 6. Check

- Every module supports the page's main action; nothing competes with it.
- Copy proofread (spelling, umlauts, the brand's form of address, German typography).
- Offer and conditions match the brief.
- Mobile first: the hero, the main CTA and the film work on a phone screen.
- Accessibility: heading order, alt texts, link texts that say where they go, subtitles on video,
  readable contrast.

## Step 7. Deliver the page package

One document per page in the target folder:

1. Page summary: type, URL, audience side, main action, channels sending traffic
2. Module list with copy per module
3. SEO fields
4. Image list with crops
5. Tracking list
6. Open questions and flags

Where helpful, add a simple wireframe of the page (an HTML mock-up as a Claude artifact) marked
"Wireframe for structure, not design". Draft a handover note to the page team; do not send it.
Add each page to the asset index and return a short report.
