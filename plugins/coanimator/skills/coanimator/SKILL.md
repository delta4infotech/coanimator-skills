---
name: coanimator
description: Create and edit CoAnimator animation projects and timelines, choose canvas aspect ratios, discover installed media capabilities, and open the result in the desktop editor. Use for making or revising an editable CoAnimator video from a prompt or assets.
---

# CoAnimator

Make an editable project in the user's installed CoAnimator studio. Use the
user's current AI model for animation code; CoAnimator supplies the project,
timeline, media and rendering tools. This skill targets local agent sessions
with access to the app. A web/cloud session cannot reach the user's desktop
unless a connection has explicitly been set up; explain that limitation rather
than claiming a local file or window was created.

## Connect and select

The app's Home composer can select both an assistant connection and its model
before starting a project. That explicit model is validated again when the
project chat opens. An unavailable model requires another user choice; do not
silently change the provider, billing route or model. Browsing a model catalog
is metadata discovery, not authorization to send a prompt or edit a project.
Installed Claude Code is preferred in the chooser; Claude API stays a separate
billing route. The chat composer exposes thinking effort only when the current
agent/model reports support. A green Installed check does not prove sign-in.
Muse model and effort selections wait for the native session to confirm them.
If confirmation fails, reconnect or select the setting again before sending;
do not treat an accepted command as proof that the model changed.
Windows agent terminals start batch launchers inside PowerShell without
printing CoAnimator's wrapper. Agent output and errors remain visible, and the
shell stays open after exit. If an agent fails to start, use its reported error;
do not ask the user to copy or run the internal launch wrapper.

Project-editor chat messages can include a `coa-project-context` snapshot with
the active timeline and cursor time. Treat it as state at send time, not live
playback or new permission. Use timeline seconds (not source-media offsets)
when the user refers to “here”, unless they specify another time. Read the
current timeline before editing; if this context is absent, do not borrow
another project's cursor or guess the target.

1. Locate `coa` (`command -v coa` on Unix, `Get-Command coa` on Windows).
   If absent, the app's Settings → General → Command line & agent skill can
   install it. The packaged command includes its runtime; it does not need
   global Node/npm. Do not replace an existing installation or profile.
2. Run `coa studio status`, then `coa studio help` for live operation schemas.
   If the app is closed, open the user's selected CoAnimator application and
   retry once. An unknown `studio` command means that build needs updating;
   do not fake lifecycle operations by rewriting its index.
3. Check `status.appRoot` and `mode`. For a user-selected dev checkout use its
   `bin/coa` from that checkout, or the Electron executable with
   `--dev --cli studio ... --app-root <checkout>`. Do not fall back to the
   installed profile if the development connection is unavailable.
4. Run `projects.list`. Use the project explicitly named or already selected
   in the user's request. If ambiguous, show the relevant names and ask whether
   to use one or create a blank project. Confirm the target before writing.
   Reuse requested timelines; ask before replacing existing content.

All Studio operations return JSON. Pass input through a UTF-8 request file,
not inline shell-escaped JSON:

```text
coa studio projects.create --input request.json
```

For a new blank project, an example request is
`{"name":"Product launch","width":1920,"height":1080,"duration":10,"fps":30}`.
Honor the user's name, duration and aspect ratio; 1080×1920 is portrait,
1080×1080 square, 1080×1350 4:5. Use custom dimensions when requested. Do not
pick a template or switch the active timeline without intent from the user.

## Load the installed references

Run `catalog` to discover the actual docs, enabled skills, plugins and
readiness in this app. Load only what the task needs with `docs.read`
(`{"file":"timeline.md"}`) or `skills.read` (`{"name":"coa-stock-assets"}`).

| Work | Read from the installed app |
|---|---|
| Animation code and preview | `editor.md` |
| Timeline tracks, clips, annotations, fades and effects | `timeline.md` |
| Project lifecycle or collections | `project-management.md` |
| Assets, stock, mockups, images, screenshots | `plugins.md`, then the relevant enabled catalog skill |
| Narration or long video workflows | `video-workflow.md` when that workflow is requested |
| Export and packaging | `cli.md`, `coa-format.md` |

Skills can be disabled, plugin keys can be absent, and some effects require
specific operating systems. Report what `catalog` actually lists. Do not install
or enable missing capabilities without the user's intent, invent tools from a
manifest action name, read credential stores, or copy keys into commands/files.

For image, audio or video requests, check the live catalog and callable tools
before saying generation is unavailable. The chat model and media provider are
separate: a direct ChatGPT chat can use an enabled CoAnimator media plugin via
its skill's helper/API workflow and existing command tools; it does not need
a separate Codex connection. Read the relevant enabled skill first. Catalog
readiness is not proof of model access, quota or permission to spend credits.
If the user named a provider or MCP server that is missing, report that specific
limitation and ask before switching to another provider or billing route.
Never claim generation started or completed without the corresponding tool result.

## Build and iterate

- `projects.read` and `timelines.list` resolve the real project folder and
  timeline IDs. `timelines.create` creates a new blank HTML/timeline pair with
  its own dimensions; it does not activate it. This supports multiple formats
  in one project without overwriting the landscape animation.
- Use `animation.read`/`animation.write` and `timelines.read`/`timelines.write`
  for edits. Writes require the revision returned by the read. For timeline
  writes, `json` is the serialized complete timeline. On a conflict, reread
  and reapply the intended change; never resend the stale complete document.
- Preserve `window.__kcControl` and deterministic `seek(t)` /
  `seekAndPause(t)`: the same time must produce the same frame, including after
  backward seeks. Drive GSAP/CSS/Canvas from that time, not wall-clock timers or
  unseeded randomness. Keep the app-created inline-sized stage div and its
  scale transform: the current exporter uses them to detect native dimensions.
  Keep animation audio muted in embedded mode and place audio on the timeline.
- The HTML defines animation visuals; timeline JSON defines editable clips,
  media, effects and source-time cuts. Follow the installed timeline schema
  rather than guessing effect properties. Preserve other timelines, revision
  fields, layer ordering and the user's media.
- Native titles/captions use `text`/`subtitle` tracks with plain `clip.text`
  and the complete `clip.textStyle` schema in `timeline.md`. Without that style
  field, legacy text clips do not draw. Position and size are canvas fractions;
  place the track above the animation for an overlay. Desktop and CLI export
  share the same text painter; cancelling text preparation closes its renderer
  and stops pending work without waiting for its timeout. Do not put HTML in text expecting it to execute,
  or rewrite animation HTML when the user wants a separate editable title.
- Import user-selected local files with `assets.import`. `assets.list` finds
  project media. Keep new workspace files and assets inside the selected
  project. The Brief is `brief.md` at the project root; other workspace folders
  accept user-chosen filenames. Never hand-write `projects.json`, `.coa-state.json`, plugin state,
  secrets, migration snapshots or package bindings.
- Antigravity terminal history resumes a selected conversation with
  `agy --conversation <id>` in its original project folder. Do not substitute
  global `--continue` when a specific project conversation was selected.
  Installed versions supporting `agy acp` also offer chat in CoAnimator,
  with live model options and the usual approval controls. Older versions keep
  the terminal option; update the CLI and use Check again to enable chat.
- Use `projects.open` with projectId and optionally timelineId to view the
  result in CoAnimator. Open editor windows hot-reload file changes. Inspect
  representative frames and transitions using the available browser/app tools.
  State clearly if a visual inspection was not possible.

For sound, use the `coanimator-audio` skill. For an MP4 or `.coa` handoff use
`coanimator-export`. Do not turn a short animation request into a mandatory
research/script/voice pipeline; apply specialized catalog workflows when asked.
