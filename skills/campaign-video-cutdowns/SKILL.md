---
name: campaign-video-cutdowns
description: Turns a master campaign film into every cut a channel needs, 6-second bumpers, 10, 15, 20 and 30-second cuts, vertical 9:16, 4:5 and 1:1 reframes, silent versions with burned-in subtitles and DOOH loops, by planning each cut as an edit decision list, getting it approved, building it with the connected video tool, checking it and filing it. Use whenever someone needs cut-downs, shorter versions, bumpers, vertical or square versions, subtitled or silent versions of a film or TV ad, or is called by campaign-adaptation with a video job brief.
metadata:
  owner: Marketing team
  install: Upload this folder as a skill in Claude (Team or Enterprise plan)
  version: "1.0"
---

# Video Cut-downs

Makes shorter and reshaped versions of a master film without changing what the film is. Every cut
is planned on paper first (an edit decision list), approved, then built.

Claude cannot watch video as video. It works from the script, the shot list or edit decision list
from the agency, and still frames taken from the film. Say this to the user when the package has no
script or shot list.

## Connections

| Placeholder | What it is for | If not connected |
|---|---|---|
| `{{VIDEO_TOOL}}` | Cutting, reframing, subtitling and exporting (an editing tool with a connector, or a code environment with ffmpeg) | Deliver the approved edit decision lists and storyboard strips for an editor |
| `{{FILE_STORAGE}}` | Reading the master and saving the cuts | Ask for uploads; deliver files for download |
| `{{SPEC_SHEET}}` | The media agency's current video specs | Use the defaults below, marked "confirm with media agency" |

## Rules

- **Never change the idea.** Cut, shorten, reframe, subtitle. Do not add scenes, lines or music that
  are not in the package. A cut that needs a new element is marked **Needs lead agency**.
- **Never edit the master file.** Work on copies.
- **Rights.** Check that the music, talent and footage rights allow each length and channel. If the
  rights say "no cut-downs below 15 s" or "TV only", stop for those cuts and say so.
- **End card on every cut** (logo, claim, CTA as the guidelines set it) unless the placement forbids it.

## Inputs

From a job brief (campaign-adaptation) or from the user:

- master film(s), ideally also the textless and music-only versions, and audio stems
- script, shot list or edit decision list with timecodes
- the campaign core: idea, claim, hero moments, mandatories (if no campaign core, ask for the claim,
  the end card and the 3–5 moments that matter most)
- the list of cuts to make, with specs
- copy for supers, subtitles and CTAs (from `campaign-ad-copy-adaptation` if available)
- naming rule and target folder

## Default cut menu

Use `{{SPEC_SHEET}}` when available. Otherwise these defaults:

| Cut | Length | Ratios | Typical use | Sound |
|---|---|---|---|---|
| Bumper | 6 s | 16:9, 9:16 | YouTube bumper, programmatic | On, with supers |
| Short | 10 s | 9:16, 1:1 | Social, DOOH | Off-first: subtitles |
| 15 s | 15 s | 16:9, 9:16, 4:5, 1:1 | TV/CTV, YouTube, social | Both |
| 20 s | 20 s | 16:9 | TV/CTV, YouTube | On |
| 30 s | 30 s | 16:9 | TV/CTV (if the master is longer) | On |
| DOOH loop | as the screen needs | 9:16, 16:9 | Digital out-of-home screens | None: text carries the message |

| Ratio | Resolution |
|---|---|
| 16:9 | 1920 × 1080 |
| 9:16 | 1080 × 1920 |
| 4:5 | 1080 × 1350 |
| 1:1 | 1080 × 1080 |

File: MP4 (H.264), the master's frame rate. Audio for TV: EBU R 128 loudness (−23 LUFS) unless the
spec sheet says otherwise; for online, the spec sheet's target.

---

## Step 1. Map the master

Build a **shot map** of the master: one row per shot.

| # | In | Out | Length | What we see | Voice-over / dialogue | Supers | Music | Beat |
|---|---|---|---|---|---|---|---|---|

- Take timecodes from the agency's edit decision list or shot list when there is one.
- If not, and a code environment is available, extract one still per second and one at each detected
  shot change, look at them, and build the map from the stills and the script.
- **Beat** marks the role of each shot in the story: hook, set-up, turn, hero moment, payoff, claim,
  end card. Mark the hero moments from the campaign core.
- Note where the music has natural edit points (the start of a bar or a phrase, a hit, the ending).

Show the shot map as a table with a strip of stills.

## Step 2. Plan each cut

Follow these rules by length:

| Length | What it keeps |
|---|---|
| 6 s | One hero moment, the claim, the logo. No story. Brand visible from the first second |
| 10 s | Hook + one hero moment + end card |
| 15 s | Hook + set-up + payoff + end card. One message only |
| 20 s | As 15 s, with one more beat that carries the idea |
| 30 s | The story in short; cut inside shots rather than dropping beats |

General rules:

- **First 2 seconds** must work for social and online: start on the strongest image, not on a slow
  build. For TV, the master's opening can stay.
- **Keep spoken sentences whole.** Never cut a voice-over or dialogue line in the middle.
- **Cut music on its edit points.** End on the track's ending or a clean hit. If no clean edit exists,
  mark the cut **Music edit needed** for the editor or the agency.
- **End card:** at least 2 seconds, longer for TV if the master's end card is longer. Never shorten
  the legal line's time on screen below what the guidelines require.
- **Sound off:** for social and DOOH, the cut must make sense without sound. Burned-in subtitles for
  every spoken word; supers carry the key message.

**Reframing for 9:16, 4:5, 1:1:**

- For each shot, note the focal point (faces, the item, the action) and the horizontal position of
  the crop that keeps it.
- Where the focal point moves, plan the crop to follow it (a start and end position).
- Where no crop works (two people at the edges of a wide shot), swap the shot for another from the
  same beat, or mark **Reframe not possible**.
- Keep text, faces and the logo inside the platform's safe zone: on 9:16, keep key text out of the top
  and bottom areas where the app shows its buttons and captions (use the platform's safe-zone
  overlay when available).

## Step 3. Write the edit decision list

One table per cut. The lengths must add up exactly to the target length.

```
Cut: KA_<Campaign>_YT_Bumper_06s_16x9_<Version>_DE
Target: 6.00 s | Ratio 16:9 | Sound on

| # | Source | In | Out | Length | Crop (x) | Supers / subtitles | Audio |
|---|--------|----|-----|--------|----------|--------------------|-------|
| 1 | Master 30s | 00:00:12:05 | 00:00:14:20 | 2.60 | full | — | music from bar 5 |
| 2 | Master 30s | 00:00:21:10 | 00:00:22:20 | 1.40 | full | super: [line] | |
| 3 | End card | 00:00:27:00 | 00:00:29:00 | 2.00 | full | claim + logo | music button |
Total: 6.00 s
```

Add one line under each list: which hero moments it keeps, and any flag (Needs lead agency, Music
edit needed, Reframe not possible, Rights to confirm).

## Step 4. Get approval

Show every edit decision list with a strip of stills (one per row). Ask the user to approve, change
or drop each cut. If a cut is flagged **Needs lead agency**, draft the question for the agency and
build the cut only after the answer.

## Step 5. Build the cuts

**With `{{VIDEO_TOOL}}`:** build each cut from its approved list: trim, assemble, reframe, add supers
and subtitles from the copy, add the end card, set audio levels, export to the spec.

**In a code environment with ffmpeg:** use it the same way (trim and join segments, crop and scale for
the ratio, burn subtitles from an `.srt` you write from the copy, normalise loudness, encode to MP4).
Work on copies. Keep the commands you ran in the cut's report so the build can be repeated.

**With neither:** deliver the edit decision lists, stills and subtitle files as the editor's package.

## Step 6. Check every cut

| Check | How |
|---|---|
| Length | Exact to the frame |
| Ratio and resolution | Match the spec |
| Cuts | No black or flash frames; take a still at every cut point and look |
| Framing | Stills from the start, middle and end of each reframed shot keep the focal point |
| Text | Supers and subtitles readable, spelled right, inside the safe zone, on screen long enough to read |
| Audio | No clipped words, no music jumps; loudness to spec |
| Mandatories | Logo, claim and legal line present and on screen for the required time |
| File | Format, codec, size, name |

Fix what fails and check again.

## Step 7. File and report

Save each cut to the target folder with its file name. Add or update a row in the asset index for each
cut. Return a short report: cuts made, cuts not made and why, flags still open, and the edit decision
lists.
