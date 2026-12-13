# AI Video Editing Application

A local-first, agent-driven AI video editing studio built with a **React 18 + Vite** web interface, a lightweight **Node.js HTTP / SSE** backend, **Remotion** motion graphics, **FFmpeg** compositing & loudness mastering, and local **Whisper** word-level transcription.

It supports multiple coding/AI agent CLIs — **Antigravity (`agy`)**, **Gemini CLI (`gemini`)**, **Claude Code (`claude`)**, **Codex (`codex`)**, and **Kimi (`kimi`)** — reading structured `SKILL.md` editorial workflows to turn raw presenter footage, screen recordings, and voiceovers into finished exports without modifying original source files.

---

## Architecture

```text
Browser (http://127.0.0.1:4317/?t=...)
   │  React 18 + Vite UI (tokens.ts, ThemePreview, NewEdit, JobView, VideoPlayer)
   ▼
Node.js Server (aiwithhassan-video-editing-application-main/app/src/server/)
   │  SSE progress stream • Question/Approval gate • HTTP Range MP4 playback
   ▼
Agent CLI (agy | gemini | claude | codex | kimi)
   │  Reads SKILL.md specs & writes edit/<project>/
   ├── Transcription: Python .venv (faster-whisper / mlx-whisper word timestamps)
   ├── Motion Graphics: Remotion (frame-driven React animations via useCurrentFrame/spring)
   ├── Repo Captures: Playwright Chromium + video-use skill
   └── Composite & Mastering: FFmpeg + ffprobe (ebur128 loudness normalization, burn-in captions)
```

Everything executes locally on `127.0.0.1` with a per-launch `?t=` access token. Original media files are never altered; all job artifacts and final masters are written inside `edit/<project>/`.

---

## Supported Editing Modes

| Mode | Skill ID | Default Theme | Output & Capabilities |
|---|---|---|---|
| **Intro** | `intro` (`presenter-intro-editor` / `awh-intro-editor`) | `personal` (*Signature*) | Short presenter-led intros with face-safe overlay cards, official brand logos, repo screen recordings, and `Source` or `4K` delivery. |
| **Long-Form** | `long-form` (`presenter-long-form-editor` / `awh-long-form-editor`) | `warm-paper` (*Warm Paper Sketch*) | Multi-section tutorials (camera + voiceover assembly) with presenter circular masks (`full-frame` or `never-full-frame`), sketch/IDE/blackboard themes, and optional `4K` delivery. |
| **Short-Form (9:16)** | `shortForm` (`iman-oubou-style`) | `iman-oubou-style` (*Iman Oubou Signature*) | Vertical **1080×1920 @ 30 fps** Reels, YouTube Shorts & TikTok pipeline with mobile HUD safe zones, mixed sans + glowing yellow serif captions, forest-green & coral accent pills, light-mode SaaS UI cards, 4-layer feature checklists, circular PiP, glowing gold End-CTA, and smart 9:16 reframing for 16:9 landscape footage. |

Available visual themes include *Iman Oubou Signature*, *Signature*, *Hybrid Tech*, *Navy Amber*, *Warm Paper Sketch*, *Dark Sketch Explainer*, *Blackboard Live Pen*, and *Hand-Drawn Infographic*.

---

## Repository Layout

```text
.
├── .agents/skills/                              # Native Agent Skills (awh-intro-editor, awh-long-form-editor, iman-oubou-style)
├── aiwithhassan-video-editing-application-main/
│   ├── app/                                     # Local React/Vite + Node.js HTTP/SSE web application
│   │   ├── src/client/                          # React UI, design tokens, themes & interactive 15s SVG ThemePreview
│   │   ├── src/server/                          # HTTP router, SSE progress, agent CLI invocation & prompt builder
│   │   ├── src/shared/                          # Shared TypeScript types (SkillId, JobSettings, Settings, etc.)
│   │   └── test/                                # Vitest suite & design-token enforcement check
│   ├── skills/                                  # Workspace skills (presenter-*, awh-*, iman-oubou-style, video-use, remotion-*)
│   ├── AGENTS.md & CLAUDE.md                    # Workspace rules for autonomous editing agents
│   └── SETUP_PROMPT.md                          # One-shot prompt for automated agent onboarding
├── aiwithhassan-video-editing-skills-main/      # Upstream AWH intro & long-form skill packs
└── Imanoubou/
    ├── CLIENT_README.md                         # 2-step Claude Code setup guide for the vertical Reel skill
    └── iman-oubou-style/                        # Portable Claude Code / Agent Skill (SKILL.md, style-spec.md, theme.json)
```

---

## Setup & Running Locally

### Prerequisites
- **Node.js** `>= 22` and `npm`
- **Python** `3.12` (or `3.11`)
- **`ffmpeg` & `ffprobe`** installed on `PATH`
- One authenticated coding agent CLI (`agy`, `gemini`, `claude`, `codex`, or `kimi`)

### 1. Set Up the Python Environment

From `aiwithhassan-video-editing-application-main/`:

```sh
cd aiwithhassan-video-editing-application-main
python3.12 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install requests librosa matplotlib pillow numpy playwright
```

Install local Whisper transcription:
- **Linux / Windows (WSL2) / Intel Mac:** `.venv/bin/python -m pip install faster-whisper`
- **Apple Silicon macOS:** `.venv/bin/python -m pip install mlx-whisper`

Install Playwright's headless browser for screen captures:

```sh
.venv/bin/python -m playwright install chromium
```

*(If `.claude/skills` symlink is missing on a fresh clone, create it with `mkdir -p .claude && ln -s ../skills .claude/skills`.)*

### 2. Install Dependencies, Test, and Build the Web App

From `aiwithhassan-video-editing-application-main/app/`:

```sh
cd app
npm ci
npm test
npm run build
```

### 3. Start the Application

```sh
npm start
```

The server starts on `http://127.0.0.1:4317` (or the next free local port) and prints a URL containing a fresh session access token (`http://127.0.0.1:4317/#/?t=...`). Add `-- --no-open` (`npm start -- --no-open`) to print the URL without automatically opening a browser tab.

For local UI/backend development with Vite HMR:

```sh
npm run dev
```

On first launch, open **Settings** in the web app (saved at `~/.agent-video-editor/settings.json`) to verify:
- **Workspace:** path to `aiwithhassan-video-editing-application-main`
- **Agent CLI:** `agy`, `gemini`, `claude`, `codex`, or `kimi`
- **Python:** `<workspace>/.venv/bin/python`

### Standalone Claude Code Skill (`iman-oubou-style`)

To use the vertical 9:16 Reel skill directly in Claude Code without the web UI, see [`Imanoubou/CLIENT_README.md`](Imanoubou/CLIENT_README.md) or copy `Imanoubou/iman-oubou-style/` into `~/.claude/skills/`.

---

## Third-Party Skills & Licenses

- [`video-use`](https://github.com/browser-use/video-use) — MIT License.
- [`remotion-*`](https://github.com/remotion-dev/skills) — Remotion rendering is subject to the [Remotion License](https://www.remotion.dev/license).
- `Plus Jakarta Sans` UI font (`app/src/client/public/fonts/`) — SIL Open Font License (`OFL.txt`).
