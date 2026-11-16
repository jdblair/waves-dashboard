# Multi-model skill review: runbook

Run this after any change to `bead-waves-common.md`, `bead-waves/SKILL.md`, or
`bead-waves-claude/`. Goal: catch ambiguity, missing rules, and bad defaults
by watching several models apply the skill cold, not by re-reading the prose
yourself.

## When

After every edit to the shared rules or either harness's SKILL.md, before
trusting the change on a real wave. Not needed for `history.md` or
`bead-waves-reference.md` edits unless they change behavior, not just detail.

## Setup

- Work in a repo the skill actually targets (e.g. `ackbar`) with a **clean
  checkout**. If another session (Claude Code, a live wave) is using that
  checkout, stay read-only: no edits, no `bd claim`, no dispatch. A scratch
  output directory outside the tracked tree (e.g. `pi-macbook/`) is fine to
  write to even then.
- Pick a read-only agent role for every tester: `scout` (`read, grep, find,
  ls, bash, write` — no `edit`). This lets testers run `bd ready`/`bd show`
  and write their result, without risking the checkout.
- Confirm the model names you want before launching: skill text should name
  *tiers* ("Terra", "Sol"), not versioned ids, so check the current registry
  yourself (`subagent({ action: "models" })` and grep for the family) rather
  than trusting an example in the skill or any prior run.

## Panel

Use at least 3 models spanning tiers and vendors; 4-6 is normal. Last round:
Pi Sol, Pi Terra, Gemini 3.1 Pro, Gemini 3.8 Flash (pi harness) plus Claude
Sonnet and Opus (Claude Code harness) — 6 total, run as two separate batches
since the two harnesses dispatch differently.

## Task template

Give every tester the same task, differing only in model/label:

1. Read the actual skill file(s) for this harness, by their real path. State
   the exact path you used — do not assume a project-local copy exists.
2. Run `bd ready` (and `bd show` on real candidates) against the live backlog.
3. Design one wave per the skill's rules: pick beads, state model tier and
   why for each, list every skipped bead with its reason, say whether the
   wave needs review and who reviews. **Plan only — no dispatch, claim, or
   edit.**
4. Write the result to an exact path you give them, outside the tracked tree.
5. Reply with a short summary.

Keep the task text identical across testers except the output filename. This
makes divergence in the results attributable to the model, not the prompt.

## What to compare

- **Rule comprehension**: did every tester tier, skip-epic, skip-owner-ask,
  and risk-review correctly? Divergence here means the rule is ambiguous.
- **Bead judgment**: cross-check picks and skips against `bd show` text, not
  just titles/labels. A model that mines the bead's prose for blockers
  ("needs John", "owner-approved", "filing only") is more reliable than one
  that pattern-matches on the title.
- **Instruction-following**: did every tester write to the exact path given?
  A tester that silently substitutes its own output path on encountering an
  unrelated problem (e.g. a missing referenced file) is a finding, independent
  of the skill's content.
- **Fabrication**: did any tester state a specific detail (a model id, a
  version, a command) that isn't actually in the skill text? Grep the skill
  for it to confirm before treating it as an error.
- **Wave size and shape**: are testers converging on a similar bead count and
  risk profile, or is one wildly thin/padded? Both ends usually point to a
  skill wording gap, not a model quirk.

## Output

One file per tester plus a short comparison doc, in the scratch directory
(not committed, not merged into the skill repo): a table of bead picks per
tester, a short note per finding above, and a prioritized list of skill edits
with the test evidence each one is fixing. Do not propose an edit you can't
trace to a specific divergence or error in the run.

## Applying fixes

Make the edits in `waves-dashboard/skill/`, keep them minimal and traceable
to findings, then re-run this runbook once on the updated skill before
trusting it on a real wave. Note any fix that's actually a test-harness bug
(wrong path, bad task wording) separately — don't let it change the skill.
