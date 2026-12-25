---
name: bead-waves
description: Close many issues in one session by working up to 5 at a time in parallel subagents, merging and reviewing after every wave. Use when the owner asks to "work through beads", "close as many issues as you can", "run a wave", "plan the next N waves", or wants sustained autonomous issue-clearing. Also use to resume such work after it was stopped mid-flight.
---

# bead-waves (pi)

**Read `bead-waves-common.md` (in this skill's directory) first**: the
rules. This file is only the pi tool mapping.

## Dispatch a wave
`wave-workflow.js` (this directory) is the wave-runner: claim -> parallel
workers -> merge -> review -> fixes -> `wave check` -> close.
```js
subagent({ workflow: "<abs path>/wave-workflow.js", args: {
  name, title, roster: [{ id, model, task }], skipReview, reviewModel } })
```
- Leave it async: an awaited workflow cannot relay a child's
  `contact_supervisor` question. Answer children via `subagent_supervisor`;
  host-zone runs (Postgres, Docker) need the owner's zone.
- Each worker runs with `worktree: true`; the checkout must be clean at
  dispatch (untracked files count) or the whole group is rejected.
- The script refuses a roster entry with no explicit model, leaves parked beads
  open, and closes only after `wave check`. The `wave` CLI refuses a used name.
  None of that belongs in a dispatch; `roster[].task` is only the bead's brief.

## Names
- `agent:` is a catalog role (`worker`, `reviewer`, `scout`, `researcher`), not
  a free label. `model:` must be a name the gateway serves. Never copy an id
  from this file or from memory: ids change by version. "Terra" and "Sol" name
  tiers, not ids. Reuse the alias family of your own session model (`echo
  $PI_MODEL`); an "Unknown subagent model" error lists the closest real entries.
- Probe an unfamiliar agent or model with a one-line `scout` dispatch before
  fanning out; a listed model can still 404, and each provider is its own
  namespace.

## Reviewer cost
A reviewer has a cost cap: see "Reviewer cost cap" in `bead-waves-reference.md`.

## Shell-only chores
The workflow sandbox has no shell: sweep, worktree removal and bookkeeping that
need bash are done by a shell-capable runner or you (see common, End of wave).

`history.md` is the old long version, for grepping only.
