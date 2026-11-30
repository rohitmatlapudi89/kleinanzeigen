# Creative attribute taxonomy

Code every creative against these attributes in Step 3. One row per creative. Use only the listed
values; if a value does not fit, use `other: [short description]` and tell the user, so the team can
decide whether to add it.

`unclear` is always allowed. Use it whenever you cannot see enough to decide.

## 1. Delivery

| Attribute | Values | How to decide |
|---|---|---|
| Channel | meta, tiktok, youtube, google, pinterest, other | From the data source |
| Placement | feed, stories/reels, in-stream, search/discovery, mixed | From the placement breakdown; `mixed` if no single placement has 70%+ of impressions |
| Format | static, carousel, video, collection, other | From the creative |
| Aspect ratio | 9:16, 4:5, 1:1, 16:9 | From the file |
| Video length | ≤6s, 7–15s, 16–30s, 31–60s, 60s+ | From the file or the data |

## 2. Hook (first 1–2 seconds of a video, or the first thing the eye lands on in a static)

| Attribute | Values | How to decide |
|---|---|---|
| Hook type | person to camera, item in hand, problem shown, question on screen, surprising number, before/after, transformation, text only, logo/brand first, scene/lifestyle | What is on screen in the first second. Pick the dominant one |
| Face in first second | yes, no | A human face clearly visible |
| Text on screen in first second | none, short (≤6 words), long (7+ words) | Count the words |
| Movement in first second | static frame, slow, fast cut | Number of cuts or visible motion |
| Brand shown in first 3 seconds | yes, no | Logo, brand colour block or brand name visible or spoken |

## 3. Message

| Attribute | Values | How to decide |
|---|---|---|
| Main angle | earn money, save money, declutter/space, sustainability/reuse, find something special, local/neighbourhood, convenience (shipping, payment), trust/safety, community/people, category-specific, other | The one benefit the ad leads with |
| Side of the marketplace | buyer, seller, both, professional seller | Who the ad asks to act |
| Category shown | the category of the main item (for example furniture, fashion, electronics, vehicles, property, family/baby), several, none | From the item in the creative |
| Offer or incentive | none, price/discount, free feature, shipping offer, other | Stated in the creative or copy |
| Proof | none, number/statistic, testimonial, creator, rating, press | Anything offered as evidence |
| Local reference | none, city named, local landmark/scene | Named place or recognisable local scene |

## 4. Execution

| Attribute | Values | How to decide |
|---|---|---|
| Production style | studio/polished, creator/UGC style, screen recording (app), animation/motion graphics, mixed | Overall look |
| Talent | none, creator/influencer, real user, actor, staff | Who appears. Use `creator/influencer` only if known to be one |
| Voice-over | none, creator voice, professional voice, text-to-speech | Audio track |
| Music | none, trending/licensed track, background music | Audio track |
| Subtitles | yes, no | Burned-in captions of the spoken words |
| App shown | no, briefly, main focus | Screens of the product |
| Text density (static) | low (≤10 words), medium (11–25), high (26+) | Count words on the image |
| Tone | humorous, emotional, practical/informative, aspirational, urgent | Dominant tone |

## 5. Call to action

| Attribute | Values | How to decide |
|---|---|---|
| CTA in creative | none, spoken, on screen, both | Inside the image or video, not the button |
| CTA wording type | download/install, post a listing, browse/discover, sell now, learn more, other | The ask |
| CTA button | the platform's button label | From the ad data |
| Landing | app store, app deep link, website home, category page, listing page, post-a-listing flow, other | From the landing URL |

## Coding notes

- A carousel: code the first card for hook attributes, and the whole set for message attributes.
- Variants of one concept (same video, different first frame): code each variant separately. These
  are the best evidence you will get, because only one thing changed.
- If the team already uses its own naming convention in ad names (for example
  `TT_SELL_HOOKHAND_916_v2`), map it to this taxonomy once, show the mapping to the user, and use it
  to check your visual coding.
