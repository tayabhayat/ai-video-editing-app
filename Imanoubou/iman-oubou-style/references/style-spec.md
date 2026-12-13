# Iman Oubou Instagram Reel Style Specification

Complete visual, motion, typography, layout, and audio specification derived frame-by-frame from the 4 reference reels (`1.mp4`, `2.mp4`, `3.mp4`, `4.mp4`).

---

## 1. Technical Baseline (FFprobe & EBU R128 Measurements)

| Reference | Resolution | Aspect | FPS | Duration | Video Bitrate | Audio | Integrated Loudness | LRA | True Peak | Scene Cuts |
|---|---|---|---|---|---|---|---|---|---|---|
| `1.mp4` | `720×1280` | `9:16` | `30` | `44.43 s` | `496 kbps` | `44.1 kHz` stereo | `-14.1 LUFS` | `2.5 LU` | `-0.7 dBFS` | `15` cuts (~3.0 s avg) |
| `2.mp4` | `1080×1920` | `9:16` | `30` | `48.27 s` | `1733 kbps` | `44.1 kHz` stereo | `-14.1 LUFS` | `2.8 LU` | `+0.9 dBFS` | `22` cuts (~2.2 s avg) |
| `3.mp4` | `1080×1920` | `9:16` | `25` | `63.52 s` | `2404 kbps` | `48.0 kHz` stereo | `-14.1 LUFS` | `2.0 LU` | `-0.5 dBFS` | `23` cuts (~2.8 s avg) |
| `4.mp4` | `1080×1920` | `9:16` | `30` | `59.10 s` | `2237 kbps` | `44.1 kHz` stereo | `-14.1 LUFS` | `2.3 LU` | `-0.9 dBFS` | `31` cuts (~1.9 s avg) |

**Delivery Master Spec:** `1080×1920` (`9:16` vertical, or `2160×3840` when 4K source is supplied), `30 fps`, H.264 High/Main `yuv420p`, `bt709`, AAC stereo `48 kHz`. Target loudness `-14.1 LUFS` with a `-1.0 dBTP` limiter ceiling (keep speech tightly leveled within `2.0–2.8 LU` LRA).

---

## 2. Measured Color Palette

### Primary Brand & Accent Colors
- **Deep Forest Green (Brand Anchor):** `#244B39` (radial center `#325342`, radial edge `#182921`) — used for kinetic intercut backgrounds, stacked keyword badges (`VISUAL` / `TEXT` / `SPOKEN HOOK`), pill highlights (`product launches`), and condensed uppercase statements (`AND IT TOOK ME`, `OR PAYING AN AGENCY`).
- **Terracotta / Coral Pill Accent:** `#CE6E5A` — used for tilted or inline keyword highlight pills (`tools`, `Claude prompt`, `most people`, `video is weak`, `what to change`, `11-point checklist`).
- **Warm Gradient Pill:** Linear gradient `#244B39` (left) → `#B96D4B` (right) with pure white `#FFFFFF` uppercase text (`YOUR VOICE`, `POSITIONING`, `OFFER VALUE`, `email platform`).
- **Hero Serif Yellow & End-CTA Gold:** `#FBF34D` / `#FEFF7A` with soft golden drop glow `rgba(251, 243, 77, 0.55)` — used exclusively on the hero serif emphasis word (`agrees`, `Claude`, `prompt`, `guide`, `curiosity`, `every line`) and End-CTA hero keyword (`HONEST`, `MCP`, `VIDEO`).

### Canvas & Card Surfaces
- **Pure White UI Canvas:** `#FFFFFF` (and cool UI backdrop `#E7E7E7` / `#F2F4F8` for SaaS cards).
- **Warm Paper / Claude Cream:** `#F5F1EE` / `#F7F6F4` (editorial SaaS cards and stacked gradient badges).
- **Pure Black CTA / Card Backdrop:** `#000000` (and dark scratched texture `#0B0B0C` for isolated numbered feature pills).
- **Textured Indigo-Rose Watercolor Backdrop (`4.mp4`):** Deep Indigo `#010052` blending into Rose Pink `#F0AFCB` with woven canvas grain, feathered softly into `#FFFFFF` edges.

### 4-Layer Numbered Feature Card Spectrum (`4.mp4`, `18.5s–35.0s`)
1. **Layer 1 (Amber):** Badge `#E1A128`, Fill `#FEFBE8`, Border `#F2C94C`
2. **Layer 2 (Blue):** Badge `#1679E3`, Fill `#ECF5FF`, Border `#5BA4F5`
3. **Layer 3 (Purple):** Badge `#983DF3`, Fill `#F4ECFF`, Border `#A55DF7`
4. **Layer 4 (Green):** Badge `#1BB962`, Fill `#ECFFF2`, Border `#4CE08A`

---

## 3. Typography & Caption System

All sizes below are specified for a `1080×1920` canvas (multiply by `2` for `2160×3840`).

### Typeface Pairing (High-Contrast Editorial System)
1. **Clean Geometric Sans (`Plus Jakarta Sans` / `Inter` / `Helvetica Neue`):**
   - Weights `600` (SemiBold) and `700` (Bold) for everyday talking-head captions, setup lines, UI pill captions, and card titles; `500` for card subtitles.
   - Tight negative tracking: `-0.02em` to `-0.03em`.
2. **Editorial Display Serif (`Playfair Display` / `Georgia` / `Instrument Serif`):**
   - Bold `700` for high-contrast hero emphasis words (`agrees`, `workflow`, `Claude`, `prompt`, `curiosity`, `every line`, `across 4 layers`) and glowing gold End-CTA keywords (`HONEST`, `MCP`, `VIDEO`).
   - Mixed inline or stacked directly under the white sans setup line so the viewer's eye locks on the serif word.
3. **Tall Condensed Display (`Oswald` / `Anton` / `Bebas Neue`):**
   - Weight `700` uppercase, tight line-height `0.92`, size `96–140px`, used for full-screen high-impact typography intercuts (`FIX THAT`, `AND IT TOOK ME FIVE MINUTES TO FIND OUT`, `OR PAYING AN AGENCY TO DIG INTO IT`, `GUESSING WHAT WORKS & KNOWING WHAT WORKS`).

### 5 Distinct Caption Modes (Never Use Generic Karaoke Boxes)
1. **Standard Talking-Head Caption (Clean Overlay):**
   - `1–3 words` per phrase, sentence-case or lowercase (`exactly where`, `it went.`, `what makes this`, `before you`), centered at `y ≈ 1160–1260px` (above the chest/mic or right across the collar).
   - White `#FFFFFF`, `42px` bold, `1.5px` dark stroke or crisp drop shadow `0 2px 10px rgba(0,0,0,0.65)`.
2. **Two-Tier Mixed Sans + Yellow Serif Accent:**
   - Top setup phrase in white sans (`36–42px`, `fontWeight: 700`), stacked tightly (`-6px` line gap) over the hero word(s) in `#FBF34D` serif (`86–108px`, `fontWeight: 700`) with warm dark shadow (`0 4px 18px rgba(0,0,0,0.45)`).
   - Seen across `1.mp4` (`when it / agrees`), `2.mp4` (`this give / Claude` + tilted `#CE6E5A` `tools` pill), and `4.mp4` (`and Claude / prompt`).
3. **Inline Color Highlight Pill:**
   - Key phrase placed inside a tight pill (`border-radius: 14–18px`, `padding: 8px 20px`) in Forest `#244B39` (`product launches`), Coral `#CE6E5A` (`Claude prompt`, `most people`, `video is weak`, `what to change`, `11-point checklist`), or Warm Gradient `#244B39 → #B96D4B` (`email platform`).
4. **Adaptive UI-Context Pill Caption:**
   - Centered above or directly below light/dark UI screenshots (`y ≈ 360px` above card or `y ≈ 1310px` below card).
   - **On light white/cream UI:** `#000000` pill (`1.mp4`, `2.mp4`, `4.mp4`) or `#838383` slate pill (`3.mp4`) with `#FFFFFF` bold sans text (`36px`).
   - **On dark UI (`3.mp4` at `43.0s`):** `#FFFFFF` white pill with `#111315` dark bold text (`I could do this`, `just by typing`, `in the URL.`).
5. **Hook Banner (`0.0s–2.5s`):**
   - **White Rounded Pill Card (`1.mp4`):** `#FFFFFF` box, `border-radius: 24px`, `padding: 24px 36px`, `#000000` bold uppercase sans (`50px`). Used when presenter wears dark colors.
   - **Full-Width Black Ribbon (`4.mp4`):** `#000000` full-width bar (`1080×165px` at `y ≈ 1310px`), `#FFFFFF` bold uppercase sans (`48px`). Used when presenter wears light/cream colors.
   - **Two-Color Kinetic Text Hook (`2.mp4`):** Full-width bold uppercase sans (`68px`), line 1 `#FFFFFF`, line 2 `#FBF34D`, with heavy black shadow across the chest.

---

## 4. Safe Zones & Talking-Head Framing

- **Instagram Reels HUD Avoidance (`1080×1920`):**
  - Top HUD reserve: `y < 210px` (status bar, Reels title).
  - Right icon rail reserve: `x > 940px` below `y = 1000px` (like, comment, share, save buttons).
  - Bottom caption/account reserve: `y > 1540px` (username, caption snippet, audio marquee).
  - **Primary Visual Stage:** `x: 60..960`, `y: 260..1460`.
- **Bottom Gradient Vignette (`1.mp4`, `2.mp4`, `4.mp4`):**
  - Measured luminance drops smoothly from natural brightness at `y = 70%` (`lum ~98`) → `y = 85%` (`lum ~31`) → `y = 95%` (`lum ~13`) → `y = 99%` (`lum ~4`).
  - Always overlay `linear-gradient(to bottom, rgba(0,0,0,0) 68%, rgba(0,0,0,0.85) 92%, rgba(0,0,0,0.97) 100%)` on talking-head footage so lower-mid captions and hook banners remain 100% legible without washing out the presenter's face.
- **Presenter Framing & Punch-In Zooms:**
  - Tight chest-up portrait crop; eyes sit at `y ≈ 26%–35%` (`500–670px`), chin at `y ≈ 46%–52%`, hand-held lav mic held cleanly at `y ≈ 56%–65%` (`1080–1250px`).
  - **Emphasis Punch-In:** Instant or 4-frame spring scale jump from `1.0×` to `1.12×–1.18×` centered on the nose bridge on key thesis turns or rhetorical questions (`4.mp4` `13.5s` `does my AVATAR look`), snapping back to `1.0×` on the next sentence cut.

---

## 5. Layout & Motion Templates (`1.mp4`–`4.mp4`)

1. **Alternating Full-Screen Kinetic Intercuts (`1.mp4`, `3.mp4`, `4.mp4`):**
   - Rapid `0.4s–0.8s` (`12–24 frame`) cuts alternating **Forest `#244B39` bg + `#FFFFFF` text** ↔ **Pure `#FFFFFF` bg + `#244B39` text**, revealing 1–3 words per cut (`so you don't even` → `have to` → `review them` → `yourself`).
2. **Light-Mode SaaS / Analytics UI Card (`1.mp4`, `2.mp4`, `3.mp4`, `4.mp4`):**
   - Centered card (`width: 880–940px`, `border-radius: 24px`, crisp `#FFFFFF` surface, `1px solid #E5E7EB`, shadow `0 20px 60px rgba(17,19,21,0.14)`) floating on `#E7E7E7` / `#F7F6F4` canvas.
   - Features animated KPI counters + smooth sparkline paths with red/green delta pills (`↓ 30.00%` `#FEE2E2`/`#DC2626`, `↑ 80.00%` `#DCFCE7`/`#16A34A`), horizontal carousel slide (`3.mp4` `8.0s`) swapping a declining chart for a rising one, or progressive typing + mouse cursor click + slow smooth camera push-in (`1.0× → 1.25×`) toward the active input field.
3. **4-Layer Stacked Feature Pill Cards (`4.mp4`, `18.5s–35.0s`):**
   - Header `across` (sans) + `4 layers` (bold serif) at top (`y ≈ 360px`), followed by 4 staggered rounded pill cards (`height: 150px`, `border-radius: 44px`, `gap: 28px`).
   - Left detached badge (`96×112px`, `border-radius: 20px`) pops in with `cardPop` spring; right bordered tinted pill slides smoothly out from behind/right of the badge, followed by sequential solo-focus full-screen dark textured cards (`#0B0B0C` with faint film scratches) as each layer is explained.
4. **2×3 B-Roll Montage Grid (`4.mp4`, `2.5s–5.3s`):**
   - Full-canvas white `#FFFFFF` grid with `18px` gutters, `2 columns × 3 rows` of `border-radius: 26px` lifestyle/AI video tiles swapping clips every `~15 frames` (`0.5s`) while an adaptive black pill caption sits centered.
5. **7-Card Radial Orbit Cluster (`4.mp4`, `16.5s–18.0s`):**
   - White `#FFFFFF` canvas with bold serif header (`I judge / every video`) above 7 rounded-square thumbnails (`210×210px`, `border-radius: 24px`) orbiting slowly around `(540, 1080)` with soft ambient shadows.
6. **Circular PiP & iPhone Reels Mockup (`2.mp4` `18.5s–21.0s`, `4.mp4` `20.0s–22.0s` & `35.5s–40.0s`):**
   - Either Forest `#244B39` canvas with centered circular presenter (`320px` dia) and tilted outlined black pills popping around it, OR Indigo-Pink watercolor backdrop (`#010052 → #F0AFCB`) with concentric `2px` black rings (`r=240, 340`) and orbiting white pill tags (`FORMAT`, `ANGLE`, `TOPIC`), transitioning seamlessly into a bottom-anchored iPhone frame showing the Reels UI.
7. **Split-Screen Presenter + UI Card (`3.mp4`, `0.0s–2.4s`, `10.0s–11.9s`):**
   - Pure white top canvas holding a bordered UI/calendar/analytics card (`y: 120..820`), with the presenter scaled into a `border-radius: 40px` bottom card (`y: 900..1920`) and crisp caption near her hairline (`y ≈ 890px`).
8. **Signature End-CTA Card (`1.mp4`, `2.mp4`, `4.mp4`):**
   - Pure `#000000` full-screen canvas, two-line centered hierarchy:
     - Line 1: `comment` (or `and comment`) in `#FFFFFF` sans `46px`
     - Line 2: keyword (`HONEST`, `MCP`, `VIDEO`) in `#FBF34D` glowing bold serif `116px` (`text-shadow: 0 0 36px rgba(251,243,77,0.6)`)
     - Line 3 (optional fade-in): payoff promise (`and I'll send it to you`) in `#FFFFFF` sans `36px`.

---

## 6. Audio Pacing & SFX Timing

- **Zero Dead Air:** All silence gaps `> 80ms` are tightened on word boundaries (`faster-whisper` timestamps + `30ms` linear audio crossfades/`afade`), yielding `0–2` brief pauses per 60s reel.
- **High Transient Density:** `~1.8–2.3` audio/visual beats per second (`88–137` transients per `45–63s` reel).
- **SFX Placement:** Subtle soft whoosh on card/intercut slides, crisp UI pop (`-18 dB` under voice) on each numbered pill badge and floating tag entrance, and gentle low-end riser into the final `#000000` End-CTA card.

