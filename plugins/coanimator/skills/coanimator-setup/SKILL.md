---
name: coanimator-setup
description: Set up CoAnimator end to end for an AI agent. Installs the CoAnimator desktop app from coanimator.com, its `coa` command, and the CoAnimator agent plugin or skills for Claude Code, Codex or other agents, asking the user before each step, then verifies the connection. Use when CoAnimator, `coa` or the CoAnimator skills are missing, when `coa studio` is unknown, or when the user asks to set up CoAnimator.
---

# Set up CoAnimator

CoAnimator is a local desktop studio for making editable animated videos with
code. Its agent skills drive the app through the `coa studio` command. This
skill installs everything in order: the app, its media packages, the `coa`
command, then the agent plugin. It never creates or edits a video project.

Rules for every step:

- Ask the user before each download, install or admin step, and say what it
  will do. Reuse anything that already works; do not reinstall it.
- Keep every operating-system security prompt (Gatekeeper, SmartScreen, UAC,
  sudo). Never disable them, and never ask the user to paste a password into
  chat. Commands that need a password are for the user to run.
- Download CoAnimator only from the coanimator.com links below.
- Commands that write outside the workspace may be blocked by your sandbox.
  Ask for permission, or give the user the command to run in their terminal.

## 1. Check what is already there

- System: OS and CPU (`uname -sm` on macOS/Linux;
  `$env:PROCESSOR_ARCHITECTURE` on Windows).
- The app:
  - macOS: `/Applications/CoAnimator.app` or `~/Applications/CoAnimator.app`;
    version with
    `defaults read /Applications/CoAnimator.app/Contents/Info.plist CFBundleShortVersionString`.
  - Windows: `$env:LOCALAPPDATA\Programs\coanimator\CoAnimator.exe`.
  - Linux: `/opt/CoAnimator/coanimator` (deb) or a `CoAnimator-*.AppImage`
    the user points to.
- `coa`: `command -v coa` (macOS/Linux) or `Get-Command coa` (Windows).
- Agents on this machine: `claude` and `codex` on PATH, plus the agent you are
  running in.

## 2. Ask the user

Show what you found in one short list, then ask in one message:

- Install or update the CoAnimator app? (Skip if it is already installed.)
- On Linux: the deb (recommended on Debian/Ubuntu) or the AppImage?
- Install missing media packages (step 4)? FFmpeg is required for audio and
  export.
- Install the `coa` command? It is required for the agent skills.
- Which agents should get the CoAnimator plugin: the one you are running in,
  and any other agent found in step 1?

Do only what the user agrees to.

## 3. Install the app

Official links (they redirect to the current release):

| System | Link |
|---|---|
| macOS, Apple silicon | `https://coanimator.com/api/updates/download/mac` (`.dmg`) |
| Windows | `https://coanimator.com/api/updates/download/windows` (`Setup.exe`) |
| Linux x64, Debian/Ubuntu | `https://coanimator.com/api/updates/download/linux-deb` (`.deb`) |
| Linux arm64, Debian/Ubuntu | `https://coanimator.com/api/updates/download/linux-deb-arm64` |
| Linux x64, other | `https://coanimator.com/api/updates/download/linux` (`.AppImage`) |
| Linux arm64, other | `https://coanimator.com/api/updates/download/linux-arm64` |

The download page for people is `https://coanimator.com/download`. If a link
fails, or the system is not listed (for example an Intel Mac, where `uname -m`
prints `x86_64`), send the user to that page and stop.

**macOS**

```sh
curl -fL -o "$TMPDIR/CoAnimator.dmg" https://coanimator.com/api/updates/download/mac
hdiutil attach -nobrowse -readonly "$TMPDIR/CoAnimator.dmg"
```

Copy `CoAnimator.app` from the mounted volume to `/Applications` with
`ditto`, then `hdiutil detach` the volume and delete the `.dmg`. Run
`spctl -a -vv /Applications/CoAnimator.app`: it must say `accepted` and
`Notarized Developer ID`. If not, stop and tell the user. Open it with
`open -a CoAnimator`.

**Windows (PowerShell)**

```powershell
$setup = Join-Path $env:TEMP 'CoAnimator-Setup.exe'
Invoke-WebRequest -Uri https://coanimator.com/api/updates/download/windows -OutFile $setup
(Get-AuthenticodeSignature $setup).Status
Start-Process -FilePath $setup -Wait
```

Continue only if the signature status is `Valid`. The installer is per-user
and needs no admin rights. Delete the downloaded file afterwards.

**Linux**

Download with `curl -fL -o` to a temporary path. For the deb, the user runs
`sudo apt install ./<file>.deb`; it also sets up the Chromium sandbox. For an
AppImage, save it where the user chooses and `chmod +x` it. Ubuntu 23.10 and
later should use the deb.

## 4. Media packages

CoAnimator needs these on the system. Check each one first and install only
what is missing, with the user's permission.

| Package | Needed for | macOS | Windows | Linux |
|---|---|---|---|---|
| FFmpeg + FFprobe | audio, video clips, export | `brew install ffmpeg` | `winget install --id Gyan.FFmpeg --exact --source winget` | `apt-get install -y --no-upgrade ffmpeg`, `dnf install -y ffmpeg` or `pacman -S --needed ffmpeg` |
| unzip | opening `.coa` files and ZIPs | built in | not needed (PowerShell `Expand-Archive`) | the deb installs it; AppImage: `apt install unzip` |
| libfuse2 | running the AppImage on Ubuntu 22.04 | — | — | `apt install libfuse2` |
| Node.js | only the `npx skills add` route in step 7 | optional | optional | optional |

- Check FFmpeg with `ffmpeg -version` and `ffprobe -version`
  (`Get-Command ffmpeg, ffprobe` on Windows). One FFmpeg package includes
  FFprobe.
- Reuse working tools. Use only the package manager the system already has:
  find Homebrew on PATH, `/opt/homebrew/bin/brew` or `/usr/local/bin/brew`,
  and WinGet with `Get-Command winget`. If none is present, point the user to
  `https://ffmpeg.org/download.html` and stop; do not install a package
  manager or download FFmpeg from elsewhere.
- On Linux, read `/etc/os-release` and use only that distribution's package
  manager; refresh apt indexes first. Do not add repositories or upgrade the
  whole system. Package-manager commands with `sudo` are for the user to run.
- Verify after installing: make a one-second test file and read it back, then
  delete it.
  ```sh
  ffmpeg -hide_banner -loglevel error -f lavfi -i testsrc=duration=1:size=64x64:rate=10 -c:v libx264 -pix_fmt yuv420p coa-test.mp4
  ffprobe -hide_banner -loglevel error -show_entries stream=codec_name -of csv=p=0 coa-test.mp4
  ```
  The second command should print `h264`.
- On first launch the app runs the same check and can install FFmpeg itself.
  If its setup screen already shows media tools as ready, skip this step.
  Re-check after any installer exit, even a failed one: the package may
  already be installed. Stop after two failed attempts and tell the user why.

## 5. Install the `coa` command

The easiest route is in the app: **Settings → General → Command line & agent
skill → Install coa command**, or the **CoAnimator → Install coa Command Line
Tool…** menu item. Or, in a terminal the user runs (it asks for their
password):

- macOS: `sudo ln -sf /Applications/CoAnimator.app/Contents/Resources/coa /usr/local/bin/coa`
- Linux deb: `sudo ln -sf /opt/CoAnimator/resources/coa /usr/local/bin/coa`
- Linux AppImage: no install needed; the AppImage is the command:
  `./CoAnimator-<version>.AppImage --cli studio status`
- Windows: use the in-app button. It adds `coa` to the user PATH without
  admin rights. Open a new terminal afterwards.

Until `coa` is on PATH you can call the app directly:
`/Applications/CoAnimator.app/Contents/MacOS/CoAnimator --cli studio status`
(macOS) or
`& "$env:LOCALAPPDATA\Programs\coanimator\CoAnimator.exe" --cli studio status`
(Windows).

## 6. Check the connection

Run `coa studio status`. If it says to open CoAnimator, open the app and
retry once. An unknown `studio` command means an old build: ask the user to
update from the app's Settings → Updates or from coanimator.com/download.

## 7. Install the CoAnimator plugin

For each agent the user chose in step 2. Skip an agent that already has the
`coanimator` skills.

- **Claude Code**
  ```sh
  claude plugin marketplace add delta4infotech/coanimator-skills
  claude plugin install coanimator@coanimator
  ```
- **Codex**
  ```sh
  codex plugin marketplace add delta4infotech/coanimator-skills
  codex plugin add coanimator@coanimator
  ```
- **Any other agent** (Cursor, Gemini CLI, Copilot and others)
  ```sh
  npx skills add delta4infotech/coanimator-skills
  ```

The plugin adds the `coanimator`, `coanimator-audio`, `coanimator-export` and
`coanimator-setup` skills.

## 8. Finish

Report what you installed and where, and anything that still needs the user.
Never say setup is finished until `coa studio status` succeeds. Ask the user
to start a new agent session so the skills load, then try:

> Make a five-second product animation in CoAnimator. Ask which project to use.

Links: https://coanimator.com · https://coanimator.com/download ·
https://github.com/delta4infotech/coanimator-skills
