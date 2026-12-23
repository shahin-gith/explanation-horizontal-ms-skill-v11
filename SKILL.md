---
name: explanation-horizontal-ms-skill-v11
description: Explanation Horizontal MS Skill V11 — horizontal (1920x1080) Bengali explanation/tutorial videos. Lite light background, heading only at top, no subtitle, no brand text, small AI tag in one corner, centre process animation one item at a time matched to the voice (what comes from what, what is happening). Optional rounded screen-record frame mode for app/website tutorials. Use for horizontal how-to, app/website tutorial, process explanation, YouTube explainer.
version: 1.0.0
---

# Explanation Horizontal MS Skill V11

Horizontal sister of Explanation Tutorial MS Skill V9 (vertical). Same approved rules, wide canvas: use the width for left→right process flow.

## Quick start
1. One heading (the question), 3–5 spoken steps, one process chain per step.
2. Render 1920×1080, lite background rotating per step, heading top, AI tag corner, centre animation only.
3. Each item appears/acts on its naming word; previous item leaves before the next focus.
4. Frame-check a 1fps motion strip before showing. Approval gates: topic → script → example/video → upload.

## 1. Purpose & scope
- **Use:** horizontal explanation/tutorial — how an app/website/service/process works, step-by-step how-to, YouTube/Facebook big video.
- **Out of scope:** vertical Reels (use V9), documentary/map (Combined Explanation V8), news cards, Islamic amal videos (their own style), cartoon story.
- **Output:** 1920×1080 MP4, Bengali voice, soft music bed (never in Islamic content), loudnorm I=-16 TP=-1.5.

## 2. Fixed vs variable
| Fixed every run | Variable per topic |
|---|---|
| 1920×1080 horizontal | Heading text, step count (3–5) |
| Lite light background only (cream/mint/sky/peach), subtle drifting shapes/dot grid, smooth crossfade per step | Which lite colour per step |
| Heading only at top, ≥80px, dark on light, accent underline | Subject labels inside animation (≥44px) |
| **No subtitle below. No brand/kicker/counter/progress text** | Process objects (calendar, seat, card, ticket…) |
| Small "AI" tag, one top corner only | Screen-record frame mode on/off |
| One subject focus at a time; next only when voice says next | Voice, music track |
| Process animation: element moves/transforms/flows — static card fade-in is a defect | Flow direction (left→right default) |
| Element acts on naming word; spoken number = shown number | Hero number when topic has one |

## 3. Steps
1. **Script:** heading question + one spoken line per step; each line names its subject. Verify facts/claims from the maker/source; never invent prices, dates or steps.
2. **Process chain per line:** write what comes from what (e.g. date+route → seat turns green → payment → ticket). If a line has no visible process, rewrite it.
3. **Voice:** record/TTS per line, measure with ffmpeg silencedetect; scene timing from measured voice, ~0.5s gap between steps, normal speed always.
4. **Animate:** wide centre stage; item enters slow smooth (fade+scale ~0.7s), acts (cursor travels & clicks, route line draws, coin travels, check draws itself), then leaves/shrinks before next focus. Use width: source left, result right, dashed path between.
5. **Screen-record mode (app/website topics):** recording inside rounded frame with soft border on lite background; zoom/pan to clicked area on the spoken step; blur personal data; never show passwords/OTP.
6. **Check:** 1fps motion strip — different process stage every second, heading readable, no extra text, labels not covered. Fix only broken frames, new versioned filename.

## 4. Do's & don'ts
- Do: bigger text, visual = spoken subject, vary visual every step, subject label beside its object.
- Do: step dots (no numbers/text) allowed at bottom centre.
- Don't: subtitle bar, brand name, kicker pill, source pill, dark/saturated background, repeating the same card, all items shown together, pop-in without motion, covering a label with a moving object.
- Don't copy reference content/branding/music — technique only.

## 5. Unclear parts — flag, don't guess
- Channel orientation conflict (vertical channel, horizontal skill): flag + propose V9 vertical version.
- Real app screens unavailable: propose drawn UI mock (labelled generic) vs screen-record; ask once.
- Unknowns from reference: exact font/easing; our Baloo Da 2 / Noto Sans Bengali + ease-out cubic is the standing substitute.

## 6. Prompt template + checklist
```text
Explanation Horizontal MS Skill V11 দিয়ে horizontal video বানাও।
Heading: <প্রশ্ন>
Steps (voice line + process chain):
1. <line> → <object acts how>
2. <line> → <object acts how>
3. <line> → <result appears how>
Lite background, heading only, no subtitle/brand, AI tag corner, one item at a time, voice-matched.
```
Checklist: ☐ heading ≥80px readable ☐ lite bg only ☐ no subtitle/brand ☐ AI corner small ☐ one focus at a time ☐ process visible (from→to) ☐ naming-word timing ☐ labels uncovered ☐ motion strip checked ☐ facts verified
