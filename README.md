# CoAnimator skills

Agent skills and plugin for [CoAnimator](https://coanimator.com). They let an AI
coding agent create editable animations, add sound and export videos in your
local CoAnimator app.

## Quick setup: let your agent do it

Give this to your agent:

```
set up https://raw.githubusercontent.com/delta4infotech/coanimator-skills/main/setup.md
```

It installs the CoAnimator app, the media packages it needs (FFmpeg), the `coa`
command and then these skills, asking you before each step.

## Install the skills yourself

### Claude Code

```bash
claude plugin marketplace add delta4infotech/coanimator-skills && claude plugin install coanimator@coanimator
```

### Codex

```bash
codex plugin marketplace add delta4infotech/coanimator-skills && codex plugin add coanimator@coanimator
```

### Other agents

```bash
npx skills add delta4infotech/coanimator-skills
```

Start a new agent session after installing.

## Requirements

- The CoAnimator desktop app, from [coanimator.com/download](https://coanimator.com/download).
  The `coanimator-setup` skill can download and install it for you.
- The app's `coa` command, installed from Settings → General. FFmpeg and
  FFprobe are needed for audio and export; the app sets them up on first launch.
- Optional: the ElevenLabs Audio plugin enabled in CoAnimator, for generated
  sound effects.

## Included skills

- `coanimator-setup`: installs or repairs the CoAnimator app, its media
  packages, the `coa` command and this plugin.
- `coanimator`: projects, timelines, aspect ratios, animation and app preview.
- `coanimator-audio`: library sounds, requested sound effects and audio clips.
- `coanimator-export`: MP4 export and editable `.coa` handoff.

## Try it

> Make a five-second product animation in CoAnimator. Ask which project to use,
> create a portrait timeline, add a sound effect and open it in the editor.

This package contains instructions only. It holds no credentials, connection
tokens or user projects, and it does not render in the cloud.
