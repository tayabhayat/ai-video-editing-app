---
name: iman-oubou-style
description: Edit talking-head, B-roll, or screen-recording footage into Iman Oubou's signature 9:16 vertical Instagram Reel style using Whisper word-level transcription, Remotion motion graphics, and FFmpeg compositing. Trigger whenever a user uploads raw video footage or asks to edit a Reel/Short/TikTok in Iman Oubou's editorial aesthetic (high-contrast sans/serif captions, forest green & coral accent pills, crisp light-mode SaaS/analytics UI cards, kinetic intercuts, 4-layer feature checklists, circular PiP, and glowing gold End-CTA cards).
---

# Iman Oubou Instagram Reel Style Editor

Transform raw talking-head footage, screen recordings, and B-roll into a tight, zero-dead-air `1080×1920` (`9:16`) vertical Reel matching Iman Oubou's editorial system.

Load [references/style-spec.md](references/style-spec.md) for the exact visual design bible and [assets/theme.json](assets/theme.json) for machine-readable colors, typography scales, safe zones, springs, and audio targets.

---

## Non-Negotiable Production Rules

1. **Never modify original source footage.** Put all intermediate and final files inside `edit/<project>/`.
2. **Word-level transcription first.** Use local `faster-whisper` (or `mlx-whisper` on Apple Silicon) with `word_timestamps=True`. Never re-transcribe unchanged sources.
3. **Zero dead air with click-free cuts.** Trim pauses `> 80ms` strictly on word boundaries (`30–50ms` padding) and apply `30ms` linear `afade=t=in/out` at every segment edge so cuts flow cleanly at `~1.8–2.3` beats/sec.
4. **Frame-driven Remotion motion only.** Drive every entrance, scale, and counter via `useCurrentFrame()`, `spring()`, and `interpolate()` against `assets/theme.json`. Never use CSS animations or transitions.
5. **Captions composite LAST (or inside the top layer above graphics/vignette)** inside Instagram Reel safe zones (`y: 260–1460`, `x: 60–960`).
6. **Verify before delivery.** Inspect contact sheets of rendered frames at every cut/transition and run `ffprobe` + `ebur128` loudness verification.

---

## Step-by-Step Workflow

### Step 1 — Intake, Probe & Safe-Zone Check

1. Probe every input clip (`ffprobe -v error -show_format -show_streams <file>`) and record resolution, exact FPS, duration, audio sample rate, and SHA-256.
2. Extract 3–5 representative frames of the talking-head footage (`ffmpeg -ss <t> -i <src> -frames:v 1`) and verify:
   - Presenter eye line (`y ≈ 26%–35%`), chin (`y ≈ 46%–52%`), and handheld mic position (`y ≈ 56%–65%`).
   - Wardrobe tone (dark wardrobe → use **White Rounded Hook Banner** `#FFFFFF`/`#000000`; light/cream wardrobe → use **Full-Width Black Hook Ribbon** `#000000`/`#FFFFFF`).
3. Normalize working timeline to `1080×1920` (`30 fps`, `bt709`), or `2160×3840` if 4K vertical delivery is requested.

### Step 2 — Word-Level Transcription & Jump-Cut Assembly

1. Extract `16 kHz` mono PCM WAV and run local Whisper word-level transcription:
   ```python
   from faster_whisper import WhisperModel
   model = WhisperModel("medium", compute_type="auto")
   segments, _ = model.transcribe("audio_16k.wav", word_timestamps=True)
   ```
   Save `edit/<project>/transcript.json` with exact `{word, start, end}` entries.
2. Identify retakes, stumbles, and silences `> 80ms`. Build an cut EDL (`cut_edl.json`) snapping edges to word boundaries (`±40ms` pad).
3. Extract clean segments with `30ms` audio fades (`afade=t=in:st=0:d=0.03,afade=t=out:st={dur-0.03}:d=0.03`), concatenate into `edit/<project>/base_cut.mp4`, and re-map word timestamps to output-timeline seconds:
   `out_t = word_t - seg_start + seg_offset`.

### Step 3 — Beat Mapping & Editorial Directive

Map the output transcript into sequential visual beats in `edit/<project>/editorial-directive.json` (each beat `1.5–4.0s` max so visuals never stagnate):

| Beat Role | Recommended Treatment (`style-spec.md` Template) |
|---|---|
| **0.0–2.5 s Hook** | Talking head + bottom vignette + **Hook Banner** (white pill or black ribbon) OR two-line white/yellow kinetic hook + optional `2×3` B-roll grid (`0.5s` swaps). |
| **Setup / Problem** | **Talking Head + 2-Tier Mixed Serif Caption** (white sans setup over large `#FBF34D` serif hero word) + **1.14× punch-in zoom** on rhetorical emphasis. |
| **Contrast / Turn** | **Alternating Kinetic Intercuts** (`0.4–0.8s` cuts flipping Forest `#244B39` bg / `#FFFFFF` text ↔ `#FFFFFF` bg / `#244B39` text) or tall condensed (`Oswald`) stack. |
| **Tool / Proof Demo** | **Light-Mode UI Card** (`border-radius: 24px` on `#E7E7E7`/`#F7F6F4`) with animated counters/sparklines or progressive typing + adaptive pill caption (`#000000`/`#838383` on light, `#FFFFFF` on dark). |
| **Framework / Steps** | **4-Layer Stacked Feature Pills** (`across 4 layers` serif header + Amber/Blue/Purple/Green numbered pill badges) → solo dark-textured focus cards (`#0B0B0C`). |
| **Deep Dive / Process** | **Circular PiP Stage** (`320px` presenter circle on Forest `#244B39` or Indigo-Rose watercolor `#010052 → #F0AFCB` with orbiting pill tags) or **50/50 Split-Screen**. |
| **Final CTA** | **Signature End-CTA** on `#000000`: white sans lead (`comment`) + glowing gold `#FBF34D` serif keyword (`VIDEO`, `PROMPT`, etc.) + payoff line. |

Also note caption emphasis highlights (`#244B39` forest pill, `#CE6E5A` coral pill, or `#244B39 → #B96D4B` gradient pill) and SFX cue points (`whoosh_transition`, `pop_pill`, `click_ui`).

### Step 4 — Build & Render Remotion Graphics

1. Scaffold a local Remotion workspace inside `edit/<project>/remotion/` (using `npx create-video@latest --blank` or copying project dependencies) and install `@remotion/google-fonts`.
2. Load `assets/theme.json` and Google Fonts:
   - `@remotion/google-fonts/PlusJakartaSans` (weights `500`, `600`, `700`, `800`)
   - `@remotion/google-fonts/PlayfairDisplay` (weight `700`)
   - `@remotion/google-fonts/Oswald` (weight `700`)
3. Implement modular components driven strictly by `useCurrentFrame()` and the springs in `assets/theme.json`:
   - `BottomVignette`: `linear-gradient` starting transparent at `68%` down to `rgba(0,0,0,0.97)` at `100%`.
   - `HookBanner` & `TwoTierCaption`: word-synced entrance (`4 frames`, `captionSnap` spring), adaptive wardrobe/card pill contrast, max `1–4` words per beat.
   - `KineticIntercut`: alternating `#244B39` / `#FFFFFF` backgrounds with condensed `Oswald` or bold `Plus Jakarta Sans` builds.
   - `LightModeUICard`: centered `940px`-wide rounded card with `cardPop` spring, animated counter interpolation, cursor click, and `uiPushIn` (`[0.22, 1, 0.36, 1]`) zoom.
   - `FeatureLayerStack` & `BrollMontageGrid`: 4-color numbered pill stack + `2×3` rounded tile grid (`18px` gutters, `26px` radius).
   - `CircularPresenterStage` & `GlowEndCTA`: circular masked presenter with orbiting tags/rings, closing on pure `#000000` with glowing `#FBF34D` serif CTA.
4. Render alpha-transparent overlay tracks as ProRes 4444 (`npx remotion render ... --codec=prores --prores-profile=4444 --pixel-format=yuva444p10le`) and full-screen scenes cleanly at `1080×1920`, `30 fps`.

### Step 5 — FFmpeg Compositing, SFX & Loudness Mastering

1. Composite overlays onto `base_cut.mp4` (forcing `prores` decoder for alpha tracks, applying `1.14×` punch-in crop/scale keyframes on talking-head emphasis beats, and applying captions LAST).
2. Mix subtle transition whooshes and UI pop SFX at `-18 dB` relative to speech.
3. Master audio to `-14.1 LUFS` (`-1.0 dBTP` ceiling, tight `2.0–2.8 LU` dynamics) using FFmpeg `loudnorm` / `compand`, and encode final `edit/<project>/master.mp4` (`libx264`, `yuv420p`, `bt709`, `aac 48 kHz`, `-movflags +faststart`).

### Step 6 — Verification & Delivery

1. Run `ffprobe` to verify `1080×1920` (or `2160×3840`), `30 fps`, `yuv420p`, `bt709`, duration match, and zero missing frames.
2. Run `ffmpeg -i edit/<project>/master.mp4 -af ebur128=peak=true -f null -` and verify integrated loudness `≈ -14.1 LUFS` and peak `≤ -1.0 dBTP`.
3. Generate verification contact sheets across cut boundaries, caption transitions, UI cards, and the final End-CTA frame; visually inspect every sheet to confirm mic/face clearance, crisp readability, and zero alpha edge halos before reporting completion.

