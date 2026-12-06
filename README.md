# Claude Editing: video editing workspace

A Claude Code workspace set up for video editing, motion graphics and 3D animation. 113 skills are vendored in `.claude/skills/` (project scope), with FFmpeg, yt-dlp and Whisper as the underlying tools.

See [CLAUDE.md](CLAUDE.md) for layout, tooling quirks on this Windows machine, and which skill to reach for.

## Skills installed (from the 15-repo list)

| # | Source repo | Installed as |
|---|-------------|--------------|
| 03 | kajisho5/ffmpeg-skill | `ffmpeg-skill` |
| 04 | ychoi-kr/claude-ffmpeg-skill | `ffmpeg-usage` |
| 05 | kurbaitaev/ghost-editor | `ghost-editor` |
| 06 | AgriciDaniel/claude-shorts | `shorts` |
| 07 | CloudAI-X/threejs-skills | 13 × `threejs-*` |
| 08 | Impertio-Studio/Three.js-Claude-Skill-Package | 24 × `threejs-{core,impl,syntax,errors,agents}-*` |
| 09 | iart-ai/motion-skills | 15 of its 19 packs, 42 skills (see below) |
| 10 | Barty-Bart/motion-graphics | 6 (`explainer-*`, `motion-broll`, `object-separation`, `sound-effects`) |
| 11 | mattypark/Motion-graphics-skill | `motion-video-director` |
| 13 | remotion-dev/remotion | 14 × `remotion-*` (the packaged agent skills) |
| 14 | heygen-com/hyperframes | 9 (`hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`, `remotion-to-hyperframes`, `reverse-any-video`, `slideshow`, `style-sampling`, `figma`) |

iart-ai packs installed: tiktok-video, text-message-video, youtube-video, ecommerce-video, ad-video, data-animation, explainer-video, map-animation, motion-design, kinetic-typography, freelance-motion, lower-thirds, b-roll, talking-head, javascript-animation.
Not installed (frontend/3D/math, overlapping the Three.js skills): web-animation-skills, webgl-animation-skills, manim-skills, generative-illustration-skills. Add one by copying its `skills/<name>` folder from `https://github.com/iart-ai/<pack>` into `.claude/skills/`.
The TikTok pack's `lower-thirds` clashed with the dedicated lower-thirds pack, so it is installed as `tiktok-lower-thirds`.

## Tools (not skills)

| # | Repo | Status |
|---|------|--------|
| 01 | yt-dlp/yt-dlp | Installed in `.venv` (`python -m yt_dlp`) |
| 02 | openai/whisper | Installed in `.venv` (`python -m whisper`) |
| 12 | LPengYang/MotionClone | Reference copy in `tools/MotionClone/`; needs a GPU, model weights and its own conda env (`environment.yaml`) |
| 15 | zhuyansen/awesome-claude-video-skills | Curated link list only, nothing to install: https://github.com/zhuyansen/awesome-claude-video-skills |
| - | FFmpeg 9.1 | Installed system-wide via winget (`Gyan.FFmpeg`) |

## Setup on a fresh machine

```powershell
winget install --id Gyan.FFmpeg -e
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Remotion / HyperFrames / `shorts` projects need `npm install` in their own folder (e.g. `.claude/skills/shorts/remotion`) before rendering.
