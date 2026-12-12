# Changelog

All notable changes to iriscale_voice. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [SemVer](https://semver.org/). Every entry links the PR that shipped it.

## [Unreleased]

## [0.1.39] - 2026-12-12

### Fixed
- **The session board opened, and stayed, on an old version.** Claude Code keeps every
  plugin version it has fetched, and a window opened before an update keeps running the
  old one. Its next event could open the board from that copy, and a running board never
  changed version. The board now starts from the newest installed copy (sibling plugin
  versions and the Windows launcher), and once a minute it checks for a newer one and
  hands over to it in the same window.
- **Doubled header lines and leftover text at the top of the board.** A row is wider
  than the 84-column window, so rows wrapped and the frame scrolled. The next repaint
  starts at the top left, and the title and column-header lines did not clear to the
  end of the line, so old text showed through. The board now turns line wrapping off
  while it runs (long rows are clipped), every line clears to its end, and a resized
  window is cleared and repainted.

Board fixes: [#57](https://github.com/justbuild-it/iriscale_voice/pull/57).

## [0.1.38] - 2026-12-12

### Fixed
- **No announcements at all, while the session board kept working.** Every line is spoken
  by Windows PowerShell, and Windows keeps one Volume Mixer level per program. Wispr
  Flow's "mute audio while dictating" turns down whatever is playing when you start to
  dictate. When that was an announcement, the speaker stopped (it gives way to
  dictation) and exited before Wispr turned it back up, so PowerShell stayed at 0% and
  every later line was silent. Before each line the speaker now checks its own level:
  at 0% or muted, it sets it back to 100% and the log says `VolumeRestored`. Any other
  level is left as you set it.

### Added
- Setting `restore_volume` (default `true`; `false` never touches the Volume Mixer).

Volume Mixer self-restore: [#56](https://github.com/justbuild-it/iriscale_voice/pull/56).

## [0.1.37] - 2026-12-07

### Fixed
- **Announcements talked over dictation.** Dictation comes in bursts: a line started in
  the pause between two sentences was cut when the mic reopened, then restarted as soon
  as it closed again, so it kept talking over you. Lines now wait until the mic has been
  quiet for `mic_settle` seconds (default 3) before speaking, and again before each
  retry. While a speaker waits it keeps the speak lock fresh, so the next announcement
  queues behind it instead of deciding after 20 s that the lock was stale and speaking
  on top.
- **A long dictation was taken for a meeting.** Since 0.1.35 a mic still held after
  `mic_wait` (30 s) counted as a call, so dictating for more than 30 s queued the line
  and later said *"while you were in a meeting: 1 announcement, nothing still needs
  you"*. Dictation tools are now recognised by name (Wispr Flow, Superwhisper, Dragon,
  Voice Access, Talon, Aqua Voice, Willow; add more with `dictation_apps`). Their hold is
  waited out for up to 10 minutes and never counts as a meeting. A call app holding the
  mic at the same time still does.
- **Summaries that said nothing.** After a meeting or quiet hours, if nothing still
  needs you, nothing is said. The log keeps an `AfterMeeting (not spoken: N held,
  nothing still needs you)` line.

### Added
- Settings `mic_settle` and `dictation_apps`.

Dictation and summary fixes: [#55](https://github.com/justbuild-it/iriscale_voice/pull/55).

## [0.1.36] - 2026-12-05

### Fixed
- **Windows showed "Part of this app has been blocked … capture-1.dll".** 0.1.35 compiled
  its live-microphone helper once and cached it as `capture-1.dll` next to the runtime
  state. That file is built on your machine, so it is unsigned, and Windows Smart App
  Control (and WDAC policies) block unsigned DLLs loaded from disk, with a Windows Security
  pop-up each time. Detection kept working through an in-memory fallback, but the pop-up
  came back on announcements and meeting checks. The helper is now always compiled in
  memory (about a quarter of a second, in the background speaker) and nothing is written
  to disk; the `capture-1.dll` left by 0.1.35 is deleted on first use. Verified on a
  machine with Smart App Control on: no code-integrity events. Nothing was harmful: the
  file was iriscale voice's own code, and Windows did what it is meant to do.

Smart App Control fix: [#54](https://github.com/justbuild-it/iriscale_voice/pull/54).

## [0.1.35] - 2026-12-05

### Fixed
- **Meeting detection stopped working on Windows 11 26H2.** Since early November 2026
  Windows no longer writes the per-app microphone record (`LastUsedTimeStart/Stop` under
  `CapabilityAccessManager\ConsentStore`) for any app; the history moved to a database
  ordinary users cannot read. Every call looked "free", so announcements were spoken into
  Meet, Teams and Zoom again, and dictation was no longer waited out either. The speaker
  now asks the Windows audio engine which apps are capturing right now (WASAPI capture
  sessions on every input device). That has no start time, so the speaker times each hold
  itself (`mic.seen` next to the runtime state), and a hold first noticed while a line is
  waiting counts as a call once it outlasts `mic_wait` (dictation lets go within seconds).
  The registry record is still used for its start time where Windows writes it, and an
  entry left open there is ignored when nobody is actually capturing. While a hold is in
  progress any mic hold continues the meeting, so the post-meeting summary can no longer
  be spoken into a call that is still running. The capture helper was compiled once and
  cached (`capture-1.dll`); 0.1.36 removed the cache (Smart App Control blocked it).
- **A finished session could stay "working" for ever.** A Stop is "paused, not done" while
  background work runs, but an artifact's *live updates* monitor, a Monitor stream or a
  dev server in a background shell never ends, so the session never said "done" and sat
  as *working* on the board. Those watchers no longer count; agents, workflows and finite
  shells (a test run) still do.
- **Quiet hours were invisible.** Lines skipped inside quiet hours left no trace, so
  silence after 22:00 looked like a broken plugin. They are now logged as `Quiet`,
  counted by `status` (*quiet now until 08:00, 3 announcements not spoken*) and the board
  header, and your first prompt after the window hears *"during quiet hours: payments needs
  your answer, billing ready for review"* - including sessions that finished, since nobody
  heard those "done"s.

### Added
- **`/iriscale-voice:quiet`** (CLI: `iriscale-voice quiet`): `on` and `off` (keeps the
  times, new `quiet` setting), `start 23` / `end 7` change one end, `22-8`, `22:30-7` or
  `10:30pm-7am` set both, `clear` removes them, no argument shows them. Configs with only
  `quiet_hours` keep working (on).
- `mic_ignore`: apps that hold the mic all day without being a call (OBS, a voice chat);
  Krisp, NVIDIA Broadcast and Voicemeeter are ignored by default. `meeting` names the app
  it sees, so you know what to add.

## [0.1.34] - 2026-10-19

### Added
- **Meeting awareness (Windows).** The microphone record from 0.1.28 sees a meeting exactly
  as it sees dictation - an app holding the mic - except that it lasts an hour, so the
  30-second wait expired and announcements landed in Google Meet, Teams and Zoom calls
  (and in a screen recording). The speaker now classifies the hold: Do Not Disturb on,
  a camera open, or a mic held longer than `meeting_after` (2) minutes is a meeting; a
  shorter hold is dictation and is waited out as before. In a meeting nothing is spoken:
  lines are queued, the board header says *in a meeting (chrome.exe, 12 min) - 3 held*,
  the log records each as `MeetingHold`, and once the mic has been free for
  `meeting_grace` (60) seconds one line is spoken through the normal pipeline -
  *"while you were in a meeting: payments needs your answer, billing ready for review"*
  (`AfterMeeting` event, so presets, quiet hours, mutes and the cooldown apply). Held
  review rows count only if they changed during the meeting. `meeting_urgent=answer` lets
  permission prompts through; `meeting_summary=false` drops the summary; `respect_dnd`
  covers presenting (Windows turns Do Not Disturb on when you duplicate your display).
  Nothing changed on the hook path.
- **`/iriscale-voice:meeting`** (CLI: `iriscale-voice meeting [on|off|N|status]`): hold by
  hand for N minutes (phone calls, listen-only joins), end early with `off`, or see whether
  you are in one. `status` and the board show the same. `say`, `test` and `speaker` are
  never held - you asked to hear them.
- macOS/Linux meeting detection is planned alongside microphone awareness there.

## [0.1.33] - 2026-09-19

Passive Codex status: [#48](https://github.com/justbuild-it/iriscale_voice/pull/48).
Automatic npm publishing: [#49](https://github.com/justbuild-it/iriscale_voice/pull/49).
Claude review reminders: [#50](https://github.com/justbuild-it/iriscale_voice/pull/50).

### Added
- Publish `@iriscale/voice` to npm automatically when a GitHub release is published:
  `.github/workflows/publish.yml` checks out the tag, refuses to run unless
  `package.json` matches it, and publishes with provenance through npm trusted
  publishing. Releases no longer depend on someone remembering to publish by hand.

### Fixed
- Make repeated review reminders opt-in and omit stale review states from default
  welcome-back announcements. Claude typing after an idle alert is not reported;
  initial completion/idle notifications and permission/error reminders remain.
- Keep the dashboard passive: Codex completion shows gray DONE without requiring
  acknowledgement. Preserve completion speech, suppress unsupported review reminders
  and review summaries, and clarify that typing-based review detection is Claude-only.

## [0.1.32] - 2026-09-12

Codex automatic-review alert fix: [#46](https://github.com/justbuild-it/iriscale_voice/pull/46).

### Fixed
- Suppress Codex permission alerts and blocked dashboard states for automatic
  approval review. Alert only when the current turn records a human reviewer;
  missing or unverifiable reviewer metadata stays quiet. Claude alerts are unchanged.

## [0.1.31] - 2026-09-12

Windows Codex hook timeout fix: [#44](https://github.com/justbuild-it/iriscale_voice/pull/44).

### Fixed
- Prevent Windows Codex hook timeouts when background lifecycle watchers retain
  inherited output pipes. Isolate the runtime from Codex's streams while preserving
  foreground results and background notifications; test normal mode, not only debug mode.

## [0.1.30] - 2026-09-12

Codex integration fixes: [#42](https://github.com/justbuild-it/iriscale_voice/pull/42).

### Fixed
- Launch Windows Codex hooks correctly from PowerShell as well as cmd, fixing
  prompt-submit "Hook failed / hook exited with code 1" errors before the runtime starts.
- Use Codex `Stop` and `SessionEnd` lifecycle hooks for completion and cleanup,
  excluding temporary internal requests from alerts and the board. Remove the old
  voice notifier while restoring unrelated notifier settings. Reapply installation
  and review all five hooks after restarting Codex (0.154.0 or newer).

## [0.1.29] - 2026-09-11

Audit fixes: [#37](https://github.com/justbuild-it/iriscale_voice/pull/37).
Codex dashboard fixes: [#38](https://github.com/justbuild-it/iriscale_voice/pull/38).

### Fixed
- Preserve Windows Codex notification JSON through a native stdin bridge, so
  unnamed sessions show their project folder instead of a collapsed Windows path.
  Use the latest Codex title record on board refresh and identify unnamed Codex
  hooks correctly. Reapply the Codex installation and restart Codex after updating.
- Preserve Codex TOML settings across quoted brackets, comments, multiline values,
  and quoted keys; reject uncertain boundaries before installing. Both npm and
  PowerShell installers preserve mixed hook groups and restore displaced notifications.
- Scrub quoted credential prefixes and API-key header values before speech, logs,
  and session state; skip environment assignments in program-only announcements.
- Keep reminder schedules through duplicate events; install Codex's `PostToolUse`
  resume hook to clear answered permissions after the tool finishes.
- Make npx updates refresh the stable runtime at recorded agent homes. Protect
  backup names against collisions and preserve Unicode Windows launcher paths.
- Store scratch files in a private user configuration directory; reject symlinks and
  directories owned by another user. Restart the board after upgrading.
- Quote macOS Terminal launch paths, report speech/launch failures, and advertise
  focus shortcuts only for supported rows. Add structural Codex installer diagnostics
  without rejecting unrelated asynchronous hooks.
- Correct package names and document Codex event limits. Add shared installer and
  runtime regression coverage to CI and the prepublish checks.

## [0.1.28] — 2026-09-10

### Fixed
- **No "waiting for you" while background agents are still running.** Claude Code's idle
  timer does not look at background agents, so a minute after the main turn paused it
  sent the idle notice and the plugin spoke it and moved the row to *needs your review*,
  wiping the *waiting for 2 agents* note. The notice is now ignored while the row is
  *working* (or *scheduled*) with work in flight; the row and its note stay put, and
  "done" comes when the last agent lands and the real final turn ends. Permission
  prompts and errors still speak.

### Added
- **Microphone awareness on Windows** (`mic_aware`, on; `mic_wait`, 30 s). Windows keeps
  a per-app record of microphone use for its privacy indicator; while an app holds the
  mic its stop time is zero. The speaker now waits while any app has the mic open
  (dictation such as Wispr Flow or voice typing, a call) and, if the mic opens
  mid-sentence, cancels the speech and says the line again once the mic closes - so the
  plugin's words no longer land in your dictated prompt. Speech moved from an inline
  PowerShell command to a small `speak.ps1` written next to the state; the hook path is
  unchanged. macOS (CoreAudio) and Linux (PulseAudio/PipeWire) equivalents are on the
  roadmap.

## [0.1.27] — 2026-09-10

### Fixed
- **Welcome-back summaries were silent.** The line was launched with its stdin pointed at
  `/dev/null`, which discarded the message being piped in, so the log showed an empty
  `WelcomeBack` and nothing was said. Now spoken with its text.

### Added
- **`/iriscale-voice:review-window 10`** (CLI: `iriscale-voice review-window [minutes|default]`) sets
  Claude Code's idle window - the time after a turn ends during which a keypress in that
  session still marks it reviewed - without anyone editing JSON. Backs `settings.json` up,
  edits it with node or python3 when present and a careful text edit otherwise, validates the
  result, restores the backup if it ever came out invalid. `status` recommends it while the
  60 s default is in effect. `npx /voice install claude --apply` sets ten minutes
  too, only when you have not chosen a value.

### Changed
- **The review window is visible and documented.** `status` says how long after a turn ends
  a keypress still counts as reviewed, and the board footer states it (*reviewed = a key
  pressed there within 60s of finishing*). It is Claude Code's `messageIdleNotifThresholdMs`;
  the docs now recommend `600000` (ten minutes) because with the default a session you
  return to after a couple of minutes can only be cleared by sending a prompt - Claude's
  idle notice is one-shot, so typing later is invisible.

## [0.1.26] — 2026-09-10

### Fixed
- **The test suite no longer shares state with your live sessions.** The script keeps its
  turn clocks, cooldown files, `last_prompt` and the board pid under `$TMPDIR/iriscale-voice`,
  and the suite used the real one: a `last_prompt` older than ten minutes from your own
  sessions made `stamp` print a welcome-back line inside a captured check (the traversal
  test then failed with `[: integer expression expected`), and the suite left its
  `evil.start` and `brd-*.last` files next to yours. `TMPDIR` now points into the
  suite's throwaway directory. CI never saw it - fresh runners have no history.

## [0.1.25] — 2026-09-10

### Added
- **`/iriscale-voice:speaker`** (CLI: `iriscale-voice speaker`) — who does the talking.
  Without an argument it shows the voices worth using and where clearer ones come from
  (macOS: Manage Voices downloads an *Enhanced*/*Premium* variant; Windows: Speech
  settings) — macOS installs about forty English voices and most are novelty toys (Boing,
  Bubbles, Zarvox) or 1980s formant voices (Albert, Fred), so the default output is a
  shortlist of the natural ones actually installed and `speaker --all` prints every one.
  A voice macOS lists twice (the plain entry and its Siri variant) is shown once. With a
  name it sets the voice and speaks a sample so you hear the change at once; on macOS a
  name `say` does not know is refused instead of failing silently later. `speaker default`
  restores the system voice, and `voices` is an alias for the list. Every line of the
  list fits 80 columns, and its slash command answers in prose rather than pasting the
  block: column-aligned terminal text does not wrap in a chat pane, so it scrolled
  sideways and lost the ends of its longest lines (one ran to 106 characters). It closes
  by writing the command out — `/iriscale-voice:speaker "Samantha"` — rather than
  describing it.
- **`install claude` respells the commands it writes.** Slash commands are authored in the
  plugin's namespaced form, but outside the plugin they are flat files invoked with a
  hyphen, so a command telling you to run `/iriscale-voice:speaker` was pointing at
  something that does not exist in that install. Command bodies are now rewritten to
  `/iriscale-voice-…` as they are copied, next to the existing `${CLAUDE_PLUGIN_ROOT}`
  substitution.
- **`pronounce`** setting: `word=spoken` pairs for anything the synthesizer mangles —
  `pronounce=iriscale=eye riss scale,naro=nah row`. Whole-word, any case, wins over the
  built-in list, and still passes through `clean()` so a value can never reach the shell.

### Changed
- **Announcements are easier to understand.** The synthesizer now gets a version of each
  line tuned for the ear while the log, board and repeat guard keep the plain text: a
  short pause after the session name (*"payments api, done"* instead of one run-on
  phrase), CamelCase tool names split (*Ask User Question*, *Web Fetch*), the two-character
  hash Claude Code appends to auto-named sessions spelled out (*iriscale voice 4 D* rather
  than "fourd"; real words such as *cafe* are left alone), and common CLI names said the
  way people say them (*N P X*, *E S lint*, *kube control*, *P S Q L*, *and then* for
  `&&`). `IRISCALE_VOICE_DEBUG=1` now prints both the plain line and the spoken form.

### Fixed
- **A renamed or dropped slash command lingered forever.** `install claude` only ever
  wrote the commands it ships and never took back one it had shipped before, so a command
  that changed name stayed in the picker calling a subcommand the script no longer has
  (and `uninstall claude` left it behind too). Both now sweep every `iriscale-voice-*.md`
  in `~/.claude/commands` whose body points at our script; a file of your own that happens
  to share the prefix is left alone.
- **Voice names with parentheses were silently ignored.** macOS lists its clearer voices
  as `Eddy (English (US))` and downloaded ones as `Samantha (Enhanced)`, but the `voice`
  setting rejected any name containing `(`/`)` and fell back to the system default without
  a word. Parentheses are now allowed (they are inert inside the quoted `say` argument and
  the single-quoted PowerShell string; quotes, backslashes, backticks and `$` are still
  refused).
- **"still needs your answer" spoken after you had already answered.** Answering a
  permission prompt or an `AskUserQuestion` fires no `UserPromptSubmit`, so nothing told
  the plugin the dialog was gone: the session stayed *needs your answer* until the turn
  ended, and if Claude worked on for more than three minutes the reminder watcher spoke
  *"… still needs your answer, 3 minutes"* over a session that was busy, not blocked. A
  new `PostToolUse` hook (`resume`, the eighth hook) marks the session *working* the
  moment the tool you were asked about runs: it moves `since`, which ends that turn's
  watcher, clears the reminder schedule, and counts as you being present for
  `remind_pause`. It fires on every tool call, so it is builtins-only and touches nothing
  unless the session was actually blocked - a `ready`/`review` row keeps its review
  lifecycle. A second prompt in the same turn now also restarts the 3/10-minute clock
  instead of inheriting the first one's. Codex has no post-tool hook, so a Codex row
  still clears on your next prompt or the turn's end. Plugin users get the hook on
  update; `install claude --apply` users re-run the installer.

## [0.1.24] — 2026-09-09

### Added
- **`npx @iriscale/voice@latest install codex --apply` — a Codex installer for every OS.**
  macOS and Linux had no installer at all (README: *"No installer yet"*), and getting
  `iriscale-voice` onto a PATH meant cloning the repo. One command now installs the
  script to a stable directory (`~/.local/share/iriscale-voice`, or
  `%LOCALAPPDATA%\Programs\iriscale-voice` — the same root `install.ps1` uses), puts it
  on PATH, installs the `$iriscale-voice` skill, and merges `notify` plus the
  `UserPromptSubmit`/`PermissionRequest` hooks into `~/.codex/`. It backs up every file
  it edits, validates a pre-existing `hooks.json` **before** writing anything, is
  idempotent, and is reversed exactly by `iriscale-voice uninstall codex`. Without
  `--apply` it writes nothing and prints the configuration with your paths filled in.
  Node is an install-time dependency only — hooks still call the same zero-dependency
  POSIX script directly, and `npm install` on its own touches no configuration. The
  hooks hold absolute paths, so voice works whether or not the command is on your
  `PATH`; when `~/.local/bin` is not on it, the installer prints the exact line for
  your shell. ([docs/install/npm.md](docs/install/npm.md), #28)
- **`install claude --apply` — Claude Code without the plugin.** The same npx line
  installs the seven hooks into `~/.claude/settings.json`, the skill, and the
  slash commands, resolving `${CLAUDE_PLUGIN_ROOT}` to the stable path as it writes.
  `~/.claude/commands/` takes flat files only — a subdirectory there is not a namespace,
  only skills namespace by directory — so outside the plugin the commands are spelled
  `/iriscale-voice-status` rather than `/iriscale-voice:status`. `iriscale-voice doctor
  claude` reports what is installed and flags a duplicated hook (counted per matcher, so
  the two `Notification` matchers are not mistaken for one). The plugin stays the recommended route for Claude Code; running both
  would speak twice — Claude Code deduplicates a handler across settings files but keeps a
  plugin's copy separate — so the installer refuses unless `--force`, keying on
  `enabledPlugins` in the settings files and on a real plugin manifest rather than on a
  marketplace merely having been added. Both agents share one copy of the script — uninstalling one leaves it for
  the other, and the last one out removes it.
- **Your own configuration survives.** Codex allows a single top-level `notify`, so ours
  displaces any other — it is now remembered and restored on uninstall instead of leaving
  you to dig it out of the backup. And a hook of your own that happens to call the CLI
  (`iriscale-voice say "build done"`) is no longer mistaken for one of ours and removed:
  ownership is decided by the internal event argument our own entries always end with.
- **Hooks are appended, never replaced.** Installing for either agent used to overwrite
  the whole `UserPromptSubmit` entry, discarding a hook of the user's own on the same
  event. Our entries are now merged in beside existing ones and replaced individually on
  re-install, and uninstall removes only ours.
- **Known divergence, unchanged:** `install.ps1` still *replaces* each Codex hook event
  rather than appending, so the PowerShell route can still discard a `UserPromptSubmit`
  hook of the user's own where the npm route now preserves it. Running the npm installer
  over a PowerShell install is safe (it recognises those entries as ours and replaces
  them without duplicating), so no one ends up speaking twice. Fixing `install.ps1`
  itself needs a Windows machine to verify on and is deliberately left for a maintainer
  who has one.
- `package.json` joins the version guard: script `VERSION`, three manifests and the
  package must agree, and `test/npm.sh` covers both installers against throwaway
  `~/.codex` and `~/.claude` directories.

## [0.1.23] — 2026-09-07

### Added
- **Passive review lifecycle.** Nothing to click or acknowledge. Claude Code fires its
  idle notice 60 s after a turn ends only if no key was pressed in that session (focus and
  mouse do not count); the plugin already receives it. A READY Claude session that
  outlives that window with no notice becomes **reviewed**; one that gets the notice
  becomes **needs your review**. The board now says **needs your answer** (permission
  prompt), **needs your action** (error), **needs your review**, ready, working,
  scheduled, reviewed - and no longer greys a row out by the clock (`board_ready_minutes`
  removed).
- **Reminders, few and merged.** After the first announcement, a session that still needs
  you is reminded on a schedule: answers at 3 and 10 minutes, review at 15, errors at
  10 (`remind_answer` / `remind_review` / `remind_action`; `verbose` 3,10,20 / 10,30 /
  10; `basic` never). Several due at once become one line (*"still waiting: payments
  needs your answer, billing ready for review"*); a reminder is skipped, not deferred,
  if you sent a prompt anywhere in the last `remind_pause` minutes (2); then silence.
- **Welcome back.** After `welcome_back` quiet minutes (10), your next prompt is preceded
  by *"while you were away: …"* naming what waits. Off with `0`.
- Events `Remind` and `WelcomeBack` (on in standard and verbose) so quiet hours, mutes
  and the cooldown apply to them too. A detached watcher per session-turn does the
  timing; the hook path stays builtins-only.

## [0.1.22] — 2026-09-07

### Fixed
- **No more "done" when the session is only between steps.** Claude Code (2.1+) sends
  `background_tasks` and `session_crons` on `Stop`, precisely so a hook can tell "done" from
  "paused until background work wakes me". A `Stop` with agents, shells, monitors or
  workflows in flight is now the `StepDone` event: silent in `basic`/`standard`, spoken
  in `verbose` as *"…finished a step, 1 agent still running"*, and the board keeps the
  row on **working** with a note naming what it waits for (*waiting for 1 agent: Repo
  digest…*). A `Stop` that only waits for a `/loop` or scheduled wake-up is `Scheduled`
  (silent, board **scheduled**). Hosts without the field behave as before.
- **"done after N minutes" now covers the whole job.** Claude's own wake-ups after
  background work arrive as `UserPromptSubmit` with `source` other than `user`; those no
  longer restart the turn clock, so the elapsed time runs from your prompt to the real
  finish.

### Added
- `note=` in the session state file (what the session is waiting on); the board shows it
  in the last column when present.

## [0.1.21] — 2026-09-07

### Fixed
- **`test` now respects `mute`.** It used to call the speech backend unconditionally,
  so `mute` (`enabled=false`) could not be trusted to mean "totally silent" - a muted
  `test` still spoke. It now checks `enabled` (and `IRISCALE_VOICE_OFF`) first and, if
  muted, prints a message instead of speaking and points to `say <text>` for anyone who
  deliberately wants to force speech while muted (e.g. to sanity-check the backend before
  unmuting). Found and fixed by @VayakAkshay while verifying the plugin end-to-end (#24, #25).

## [0.1.20] — 2026-09-04

### Added
- **`test` finds the silent-plugin case on Windows.** Windows keeps a volume level per
  application in the Volume Mixer, and every announcement is spoken by `powershell.exe`,
  so one stray drag of that slider to 0% mutes the plugin in every session while the
  speech engine still reports success (this happened to us). `iriscale-voice test` now
  speaks through a PowerShell that reads its own mixer level while it talks and warns
  when it is 0% or muted (and when the output device is); `test --fix` sets it back to
  100%. `/iriscale-voice:test` passes arguments through, so `/iriscale-voice:test --fix`
  works from Claude Code.

## [0.1.19] — 2026-09-04

### Fixed
- **`iriscale-voice update` now actually updates.** The installed `install.ps1` is pinned
  to the release it installed (a supply-chain measure from 0.1.17), and `update` re-ran
  it as-is - so it re-installed the same version forever. `-Update` with no explicit
  `-Ref` now asks GitHub for the latest release tag and installs that; if the lookup
  fails it says so and stays put. The installer also prints which release it installed.

## [0.1.18] — 2026-09-04

### Added
- **The board can keep itself open.** `board_autostart=true`: on any session event, if
  no board window is alive (pid file + `kill -0`), one is opened in its own terminal
  window — Windows Terminal on Windows (`board_window`, `board_window_pos` for size and
  place), Terminal.app on macOS, the first of `x-terminal-emulator`/`gnome-terminal`/
  `konsole`/`xterm` on Linux. So it comes back after an update, a reboot, or an
  accidental close, with nothing for the user to restart.
- `iriscale-voice board --open` and the `/iriscale-voice:board` slash command: start the
  board in its own window and return.
- The board writes `$TMP/iriscale-voice/board.pid` while running and removes it on exit.
- `iriscale-voice forget <name|--all>`: drop rows from the board now.

### Fixed
- **The board no longer fills up with sessions that are gone.** A session whose process
  has exited is forgotten (Claude records its pid; on Windows one `ps -W` per sweep, since
  MSYS `kill -0` cannot see Windows pids); a session with no pid - Codex, or an event fed
  by hand while developing - is forgotten after `board_hide_hours` without an event,
  instead of being merely hidden. Swept by `sessions` and by the board once a minute;
  never on the hook path.

## [0.1.17] — 2026-09-03

Release-readiness pass: two independent reviews (security/robustness, docs/UX) plus
CI. Nothing here changes what the voice says for `done` / `waiting` / `error`.

### Security & privacy
- **Permission prompts scrub credentials before speaking or logging.** The command is
  still spoken (up to 60 characters - that is the point of the announcement), but words
  that look like secrets are replaced with "redacted": `Bearer …`, `sk-…`, `ghp_…`,
  `AKIA…`, `password=…`, `user:pass@host` in URLs, and the value after `--token`,
  `--password`, `-p`, `--api-key`. New setting `command_detail`: `redacted` (default),
  `program` (program + first word only, for shared spaces), `full` (verbatim). The old
  behaviour put secrets on the speaker and in a plaintext log unconditionally.
- Session ids are restricted to `[A-Za-z0-9._-]` before they become file names (they are
  written under the state dirs and `rm -f`'d on `SessionEnd`; a crafted id could escape).
- State and scratch directories are created mode 700 (`/tmp` can be shared).
- `clean()`'s allowlist is now a documented, tested invariant: it can never admit
  `' " \ ` $`, which is what keeps the PowerShell speech command safe.
- Config values used in the speech command are validated (`volume`/`rate` numeric,
  `voice` restricted); `config set` rewrites with builtins so `| & \` in values can no
  longer corrupt the file; keys must be `[A-Za-z0-9._]`.
- The activity log rolls at 1 MB.
- `install.ps1` validates `hooks.json` before touching anything, reports which steps
  completed if it fails midway, and installs from the **release tag matching the
  installer** (`-Ref`, default `v0.1.17`) instead of the moving `main`. `SECURITY.md`
  explains what the tool touches and how to install with inspection.

### Fixed
- **`/iriscale-voice:config …` was broken since 0.1.4** — the command file ran a garbled
  shell line. `/iriscale-voice:config list` etc. work again.
- `docs/install/codex.md` showed Windows paths with backslashes, which are invalid TOML/
  JSON escapes; copy-pasting corrupted `config.toml`/`hooks.json`. Forward slashes now.
- The bundled skill is host-aware: in Claude Code it points at the slash commands and the
  plugin's own CLI path; it no longer tells macOS users to run a Windows installer.
- `board` on a strict POSIX `sh` (dash) had dead keys; it now re-executes itself under
  bash/zsh when available and says so otherwise.
- `jget` honours JSON escapes, so a command containing quotes is read whole instead of
  being cut at the first `\"`.
- `notify-send` title is "iriscale voice", not "Claude Code".
- Timing guard for non-blocking speech relaxed to 2 s (the bug it guards was 7 s); it
  flaked on a slow run.

### Added
- **CI**: `.github/workflows/test.yml` runs the suite on Ubuntu (dash + bash), macOS
  (`sh`) and Windows (Git Bash), checks the four version manifests agree, and parses the
  JSON. First time macOS/Linux run the suite at all.
- `.gitignore`, `SECURITY.md`.

### Docs
- Honest platform claims: verified on Windows; macOS/Linux run the same POSIX script and
  pass CI but the speech backends there are untested by the maintainers. Click-to-focus
  is Windows (+ Linux with `wmctrl`), not macOS.
- README reordered for Claude Code first; upgrading covers both install paths; the
  board is no longer listed as future work.
- `docs/PLATFORMS.md` status column says "planned" instead of fictitious versions;
  `docs/ROADMAP.md` release table de-duplicated and renumbered; CONTRIBUTING describes
  the guard tests that actually exist and adds "update the README's pinned install URL"
  to the release steps.

## [0.1.16] — 2026-08-28

### Changed
- Board header clock is labelled: `updated 15:32:38`. It is the time of the last repaint
  (a state change or the `board_interval` heartbeat), not a live clock.
- Decision recorded in the roadmap: selecting the terminal *tab* inside an IDE is out of
  scope. Real setups run several IDE windows across screens, each with several tabs; the
  board raises the right window and names the tab, and stops there.

## [0.1.15] — 2026-08-28

### Fixed
- **Focus is fast**: ~3 s → well under 1 s. One WMI query for the process table instead
  of one per ancestor hop, and `WScript.Shell.AppActivate` instead of an `Add-Type`
  compile on every click. Keys act immediately: the board reads one character at a time
  instead of waiting a second for more.
- **Focus says what happened.** When the session lives in a tab of a multi-session host
  (Devin, VS Code, Windsurf, Cursor, Windows Terminal) the note now reads *"Devin is in
  front - it hosts several sessions, so pick the terminal tab named 'geo.3'"* instead of
  claiming success that changed nothing visible. That was the "pressing 3 found nothing"
  report: all rows resolved to the same already-front IDE window.
- Board header shows the version; footer fits 80 columns.

## [0.1.14] — 2026-08-28

### Added
- **Click a session on the board to bring it to the front.** `board` now numbers its
  rows, reports mouse clicks (SGR 1006), and on a click or a digit key raises that
  session's window: it walks up from the session's pid to the first ancestor that owns a
  window - the terminal or IDE hosting it. Exact for sessions in their own windows; for
  tabs inside one host (Windows Terminal, Devin, VS Code) it raises the host and the
  highlighted row tells you which tab. Windows implemented; Linux via `wmctrl` if present;
  macOS says "not implemented yet" (agents there don't yet expose a usable pid chain).
- `iriscale-voice focus <row|name|pid>` as a standalone command (what the board calls).
- Board footer explains the keys; terminal state (raw mode, mouse reporting, cursor) is
  restored on exit.

## [0.1.13] — 2026-08-28

### Fixed
- **`iriscale-voice update` (and `uninstall`) never worked through the Windows launcher.**
  The launcher runs `bin\iriscale-voice` in bash, which keeps the file open; the
  installer then tried to overwrite that same file and Windows refused ("being used by
  another process"). Both commands now detach the installer so the launcher exits first
  (progress in `$TMP/iriscale-voice/update.log`), and the installer stages the new
  script as `.new` and swaps it with retries instead of failing outright. Workaround
  for 0.1.9–0.1.12: re-run the one-liner (`irm … | iex`) directly.
- Release checklist: verify `HEAD == origin/main` and the version string before
  tagging — the v0.1.12 tag was cut from a stale local main after a failed pull, and
  the tag ruleset (correctly) makes tags immovable. See CONTRIBUTING.

## [0.1.12] — 2026-08-28

### Fixed
- **Board colours printed as text** (`[32m*[0m`): the `ESC` variable that every colour
  and cursor sequence is built from was never defined in 0.1.11, so each sequence lost
  its first byte. Defined now. `sessions --color` forces colour when stdout is not a
  terminal (tests use it); a test asserts the colour path emits real escape bytes and
  `--plain` emits none - the gap that let 0.1.11 through.

## [0.1.11] — 2026-08-28

### Added
- **Session board.** `iriscale-voice sessions` prints every live session with its state
  (needs your answer / ready / working / waiting / error / idle), how long it has been
  there, which agent, and what was last said. `iriscale-voice board` is the live version
  for a terminal pane or a small Windows Terminal window off to the side: it **redraws
  only when a session changes state** (plus a heartbeat so ages tick), overwrites in
  place with no flicker, and shows a colour legend. `q` quits.
- **Session state layer**, the piece that makes the board agent-independent: on every
  hook event the script writes one key=value file per session to
  `~/.claude/iriscale-voice-sessions/` (agent, name, status, since, pid, cwd, last
  said). Builtins only; hook latency unchanged. Claude sessions that predate this
  version are synthesized from `~/.claude/sessions` so nothing is missing on first run.
- Settings: `board_ready_minutes`, `board_hide_hours`, `board_interval`.
- Design note with the measured options: `docs/design/status-board.md` (#13).

### Not yet
- Click-to-focus (next release): mouse reporting in the pane, raise-by-pid for
  sessions in their own windows, host window otherwise.

## [0.1.10] — 2026-08-19

### Fixed
- **0.1.9 installer wrote hooks Codex ignores.** `install.ps1` emitted only `commandWindows`;
  Codex requires the portable `command` field to exist (the Windows override alone shows
  as `Installed 0`). The installer now writes both. `doctor codex` flags hooks missing
  `command`; tests cover installer output and the doctor check. Re-run the installer
  (or `iriscale-voice update`) to repair an existing install.

## [0.1.9] — 2026-08-18

### Added
- One-command Windows Codex installer with a stable launcher, user `PATH`, PowerShell
  tab completion, idempotent configuration merging, backups, update, and uninstall.
- Codex plugin manifest and `$iriscale-voice` skill for discoverable status,
  diagnostics, testing, and configuration commands.
- `iriscale-voice completions powershell|bash|zsh`, `?` help, `install codex --apply`,
  `update`, and `uninstall codex` CLI surfaces.

## [0.1.8] — 2026-08-18

### Fixed
- **Codex hooks failed with "date: command not found".** `install codex` printed the
  shell that `command -v sh` resolves to - Git's RAW MSYS `usr/bin/sh.exe`, which
  gets no `/usr/bin` on PATH when launched directly by a Windows process, so `date`,
  `uname`, `mkdir` and `tr` were all missing. It now prefers the `bin/sh.exe` WRAPPER,
  which sets PATH up. (The hand-tested notify line already used the wrapper - that is
  why turn announcements worked while the regenerated hooks failed.)
- **Degraded-environment hardening**, so a PATH-less launch can never error or
  mis-fire again: `os()` answers from Windows' own `$OS` variable without spawning
  `uname`; a dead clock skips quiet hours instead of reading as midnight (which
  silently suppressed everything inside a wrapping window); min-turn and cooldown
  gates disengage rather than misfire; `clean()` falls back to a builtin scrub
  instead of speaking an empty string.
- Tests: dead-clock, `$OS` detection, and "install codex must never print the raw
  usr/bin sh" guards. 110 checks.

## [0.1.7] — 2026-08-18

### Fixed
- Codex `PermissionRequest` and `UserPromptSubmit` hooks are now synchronous because
  Codex 0.147 skips asynchronous hook definitions, leaving them at `Installed 0`.
- Permission announcements now explicitly say the session is waiting for an answer.

### Added
- `iriscale-voice doctor codex` performs a read-only check for missing Codex notify or
  hook configuration and the unsupported `async: true` form.
- **Speech no longer blocks the calling host.** The speaker runs in a detached
  background subshell; the hook returns in ~0.4 s instead of ~7 s. Required for Codex,
  whose hooks are synchronous - it froze for the whole spoken phrase before showing a
  permission prompt. Guard test: with 3 s speaker stubs the hook must return within 1 s.

## [0.1.6] — 2026-08-18

### Added
- **Codex CLI support** (`docs/install/codex.md`), verified live on Codex 0.147.0:
  - `notify` mode: `iriscale-voice notify` takes the turn JSON from the last argument
    (also accepts bare JSON as `$1`); `agent-turn-complete` → done. One `config.toml`
    line, no hook-trust prompts.
  - Codex `/rename` names read from `~/.codex/session_index.jsonl` (`thread-id` →
    `thread_name`), same as Claude's `/rename`.
  - Optional two-hook `hooks.json` for `PermissionRequest` + turn-start stamp.
  - `iriscale-voice install codex` prints both configurations with absolute paths and
    never edits Codex configuration.
- **Alias layers** (first slice of multi-agent support): session id from `session_id` |
  `thread-id` | `sessionId` | `conversation_id`; events `agentStop`/`AfterAgent`/
  `TaskComplete`/`session.idle`/`post_cascade_response` → Stop, `errorOccurred`/
  `session.error`/`TaskCancel` → StopFailure, `permissionRequest`/`permission.asked` →
  PermissionRequest.
- `docs/install/` — one page per agent.
- Synthetic alias coverage for Copilot (`sessionId`, done/error), Gemini (`AfterAgent`),
  and Cursor (`stop` status plus `workspace_roots`).

## [0.1.5] — 2026-08-17

### Changed
- **5× faster on Windows.** Every hook event ran ~1.5–1.8 s of shell before speaking,
  because each config lookup spawned `sed | tail | tr` and each JSON field `grep | head |
  sed` — ~40 external processes at 25–50 ms each on MSYS. The config file is now read once
  into memory, and every lookup, JSON field, path basename and name-cleanup step uses
  shell builtins only. Hook path 1479 → 283 ms (best of 5); `status` 1739 → 455 ms;
  test suite 82 → 26 s. macOS/Linux fork cheaply so gain less, but still run fewer
  processes.
- Test guard: the hook path may spawn at most one text-processing tool (`sed`, `grep`,
  `tr`, `awk`, `cut`, `head`, `tail`, `cat`, `find`), measured with PATH shims. 89 checks.

## [0.1.4] — 2026-08-17

### Fixed
- **Slash commands are now one per subcommand, under the plugin namespace:**
  `/iriscale-voice:status`, `:test`, `:help`, `:preset <name>`, `:mute`, `:unmute`,
  `:quiet <start-end|off>`, `:config <list|get|set|unset|path>`. Type `/iriscale-voice:` and
  autocomplete lists them. 0.1.3 had a single command file named like the plugin, which
  Claude Code exposed as `/iriscale-voice:iriscale-voice` — technically present, unusable.
- README "Upgrading": after `/plugin marketplace update iriscale`, **restart Claude Code** —
  `/reload-plugins` re-reads the plugin directory the session started with, so new or
  renamed commands only appear after a restart.
- Test guard replaced: docs may never mention a bare `/<command>`; always the namespaced
  form. Suite calls `status` once per preset instead of once per event (still slow on
  Windows — process-spawn cost in `cfg`; fix is next release). 88 checks.

## [0.1.3] — 2026-08-17

### Fixed
- **`/voice` did nothing — it's a Claude Code built-in.** Claude Code has its own `/voice`
  (dictation mode: hold / tap / off), and built-ins shadow a plugin's short-form command
  name, so `/voice help` toggled dictation instead of reaching us. The slash command is now
  **`/iriscale-voice`** (`/iriscale-voice help`, `/iriscale-voice config list`, …) —
  same name as the plugin and the CLI, no collision. If you ran the bare `/voice` while
  this was broken, Claude Code's dictation mode is now on: `/voice off` turns it back off.
- Test added: no bundled command may share a name with a Claude Code built-in.

## [0.1.2] — 2026-08-16

### Added
- **The command is now `iriscale-voice`** (was `bin/notify.sh`). Named after the product,
  no extension, executable bit set — like `gh` or `claude`. `/voice` (fully
  `/iriscale-voice:voice`), the plugin `iriscale-voice`, and the command `iriscale-voice`
  now all share one name. Docs cover putting it on PATH for use outside Claude Code.
- **Standard command-line interface** on `bin/iriscale-voice`: `--help`/`-h`, `--version`/`-V`,
  `status`, `config list` (every key with current value, default and meaning),
  `config get|set|unset|path|edit`, `events`, `presets`, `say`, `test`, `mute`,
  `unmute`. Unknown commands exit 2 with usage. `/voice` maps onto it 1:1.
- `docs/PLATFORMS.md`: support matrix for 14 other coding agents (Codex CLI, Copilot CLI,
  Grok Build, Gemini CLI, Junie, Cursor, Devin, OpenCode/Kilo, Windsurf, Cline, Aider,
  Amp, Kiro, and the ones with no hook system), with adapter plan and effort per agent
  (#1).
- `CHANGELOG.md` and a documented release process in `CONTRIBUTING.md` (#1).
- Tests: CLI behaviour, and a guard that the version in `bin/notify.sh`, `plugin.json`
  and `marketplace.json` agree; every `config list` key must be documented in
  `docs/CONFIG.md`. 72 checks.

### Changed
- **Versioning policy:** every release bumps the patch number (0.1.1 → 0.1.2 → …) —
  small, frequent, visible releases. Roadmap re-numbered accordingly with a per-release
  plan through 0.1.12.

## [0.1.1] — 2026-08-16

### Fixed
- **Repeated announcements.** A looping subagent fired `SubagentStop` every ~32 s and
  every one was spoken. New `repeat_cooldown` setting (default 60 s): the same line for
  the same session inside the window is spoken once. `repeat_cooldown=0` disables.
- **"soob-agent".** TTS engines read "subagent" as one word; it now says "sub agent done".
- Root cause of the loop being audible at all was a leftover `event.SubagentStop=on`
  written to the live config by an early test run — the test harness now uses a
  throwaway config dir and can no longer touch `~/.claude/iriscale-voice.conf`.

### Verified
- `idle_prompt` Notification matcher and `PermissionRequest` both observed firing live
  (previously written to docs only).

## [0.1.0] — 2026-08-15

First release as a Claude Code plugin.

### Added
- `bin/notify.sh`: one zero-dependency POSIX script for every hook event. Speaks via
  System.Speech (Windows), `say` (macOS), `spd-say`/`espeak`/`notify-send` (Linux).
- Presets `off | basic | standard | verbose`, per-event overrides, quiet hours,
  mute/only session lists, minimum turn length, concurrent-session lock, activity log.
- `PermissionRequest` speaks the tool or shell command ("wants to run git push");
  `StopFailure` speaks the reason ("stopped: rate limit"); long turns get elapsed time.
- `/voice` slash command: `status | test | preset | mute | unmute | quiet | set | say`.
- Repo is its own marketplace: `/plugin marketplace add justbuild-it/iriscale_voice`.
- `test/run.sh` (41 checks), `docs/CONFIG.md`, `docs/ROADMAP.md`.
- `.gitattributes` forcing LF so the script survives Windows checkouts.

### Fixed
- Session-name lookup took the last `"name":` in the session file — inside `formerNames`
  — so any `/rename`d session spoke its old name.

### Removed
- `userConfig` block from `plugin.json`: it made the CLI nag on every install.

[Unreleased]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.39...HEAD
[0.1.39]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.38...v0.1.39
[0.1.38]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.37...v0.1.38
[0.1.37]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.36...v0.1.37
[0.1.36]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.35...v0.1.36
[0.1.35]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.34...v0.1.35
[0.1.34]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.33...v0.1.34
[0.1.30]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.29...v0.1.30
[0.1.31]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.30...v0.1.31
[0.1.32]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.31...v0.1.32
[0.1.33]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.32...v0.1.33
[0.1.29]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.28...v0.1.29
[0.1.28]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.27...v0.1.28
[0.1.27]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.26...v0.1.27
[0.1.26]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.25...v0.1.26
[0.1.25]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.24...v0.1.25
[0.1.24]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.23...v0.1.24
[0.1.23]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.22...v0.1.23
[0.1.22]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.21...v0.1.22
[0.1.21]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.20...v0.1.21
[0.1.20]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.19...v0.1.20
[0.1.19]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.18...v0.1.19
[0.1.18]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.17...v0.1.18
[0.1.17]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.16...v0.1.17
[0.1.16]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.15...v0.1.16
[0.1.15]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.14...v0.1.15
[0.1.14]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.13...v0.1.14
[0.1.13]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.12...v0.1.13
[0.1.12]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.11...v0.1.12
[0.1.11]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.10...v0.1.11
[0.1.10]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.9...v0.1.10
[0.1.9]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/justbuild-it/iriscale_voice/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/justbuild-it/iriscale_voice/releases/tag/v0.1.0
