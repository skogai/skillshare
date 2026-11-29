---
name: hc
description: Run, read, message and wait on programs and coding agents in persistent herdr-core terminals with `hc`. Use for long-running work (servers, builds, test watchers) and for starting or talking to other agents, instead of backgrounding a shell process.
---

Run `hc --skill` before using hc and follow it: it prints the manual for the
installed version, so it never goes stale. `hc` is herdr-core, not `herdr`
(the older terminal multiplexer). Your own address is `$HC_TERMINAL_ID`,
unset when you aren't running inside herdr-core.

To change what the person sees in the Herdr window (spaces, tabs, panes),
use the herdr-app skill.
