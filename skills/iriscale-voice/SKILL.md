---
name: iriscale-voice
description: Install, diagnose, and manage iriscale voice notifications. Use when the user asks about voice alerts, iriscale voice status, testing, muting, presets, configuration, the session board, Codex hook setup, installation, updating, uninstallation, or why an agent did not speak.
---

# iriscale voice

Run requested read-only commands immediately; ask before commands that change
installation or user configuration.

## Which interface you are in

- **Claude Code, plugin install**: use the slash commands `/iriscale-voice:status`,
  `:test`, `:preset <basic|standard|verbose|off>`, `:mute`, `:unmute`,
  `:quiet <on|off|start T|end T|start-end>`, `:speaker [<name>|default]`, `:config <list|get|set|unset|path>`, `:help`. The same CLI is
  at `${CLAUDE_PLUGIN_ROOT}/bin/iriscale-voice` for anything else (`sessions`, `board`,
  `focus`).
- **Claude Code, npm install** (`npx @iriscale/voice@latest install claude --apply`): the
  same commands are flat and hyphenated - `/iriscale-voice-status`, `/iriscale-voice-test`,
  `/iriscale-voice-preset` - and `iriscale-voice doctor claude` diagnoses the setup.
- **Codex** or a plain shell: use the `iriscale-voice` CLI on PATH. If it is missing,
  install it on any OS with `npx @iriscale/voice@latest install codex --apply`
  (Windows without Node: the PowerShell one-liner in the README).

## Commands

- Inspect: `iriscale-voice status`, `iriscale-voice sessions`, `iriscale-voice doctor codex`,
  `iriscale-voice config list`
- Test: `iriscale-voice test` (Windows: also reports PowerShell's Volume Mixer level; `test --fix` restores it to 100%. Announcements also restore a 0%/muted level themselves unless `restore_volume` is false; the log says `VolumeRestored`)
- Review window: `iriscale-voice review-window 10` (Claude Code: `/iriscale-voice:review-window 10`) — a key pressed in a session within 10 minutes of its turn ending marks it reviewed; 60 s is Claude Code's default. Restart Claude Code after changing it.
- Quiet hours: `iriscale-voice quiet` shows them; `quiet on`, `quiet off` (keeps the times), `quiet start 23`, `quiet end 7`, `quiet 22-8`. Lines held back are logged as `Quiet`; the first prompt after the window hears what still waits. If someone asks why nothing was said at night, check `status` for quiet hours first.
- Meetings: `iriscale-voice meeting` (Claude Code: `/iriscale-voice:meeting`) shows whether announcements are being held; `meeting 45` holds by hand for 45 minutes, `meeting off` ends it. On Windows a mic held over 2 minutes (or still held after `mic_wait` when a line is waiting), an open camera or Do Not Disturb holds automatically and one summary is spoken when the meeting ends. The mic check asks the audio engine which apps are capturing; if an always-on app (OBS, a voice chat) keeps it "in a meeting", `meeting` names it and `config set mic_ignore <app>` excludes it. Dictation tools (Wispr Flow and others; more via `dictation_apps`) are waited out, never counted as a meeting; lines wait until the mic has been quiet for `mic_settle` seconds. The after-meeting and after-quiet-hours summaries are only spoken if something still needs you.
- Speaker: `iriscale-voice speaker` shows the voices worth using on this machine, `speaker --all`
  every one (alias: `voices`);
  `iriscale-voice speaker "<name>"` sets one and speaks a sample; `speaker default` restores
  the system voice. `config set pronounce "word=spoken,..."` fixes words it mangles.
- Control: `iriscale-voice mute`, `iriscale-voice unmute`,
  `iriscale-voice config set <key> <value>`
- Board: `iriscale-voice board` (live pane; click or press a row number to raise that
  session's window; `q` quits)
- Install (any OS, needs Node 18+): `npx @iriscale/voice@latest install codex --apply`;
  without `--apply` it writes nothing and prints the config to paste. Lifecycle:
  `iriscale-voice update`, `iriscale-voice uninstall codex`
- Discover: `iriscale-voice --help`

## Why didn't it speak?

1. `iriscale-voice status` - is `enabled` true, is the event in the preset, quiet hours?
2. `tail ~/.claude/iriscale-voice.log` - did the event arrive at all?
3. Codex: `iriscale-voice doctor codex`, then `/hooks` in Codex must show `Installed 1`
   and `Active 1` for `UserPromptSubmit`, `PermissionRequest`, `PostToolUse`, `Stop`,
   and `SessionEnd` (Codex 0.154.0+); restart
   Codex after changing hooks. For target validation use `npx @iriscale/voice@latest doctor codex`.
   `PostToolUse` clears an answered permission after the tool finishes, not on approval.
