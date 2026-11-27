---
name: faceless-tech-explainer
description: Use to produce a faceless tech video of 2-5 minutes - a tutorial, an AI tool test, a product film or a comparison. Covers choosing the topic from the last 48 hours, real footage and real screen recordings instead of generated UI, one locked visual style, pacing and sync rules, voice and single-line subtitles, and review structure.
---

# Faceless tech explainer

A recipe, not a template. Numbers below are house conventions from our own production and from two third-party creators we studied; they are not platform facts. Test them against your own retention graph.

## 1. Pick the topic

- Open with a topic from the last 48 hours of real news or releases when the video is about news. Check the date, product name and numbers against the first-party source before they go on screen.
- Topics that earned views in one published channel analysis (second-hand, not verified by us): a test that spends real money or follows fixed rules ("I gave an AI 100 dollars"), a calculation that tells the viewer what they can save or earn, a strong search pain plus a specific tool name. Topics that did not: big-company gossip, macro news, vague inspiration.
- One video answers one question. Put the word people search into the first ten characters of the title, the spoken opening and the cover.

## 2. Visual system

- Lock one visual style before the first episode: colours, fonts, a small library of animated components (cards, comparison tables, callouts, counters). Every video uses the same library. Do not change skin per episode; add new components in the same style instead. Do not copy another creator's palette or subtitles.
- Background: real footage (stock or your own) and real screen recordings with a real cursor. Never draw a software interface with an image generator. When showing your own product, reproduce the real interface from its real styles, and show only states that exist: no fake pop-ups, no fake typing, no invented glow.
- The cursor is hidden until just before a click (about 0.3 s fade-in) and fades out after (about 0.35 s). While AI is working on its own, no cursor.
- No permanent corner avatar and no fake animated voice bars: give the screen to footage and recordings.
- Anonymise everything on screen: no real customers, private paths, keys or voice IDs. Use fictional data.
- No footage reuse from older videos: every picture serves this video's narration.
- A 5-second product or app transition is fine in the middle once the useful content has been delivered; the first 15 seconds are for the viewer's problem and the test conflict, not your product.

## 3. Pace and sync

- New picture every 4 to 8 seconds; no single shot over about 11 seconds; no shot repeated; no slow zoom without purpose (a push-in of 0.55 to 0.95 s is a gesture, over 1.4 s is a drift).
- When the voice says a key word, the picture changes to the matching state within about 0.08 to 0.15 s. During pauses, something local still changes every 2 to 5 seconds.
- Keep the background footage bright and clear; do not cover it with grey haze.
- Turn abstract ideas into physical images that change as the point is made:

| Abstract idea | Physical image |
|---|---|
| Quality quietly dropping | A glass of strong juice topped up with water until it is pale |
| Subscription not worth it | A scale with a price tag on one side and a few small items on the other, tipping toward the tag |
| Weekly allowance nearly used up | A 7-day water tank, level dropping day by day, "half" on day 2, "empty" on day 4 |
| Capability ceiling | Blocks stacked until a ceiling beam presses on them |
| Billing difference | Usage meter racing up against a flat monthly line |

## 4. Structure for a comparison or review

1. Open with a proof number: what you saved or got for free. Avoid frightening on-screen amounts of money in the first seconds.
2. One card per tool: one physical image, one judgment, one point an expert would argue about. Do not read specs.
3. Close with a summary table the viewer wants to screenshot.

## 5. Voice and subtitles

- Use a natural-sounding voice at 1.0x speed; do not speed it up past about 4 percent, which makes it audibly synthetic.
- Word-level timing from a speech model; subtitles on a single line, no box. As a reference line length: 15 Chinese characters, 44 English characters on landscape, 26 English characters on portrait. These are our limits for readability, not platform rules.
- Chinese and English versions are separate edits written for each audience, not translations of one script. See `multi-platform-release` for which orientation each platform wants.

## 6. Vertical (9:16) safe zones

Phone overlays cover parts of the frame. On one 1080 by 1920 phone we measured: nothing important in the top 290 px; subtitle band starting near y=1055 with a right margin of about 195 px (the like/share column sits at the right edge) and a left margin of 44 px; the bottom area below about y=1280 is covered by the caption and navigation bar. Keep text out of it, but still fill the bottom with picture; never leave empty black. Check your result with a red mask over the unsafe areas before export, and see `cover-specs` for covers.

## 7. Before export

1. Check each platform's AI-content label and disclosure rules (see `tiktok-account-setup`).
2. Export at the highest resolution your pipeline reaches and watch the whole thing once with sound; subtitles and visuals separately.
3. Title, cover and release copy: `video-packaging`, `cover-specs`, `series-release-copy`.
4. Keep a short list of the sources for every claim and number in the script, with the date of each source.
