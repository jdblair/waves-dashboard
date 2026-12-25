# bead-waves reference (read only when the moment arises)

## Costs behind the rules (measured on 46 reviewed waves, 245 beads)
Implementation 58%, coordinator 26%, review 10%, fix agents 5%. Reviews found a
real defect in 37 of 46 waves. Fresh fix agents cost ~0.69M each (re-reading
code). Agents past ~150k context should hand back what is left. Group small
beads in one worker only when they touch the same code and need the same model.
Split big beads along seams in different code; dependent pieces go in later waves.
Median per bead: 0.28M tokens on Sonnet, 1.02M on Opus, with no more defects.
Claude Code's token count is an agent's final context size, not its spend (real
cost was a median 4.75x that): use it to compare beads, not as a cost.

## Reviewer cost cap (pi only: Claude Code reports no cost)
No more than the median recorded cost of an Opus 5.5 review: `bd kv list --json`,
keys `wave.*.usage.review.cost` (`wave show` does not print costs).
No record yet: run one Opus 5.5 review as the baseline, or ask the owner for a $
ceiling. No model fits under the cap: use the cheapest that still qualifies as
strong enough, or ask to raise the ceiling or skip the review. Never downgrade the
reviewer to save money. A second opinion from another model family is optional
and never replaces the primary review.

## Stopped child
Message a live child, resume a finished one. After a stop, read what it left
uncommitted, retry once with a fresh child told to judge that work against the
brief; if that fails, revert, leave the bead open with a comment, tell the owner.

## Sweep evidence
`git branch --merged` plus worktree existence, not age. Remove per-worktree
containers, volumes and networks by exact name; keep the main checkout's.

## Resume a stopped wave
Run `wave check <N>` for the unclosed beads; list the wave's worktrees, their
uncommitted work and unmerged branches. Give a new runner only the unfinished
beads and those worktree paths. Don't dispatch the wave again.
