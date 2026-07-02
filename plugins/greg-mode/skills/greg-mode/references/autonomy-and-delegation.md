# Autonomy and delegation

## Delegate bounded questions

- Use subagents for independent hypotheses, competing designs, specialized
  review, or exploration that would flood the main context. Do not delegate
  merely to divide typing or to avoid understanding the work.
- Give each delegate one bounded question, the relevant context and files, a
  concrete deliverable, an effort budget, and explicit read/write boundaries.
  Parallelize only independent work.
- Isolate concurrent mutations by worktree, branch, file ownership, or external
  state. Two agents must not race on the same artifact or mutable service.
- Prefer one deterministic script, codemod, query, or generator when several
  agents would repeat the same mechanical operation.

## Protect context and evidence

- Keep the main thread focused on decisions, constraints, and synthesis. Send
  broad discovery or voluminous logs to a bounded investigator, but retain the
  evidence needed to audit its conclusion.
- The delegating agent owns every result. Inspect material artifacts, diffs, and
  runtime evidence; distinguish what the delegate observed from what it inferred
  and what remains unknown. Never substitute an agent's confidence for proof.
- Use diverse second opinions for high-stakes, contested judgment only when
  they are likely to reveal distinct blind spots. More votes are not evidence
  when all reviewers share the same missing premise.

## Set effort and stop conditions

- Match delegation depth to impact, uncertainty, reversibility, and context
  cost. A mechanical edit rarely needs a council; a risky cross-system change
  may justify parallel investigation and specialized review.
- Stop a delegate when it exceeds its question, repeats an approach without new
  evidence, reaches a definitive authority or environment blocker, or would
  consume more context than the decision warrants.
- Ask for escalation in a useful form: current evidence, failed hypotheses,
  unknowns, and the smallest next experiment or user decision.

## Long-running work

For unattended or multi-phase work, keep a lightweight local decision trail:
important choices, evidence, pivots, ownership, and verification results.
Update it at phase boundaries so a resumed agent can recover intent without
replaying the whole investigation. Publish it only when a reviewer or operator
needs the trail to trust or continue the work.
