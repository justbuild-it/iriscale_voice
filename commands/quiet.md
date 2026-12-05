---
description: Quiet hours - nothing is spoken inside the window. on / off (keeps the times) / start 23 / end 7 / 22-8 / 10:30pm-7am; no argument shows them
argument-hint: on | off | start <time> | end <time> | <start>-<end> | clear
disable-model-invocation: true
allowed-tools: Bash(sh *)
---

Run: `sh "${CLAUDE_PLUGIN_ROOT}/bin/iriscale-voice" quiet $ARGUMENTS`

Show the command's output verbatim. If it printed usage or an error, show that and stop — do not guess at settings. Never edit config files by hand; the CLI owns them.
