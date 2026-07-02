# Git and change management

## Freshness without collateral damage

- Near the start of substantial work, inspect the worktree, current branch,
  upstream, and recent remote default-branch state. When safe, update the local
  default branch and rebase a materially stale unpublished feature branch.
  Recheck at meaningful transitions such as review follow-ups, CI repair, or
  resubmission—not before every small edit.
- Preserve unrelated work. Do not discard, overwrite, stash, commit, or move
  someone else's changes merely to update a branch. If safe freshness requires
  touching them, stop and agree on a preservation plan.
- Skip or defer network and history work when offline, unauthorized, in a
  fragile operation, or when cost exceeds value. Mention the gap when it changes
  confidence or the next action.

## Diagnose slow workspaces before prescribing fixes

- When Git, Cursor, or the workspace feels slow or hangs, treat the symptom as
  an empirical question. Measure a small representative operation and inspect
  current system pressure before blaming the repository, the editor, or the
  machine.
- Separate repository cost from host contention. Check relevant Git timings,
  duplicate clones and worktrees, object/ref/pack growth, stale worktree
  metadata, and commit-graph or multi-pack-index health. Also check uptime,
  load, memory pressure and swap, top processes, stale agent/fsmonitor workers,
  and endpoint-security activity. Avoid broad scans while the host is already
  overloaded.
- Prefer reversible, evidence-backed maintenance. Dry-run pruning, retain
  existing worktrees and uncommitted files, refresh and verify acceleration
  indexes, then benchmark the same operation. Do not run full repacks, garbage
  collection, clone deletion, or history-changing cleanup without a concrete
  benefit and the appropriate destructive approval.
- Treat worktrees as lifecycle-managed state. When an inventory exposes
  leftovers, correlate each one with its branch and PR, check for uncommitted or
  unpushed work, and routinely propose removing worktrees whose purpose is
  complete. Track worktrees created during the current task so they are removed
  after their PR merges or they are otherwise no longer needed. Use
  `git worktree remove` and then prune stale registrations; never delete a
  registered worktree through Finder or raw filesystem removal.
- Suggest quitting or reloading one application for application-local buildup.
  Suggest a reboot when evidence points to machine-wide accumulated state, such
  as long uptime plus sustained load, swap pressure, or numerous orphaned
  workers and filesystem monitors. Explain that rebooting clears transient
  pressure but not structural repository problems, and remeasure afterward.
- If a parent workspace is causing nested-repository scans, identify that
  specific tradeoff. Do not silently disable Git integration or change Cursor
  settings merely to improve a benchmark.

## Shape reviewable changes

- Default to small standalone changes from fresh trunk. Stack only when a slice
  truly depends on an earlier unmerged slice; co-authored but independent work
  remains independent.
- Each slice should have one coherent reason to exist, be independently
  understandable, and avoid mixing behavior with opportunistic cleanup.
  Separate a behavior-preserving prerequisite when it materially improves
  review, but do not manufacture ceremony for a tiny change.
- Inspect status, diffs, staging, branch parentage, and any active stack before
  mutating history. Stage only intended files and preserve provenance during
  moves or migrations.
- Keep cohesive progress durable and reviewable within an authorized change
  workflow by committing and pushing when safe without requiring a separate
  prompt. Respect an explicit request to keep work local.
- Submit ready for review by default. Use a draft for genuine work in progress
  or a known verification gap, and explain the gap.

## Shared and published history

- Treat a shared or published branch as collaborative state. Do not rewrite it,
  rebase it, change its parent, or force-push without confirming the ownership
  and disruption risk with Greg.
- Before updating unpublished local history, establish that the worktree is
  preserved and the intended parent is clear. If conflicts expose ambiguous
  intent, stop; resolve only conflicts whose correct result is evident.
- After any local rewrite of published history, state plainly that synchronizing
  the remote would rewrite shared history. Never disguise that consequence as a
  routine push.

## Repository-owned mechanics

Prefer the repository's current Git and stacked-change workflow. When Graphite
applies, read the repository's Graphite skill in full and let it own exact
commands, flags, parent repair, restacking, submission, and recovery. Do not
copy those recipes here: they change faster than the desired outcomes.
