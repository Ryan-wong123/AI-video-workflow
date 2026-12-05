# AI video workflow for Flow and HyperFrames

The user prefers real AI-generated moving footage from Google Flow, with character/background reference images and narration generated with the clip, then edited and rendered in HyperFrames.

## Start each new video

1. Read this file and the target project's `README.md`, `ARTWORK_WORKFLOW.md`, `story.txt`, `STORYLINES.md`, `SPEC.md` `index.html` when present. Preserve earlier source files and exports; use a new project folder or new output filename instead of overwriting a prior video.
2. Clarify the brief from what the user already said: subject, audience, target length, style, aspect ratio, language, narration/character dialogue, and any content limits. Do not ask again for answers that are already in the conversation or project files.
3. Unless the user already chose a story or asked to skip options, propose three distinct story concepts and wait for their choice. After selection, write a timed story plan and shot list before generation. Use the user's current clip duration; the standing preference is **10 seconds per Flow clip**. For every clip, specify its time range, visible action, characters/background, camera idea, exact spoken line, speaker, and approximate delivery timing. Keep each line short enough to fit comfortably in its own 10-second clip.
4. Keep the approved storyline and script as project files (for example, `STORYBOARD.md` and `SCRIPT.md`) so later clips and edits stay consistent. The plan should distinguish what viewers see from what the voice says.

## Character and background references

- Make reference images before generating the matching clips. Prefer Google Antigravity when it is available in the user's signed-in workspace. If it is not available, use the built-in image generator and tell the user which tool was used. Never claim Antigravity was used if it was not.
- Create a clear reference for each recurring character and key location. Save them in the project under `assets/references/` (or preserve an established reference folder in an existing project).
- Keep character count, silhouette, colors, distinctive features, scale, and environment consistent across the storyboard. Attach the relevant reference images as Flow ingredients for every clip that uses them.
- Use original characters when the user asks for original designs. If Flow rejects a prompt involving named film characters, explain the refusal and ask whether they want original analogues; do not silently change the cast.

## Generate clips and narration in Flow

- Use **Omni Flash 1.2 with Ingredients mode** for the preferred integrated voice-reference workflow when Flow currently offers it. Add the chosen voice under **Add ingredients → Voices** and reference it in the prompt (for example `@Voice: Charon`). Attach the matching character and location images too. If the user requests another model, use it only if the selected model supports the needed ingredients and voice features.
- Generate one 10-second clip per planned beat, in 9:16 unless the user specifies another aspect ratio. Check the selected model, duration, resolution, output count, and credit price in Flow before spending credits. The earlier project used 360p originals to stretch a 50-credit test across five clips; this is a precedent, not a promise that current prices stay the same. Explain that rendering 360p clips on a 1080p canvas upscales the source and does not restore detail.
- The user prefers to use the current Flow credit balance for the video when they explicitly say to use all remaining credits. Respect any lower cap they give. Never upgrade, purchase credits, or exceed the stated balance. If no budget or “use all remaining” instruction is given, establish the budget before generating multiple clips.
- For each prompt, repeat concise character identity details, specify the location, framing, camera movement, beginning/action/ending beat, and the **exact** spoken line and delivery. State which voice speaks, which characters stay silent, and any intended sound effects. Keep speech synchronized to an action that fits within the same 10-second clip; leave a brief pause at the start or end when needed. Do not rely on prompt text alone to create voice: verify that the Voice ingredient is attached.
- Review each generated result for visual continuity, the requested action, and spoken audio. Use remaining authorized credits to patch or regenerate clips that have clear defects before spending credits on optional extra shots. Stop when Flow reports zero credits or the user cap is reached.
- Download each selected result from Flow's **Download media → Original size** option into `assets/video/`. Name clips in story order with stable descriptive names, then make those exact names match the `src` paths in `index.html`. Verify each file exists and use `ffprobe` to check its duration, dimensions, and audio stream. If a Flow download opens as a video stream instead of saving, use the browser's normal **Save video as** action. If the signed-in Flow page or download host is blocked, do not bypass the browser security gate; ask the user to allow codex to take control of the computer to save the clips into the project folder and continue once present.

## Spoken audio and timing

- Prefer voice-reference audio generated inside the Flow clip, so the picture and line share the same 10-second source timing. Do not assume the presence of audio means narration was produced.
- Use `whisper-cli`/Whisper large-v3 on the rendered audio to confirm the words and approximate timing when it is installed. Also use `hyperframes audio <video> --json` and `ffprobe` to confirm an audio stream, duration, silence/clipping metrics, and basic levels. A transcript verifies recognized words, not naturalness, emotional delivery, or mix quality; say when no one listened to the audio.
- If narration is missing or incorrect, regenerate/patch within the authorized Flow budget. If credits are gone, report what is missing and ask whether the user wants a separately generated TTS track. Do not silently switch to Gemini TTS or spend separate API credits. If the user authorizes a separate voice track, use the script's line timings and align it in HyperFrames against the action; adjust clip trims or shot timing to fit the measured speech duration.
- Preserve each source clip's audio in HyperFrames using `data-has-audio="true"` only when an audio stream exists. Add separate `<audio>` clips only for separately generated/approved audio. Add subtitles only if requested or included in the approved plan.

## Assemble, review, and render in HyperFrames

- Use the actual Flow MP4s as `<video class="clip">` footage. Do not replace requested AI video with SVG characters, still images animated in CSS/GSAP, or a fabricated placeholder. CSS/GSAP is appropriate for editable titles, transitions, and supporting overlays.
- Set the root composition to 1920×1080 at 30 fps for a landscape delivery unless the user requests another size. Set each clip's start/duration to its approved timeline position, avoid unintended gaps/overlaps, and set root `data-duration` to the final end time. Preserve source audio and use relative `assets/...` paths.
- Work from the installed HyperFrames skill launcher in the project directory:

  ```powershell
  $hf = Join-Path $HOME ".agents\skills\hyperframes\scripts\plugin-cli.mjs"
  node $hf --cli-version latest memory --json
  node $hf --cli-version latest check --json
  node $hf --cli-version latest snapshot --review
  node $hf --cli-version latest preview --background
  node $hf --cli-version latest render --quality looks -o "<video-name>.mp4"
  ```

- Read check findings and fix errors; review the beat, seam, and phone sheets and write `REVIEW.md`. Preserve intentional hard cuts or establishing beats in the review note. If Chrome fails inside the sandbox, use an approved execution environment/permission that lets HyperFrames launch it; do not treat a failed browser check as a pass. The `--no-browser-gpu` mode may work on this PC but renders more slowly.
- After rendering, verify the final MP4's duration, dimensions, frame rate, codecs, and audio track with `ffprobe`. Run HyperFrames audio analysis and the transcript check when narration matters. Do not describe an upscaled 360p source as native 1080p detail.
- Give the user a direct link to the MP4, the project folder, and the running HyperFrames preview URL when available. State clearly what passed, what failed, and whether the sound was listened to or only measured/transcribed.

## Reusable kickoff prompt

> In `[PROJECT PATH]`, help me make a new video about `[THEME]` for `[AUDIENCE]`, about `[TOTAL LENGTH]` long. Plan it as separate 10-second Google Flow clips. First give me three distinct story concepts and wait for me to choose. After I choose, create the timed story plan, shot list, exact voice-over/character lines, and the action happening in each clip. Make consistent character and background reference images with Google Antigravity if available (otherwise tell me and use the built-in image generator). Use Google Flow Omni Flash 1.2 Ingredients mode with the matching image references and a voice reference for every spoken line. Check the current credit cost and use up to `[CREDIT BUDGET / ALL REMAINING CREDITS]`, never buying more. Download the chosen clips into `assets/video/`, patch defects within that budget, then assemble the actual footage and audio in HyperFrames. Check and review the timeline, render the finished MP4, and report resolution, audio/transcript verification, and any remaining limitations.
