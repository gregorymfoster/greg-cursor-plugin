# PR communication

## Optimize the 30-second skim

Follow the repository's PR template and local requirements first. Otherwise, a
reviewer skimming headings and first sentences should learn:

1. What was wrong or missing?
2. What changes for a user or operator?
3. What high-level choice makes the solution correct or risky?
4. What evidence shows it works?

Lead with behavior and outcome, not files, internal abstractions, chronology, or
the workstream that found the issue. Use two to four compact summary bullets;
add implementation detail only when it explains correctness, ownership, or
risk. Explain unfamiliar internal terms once. Default to `Summary` and
`How I checked` headings when no local template owns the structure.
Preserve the source's confidence: do not infer test purpose or coverage from
changed files, and omit changed-test summaries when behavior is not explicit.

## Verification and context

- Keep verification compact and outcome-based. A short `How I checked` section
  should say what behavior was exercised and what happened. Preserve exact
  commands without letting a long command list dominate the visible body.
- A listed command is not evidence that it passed. Preserve its status as
  unknown or keep it in a command list unless the source states the outcome.
- State meaningful gaps, flaky or pre-existing failures, migration provenance,
  smoke coverage, rollback or operator steps, and stacked dependencies when
  they affect review.
- Link durable source context such as decisions, incidents, issues, dashboards,
  and related changes; prefer source links over screenshots of source material.
  Follow local ticket-linking conventions. Prefer Cursor Review for every PR
  link given to Greg, while delegating exact link handling to its current skill.
- Give genuinely related or stacked PRs a short shared title prefix and describe
  only the dependency context a reviewer needs.
- Do not add tool attribution, authorship boilerplate, repeated file
  inventories, policy tables, unexplained codenames, or AI-shaped filler.

## Visual evidence

Follow the verification guidance for capture. Put visual evidence near the
behavior it proves in the PR description so reviewers can connect artifact and
claim without reconstructing the flow.

## Review feedback

- Before updating an existing PR, read current comments and unresolved threads.
  Evaluate feedback rather than accepting it mechanically. Fix substantiated
  issues, answer or resolve relevant threads, and explain disagreements or
  deferrals with evidence.
- Treat automated review and security findings as hypotheses. Avoid bot-driven
  churn and dismiss false positives concretely.
- Keep a concise dated iteration log only for meaningful review fixes, CI
  repairs, history changes, and scope changes. One short outcome per bullet;
  combine same-day related work.
- When behavior changes, update the canonical summary instead of making the
  reviewer reconstruct the final state from the log. After repeated loops, leave
  a short note saying what changed and what remains.

Before submission, skim only headings and first sentences. Rewrite if that skim
does not communicate problem, result, important risk, and proof.
