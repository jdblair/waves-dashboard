# bead-waves: shared rules (read first)

Invoking the skill is the grant of autonomy: pick beads from `bd ready` by
priority (up to 5, small ones preferred; a smaller wave beats padding it), say
what and why, continue. Skip epics and beads that need the owner's decision,
credentials or access; list them as skipped with the reason.
`/bead-waves <ids>` works those instead. Detail: `bead-waves-reference.md`.

## Roles
You are the **coordinator**; your context is re-read every turn, so protect it.
One **wave-runner** subagent per wave does: claim -> parallel workers (own
worktree each) -> merge -> review -> apply fixes -> tests -> close -> return
one short report. It returns only after fixes are applied and the suite is
green on the merged tree (or it says what is red and why). Never code, merge,
review or fix in your own context, even when a finding looks small. A worker's
task is only its bead's cold-start brief (goal, files, acceptance, out of
scope, when to park); the protocol is the runner's.

## Conserve context
- Reports at most ~200 words: files changed (flag shared files and contracts),
  tests and result, what is left or parked and why, beads filed. Say so in every
  prompt.
- Never read a file over ~50 KB whole (e.g. `docs/design/README.md`): grep
  headings, read the section. Put this in every agent prompt.
- Tail test output only (test commands: the project's CLAUDE.md); batch `bd` calls into one shell call.
- After 3 waves or ~200k tokens, recommend a restart at a wave boundary.

## Models (state each bead's model in your picks)
- **Cheap tier by default** (Sonnet; Terra on pi), 3 or 4 beads in 5: clear
  fixes, docs, tests for existing behaviour, UI tidies, one or two files,
  concrete descriptions. Median 0.28M tokens vs 1.02M on Opus, no more defects.
- **Strong tier** (Opus; Sol on pi): design judgment, several modules, a shared
  contract (signature, schema, route), a write path, or a vague bead. Label
  `model:cheap` or `model:strong` on the bead overrides.
- Escalate a cheap bead that fails review or tests.
- Reviewer at least as strong as the strongest worker. $ ceiling and its source
  (`wave show`, else ask the owner): see the reference. Never assume a cost.
- With few beads the 3-or-4-in-5 ratio is a guide, not a quota: tier each bead
  on its own merits.

## Review (runner, after merge)
- Review risky waves only: load or business rules, SQL, auth, ops, deploy, a
  write path. Skip for docs, research, specs, mockups, small UI tidies.
- Fresh reviewer reads the merged diff, not worker reports; tell it the suite
  passes, name the riskiest invariant, ask CONFIRMED vs PLAUSIBLE, no invented
  findings, and what would only fail in production.
- New tests are mutation-checked. Never merge a change that makes a latent bug
  reachable. Send fixes back to the owning worker by message, not to fresh fix
  agents; then re-run the suite.

## Stopping
Stop between waves, never mid-wave. A parked bead returns with its question for
the owner. "As many as possible" is not a stopping rule: ask for a cap. A stated
budget is binding.

## End of wave (the runner, or the coordinator if the runner has no shell)
Sweep merged worktrees, never mid-wave. `rm <worktree>/ui/node_modules` (no
trailing slash) before `git worktree remove --force`, or the main checkout's
copy is emptied. A stopped child cannot be resumed: see the reference.
