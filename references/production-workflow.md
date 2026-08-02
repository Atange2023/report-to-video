# Production Workflow

## Folder contract

```text
project/
  BRIEF.md          # audience, promise, privacy decisions
  SCRIPT.md         # locked narration
  STORYBOARD.md     # scene jobs and rough timings
  assets/           # audio, VTT/SRT, approved images
  index.html        # HyperFrames composition
  snapshots/        # inspected preview frames
  renders/          # final MP4
```

## Timing order

1. Create an estimated scene board.
2. Generate final narration.
3. Read actual duration with `ffprobe`.
4. Create/export VTT or SRT from the final audio.
5. Adjust scene windows to audio timing; captions use the exact cue start/end.
6. Render and recheck the final file.

Do not use estimated script timings after real audio exists.

## Edge TTS example

macOS/Linux:

```bash
.venv/bin/edge-tts --voice zh-CN-YunyangNeural --rate=-8% \
  --file assets/narration.txt \
  --write-media assets/narration.mp3 \
  --write-subtitles assets/narration.vtt
```

Windows PowerShell:

```powershell
.venv\Scripts\edge-tts --voice zh-CN-YunyangNeural --rate=-8% --file assets\narration.txt --write-media assets\narration.mp3 --write-subtitles assets\narration.vtt
```

## Quality gate

```bash
npm run check
npx hyperframes snapshot --at 5,15,30
npx hyperframes render -o renders/final.mp4 --quality high --strict
ffprobe -v error -show_entries format=duration -show_entries stream=codec_type,width,height -of default=noprint_wrappers=1 renders/final.mp4
```

Fix all check errors. Review warnings rather than dismissing them: a dense timeline can work for a prototype but should be split into scene files before a team maintains it.

## Typical failures

| Symptom | Cause and response |
|---|---|
| `node`/`ffmpeg` not found | Install prerequisite, reopen terminal, then verify PATH. |
| First render is slow | Chrome runtime is downloading; wait once, then reuse cache. |
| Empty system-voice audio | Inspect with `ffprobe`; change voice/provider only after approval. |
| Subtitle overlap error | Make preceding cue end at or before next cue start. |
| Font fails in snapshot | Use an installed local font with `@font-face src: local(...)`, then inspect actual output. |
| Speech and picture drift | Rebuild timings from final audio/VTT, not script estimates. |
