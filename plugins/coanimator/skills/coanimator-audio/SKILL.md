---
name: coanimator-audio
description: Add sound effects, music or narration to a CoAnimator timeline using existing media, the app's sound library, or requested ElevenLabs sound generation. Discover configured audio capabilities and place clips at measured timings.
---

# CoAnimator audio

Connect with `coa studio status` and inspect `help` for exact input schemas.
Resolve the user's project and timeline first (`projects.list`,
`timelines.list`); ask when the target is ambiguous. Read installed
`timeline.md` and `plugins.md` via `docs.read` before editing tracks.

1. Use `assets.list` for existing music, voice and SFX. Import a user-selected
   file with `assets.import`; do not search unrelated personal folders.
2. For library sounds, run `sfx.list`, select a returned file and call
   `sfx.add` with projectId and file. It copies the sound into project assets
   so the project remains portable after an app update.
3. For a sound the user wants generated, inspect `catalog` for ElevenLabs
   Audio. `sfx.generate` takes projectId, prompt and duration (0.5–30 seconds).
   It uses the app's configured credential without exposing it to the agent.
   Generation uses the user's provider credits. Explain that before a proposed
   paid generation; a direct request to generate a sound is authorization for
   that sound. Do not batch extra alternatives or automatically retry after
   an uncertain timeout or quota error.
4. Read the chosen timeline. `audio.place` takes projectId, timelineId,
   expectedRevision, project-relative file, start in seconds, optional trackId
   and volume (0–1). It probes the real duration and creates an audio track if
   necessary. Use separate voice, music and SFX tracks when useful. It extends
   the timeline if needed, so check the intended video duration afterward.
5. Inspect/listen to the result. Use `timelines.write` with the returned
   revision for clip trimming, fades, ducking, effects or volume adjustments
   supported by the installed schema. Never stretch narration solely to fit
   guessed timings.

For TTS or generated music, discover the corresponding enabled skill in
`catalog` and read it with `skills.read`; otherwise use a connected provider
tool if the user authorized it, or import supplied audio. SFX generation is
not a TTS or Music API. This connection does not implement a universal
`plugins.invoke` or expose provider keys to external agents. Missing key/setup
errors belong in CoAnimator → Plugins; never inspect encrypted key stores.

Pass requests with `--input <request.json>` (or stdin with `--input -`), not
shell-interpolated JSON. Open the project using `projects.open` after changes.
