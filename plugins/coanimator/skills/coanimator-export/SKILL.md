---
name: coanimator-export
description: Preview, render and package a selected CoAnimator project or timeline using the installed app's export settings, quality and license rules. Use for MP4 exports, alternate aspect ratios, partial ranges or an editable .coa handoff.
---

# CoAnimator export

Read `coa studio status`, `help`, and the installed `cli.md` through
`docs.read`. Resolve the requested project and timeline. If `studio` is absent
on an older app, `coa --help` and its shipped `docs/cli.md` remain authoritative
for export-only requests; do not claim new Studio operations are available.

Use the `projectDir` returned by `projects.read` as the render target and the
explicit timeline ID. Read the animation and timeline first; preserve the
requested duration, frame rate and aspect ratio. Resolution changes the short
side of the canvas, not its aspect ratio. Create a separate timeline when the
user asks for a differently composed portrait/square version.

```text
coa render <projectDir> --timeline <id> --resolution 1080p --fps 30 --quality standard --out <projectDir>/renders/video.mp4
```

This is an example, not a fixed preset. Use the installed CLI's current options:
resolution, independent FPS, quality, range start/end, engine, workers and
software encoding. Keep Standard and Auto workers unless the user asks for
another approach. Lower quality does not reduce the number of captured frames.
The app enforces Free/Pro export limits; do not bypass the badge or license
checks, and do not silently downgrade an explicitly requested Pro resolution.
Omitting resolution lets the CLI choose its licensed default.

For a dev checkout, run its CLI from that checkout. For a deliberately isolated
profile, pass the same `--user-data-dir=<absolute-path>` to the render command.
Never swap in the installed binary or another profile to work around an error.
Do not start concurrent exports against the same app profile: wait for the
current export to finish. Keep names unique unless replacing an output is
explicitly intended.

Check the command exit status and output file. When FFprobe is available,
verify dimensions, FPS, duration and audio streams; inspect representative
frames, cuts, title bounds and the end frame with the available visual tools.
Exported duration can round up by less than one frame. Distinguish an encoded
file from a visually reviewed one. Do not change animation timing to conceal
a capture failure. The CLI owns supported recovery; avoid extra unbounded
rerender loops. Cancellation should stop the current command.

For an editable handoff, read `coa-format.md` and use:

```text
coa pack <projectDir> --out <destination.coa>
```

The source stays a folder project. Use `projects.open` to open/focus the
selected project and timeline in CoAnimator for further editing. Return links
to both the requested MP4 and `.coa` when generated. Publication or uploading
is a separate user action, not an automatic part of exporting.
