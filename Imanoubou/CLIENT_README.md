# Iman Oubou Reel Editor — Claude Code Skill

This package gives **Claude Code** your exact `9:16` vertical Instagram Reel style (`1080×1920`, `30 fps`): mixed sans-serif and glowing yellow serif captions, forest-green & coral accent pills, crisp light-mode SaaS/analytics cards, kinetic intercuts, 4-layer numbered feature pills, circular PiP framing, and your pure-black glowing gold End-CTA.

---

## 2-Step Quick Start in Claude Code

### Step 1 — Install the Skill
Unzip the skill into your Claude Code skills folder (either globally for all projects, or inside a video project folder):

```sh
mkdir -p ~/.claude/skills && unzip -o iman-oubou-style-claude-skill.zip -d ~/.claude/skills/
```

### Step 2 — Run It on Your Footage
Open Claude Code in the folder containing your raw video(s) and send:

```sh
claude "Use the iman-oubou-style skill to edit raw_video.mp4 into a 9:16 Instagram Reel with captions, UI cards, and my End-CTA."
```

---

## What's Inside `iman-oubou-style/`
- `SKILL.md` — Step-by-step production workflow for Whisper word-level transcription, zero-dead-air jump cutting, Remotion component generation, FFmpeg compositing, and loudness mastering (`-14.1 LUFS`).
- `references/style-spec.md` — Complete frame-by-frame design bible extracted from your reference reels.
- `assets/theme.json` — Deterministic color tokens, font pairings, safe zones, spring physics, and audio specs.

