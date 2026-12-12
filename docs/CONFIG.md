# Configuration

Most people never need this page. Pick a preset with `/iriscale-voice:preset basic` and you're
done. Everything below is for tuning.

## Where settings live

`~/.claude/iriscale-voice.conf` — plain `key=value`, one per line, `#` for comments.
Created on first `/iriscale-voice:…` command; safe to edit by hand; re-read on every event, so
there is nothing to restart. It lives outside the plugin folder so updates never
touch it.

Precedence, highest first:

1. `IRISCALE_VOICE_OFF=1` in the environment — instant mute, no file edits
2. `~/.claude/iriscale-voice.conf`
3. Built-in defaults (= the `standard` preset)

The file is created the first time a setting is written (`config set`, a preset change,
`mute`/`unmute`); until then everything runs on defaults.

## Presets

| preset | speaks on |
|---|---|
| `basic` | turn finished · waiting for you |
| `standard` *(default)* | basic + stopped with an error · wants to run `<command>` / use `<tool>` — and stays silent on turns under 30 s |
| `verbose` | standard + subagent finished · agent finished · session ended |
| `off` | nothing (stays installed) |

## All keys

| key | default | meaning |
|---|---|---|
| `preset` | `standard` | see above |
| `enabled` | `true` | `false` = silent. `/iriscale-voice:mute` sets this |
| `event.<Event>` | *(from preset)* | `on`/`off` — override one event regardless of preset. Events: `Stop`, `StopFailure`, `PermissionRequest`, `idle_prompt`, `agent_completed`, `SubagentStop`, `SessionEnd`, `StepDone` (turn paused, background work running), `Scheduled` (turn paused for a /loop or scheduled wake-up) |
| `quiet` | `on` | the switch for `quiet_hours`: `off` silences nothing and keeps the times. `/iriscale-voice:quiet on` / `off` |
| `quiet_hours` | *(none)* | `start-end`, 24-hour, may wrap midnight: `22-8`, `22:30-7`. Nothing speaks inside the window; each line held back is logged as `Quiet`, `status` and the board count them, and your first prompt afterwards hears *"during quiet hours: payments needs your answer, billing ready for review"*. Set it with `/iriscale-voice:quiet 22-8`, `quiet start 23`, `quiet end 7`, `quiet 10:30pm-7am` |
| `min_turn_seconds` | `30` (standard) / `0` | don't announce "done" for turns shorter than this. Errors and permission prompts ignore it — those always speak |
| `say_elapsed` | `true` | append "after N minutes" to "done" when a turn ran 60 s or more |
| `command_detail` | `redacted` | what a permission prompt says about the command. `redacted`: up to 60 characters with credential-looking words scrubbed — *"…to run git push origin main --force"*, *"…to run curl -H Authorization: Bearer [redacted]"*. `program`: the program and its first word only (*"…to run git push"*) — for shared offices and calls. `full`: verbatim, no scrubbing. The same text goes to the log |
| `mute_sessions` | *(none)* | comma-separated session names to never announce |
| `only_sessions` | *(none = all)* | comma-separated; if set, announce ONLY these |
| `voice` | OS default | `/iriscale-voice:speaker` shows the voices worth using — macOS installs about forty English ones and most are novelty toys (Boing, Zarvox), so the default list is a shortlist and `speaker --all` prints every one. `/iriscale-voice:speaker "<name>"` sets one and speaks a sample, `/iriscale-voice:speaker default` goes back. macOS lists its clearer voices as `Eddy (English (US))`, `Flo (English (UK))`, and downloaded ones as `Samantha (Enhanced)` — quote the name: `set voice "Samantha (Enhanced)"`. Windows: a SAPI voice such as `Microsoft Zira Desktop`. Linux: ignored |
| `pronounce` | *(none)* | how to say words the synthesizer gets wrong: `word=spoken` pairs, comma-separated, whole word, any case — `pronounce=iriscale=eye riss scale,naro=nah row`. Applied before the built-in fixes below |
| `rate` | `0` | speaking speed, -10 (slow) to 10 (fast) |
| `volume` | `100` | 0–100 (Windows only; others use system volume) |
| `restore_volume` | `true` | Windows: if Windows PowerShell (the speaker) is at 0% or muted in the Volume Mixer when a line is due, set it back to 100% first and log `VolumeRestored`. Any other level is kept. Windows remembers the level per program, and Wispr Flow's "mute audio while dictating" can leave it at 0% when it catches a line mid-sentence. `false` = never touch the mixer |
| `mic_aware` | `true` | Windows: hold an announcement while any app has the microphone open (Wispr Flow, voice typing, a call) so it cannot land in your dictation; if the mic opens mid-sentence, stop and say the line again once it closes. Asks the Windows audio engine which apps are capturing right now (live, every build), and also reads the per-app record behind the privacy indicator where Windows still writes it (Windows 11 26H2 stopped, November 2026). macOS/Linux: planned |
| `mic_wait` | `30` | seconds to wait for the microphone to close before speaking anyway. A dictation tool (`dictation_apps`) is waited out for up to 10 minutes: you are still talking to your computer |
| `mic_settle` | `3` | seconds the microphone must stay closed before a line is spoken. Dictation comes in bursts; a line started in the pause between two sentences would talk over the next one |
| `dictation_apps` | *(none)* | Windows: more dictation tools, comma-separated. Their mic is waited out and never counted as a meeting, however long you dictate. Wispr Flow, Superwhisper, Dragon, Voice Access, Talon, Aqua Voice and Willow are built in |
| `meeting_aware` | `true` | Windows: hold announcements while you are in a meeting - a mic held longer than `meeting_after`, a camera open, or Do Not Disturb on (Meet, Zoom, Teams, note-takers and screen recorders all show up the same way) - and say one summary when it ends: *"while you were in a meeting: payments needs your answer, billing ready for review"*. If nothing still needs you, nothing is said (the log notes it). The board and log keep everything meanwhile. macOS/Linux: planned; `meeting 45` holds by hand anywhere |
| `meeting_after` | `2` | minutes a microphone must have been held before it counts as a meeting rather than dictation. A hold first noticed while a line is waiting (the call was already running) counts as a meeting once it outlasts `mic_wait`. Dictation tools never count |
| `mic_ignore` | *(none)* | Windows: apps that hold the mic all day without being a call, comma-separated (`obs64,discord`); `/iriscale-voice:meeting` names the app it sees. Krisp, NVIDIA Broadcast and Voicemeeter are always ignored |
| `meeting_grace` | `60` | seconds the mic must stay free after a meeting before the held summary is spoken |
| `meeting_summary` | `true` | `false` = drop held announcements silently when the meeting ends |
| `respect_dnd` | `true` | Windows Do Not Disturb counts as a meeting (Windows turns it on when you duplicate your display to present) |
| `meeting_urgent` | *(none)* | kinds never held: `answer` (permission prompts), `action` (errors); comma-separated |
| `serialize` | `true` | queue announcements so concurrent sessions never talk over each other |
| `repeat_cooldown` | `60` | seconds; the *same* announcement for the *same* session inside this window is said once. Guards against a looping subagent or a double-firing hook. `0` disables |
| `remind_answer` | `3,10` | minutes after a permission prompt to say "still needs your answer" (comma list); `off` = never. Presets: standard `3,10`, verbose `3,10,20`, basic never |
| `remind_review` | `off` | opt-in review reminder minutes (comma list). Disabled in every preset because typing after Claude's idle alert is not reported. Setting a schedule also includes these sessions in welcome-back summaries; it may repeat after you have read or typed in the session. |
| `remind_action` | `10` | minutes after an error to remind; `off` = never |
| `remind_pause` | `2` | skip a reminder (it still counts toward the cap) if you sent a prompt anywhere within this many minutes |
| `welcome_back` | `10` | after this many quiet minutes, your next prompt is preceded by *"while you were away: …"* naming what waits; `0` = off |
| `log` | `~/.claude/iriscale-voice.log` | tab-separated `time  event  text`. `none` to disable |
| `board_hide_hours` | `24` | a session with no process and no event for this long is forgotten (Codex records no pid) |
| `board_interval` | `30` | seconds between board heartbeats (the *for* column ticks); a state change redraws immediately regardless |
| `board_autostart` | `false` | `true` = whenever a session event arrives and no board window is open, open one in its own terminal window. The board comes back by itself after an update, a reboot, or an accidental close |
| `board_window` | `84,20` | board window size, columns,rows (Windows Terminal) |
| `board_window_pos` | `1100,80` | board window position, x,y pixels (Windows Terminal) |

## The session board

```sh
iriscale-voice sessions            # one frame: every live session, state, how long, what was last said
iriscale-voice board               # live; redraws only when a session changes state; q quits
iriscale-voice board --interval 10 # heartbeat every 10 s instead of 30
```

`iriscale-voice board --open` (or `/iriscale-voice:board` in Claude Code) starts it in its
own window and returns. To have it open itself whenever it's missing:

```sh
iriscale-voice config set board_autostart true
```

The board forgets a session when its process is gone (checked by `sessions`, and by the
board once a minute). A session that records no pid - Codex, or an event you fed by hand
while developing - is forgotten after `board_hide_hours` (24) without an event. To drop
rows now: `iriscale-voice forget <name>` or `forget --all`; a session comes back on its
next event.

State comes from one small file per session in `~/.claude/iriscale-voice-sessions/`,
written by the same script on every hook event — so any agent that calls it feeds the
board. States, in board order: **needs your answer** (permission prompt) · **needs your
action** (error) · **needs your review** (finished, and a minute passed with no key pressed
there) · **ready** (finished under a minute ago) · working · scheduled · **reviewed**.

**Reviewed is passive.** Claude Code fires its idle notice 60 s after a turn ends only if
no key was pressed in that session; the plugin listens for it. No notice inside the
window means a key was pressed, so the row becomes *reviewed*; the notice arriving means
nobody touched it, so it becomes *needs your review* and the reminders start. **Clicking
into the session or giving it focus does not count; press a key.** The window is Claude
Code's `messageIdleNotifThresholdMs` (default 60000) plus 30 s. **Run `iriscale-voice review-window 10`** (or
`/iriscale-voice:review-window 10` in Claude Code) once and restart Claude Code: it sets that
key to ten minutes, backing the file up first. With the default, a session you come back to
after a couple of minutes can never become *reviewed* by typing (Claude's one-shot notice has
already fired), only by sending a prompt. `npx @iriscale/voice@latest install claude --apply` sets it
for you unless you chose a value. `review-window default` puts it back; `status` and the
board footer show the window in effect. Codex has no idle notice,
so Codex sessions stay *ready* until your next prompt there. **Needs your answer clears
after the approved tool finishes:** `PostToolUse` fires in Claude Code and Codex, and
the row goes back to *working* with its reminders cancelled. A long-running tool may
remain marked as waiting until its result arrives. Reminders and the
welcome-back summary are the `remind_*` and `welcome_back` keys above.

**What the speaker hears.** The log keeps the plain line; the synthesizer gets a version
tuned to be understood: a short pause after the session name (*"payments api, done"*),
CamelCase tool names split (*Ask User Question*), the two-character hash Claude Code
appends to auto-named sessions spelled out (*iriscale voice 4 D*, not "fourd"), and
common CLI names said the way people say them (*N P X*, *E S lint*, *kube control*,
*and then* for `&&`). `IRISCALE_VOICE_DEBUG=1` prints both forms; `pronounce` above adds
your own words and wins over the built-in list.

A small window off to the side, on Windows Terminal:

```
wt -w iriscale --size 64,18 --pos 1180,80 --title sessions iriscale-voice board
```

## Session names

The spoken name is, in order: the session's `/rename` name → the working-directory
folder name → "Claude". Underscores and hyphens are spoken as spaces
(`iriscale_voice` → "iriscale voice"). So `/rename` your sessions and you'll know
which terminal is talking.

## Command line

The command is named after the product: **`iriscale-voice`**. It's the same script the
hooks call. `--help` is the source of truth; the table above is kept in sync with
`config list` by a test.

Get it on your PATH with `npm install -g @iriscale/voice` (any OS), or let
`npx @iriscale/voice@latest install <codex|claude> --apply` link it for you — see
[install/npm.md](install/npm.md). Either Codex installer also puts it there.

```sh
iriscale-voice --help              # all commands
iriscale-voice status              # what's configured, what will speak
iriscale-voice sessions [--plain]  # every live session, one frame
iriscale-voice board               # live board; click/number a row to raise it; q quits
iriscale-voice focus <n|name|pid>  # raise a session's window (Windows; Linux with wmctrl)
iriscale-voice forget <name|--all> # drop a row from the board now
iriscale-voice review-window [N|default] # how long a keypress after a turn still marks it reviewed (sets Claude Code's idle window)
iriscale-voice meeting [on|off|N|status] # hold announcements by hand for N minutes; no argument shows whether you are in one
iriscale-voice config list         # every key: current value, default, meaning
iriscale-voice config get preset
iriscale-voice config set preset basic
iriscale-voice quiet [on|off|start T|end T|S-E] # quiet hours: quiet on, quiet start 23, quiet end 7, quiet 22-8; no argument shows them
iriscale-voice config path         # where the file is
iriscale-voice mute | unmute
iriscale-voice events              # every event, when it fires, what it says
iriscale-voice presets
iriscale-voice test [--fix]        # speak a test phrase; Windows: also reads the Volume Mixer level for PowerShell, --fix restores 100%
iriscale-voice say "any text"
iriscale-voice doctor codex        # check a Codex setup
iriscale-voice doctor claude       # check a Claude Code setup (npm installs)
iriscale-voice install codex       # print the config; --apply writes it
iriscale-voice install claude      # same, for Claude Code without the plugin (npm)
iriscale-voice update | uninstall codex | uninstall claude
iriscale-voice completions powershell|bash|zsh
iriscale-voice --version
```

**Inside Claude Code** you don't need any of this — `/iriscale-voice:<command>` runs the same
thing (`/iriscale-voice:config list`, `/iriscale-voice:preset basic`, `/iriscale-voice:help`).

**Outside Claude Code** (other agents, scripts, or just preference), put it on your PATH
once. The plugin installs it at
`~/.claude/plugins/cache/iriscale/iriscale-voice/<version>/bin/iriscale-voice`; from a
git checkout it's `bin/iriscale-voice`.

```sh
# macOS / Linux: from a git checkout (the plugin-cache path changes with each version)
git clone https://github.com/justbuild-it/iriscale_voice ~/.iriscale-voice
ln -s ~/.iriscale-voice/bin/iriscale-voice ~/.local/bin/iriscale-voice
```

Then `iriscale-voice --help` works anywhere, and `git -C ~/.iriscale-voice pull` upgrades.
On Windows use the installer in the README instead — it puts a stable launcher on PATH
and handles updates.

## Debugging

```sh
IRISCALE_VOICE_DEBUG=1 sh bin/iriscale-voice Stop < payload.json   # prints the decision, never speaks
tail ~/.claude/iriscale-voice.log                             # what actually fired
```

`test/run.sh` fires every event through every preset in debug mode. Events you feed by
hand land on the board like real ones; point `CLAUDE_CONFIG_DIR` at a scratch directory
(the suite does) or `iriscale-voice forget --all` afterwards.
