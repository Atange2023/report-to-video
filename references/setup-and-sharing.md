# Setup and Sharing

## What colleagues need

Use a modern 64-bit Windows PC or Apple-silicon/Intel Mac. Recommended: 16 GB RAM, 4 CPU cores, and 10 GB free storage. Minimum for short text/diagram videos: 8 GB RAM and 5 GB free space. A GPU is helpful but not required; HyperFrames can render via local Chrome and FFmpeg.

Required software:

1. Codex or another agent host that supports Agent Skills.
2. Node.js 22 or newer, including `npx`.
3. FFmpeg available on `PATH`.
4. Python 3.9 or newer only when using Edge TTS.
5. Internet for initial HyperFrames/Chrome download and for Edge TTS. Local rendering needs no cloud account.

Corporate-network note: Node, Python, headless Chrome, npm, and Microsoft Edge TTS may need firewall/proxy approval. Do not upload confidential reports to an online voice provider.

## Install this Skill from GitHub

After this repository is public, install the Skill with:

```bash
npx skills add Atange2023/report-to-video --full-depth
```

Restart Codex (or the colleague's compatible agent) after installation so it discovers `report-to-video`. Then start with a request such as:

```text
Use $report-to-video to turn this PPT into a 60-second 16:9 Chinese narrated video. Use local rendering; ask before online TTS.
```

If an agent does not support `npx skills add`, copy this repository folder to its Skills directory (Codex: `~/.codex/skills/report-to-video`; Windows: `%USERPROFILE%\.codex\skills\report-to-video`) and restart the agent. Keep `SKILL.md`, `agents/`, and `references/` together.

Verify:

```bash
node --version
npx --version
ffmpeg -version
python3 --version   # macOS
py --version        # Windows
```

## First-time install

### macOS

Install Node 22 LTS and FFmpeg with your approved package manager, then verify the commands above. In a project folder:

```bash
npx hyperframes init my-video --non-interactive --example=blank --skill=general-video
cd my-video
python3 -m venv .venv
.venv/bin/python -m pip install edge-tts
npx hyperframes skills update general-video
```

### Windows PowerShell

Install Node 22 LTS, FFmpeg, and Python with your organization-approved installer/package manager; close and reopen PowerShell after PATH changes. In a project folder:

```powershell
npx hyperframes init my-video --non-interactive --example=blank --skill=general-video
cd my-video
py -m venv .venv
.venv\Scripts\python -m pip install edge-tts
npx hyperframes skills update general-video
```

The first render downloads a Chromium runtime (about 100 MB). Do not delete it unless reclaiming disk space; later renders reuse it.

## First successful run

1. Put the report, Word file, or PPTX in a new working folder.
2. Ask the agent to use `$report-to-video`; provide audience, one intended takeaway, desired length, and language. It should default to 16:9.
3. Review the brief, script, and storyboard before voice generation when content accuracy matters.
4. Explicitly approve any online voice/TTS choice. Generate audio and VTT/SRT first.
5. Review the generated contact sheet/preview, then explicitly approve the final render.
6. Receive `renders/final.mp4` plus the script, storyboard, audio, caption file, and source HTML.

## Voice choices and privacy

| Option | Quality | Network | Notes |
|---|---|---|---|
| System voice | Varies | No | Test first; a listed voice can still produce empty audio. |
| HyperFrames local Kokoro | Basic | Initial model download | Current bundled Chinese voice may not meet male-voice needs. |
| Edge TTS | Good practical default | Yes | Script is sent to Microsoft; no account required. |
| HeyGen/ElevenLabs | Higher choice/quality | Yes | Account, consent, and possible cost required. |

Never send confidential reports to an online TTS service without approval.

## Quick health check

```bash
npx hyperframes doctor
npx hyperframes --help
```

For a new project, run `npm run check` before rendering. If Chrome, Node, or FFmpeg is missing, fix that prerequisite before changing video code.
