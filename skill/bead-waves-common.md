# bead-waves: shared rules (read first)

## Axioms
Everything below follows from these four. If a case is not covered, decide from
the axioms. If you want to add a rule, first check whether an axiom is wrong.

1. **The main thread only talks with the owner, chooses work, dispatches it and
   relays short reports.** Everything else happens in a subagent: code, merges,
   conflicts, reviews, fixes, tests, sweeps, pushes, recovery. Its context is
   re-read every turn and must last for many waves.
2. **State lives in `bd` and git, never only in a conversation.** Any agent, the
   main thread included, can be replaced by a fresh one that reads them.
3. **An agent knows only what its prompt says, and returns only a short report.**
4. **Risk decides the spend.** Sonnet and no review by default; Opus and a review
   where a mistake is expensive.

## The main thread (coordinator)
You are the coordinator unless your prompt gives you another role.

**Autonomy.** Invoking the skill is the grant: pick from `bd ready` by priority
(up to 5, small ones preferred), say what and why, list every skipped bead with
its reason, continue. `/bead-waves <ids>` works those instead. Aim for at least
3; fewer only when the rest are epics or need the owner's decision, credentials
or access.

**Eligibility.** `bd show` each candidate and read its text for "owner approved",
"filing only", "ask first", "needs John" or a pending decision; labels do not
show these. A design bead whose deliverable is options plus a recommendation is
eligible; only its implementation is gated.

**CI does not hold up the next wave** (owner, 2026-12-26, accepting the risk of
building on broken code). Where a project has CI, read the latest result, status
only, when picking a wave. Red: file a bead for it and put it first in the wave.
Nor does it hold up a deploy.

**Dispatch** one wave-runner per wave. If it dies, dispatch a new one (reference:
"Resume a stopped wave").

**Between waves**, when the owner asks for a feature or fix, settle the design
with them, file a bead, dispatch it. Edit code yourself only if the owner says
so, or for a trivial change: one file, a few lines, no investigation.

**Keep going.** No session wave limit; the owner tracks context (owner,
2026-11-26). Don't suggest a restart on wave count or context size. Auto-compact
works well: afterwards re-read this skill and pick up from `bd` and `wave check`.
"As many as possible" means until no eligible beads are left, without asking for a
cap. A stated budget is binding. Stop or hand off only between waves, with beads
synced and a short summary: merged, deployed, planned, waiting on the owner.

## The wave-runner
Owns the wave from claim to deployed: workers in parallel (own worktree each) ->
merge to main -> tests -> review -> fixes -> tests -> close -> sweep -> push ->
deploy -> report. It returns when the suite is green on the merged tree and main
is pushed and deployed, or says what is red or blocked and why.

- **Merge.** Main means the project's main branch, also when the session runs on
  another branch or worktree; the prompt then says whether that branch's own
  commits go to main too. Never merge a change that makes a latent bug reachable.
  When the wave has no review, skim each diff before merging it.
- **Fixes** go back to the owning worker by message, not to a fresh agent.
- **Sweep** merged worktrees only after the last merge. `rm
  <worktree>/ui/node_modules` (no trailing slash) before `git worktree remove
  --force`, or the main checkout's copy is emptied.
- **Push** after every wave (owner, 2026-12-25): commit what the wave left (never
  another session's changes), push main, sync beads if a remote is set up. Only
  when green, never by force. Remote moved on: merge it, re-run the suite, push
  again. This is the explicit request that the "Conservative (default)" beads text
  in each CLAUDE.md asks for; only a project's own rule against pushing overrides
  it.
- **Deploy** after the push, without asking (owner, 2026-12-26), when green and the
  project has a deploy procedure: follow it, check the live result as it says,
  then `wave deployed <N>`. If the live check fails, roll back by that procedure
  and report. Don't deploy, but report why, when the project has a stricter
  deploy rule, the deploy needs the owner (kluis locked, a secret to set), or it
  would delete data that cannot be restored.
- **Push or deploy errors.** If the error says to repeat the identical call, do
  that once: it is not a refusal. If that is refused too, don't work around it.
  Report "not pushed" or "not deployed" with the exact command; the main thread,
  which holds the owner's instruction, runs that one command.
- **Green** means the tests the project's CLAUDE.md asks for before a merge, not
  what CI runs after the push.

## Prompts and reports
Every prompt includes:
- goal, files, acceptance, out of scope, when to park; the mechanism, and what is
  most likely to go wrong; "no" is a good outcome if well evidenced;
- the wave roster; report changes to shared files (two workers changing one
  contract is a conflict only the suite finds);
- report in at most ~200 words: files changed (flag shared ones), tests and
  result, what is left or parked and why, beads filed;
- never read a file over ~50 KB whole: grep headings, read the section. Tail test
  output only (commands: the project's CLAUDE.md). Batch `bd` calls;
- write output only to the path given. If a file this skill names is missing, say
  so in the report and carry on.

A parked bead returns with its question for the owner.

## Records
- **One bead per worker.** If a worker gets several, the runner comments the
  grouping on each bead.
- **The model and tokens of every agent**, reviewer, runner and retries included.
  No count available: say so; never estimate.
- **Every bead created during the wave**: `bd create ... --deps
  discovered-from:<bead id>` (a reviewer uses the bead whose code it concerns),
  id reported. The dashboard counts only linked beads. No `wave-<N>` label:
  `wave check` would fail on them. Say this in every worker and reviewer prompt.
- The runner's report has a table on top of its ~200 words (agent, beads, model,
  tokens), then every bead created.

## Risk: models and review
**Sensitive:** sign-in and permissions, secrets, money, personal data, deploys,
anything that deletes or migrates data. **Complex:** design judgment, several
modules, a shared contract (signature, schema, route), a write path, a vague bead.

- **Sonnet (Terra on pi) whenever possible**, typically 3 or 4 beads in 5. **Opus
  (Sol on pi)** for sensitive or complex beads, **and for every code review**.
  Always pass `model` and state it in your picks. A `model:cheap` or
  `model:strong` label overrides. The runner escalates a Sonnet bead that fails
  review or tests.
- **Review** a wave with a sensitive bead, load or business rules, SQL, ops or a
  write path. Skip docs, research, specs, mockups, small UI tidies.
- The reviewer is fresh and reads the merged diff, not worker reports. Tell it the
  suite passes, name the riskiest invariant, ask CONFIRMED vs PLAUSIBLE, no
  invented findings, and what would only fail in production. New tests are
  mutation-checked.
