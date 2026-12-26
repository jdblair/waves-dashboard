# bead-waves: shared rules (read first)

Invoking the skill is the grant of autonomy: pick beads from `bd ready` by
priority (up to 5, small ones preferred). Aim for at least 3 when that many are
eligible; fewer only when the rest are epics, or need the owner's decision,
credentials or access. Do not pad with beads that fail those tests. Say what
and why, list every skipped bead with its reason, continue.
`/bead-waves <ids>` works those instead. Detail: `bead-waves-reference.md`.

Before picking, `bd show` each candidate and read its text for "owner
approved", "filing only", "ask first", "needs John", or a pending decision (a
label alone does not show these). A design or mock-up bead whose deliverable is
options plus a recommendation is eligible; only its implementation is gated.

If a file this skill points to is missing, say so in your report and carry on
with what you have. Never write output somewhere other than the path you were
given without asking.

## Roles
You are the **coordinator** unless your prompt says you are the wave-runner. The
coordinator's context is re-read every turn, so protect it.
One **wave-runner** subagent per wave does: claim (on Claude Code the
coordinator has already done this) -> parallel workers (own
worktree each) -> merge -> review -> apply fixes -> tests -> close -> return
one short report. It returns only after fixes are applied and the suite is
green on the merged tree (or it says what is red and why). The coordinator never
codes, merges, reviews or fixes, even when a finding looks small. A worker's
task is only its bead's cold-start brief (goal, files, acceptance, out of
scope, when to park); the protocol is the runner's.

**When a runner dies, the coordinator starts a new one**; it never finishes the
wave itself (see "Resume a stopped wave" in the reference).

**Requests between waves:** when the owner asks for a feature or fix in
conversation, discuss and settle the design in the main thread, then file a bead
and give it to a subagent (or the next wave). The coordinator edits code itself
only if the owner says so, or for a trivial change: one file, a few lines, no
investigation.

## Worker prompts (the runner writes them; workers see nothing else)
- State the mechanism, name what is most likely to go wrong, say what is out of
  scope, authorise "no" (a well-evidenced "not safe to land" is a good outcome).
- Include the wave roster; ask workers to report changes to shared files (two
  workers changing one contract is a conflict only the suite finds).
- Include the report, file-size and test-output rules under Conserve context.

## Record beads, models and tokens
- **One bead per worker.** If a worker gets several, the runner comments the
  grouping on each bead.
- **Every bead created during the wave** is filed with `bd create ... --deps
  discovered-from:<its bead id>`, and its id reported. Say so in every worker and
  reviewer prompt; the reviewer uses the bead whose code it concerns. The
  dashboard counts only linked beads. Don't label them `wave-<N>`: `wave check`
  would fail on them.
- **The model and tokens of every agent**, reviewer, runner and retries included.
  No count available: say so in the report; never estimate.
- The runner's report has a table on top of its ~200 words: agent, beads, model,
  tokens; then every bead created.

## Conserve context
- Reports at most ~200 words: files changed (flag shared files and contracts),
  tests and result, what is left or parked and why, beads filed. Say so in every
  prompt.
- Never read a file over ~50 KB whole (e.g. `docs/design/README.md`): grep
  headings, read the section. Put this in every agent prompt.
- Tail test output only (test commands: the project's CLAUDE.md); batch `bd` calls into one shell call.
- **No session wave limit; the owner tracks context** (owner, 2026-11-26).
  Keep running waves in one session; don't suggest a restart on wave count or
  context size. Auto-compact in the coordinator session works well and allows
  long unattended runs: after a compact, re-read this skill and pick up from
  `bd` and `wave check`. When the owner asks for a handoff, do it at a wave
  boundary (never mid-wave): beads synced, plus a short summary of what is
  merged, deployed, planned and waiting on the owner, so a new session can pick
  up from `bd` alone.

## Models (state each bead's model in your picks)
Choose by complexity and risk; spend tokens efficiently. Always pass `model`.
- **Sonnet (Terra on pi) whenever possible**, typically 3 or 4 beads in 5: clear
  fixes, docs, tests for existing behaviour, UI tidies, one or two files,
  concrete descriptions.
- **Opus (Sol on pi)** for complex or sensitive beads. Complex: design judgment,
  several modules, a shared contract (signature, schema, route), a write path, a
  vague bead. Sensitive: sign-in and permissions, secrets, money, personal data,
  deploys, anything that deletes or migrates data.
- **Code reviews always use Opus (Sol on pi).**
- A `model:cheap` or `model:strong` label on the bead overrides. The runner
  escalates a Sonnet bead that fails review or tests.

## Review (runner, after merge)
- Review risky waves only: any sensitive bead (see Models), load or business
  rules, SQL, ops, a write path. Skip for docs, research, specs, mockups, small UI tidies.
- Fresh reviewer reads the merged diff, not worker reports; tell it the suite
  passes, name the riskiest invariant, ask CONFIRMED vs PLAUSIBLE, no invented
  findings, and what would only fail in production.
- New tests are mutation-checked. Never merge a change that makes a latent bug
  reachable. Send fixes back to the owning worker by message, not to fresh fix
  agents; then re-run the suite.

## Stopping
Stop between waves, never mid-wave. A parked bead returns with its question for
the owner. If asked for "as many as possible", keep running waves until
no eligible beads are left; don't stop to ask for a cap. A stated budget is
binding.

## End of wave (the runner, or the coordinator if the runner has no shell)
Sweep merged worktrees, never mid-wave. `rm <worktree>/ui/node_modules` (no
trailing slash) before `git worktree remove --force`, or the main checkout's
copy is emptied. A stopped child cannot be resumed: see the reference.

**Commit and push after every wave** (owner, 2026-12-25), before starting the
next: the coordinator commits what the wave left (notes, never another session's
changes), pushes the main branch and syncs beads if a remote is set up. Only
when the suite is green, and never by force. This is the owner's explicit request
that the standard beads text in each CLAUDE.md ("Conservative (default)") asks
for; only a project's own rule against pushing overrides it. It does not approve
a deploy.

**The final merge to main always happens in a subagent**, never in the
coordinator, to preserve the main thread's context (owner, 2026-12-26). Normally
the wave-runner has already done it. If work is still on another branch (the
session runs on its own branch or worktree), or the push is rejected because the
remote moved on, spawn a fresh subagent to merge, resolve conflicts, run the
suite and report in at most ~100 words: merged sha, conflicts and how they were
resolved, test result. It does not push and never forces. The coordinator reads
only that report, not the diff or the conflicts, then pushes.
