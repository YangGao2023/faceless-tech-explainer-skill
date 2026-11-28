# Deterministic Stage Blueprint (HTML/CSS/JS Starter Components)

Use this reference when building programmatic video overlays (e.g., Playwright/Chromium frame-by-frame capture composited over live `<video>` tracks with FFmpeg or an HTML video renderer). Any coding agent can drop these patterns straight into a `stage.html` without guessing CSS tricks.

## Golden rules for flicker-free rendering

1. **Zero CSS `transition`, `animation`, or `@keyframes`.** Compute every opacity, transform, and highlight purely as a deterministic function of `t` (current timestamp in seconds).
2. **Transparent canvas over live video.** Keep `html, body, .stage { background: transparent; }` so your base `<video>` track (real B-roll or real screen recording) stays visible and moving behind frosted cards.
3. **Never put `<img>` stills inside showcase cards — and keep `.video-slot` cutouts 100% transparent.** Place the dark `.glass-card` panel around or below the media window, **never** behind the `.video-slot` itself (`background: transparent;` with border-only framing so the live `<video>` layer underneath is never darkened by a 78% black glass tint).
4. **Preserve aspect ratios strictly.** Always use `object-fit: cover` or `object-fit: contain`. Never use `object-fit: fill` or force a square crop into a wide banner.

## Locked starter palette (example dark-gold system — customize once per channel)

```css
:root {
  --bg: #0A0D12;
  --glass: rgba(14, 19, 27, 0.78);
  --gold: #E8B84B;
  --gold-bright: #FFD026;
  --text: #F8FAFC;
  --muted: #CBD5E1;
  --red: #E85545;
  --highlight-yellow: #FFE600;
}
.glass-card {
  background: var(--glass);
  backdrop-filter: blur(14px);
  border: 1.5px solid rgba(255, 255, 255, 0.14);
  border-radius: 18px;
  box-shadow: 0 24px 64px rgba(0, 0, 0, 0.56);
}
.glass-card.active {
  border-color: var(--gold);
}
```

## Component 1: Presenter side pop-up (bold takeaway card OR single large phone)

Place in the right-hand safe zone (`top: 84px; right: 64px; width: 480px;` on 1920x1080) while the presenter speaks center-frame. Never cover the face.

- **Card mode**: kicker pill (`24px`), headline (`44px` bold), giant hero word/number (`78px` `#FFD026`), and at most 3 short rows (`30px` bold).
- **Single large phone mode**: `width: 460px; height: 760px; border-radius: 42px; border: 4px solid #E8B84B;` containing one real playing screen-recording `<video>` (or transparent video slot).

```js
const clamp = (v, lo, hi) => Math.max(lo, Math.min(hi, v));
const easeOutQuart = (x) => 1 - Math.pow(1 - clamp(x, 0, 1), 4);

function sidePopupStyle(t, start, end) {
  if (t < start || t > end) return "display:none;";
  const pIn = easeOutQuart((t - start) / 0.28);
  const pOut = easeOutQuart((end - t) / 0.22);
  const op = Math.min(pIn, pOut).toFixed(3);
  const dx = ((1 - pIn) * 42).toFixed(1);
  return `opacity:${op};transform:translate3d(${dx}px,0,0);`;
}
```

## Component 2: 3x localized UI zoom + giant cursor + yellow highlighter

When teaching beginners where to click or what plain sentence to type into an AI agent:

1. **Zoom container**: set `transform-origin` to the target control `(cx%, cy%)` and smoothly interpolate `scale` from `1.0` to `2.8` over `0.65 s` (never drag past `1.0 s`).
2. **Giant white-with-black-outline SVG cursor (`84x84 px`) + gold click ripple** — drop this exact SVG directly into your stage so it stays razor-sharp on phones (interpolate `left/top` to target `(x, y)` and scale to `0.86` for `0.12 s` on click):

```html
<div id="giant-cursor" style="position:absolute;width:84px;height:84px;pointer-events:none;z-index:50;transform-origin:12px 10px;">
  <svg viewBox="0 0 64 64" width="84" height="84" xmlns="http://www.w3.org/2000/svg">
    <path d="M12 8 L12 52 L24 40 L33 57 L41 53 L32 36 L49 36 Z"
          fill="#FFFFFF" stroke="#0A0D12" stroke-width="5" stroke-linejoin="round"/>
  </svg>
</div>
<div id="click-ripple" style="position:absolute;width:96px;height:96px;border-radius:50%;border:5px solid #FFD026;pointer-events:none;z-index:49;opacity:0;"></div>
```

3. **Yellow highlighter sweep (never black text on dark bg before activation)**: keep unselected text crisp white (`#F8FAFC`), sweep `#FFE600` across, and switch ink to `#0A0D12` only once `progress > 15%`:

```css
.hl {
  display: inline; padding: 2px 6px; border-radius: 6px; color: #F8FAFC;
  background-image: linear-gradient(#FFE600, #FFE600);
  background-repeat: no-repeat; background-size: 0% 100%;
}
.hl.lit { color: #0A0D12; }
```
```js
// Inside window.__setTime(t):
const p = clamp((t - start) / Math.max(0.15, end - start), 0, 1);
el.style.backgroundSize = `${(p * 100).toFixed(1)}% 100%`;
el.classList.toggle("lit", p > 0.15);
```
4. **Live talking presenter circle (bottom-left, optional)**: `left: 56px; bottom: 72px; width: 240px; height: 240px; border-radius: 50%; overflow: hidden; border: 4px solid #E8B84B;` holding the live lip-synced presenter `<video>` track (or cut a circular FFmpeg alpha mask when compositing).

## Component 3: Real-video before/after comparison cards

Use a 2-column grid (`gap: 28px`, each card `>= 800px` wide at 1080p) where each media pane (`height: 440px`) plays real synchronized `<video>` footage (left: raw/old clip with red tag; right: upgraded clip with gold tag). Keep caption badges short (3-6 words, `>= 32px` bold) so viewers immediately compare the moving footage instead of reading paragraphs.

---

## Complete End-to-End Pipeline: Voice -> Transparent Stage -> Playable MP4

Never leave a beginner with only a `stage.html` file. Run all three steps below inside `./video-project/` to produce a ready-to-watch `out/final_1080p.mp4`.

### Step A: Free voiceover + automatic 1080p single-line `.ass` subtitles

Use `edge-tts` (`pip install edge-tts`) or the user's own voice recording to generate natural 1.0x narration + VTT timings, then convert `out/subs.vtt` directly into a crisp `1920x1080` single-line, box-free `out/subs.ass` (never rely on raw `ffmpeg -i subs.vtt subs.ass`, which defaults to tiny `384x288` text):

```bash
mkdir -p out assets stage
# Chinese lively voice example (use en-US-AndrewMultilingualNeural for English)
edge-tts --voice zh-CN-XiaoxiaoNeural --file script.txt \
  --write-media out/voice.mp3 --write-subtitles out/subs.vtt
```

Run this short Python script (`vtt_to_ass.py`) to produce crisp 1080p single-line subtitles (`<=15` Chinese chars or `<=44` English chars per line, zero grey box):

```python
# vtt_to_ass.py
import pathlib, re

vtt = pathlib.Path("out/subs.vtt").read_text(encoding="utf-8", errors="ignore")
header = """[Script Info]
ScriptType: v4.00+
PlayResX: 1920
PlayResY: 1080
WrapStyle: 2

[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
Style: Default,Arial,58,&H00FFFFFF,&H000000FF,&H000A0D12,&H00000000,-1,0,0,0,100,100,0,0,1,3,1,2,80,80,54,1

[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
"""
def split_single_line(text):
    clean = re.sub(r"<[^>]+>|\s+", " ", text).strip()
    is_cjk = bool(re.search(r"[\u4e00-\u9fff]", clean))
    limit = 15 if is_cjk else 44
    if len(clean) <= limit:
        return [clean]
    chunks, cur = [], ""
    tokens = list(clean) if is_cjk else clean.split(" ")
    for tok in tokens:
        cand = (cur + tok) if is_cjk else ((cur + " " + tok).strip())
        if len(cand) > limit and cur:
            chunks.append(cur); cur = tok
        else:
            cur = cand
    if cur: chunks.append(cur)
    return chunks

def sec(ts):
    p = [float(x) for x in ts.replace(",", ".").split(":")]
    return p[-3]*3600 + p[-2]*60 + p[-1] if len(p) == 3 else p[-2]*60 + p[-1]

def fmt_ass(x):
    return f"{int(x//3600)}:{int((x%3600)//60):02d}:{int(x%60):02d}.{int((x%1)*100):02d}"

events = []
for blk in re.split(r"\r?\n\r?\n", vtt):
    m = re.search(r"((?:\d+:)?\d{2}:\d{2}[.,]\d{3})\s*-->\s*((?:\d+:)?\d{2}:\d{2}[.,]\d{3})", blk)
    if not m: continue
    blk_lines = blk.splitlines()
    idx = next(i for i, l in enumerate(blk_lines) if "-->" in l)
    body = " ".join(l.strip() for l in blk_lines[idx + 1:] if l.strip())
    if not body: continue
    lines = split_single_line(body)
    s0, s1 = sec(m.group(1)), sec(m.group(2))
    step = (s1 - s0) / len(lines)
    for i, line in enumerate(lines):
        events.append(f"Dialogue: 0,{fmt_ass(s0 + i*step)},{fmt_ass(s0 + (i+1)*step)},Default,,0,0,0,,{line}")

pathlib.Path("out/subs.ass").write_text(header + "\n".join(events) + "\n", encoding="utf-8")
```

### Step B: Render transparent HTML stage to RGBA video (Playwright -> FFmpeg pipe)

Expose `window.__setTime = (t) => { ... }` inside `stage/stage.html`, keep `html, body { background: transparent; }`, and auto-probe `out/voice.mp3` duration so the overlay always matches the exact narration length:

```js
// render_overlay.mjs  (requires: npm i playwright && npx playwright install chromium)
import { chromium } from "playwright";
import { execFileSync, spawn } from "node:child_process";
import fs from "node:fs";
import path from "node:path";
import { pathToFileURL } from "node:url";

fs.mkdirSync("out", { recursive: true });
const FPS = 30, WIDTH = 1920, HEIGHT = 1080;
const DURATION = parseFloat(execFileSync("ffprobe", [
  "-v", "error", "-show_entries", "format=duration",
  "-of", "default=noprint_wrappers=1:nokey=1", "out/voice.mp3"
], { encoding: "utf8" }).trim());

const ff = spawn("ffmpeg", [
  "-y", "-f", "image2pipe", "-vcodec", "png", "-r", String(FPS), "-i", "-",
  "-c:v", "png", "-pix_fmt", "rgba", "out/overlay.mov"
], { stdio: ["pipe", "inherit", "inherit"] });

const browser = await chromium.launch();
const page = await browser.newPage({ viewport: { width: WIDTH, height: HEIGHT } });
await page.goto(pathToFileURL(path.resolve("stage/stage.html")).href);

for (let f = 0; f < Math.ceil(DURATION * FPS); f++) {
  await page.evaluate((t) => window.__setTime(t), f / FPS);
  const png = await page.screenshot({ type: "png", omitBackground: true });
  if (!ff.stdin.write(png)) await new Promise((r) => ff.stdin.once("drain", r));
}
ff.stdin.end();
await new Promise((r) => ff.on("close", r));
await browser.close();
```

### Step C: Composite base live video + inset real video + transparent overlay + voice + clean subtitles

- **Need `assets/base.mp4`?** Use real screen recordings, real B-roll footage, or record a live web app walkthrough via Playwright (`recordVideo`).
- **Always shift inset clips with `setpts=PTS-STARTPTS+<start_sec>/TB`** so the clip starts from its 0.0 s frame right when the card opens at `<start_sec>` (without `setpts`, the first `<start_sec>` of the clip are already skipped!).

**Full version (with inset real video card + optional soft BGM):**
```bash
ffmpeg -y \
  -stream_loop -1 -i assets/base.mp4 \
  -i assets/card_clip.mp4 \
  -i out/overlay.mov \
  -i out/voice.mp3 \
  -stream_loop -1 -i assets/bgm.mp3 \
  -filter_complex "\
    [0:v]scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,fps=30[bg]; \
    [1:v]scale=780:440:force_original_aspect_ratio=increase,crop=780:440,fps=30,setpts=PTS-STARTPTS+4/TB[card1]; \
    [bg][card1]overlay=x=100:y=320:enable='between(t,4,12)':eof_action=pass[v1]; \
    [v1][2:v]overlay=0:0:shortest=1,ass=out/subs.ass[vout]; \
    [4:a]volume=0.12[bgm]; \
    [3:a][bgm]amix=inputs=2:duration=first:dropout_transition=2[aout]" \
  -map "[vout]" -map "[aout]" -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac -b:a 192k \
  -shortest out/final_1080p.mp4
```

**Minimal version (no inset card clip and no BGM file yet — runs cleanly with just `base.mp4`, `overlay.mov`, `voice.mp3`, `subs.ass`):**
```bash
ffmpeg -y -stream_loop -1 -i assets/base.mp4 -i out/overlay.mov -i out/voice.mp3 \
  -filter_complex "[0:v]scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080,fps=30[bg];[bg][1:v]overlay=0:0:shortest=1,ass=out/subs.ass[vout]" \
  -map "[vout]" -map 2:a -c:v libx264 -crf 18 -pix_fmt yuv420p -c:a aac -b:a 192k \
  -shortest out/final_1080p.mp4
```
