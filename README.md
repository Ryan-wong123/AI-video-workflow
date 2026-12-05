# HyperFrames + AI video setup (Windows)

This guide reproduces the Windows setup used for these videos, then describes the workflow for making AI-generated moving footage and editing it in HyperFrames.

For the reusable agent instructions for new videos see [AGENTS.md](AGENTS.md). Open the new project folder in Codex so these instructions are loaded in a fresh chat.

## 1. Install and verify prerequisites

Install the tools from their official download pages, then open a new PowerShell window:

- [Node.js](https://nodejs.org/en/download/): Node 22 or newer, with npm.
- [FFmpeg](https://ffmpeg.org/download.html): install a Windows build and add the folder containing `ffmpeg.exe` and `ffprobe.exe` to `PATH`.
- [Python 3.11 for Windows](https://www.python.org/downloads/windows/): include the Python launcher (`py`).
- [Google Chrome](https://www.google.com/chrome/): install the desktop browser; HyperFrames uses Chrome for preview, checks, and rendering.

Verify each command resolves:

```powershell
node --version
npm --version
ffmpeg -version
ffprobe -version
py -3.11 --version
Get-Command chrome.exe -ErrorAction SilentlyContinue
```

If `chrome.exe` is not on `PATH`, check the usual install locations:

```powershell
Test-Path "$env:ProgramFiles\Google\Chrome\Application\chrome.exe"
Test-Path "${env:ProgramFiles(x86)}\Google\Chrome\Application\chrome.exe"
```

## 2. Install the HyperFrames skills and run the doctor

Install the HyperFrames skill for Codex and Antigravity:

```powershell
npx skills add heygen-com/hyperframes -g -y -a codex antigravity
```

Run the pinned setup diagnostic used for the original setup:

```powershell
npx --yes hyperframes@0.8.143 doctor
```

Address any required items it reports. Docker, Kokoro, and MusicGen are optional for this workflow and can be skipped. The installed HyperFrames skill provides its own CLI launcher; on this machine it reported version 0.10.15. For project checks and renders, use that launcher so commands follow the installed skill:

```powershell
$hf = Join-Path $HOME ".agents\skills\hyperframes\scripts\plugin-cli.mjs"
node $hf --cli-version latest --help
```

To create a project with the original pinned CLI, run `npx --yes hyperframes@0.8.143 init`. In an existing skill-managed project, use `node $hf --cli-version latest ...` for commands such as `lint`, `check`, `preview`, `snapshot`, and `render`.

## 3. Create the local audio-tools environment

The Python environment is separate from the HyperFrames project:

```powershell
$venv = Join-Path $HOME "video-tools"
py -3.11 -m venv $venv
$venvPython = Join-Path $venv "Scripts\python.exe"
& $venvPython -m pip install --upgrade pip
& $venvPython -m pip install torch torchaudio librosa demucs
```

Verify it:

```powershell
& $venvPython --version
& $venvPython -m pip show torch torchaudio librosa demucs
```

## 4. Install whisper.cpp and the large-v3 model

Download the standard Windows x64 CPU release asset named `whisper-bin-x64.zip` from the [official whisper.cpp releases](https://github.com/ggml-org/whisper.cpp/releases). Release asset names vary by platform and architecture; choose the x64 CPU ZIP, not CUDA or ARM64.

The following PowerShell pattern searches recent releases for that exact asset, so it does not depend on the `/releases/latest` endpoint containing binary assets:

```powershell
$ErrorActionPreference = "Stop"
$root = Join-Path $HOME "whisper.cpp"
$releases = Invoke-RestMethod "https://api.github.com/repos/ggml-org/whisper.cpp/releases?per_page=20"
$asset = $null
foreach ($release in $releases) {
  $asset = $release.assets | Where-Object { $_.name -eq "whisper-bin-x64.zip" } | Select-Object -First 1
  if ($asset) { break }
}
if (-not $asset) { throw "No recent release contains whisper-bin-x64.zip; inspect the official releases page and choose the Windows x64 CPU asset." }

New-Item -ItemType Directory -Force -Path $root | Out-Null
$zip = Join-Path $env:TEMP $asset.name
Invoke-WebRequest -Uri $asset.browser_download_url -OutFile $zip
Expand-Archive -LiteralPath $zip -DestinationPath $root -Force

$exe = Get-ChildItem -LiteralPath $root -Recurse -Filter "whisper-cli.exe" |
  Select-Object -First 1 -ExpandProperty FullName
if (-not $exe) { throw "whisper-cli.exe was not found after extraction." }
$bin = Split-Path $exe
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
$pathParts = @($userPath -split ";" | Where-Object { $_ })
if ($pathParts -notcontains $bin) {
  [Environment]::SetEnvironmentVariable("Path", (($pathParts + $bin) -join ";"), "User")
}
$env:Path = "$bin;$env:Path"
& $exe --help | Select-Object -First 3
```

Download the `ggml-large-v3` model (about 3 GB):

```powershell
$model = Join-Path $root "models\ggml-large-v3.bin"
New-Item -ItemType Directory -Force -Path (Split-Path $model) | Out-Null
curl.exe -L --fail --output $model "https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3.bin"
whisper-cli.exe --help | Select-Object -First 3
```

The official release page and model download are linked here: [whisper.cpp releases](https://github.com/ggml-org/whisper.cpp/releases) · [ggml-large-v3 model](https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3.bin).

## 5. Generate moving footage and assemble the video

Use each tool for the part it supports:

1. **Antigravity:** generate still character/look references with its image tool and save them inside the project, for example in `assets/antigravity/`. These are references, not character animation.
2. **Google Flow:** generate the actual short moving video clips with Veo or Omni. In the clip's download menu, choose **Original size** (for example, 720p), then copy the downloaded `.mp4` into the HyperFrames project under `assets/video/`.
3. **Codex + HyperFrames:** ask Codex to add each source clip as a timed `<video class="clip">` in the root composition, sequence clips without gaps or overlaps unless intended, and set the root `data-duration` to the final end time. Keep the generated action as the visible character motion; add editable titles, captions, narration, or music as requested. Run `lint` and `check`, review snapshots, then render the MP4.

Google Flow supports short generations, not one five-minute generation. Model, plan, region, duration, reference support, resolution, and credit cost vary. Check the model settings in Flow before each generation. Current Google guidance describes **Omni Flash 1.2** as an option for longer clips and character voice references; **Veo 3.1 Lite** is a lower-cost 720p baseline with 4-, 6-, or 8-second clips. In this account, Veo 3.1 Lite at 720p for an 8-second output showed a 10-credit cost; costs can vary. Flow can refuse prompts involving third-party characters; if it does, use original character designs and retry with a revised prompt.

### Generate character dialogue with Flow voices

For in-scene character speech, use Flow's voice-reference workflow so the voice is generated with the clip. Google's current instructions are to select **Omni Flash**, choose **Ingredients** mode, add a voice through **Add ingredients → Voices**, then refer to it in the prompt as `@Voice` (for example, `@Voice: Captain`). Choose a preset voice or create and save a custom voice. Check Flow's model selector because voice references are only supported for compatible Ingredients generations; supported models and feature availability can change.

Write a separate prompt for each short shot. Include the named speaker, exact dialogue, delivery, pauses, and what the other characters do while the speaker talks. Example:

> Use the attached character and location references. In this 8-second shot, @Voice: Captain speaks clearly: “The signal is coming from beneath the harbor.” He pauses, looks toward the water, and lowers his flashlight. Rain and distant waves are audible under the line. No other character speaks. Keep the camera steady during the sentence and leave a brief beat at the end.

Generate a short test first. Listen for intelligible words, correct speaker assignment, pronunciation, timing, and unwanted extra speech. Regenerate or simplify the line if needed. Native Flow dialogue is convenient, but timing and clarity can vary; it is not guaranteed to match a separate narration script or lip movements exactly. For a continuous narrator, create a separate voice-over audio file and sync it to the edit instead.

For this video workflow, **do not substitute SVG characters or CSS/GSAP movement of still images for requested AI-generated character footage**. CSS/GSAP remains useful for editable text, transitions, and compositing around the video clips. HyperFrames assembles and renders the footage; it does not turn a still design into generated character animation.

### Start a project

From the parent folder where you want the new project to live, run the interactive initializer and enter a project name when asked:

```powershell
npx --yes hyperframes@0.8.143 init
```

### Start a new video in a fresh Codex conversation

Open the new HyperFrames project folder in Codex and paste this prompt. Replace the bracketed values first:

> In `[FULL PROJECT PATH]`, help me make a new video about **[TOPIC]** for **[AUDIENCE]**, around **[DURATION]** long. First give me three different story concepts and wait for me to choose. Then create the timed story plan, shot list, script, and character dialogue or narration. Make consistent character and background reference images with Google Antigravity if available (otherwise tell me and use the built-in image generator) which will be used in google Flow for the video generation. Use Google Flow with Omni Flash Ingredients mode and voice references for spoken character lines. After I generate and add the clips to `assets/video/`, build the HyperFrames timeline around them, check the project, review the preview, and render the finished MP4.

Keep the project path exact and state any style, aspect ratio, language, or content constraints in the prompt too. Flow clips are short, so the shot plan should be made of separate generations that can be assembled into the requested total duration.

### Check and render

From the project folder:

```powershell
$hf = Join-Path $HOME ".agents\skills\hyperframes\scripts\plugin-cli.mjs"
node $hf --cli-version latest lint
node $hf --cli-version latest check
node $hf --cli-version latest preview
```

Review the preview, then render:

```powershell
node $hf --cli-version latest snapshot --review
node $hf --cli-version latest render --quality looks -o final-video.mp4
``

## Official references

- [Node.js downloads](https://nodejs.org/en/download/)
- [Python for Windows](https://www.python.org/downloads/windows/)
- [FFmpeg downloads](https://ffmpeg.org/download.html)
- [Google Chrome](https://www.google.com/chrome/)
- [Google Antigravity model guide](https://antigravity.google/docs/models)
- [Google Flow video model guide](https://support.google.com/flow/answer/16352836?hl=en)
- [Google Flow voice-reference instructions](https://support.google.com/flow/answer/16353334?hl=en)
- [Google Flow credit costs](https://support.google.com/flow/answer/16526234?hl=en)
