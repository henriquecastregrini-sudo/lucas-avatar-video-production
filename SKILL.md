---
name: lucas-avatar-video-production
description: End-to-end production workflow for Lucas avatar videos about AI, software and repositories. Use when given a Lucas avatar video, narration/script, topic or repository and asked to research, create B-roll references, edit, caption, mix, render or review a vertical short.
---

# Lucas Avatar Video Production

Use this workflow whenever a Lucas avatar video and script are provided. Treat each video as a new project with its own folders, but preserve the same editorial language and validation gates.

## First pass

1. Locate the avatar video, script, project folder and available media.
2. Inspect duration, resolution, FPS, audio streams and loudness.
3. Watch the full avatar before cutting. Transcribe the actual spoken words and correct recognition errors without inventing content.
4. Mark the hook, natural pauses, topic changes, B-roll opportunities and final CTA.
5. For technical topics, verify claims against primary sources before using them in captions or visuals.

The final duration is dynamic: it must end when Lucas finishes speaking after the approved cuts and breath cleanup. Never force a fixed duration such as 60.5 seconds, add silence to reach a template length, or cut the CTA just to match a previous video.

## Research and B-roll

- Prefer official repositories, README files, documentation, papers, changelogs and demos.
- Capture useful reference screens: project page, README, feature, metric, installation or relevant code/configuration.
- Assign every image or screenshot to the exact spoken phrase it illustrates.
- Prepare the strongest visual hook first; if external animation is used, prepare only the opening hook unless more animation is requested.
- Do not use decorative B-roll that does not support the narration.

## Timeline and visual language

- Use a 1080x1920 vertical canvas at 30 fps.
- Remove breaths and dead air while preserving every word, syllable and meaningful gesture.
- Keep layer order: avatar, B-roll, hook/title card, captions, SFX, music and final color layer.
- Start with the strongest hook. Use the blue rounded rectangle centered over the opening split-screen; move captions down until the rectangle disappears so text never overlaps.
- Use split-screen when the avatar continues explaining over a reference. Use avatar-only when the caption or visual focus needs a clean face shot.
- Use the validated avatar framing: subtle upward repositioning and about 10 percent zoom when needed, no black strip and no face crop.

## Captions

- Use Bebas Neue, uppercase, white fill and black outline matching the approved CapCut style.
- Never allow more than two lines. Split long phrases before rendering.
- Highlight the spoken word in yellow at the exact moment it is spoken; keep other words white.
- Synchronize word by word against the actual audio, including after the first ten seconds.
- Run an orthography pass and inspect all caption changes visually.

## Audio and transitions

- Normalize the avatar voice and keep it stable from first to last second; never fade it upward at the end.
- Use DONW MOVIE TRAILER on the first frame at high impact volume.
- Use Riser 14 only at the first B-roll-to-avatar transition, normally 4.59s to 5.09s when the hook timing matches this template.
- Use a fast horizontal blur, equivalent to CapCut Travessia do Blur, on the first transition, about 0.4s, synchronized with the Riser.
- Use short Slide or Whoosh effects immediately before later scene changes, audible but below the voice.
- Keep TRILHA SONORA1_AVATARLUCAS continuous from start to finish at the approved low level, about 25 percent of the earlier test level, with voice dominant.

## Color finish

- Apply the color layer last, from first to last frame, after captions and compositing.
- Recreate the approved CapCut Filme retro look at 40 percent as an FFmpeg approximation: warm tint, moderate contrast/saturation and visible fine grain (noise=alls=18 after grading).
- Preserve caption legibility. Do not claim a proprietary CapCut effect is pixel-identical; call it the approved visual equivalent.

## Render and mandatory QA

1. Render a versioned file in the current project's RENDER folder without overwriting prior versions.
2. Validate that duration matches the final spoken content, then validate 1080x1920 geometry, 30 fps, video stream, AAC audio and decodability.
3. Review the whole render, with extra checks at the hook, first transition, midpoint, later B-rolls and CTA.
4. Verify words, spelling, two-line limit, yellow word timing, box/caption separation, B-roll relevance, framing, voice level, music, first-frame impact, Riser, Slide effects, transition timing and retro layer coverage.
5. If the master is too large for app preview, create a second compact MP4 in the same RENDER folder while preserving the master.
6. Deliver the exact file path and state any real limitation instead of claiming perfection without checking.

## Reuse rule

When the user sends only a new Lucas avatar video and script, repeat the entire workflow automatically. Change only the project path, topic, transcript, timings, references, B-rolls and generated hook assets; preserve the editorial rules above.
