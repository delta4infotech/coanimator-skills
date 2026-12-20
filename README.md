# CoAnimator skills

Agent skills and plugin for [CoAnimator](https://coanimator.com). They let an AI
coding agent create editable animations, add sound and export videos in your
local CoAnimator app.

## Install

### Claude Code

```
/plugin marketplace add delta4infotech/coanimator-skills
/plugin install coanimator@coanimator
```

### Codex

```
codex plugin marketplace add delta4infotech/coanimator-skills
codex plugin add coanimator@coanimator
```

Then start a new task.

## Requirements

- A running CoAnimator build that supports `coa studio`.
- The app's `coa` command, installed from Settings → General. FFmpeg and
  FFprobe are needed for audio and export.
- Optional: the ElevenLabs Audio plugin enabled in CoAnimator, for generated
  sound effects.

## Included skills

- `coanimator`: projects, timelines, aspect ratios, animation and app preview.
- `coanimator-audio`: library sounds, requested sound effects and audio clips.
- `coanimator-export`: MP4 export and editable `.coa` handoff.

## Try it

> Make a five-second product animation in CoAnimator. Ask which project to use,
> create a portrait timeline, add a sound effect and open it in the editor.

This package contains instructions only. It holds no credentials, connection
tokens or user projects, and it does not render in the cloud.
