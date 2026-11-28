---
name: faceless-tech-explainer
description: Produce engaging 2-5 minute tech tutorials, AI tool demos, and product videos that complete beginners can understand without code jargon. Covers beginner-friendly plain-language scripting, real moving video inside cards (zero static PPTs or data chart walls), 3x UI zoom + oversized cursor + highlight callouts, lively presenter side pop-ups, 4-8s visual refresh cadence, single-line subtitles, and a starter HTML stage blueprint.
---

# Tech explainer & AI demo production skill (`faceless-tech-explainer`)

A battle-tested production playbook for making 2-5 minute AI tutorials, tool demos, and product videos that **feel effortless to watch even if the viewer has never written a line of code**.

- **Works 100% faceless** (voiceover + live screen recordings + real moving video cards) **or with an optional** lively on-screen host/avatar (see Section 4).
- **Works completely standalone**, and gets even stronger when combined with optional companion skills from `ai-video-skills` (`distill-video`, `cover-specs`, `video-packaging`, `multi-platform-release`). If those companion skills are not installed, do not fail or search for missing folders — handle covers, titles, and export cleanly right here.
- **Always deliver a playable MP4 video**: organize every project in a clean folder (`./video-project/{assets,stage,out}/`) and render a finished `out/final_1080p.mp4` (never stop at a raw `stage.html` file). See `references/stage-blueprint.md` for the full Voice -> Single-Line ASS Subtitles -> Transparent Stage Capture -> FFmpeg MP4 pipeline.

## 0. Beginner-proof preflight (install location & missing tools)

Assume the user does not code and has never set up video tools:
1. **Skill install location**: if asked to install this skill, place the entire `faceless-tech-explainer/` folder (including `SKILL.md` and `references/`) into the active agent's local skills directory (`~/.claude/skills/`, `~/.codex/skills/`, `~/.gemini/config/skills/`, or `~/.agents/skills/` for Doubao Desktop Local PC Mode & cross-agent standard).
2. **Check & auto-install tools (ask permission once in plain words)**: test `ffmpeg -version`, `python --version` (or `python3`), `edge-tts --version`, and `node -v`. Install what is missing (`winget install Gyan.FFmpeg` / `brew install ffmpeg`, `pip install edge-tts`, `npm i playwright && npx playwright install chromium`).
3. **Never dump raw logs on beginners**: handle errors quietly, offer clean fallbacks (e.g., use user-supplied recordings or Playwright screen captures when no B-roll is provided), and talk to the user in plain everyday words.

## 1. Audience rule: zero jargon, zero lecture tone

- **Assume the viewer knows zero code.** Write every spoken sentence so someone with no technical background immediately gets it.
- **Cut developer jargon and raw data dumps**: do not recite command flags, hex codes, software licenses, median cut counts, frame counts, or wall-of-bars statistics charts. Show the **real visual result** instead of reading metrics.
- **Never expect beginners to manually clone repos or hunt for buttons.** When teaching an AI tool or skill, show the user how to hand the link or task to *any* capable AI agent they already have (e.g., Claude Code, Codex, Antigravity, Doubao Desktop Work Mode, or another agent) with one plain-language sentence so the agent handles downloading, installing, and running it.
- **Talk like an excited friend, not a lecturer.** Avoid "First / Second / Third" textbook lists, news-anchor stiffness, or hype clickbait words.

## 2. Visual system: real moving video, zero AI-PPT feel

- **Lock one clean visual identity** (for example, a dark charcoal-and-gold palette) before Episode 1. Never switch skins randomly between episodes; add new animated components inside the same visual family.
- **Backgrounds must stay alive**: lay real muted stock footage or real screen recordings on the base video track. Keep footage clear (no heavy muddy grey overlay). Never leave dead solid-black boxes filled with bullet points.
- **Every showcase card plays real moving video**:
  - Put real playing `<video>` clips (or transparent video window slots synced to a multi-track compositor) inside comparison and breakdown cards.
  - **Never stuff static screenshots or tiny 4x3 contact-sheet thumbnail walls into cards.**
  - **Never stretch or squash images non-proportionally** (no `object-fit: fill`, no cropping a square image into a thin 5:1 scrolling banner — it always turns blurry and distorted).
  - **Never draw fake animated audio wave bars** in the corner to fake motion.
- **Before vs. After must be real video vs. real video**: show the actual old boring clip playing side by side against the upgraded clip, instead of drawing static red/gold text boxes describing the difference.

## 3. Mobile-first readability & hand-holding UI demos

Most viewers watch on a 6-inch phone screen. If a label looks small on a desktop monitor, it is unreadable on mobile.

- **One big focal point per screen**: at 1080p, keep body text >= 28 px and key headlines >= 52 px. Never crowd 3-4 tiny shrunken phone screenshots side by side in one frame.
- **Show phones one at a time, large**: display a single large phone frame (65-75% of screen height) playing a real screen recording so every tap and message is crystal clear.
- **Hand-holding software tutorial trio (for teaching beginners how to use an AI agent)**:
  1. **3x localized zoom (250%-350%)** straight onto the exact button, dropdown menu, or prompt box being clicked — do not show the entire cluttered desktop window.
  2. **Oversized crisp white-and-black cursor** moving smoothly to click the exact control.
  3. **Bright yellow highlighter sweep** lighting up each phrase of the plain-language prompt inside the input box in sync with the narration.

## 4. Lively presenter integration (optional on-screen host or avatar)

If you use an on-screen presenter or digital avatar:
- **Lively, smiling, warm energy**: never stiff, deadpan, or news-anchor serious. Match voice tone and facial motion to friendly enthusiasm.
- **Half-body framing only**: avoid awkward tight face close-ups.
- **Never leave the presenter talking alone for 30 seconds**: whenever they hit a key takeaway, pop a bold **side card** or a **large single phone video window** into the right-hand safe area (never blocking the face).
- **Live talking corner bubble during UI walkthroughs**: while showing a 3x zoomed software screen, you may place a real, lip-synced, actively speaking circular video window of the presenter in the bottom-left corner (strictly real talking video — never a frozen avatar photo or fake voice bars).
- **Audio first, lip-sync second**: finalize the expressive voice track first, then drive lip-sync from that exact audio file. Never stretch silent footage to fit audio afterwards.

## 5. High-frequency pacing & sync

- **Refresh the screen every 4 to 8 seconds**: never let a single non-presenter explanatory card or static layout sit unchanged for more than 10 seconds while talking over it. Break long explanations into distinct 4-7 second visual beats.
- **No aimless slow zooms**: a purposeful push-in takes 0.55-0.95 s; dragging a zoom past 1.4 s feels like a slideshow.
- **Keyword micro-lag**: pop headlines, callouts, and highlights 0.08-0.15 s *after* the spoken keyword starts, landing cleanly in 0.22-0.30 s.
- **Natural 1.0x voice & single-line subtitles**: never speed up voice past 1.04x. Align word-level timestamps and burn clean single-line, box-free subtitles (<= 15 Chinese chars / <= 44 English chars on landscape; <= 26 chars on portrait).
- **Product demo placement**: deliver the viewer's main payoff first; weave your own product/app in naturally after the core value (never as a hard ad in the first 15 seconds).

## 6. Vertical (9:16) safe zones

On 1080x1920 vertical platforms (Shorts, TikTok, Reels): keep critical text and cards out of the top 290 px, bottom 640 px, and right 195 px (where icons sit). Always fill the bottom with live video — never leave black letterbox bars. For Shorts without custom thumbnails, put bold readable hook text inside the safe zone in the first 0.5 seconds.

## 7. Starter stage blueprint & pre-export checklist

See `references/stage-blueprint.md` for a clean, dependency-free HTML/CSS/JS component recipe (dark-gold glass theme, real-video card slots, side pop-up cards, single large phone frame, 3x UI zoom + giant cursor + yellow highlighter, and deterministic frame-by-frame rendering with zero CSS transition flicker).

Before exporting and publishing:
1. Check every claim and tool name against official docs (and never expose private keys, personal paths, or real customer data).
2. Watch the full rendered cut end to end (or run a multimodal video audit; if your agent cannot ingest MP4 directly, extract 1-fps contact sheets via `ffmpeg -i out/final_1080p.mp4 -vf "fps=1,scale=480:-1,tile=4x3" audit_%02d.jpg` and inspect every sheet) checking: audio clarity, single-line subtitles, zero language leakage, crisp aspect ratios (zero squashed images), lip-sync accuracy, and fast 4-8 s visual changes.
3. Export a finished playable MP4 at the highest resolution your workflow supports (`1920x1080` or `3840x2160` for 16:9 landscape; `1080x1920` for 9:16 vertical). If optional companion skills (`cover-specs`, `video-packaging`, `multi-platform-release`) are installed, run them next; otherwise deliver clean titles and safe-zone thumbnails directly.
