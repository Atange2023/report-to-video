---
name: report-to-video
description: Use when turning a report, research article, Word document, or PowerPoint courseware into a short narrated 16:9 video with synchronized captions.
---

# Report to Video

Convert an evidence-based document into a clear, reviewable video; never turn it into a verbatim slide reading.

## Before work

Read `references/setup-and-sharing.md` when the machine is new, the user is a colleague, or Node/FFmpeg/TTS status is unknown. Read `references/production-workflow.md` for the detailed workflow and command examples.

State the production contract: audience, one outcome, source file, format (default 16:9), target duration, narration preference, delivery location, and whether external TTS is permitted.

## Workflow

1. Inspect the report/PPT. Extract its thesis, evidence, audience, and sections; distinguish source claims from interpretation.
2. Write a short video brief, then a scene plan. Prefer 5–8 scenes for 30–90 seconds. Each scene gets one job, one visual focus, and a rough narration line.
3. Write a natural script, not copied slide text. Start with viewer value; preserve qualifiers and cite supplied evidence when relevant.
4. Resolve voice deliberately. Default to offline/local options. For a professional Chinese male voice, Edge TTS `zh-CN-YunyangNeural` is a practical no-account option, but it sends script text to Microsoft. Get consent before any online TTS or asset provider.
5. Generate audio first. Treat the real audio duration as authoritative; generate VTT/SRT from the same TTS request or transcribe final audio.
6. Build deterministic HyperFrames HTML: one paused seek-safe timeline, `data-start`, `data-duration`, `data-track-index`, and a separate timed `<audio>` element. Bind caption clips to actual cue timestamps.
7. Run `npx hyperframes check`; inspect scene snapshots; fix errors and contrast issues. Show the user a contact sheet or preview before rendering.
8. Render only after explicit approval. Verify MP4 exists, duration, resolution, video stream, audio stream, captions source, and source project.

## Practical rules

- Default to 16:9. Make 9:16 or 1:1 only on request.
- Do not claim narration, subtitles, or rendering succeeded without inspecting the produced files.
- Do not silently sign in, publish, upload a report, or use paid TTS.
- If local system voices produce zero-length audio, stop using them; switch only with user approval.
- Keep audio, script, VTT/SRT, storyboard, assets, source HTML, previews, and final render together in one project folder.

## Deliver

Return the MP4 path, duration, aspect ratio, voice/provider, caption file path, source project path, and any privacy or license note.
