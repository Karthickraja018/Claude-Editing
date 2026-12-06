# Video editing workspace

This repo is a video-editing workspace for Claude Code. Skills live in `.claude/skills/` and load automatically. Use them for any task involving video, audio, captions, reels/shorts, motion graphics, or 3D/WebGL animation.

## Layout

| Path | Purpose |
|------|---------|
| `input/` | Source footage, audio, images (gitignored) |
| `output/` | Rendered deliverables (gitignored) |
| `assets/` | Shared fonts, music, logos, LUTs, SFX |
| `projects/` | One folder per edit/reel/animation (Remotion, HyperFrames, ghost-editor projects) |
| `scripts/` | Shared verify helpers: `contact-sheet.sh`, `probe-mp4.sh`, `seek-shot.sh` (used by the iart-ai skills) |
| `tools/MotionClone/` | Reference copy of LPengYang/MotionClone (GPU research code, deps not installed) |
| `.venv/` | Python env with `yt-dlp` and `openai-whisper` (gitignored) |

## Tooling (Windows)

- **FFmpeg 9.1** is installed system-wide (`ffmpeg`, `ffprobe`). A new shell is needed the first time to pick up PATH.
- **yt-dlp**: run as `.venv\Scripts\python.exe -m yt_dlp <url>`. The `yt-dlp.exe` launcher is blocked by this machine's Application Control policy.
- **Whisper**: `.venv\Scripts\python.exe -m whisper <file> --model base`. `faster-whisper` does not work here (its `ctranslate2` DLL is blocked), so skills that prefer it must fall back to openai-whisper.
- Node is available for Remotion / HyperFrames projects (`npm install` inside each project).

## Working rules

- Probe before editing (`ffprobe`), and verify after rendering (`scripts/probe-mp4.sh`, `scripts/contact-sheet.sh`). Look at frames, don't assume.
- Keep source files in `input/` untouched; write results to `output/` or the project folder.
- Run shell helpers (`scripts/*.sh`) with Git Bash.
- Skill paths are project-relative (`.claude/skills/<name>`), so run commands from the repo root. `ghost-editor` and `shorts` were rewritten from `~/.claude/skills/...` to this form.
- `ghost-editor` recipes were written for macOS/Linux (e.g. `~/.venvs/ghost-captions/bin/python`); expect to adapt paths on Windows.

## Which skill for what

- **Cut/convert/captions/loudness/exports (FFmpeg)**: `ffmpeg-skill` (primary, verified workflow), `ffmpeg-usage` (recipes)
- **Talking-head → vertical reel**: `ghost-editor`
- **Long video → shorts with animated captions**: `shorts`
- **Code-built video**: Remotion (`remotion-*`, `remotion-video`), HyperFrames (`hyperframes`, `hyperframes-cli`, `remotion-to-hyperframes`, `reverse-any-video`)
- **Motion graphics / explainers**: `motion-video-director`, `explainer-*`, `motion-broll`, `kinetic-typography`, `animation-principles`, `after-effects`, and the iart-ai packs (see README)
- **3D / WebGL scenes**: `threejs-*` (two independent sets)
- **Delivery/client work**: `video-delivery-specs`, `creative-brief`, `client-revisions`, `motion-pricing`
