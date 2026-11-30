---
name: campaign-display-resizes
description: Redesigns a campaign key visual for every size a channel needs, display and programmatic banners, Google image assets, social statics in 1:1, 4:5 and 9:16, out-of-home posters and DOOH screens, performance and CRM variants, by grouping sizes into layout families, designing one approved master per family, building the rest in the connected design tool, and checking each file against spec and brand. Use whenever someone needs resizes, banner sets, ad sizes, social formats, poster or screen versions, performance or retargeting variants of a key visual, or is called by campaign-adaptation with a display job brief.
metadata:
  owner: Marketing team
  install: Upload this folder as a skill in Claude (Team or Enterprise plan)
  version: "1.0"
---

# Display Resizes

A resize is a redesign, not a scale. A 728 × 90 banner and a 9:16 story need different layouts of the
same parts. This skill groups sizes into layout families, gets one master per family approved, and
builds the rest from it.

## Connections

| Placeholder | What it is for | If not connected |
|---|---|---|
| `{{DESIGN_TOOL}}` | Building sizes from layered files (for example Figma, Canva, Adobe Express with a connector) | Deliver a layout spec per size, and drafts where the session can render images |
| `{{FILE_STORAGE}}` | Reading sources and saving the files | Ask for uploads; deliver files for download |
| `{{SPEC_SHEET}}` | The media agency's current specs, including file weight limits | Use the defaults below, marked "confirm with media agency" |
| `{{OOH_SPEC}}` | The out-of-home partner's print and screen specs | Use the defaults below, marked "confirm with OOH partner" |

## Rules

- **Never change the idea or the look.** Recompose the approved parts. A new image, line or graphic
  that is not in the package is marked **Needs lead agency**.
- **Never edit the source files.** Work on copies.
- **Logo always.** The logo appears on every size, as the guidelines set it (clear space, minimum size,
  colour version).
- **Brand rules win over these defaults.** Minimum type sizes, colour use and logo placement come from
  the guidelines when they set them.

## Inputs

- key visual(s), ideally layered (Figma, PSD, AI, InDesign) with separate background, hero image,
  headline, subline, CTA, logo and legal line
- the campaign core: claim, mandatories, look rules (or ask for the claim, the logo files and the
  guidelines)
- the size list, with specs
- copy per size (from `campaign-ad-copy-adaptation` if available)
- naming rule and target folder

## Default sizes

Use `{{SPEC_SHEET}}` and `{{OOH_SPEC}}` when available. Otherwise:

| Channel | Sizes (px unless noted) |
|---|---|
| Display and programmatic | 300 × 250, 336 × 280, 728 × 90, 970 × 250, 160 × 600, 300 × 600, 320 × 50, 320 × 100 |
| Google image assets | 1200 × 628 (1.91:1), 1200 × 1200 (1:1), 960 × 1200 (4:5); logo 1200 × 1200 and 1200 × 300 |
| Social statics | 1080 × 1080, 1080 × 1350, 1080 × 1920 |
| Digital out-of-home | 1080 × 1920, 1920 × 1080 (screen specs vary by network) |
| Out-of-home print | 18/1 large poster (356 × 252 cm), city light poster (about 119 × 175 cm); print specs from the OOH partner |
| CRM | Email header 600 px wide (1200 px for high-density screens); in-app banner per app spec |

## Step 1. Take the key visual apart

List every element of the key visual and its role:

| Element | Role | Must stay? |
|---|---|---|
| Logo | Brand | Always |
| Claim / headline | Message | Always, except where the guidelines allow logo-only |
| Hero image | Idea | Always; crop allowed |
| Subline / body | Support | First to drop |
| CTA | Action | On every clickable format |
| Legal line | Mandatory | Wherever required |
| Background, texture | Look | Extend or crop |

If the key visual is flat (no layers), note which elements can be separated and which cannot. Flat
sources allow cropping and extending, not recomposing; mark recomposed sizes **Source missing** and
ask for layered files.

## Step 2. Group sizes into layout families

| Family | Ratio | Sizes | Layout rule |
|---|---|---|---|
| Strip | wider than 4:1 | 728 × 90, 970 × 250, 320 × 50, 320 × 100 | Logo + headline + CTA in a row; hero image cropped hard or dropped; no subline |
| Rectangle | about 1:1 to 1.3:1 | 300 × 250, 336 × 280, 1080 × 1080, 1200 × 1200 | Image top or behind, headline, CTA, logo; subline only if it fits at readable size |
| Landscape | about 1.9:1 | 1200 × 628, 1920 × 1080 | Image one side, text the other |
| Portrait | 4:5 | 1080 × 1350, 960 × 1200 | As rectangle, more image |
| Tall | 1:2 and taller | 160 × 600, 300 × 600, 1080 × 1920 | Stack: logo, image, headline, CTA; keep text out of platform safe zones on 9:16 |
| Distance | posters, screens | OOH, DOOH | Read in seconds from far away: headline of seven words or fewer, big logo, one image |

**Drop order** when space runs out: body copy → subline → secondary image → (never) logo, claim where
required, CTA on clickable formats, legal line where required.

**Legibility:** no live text below the guidelines' minimum. If the guidelines set none: nothing below
10 px on display banners; test every headline at 100% size, not zoomed.

## Step 3. Design one master per family

For each family, design the largest size first as the master. Show the masters together and ask the
user to approve or change them. Mark any element that is not in the package as **Needs lead agency**.

## Step 4. Build every size

**With `{{DESIGN_TOOL}}`:** build each size from its family master, using components so a change to the
master flows to every size. Crop the hero image by its focal point for each size; extend backgrounds
instead of stretching.

**Without a design tool:** if the session can render images (for example an HTML or SVG layout
exported to PNG in a code environment), build drafts that way and mark them **Draft render**. Otherwise
write a layout spec per size: canvas, grid, position and size of each element, crop of the image,
type sizes, colours.

**Animated banners:** if asked for, write a frame storyboard per size (frames, timing, loop rule from
the spec) and build it only in a tool that supports animation.

## Step 5. Performance and versioned sets

When the plan asks for variants (performance, retargeting, cities, categories, buyer and seller side):

- Build a **variant matrix**: one row per variant, one column per element that changes (headline,
  image, CTA, city or category).
- Change **one element per variant** when the variants are for testing, so the result shows what
  worked.
- For dynamic templates, keep fields as placeholders (`{{CITY}}`, `{{CATEGORY}}`, `{{PRICE}}`) and list
  the longest value each field must fit; test the layout with it.

## Step 6. Check every file

| Check | How |
|---|---|
| Size | Exact pixel dimensions, or print size with bleed from the OOH spec |
| File | Format (PNG, JPG, PDF for print), colour space (RGB screen, CMYK print), weight under the spec limit |
| Text | Spelled right, readable at 100%, inside safe zones, nothing cut off |
| Logo | Present, clear space, minimum size, right version |
| Campaign | Same idea, claim and look as the master; consistent across the set (view all sizes side by side) |
| Contrast | Text readable against its background |

Fix what fails. Compress files over the weight limit without visible loss; if that is not possible,
simplify the image and say so.

## Step 7. File and report

Save each file to the target folder with its file name, add or update its row in the asset index, and
return a short report: sizes made, sizes not made and why, open flags, and a contact sheet of the
whole set.
