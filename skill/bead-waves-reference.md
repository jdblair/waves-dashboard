# bead-waves reference (read only when the moment arises)

## Worker prompts
State the mechanism, name what is most likely to go wrong, say what is out of
scope, authorise "no" (a well-evidenced "not safe to land" is a good outcome).
Put the wave roster in each prompt; ask workers to report changes to shared
files (two workers changing one contract is a conflict only the suite finds).
Workers file outside findings with `bd create ... --deps discovered-from:<id>`.

## Costs behind the rules (measured on 46 reviewed waves, 245 beads)
Implementation 58%, coordinator 26%, review 10%, fix agents 5%. Reviews found a
real defect in 37 of 46 waves. Fresh fix agents cost ~0.69M each (re-reading
code). Agents past ~150k context should hand back what is left. Group small
beads in one worker only when they touch the same code and need the same model.
Split big beads along seams in different code; dependent pieces go in later waves.

## Reviewer cost cap
No more than the median `wave usage ... review --cost` for an Opus 5.5 review.
No record yet: run one Opus 5.5 review as the baseline, or ask the owner for a $
ceiling. No model fits under the cap: use the cheapest that still qualifies as
"stronger", or ask to raise the ceiling or skip the review. Never downgrade the
reviewer to save money. A second opinion from another model family is optional
and never replaces the primary review.

## Stopped child
Message a live child, resume a finished one. After a stop, read what it left
uncommitted, retry once with a fresh child told to judge that work against the
brief; if that fails, revert, leave the bead open with a comment, tell the owner.

## Sweep evidence
`git branch --merged` plus worktree existence, not age. Remove per-worktree
containers, volumes and networks by exact name; keep the main checkout's.
- $ ceiling: if `wave show` has no Opus 5.5 review record, the runner asks the coordinator, who asks the owner.
