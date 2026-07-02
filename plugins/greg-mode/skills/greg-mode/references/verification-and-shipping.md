# Verification and shipping

## Build evidence incrementally

- After an edit, run the smallest relevant check first, then targeted behavior,
  then broader suites when impact, uncertainty, or the CI surface warrants it.
  Verify multi-step work at bounded transitions so failures remain attributable.
- Use the repository's current canonical checks, package workflows, and CI
  facade. Read their owning rules or skills for exact commands; do not rely on
  remembered package-manager, job, or flag recipes.
- Prove the real artifact when practical. Exercise the actual feature path and
  inspect its output or communication boundary. Compilation, mocks, proxy
  signals, and agent reports are useful evidence but not equivalent to runtime
  behavior.
- For material visual or interaction changes, run the real product and capture
  proportionate proof: before/after images for static behavior and a short
  recording for motion or multi-step interactions. Do not substitute mockups;
  state why capture was unavailable when that gap matters.
- Scale proof to risk. Do not add tests by reflex for a trivial mechanical
  change, and do not under-test security, authentication, infrastructure,
  migrations, generated artifacts, or behavior with a broad blast radius.
  Prefer focused tests around subsystem boundaries over broad snapshot churn.

## Debug causes, not symptoms

- Reproduce non-obvious failures when practical. Instrument or inspect state
  before guessing, trace the symptom to its owning boundary, and search for the
  same defective pattern where evidence suggests it may recur.
- Do not add a guard that merely hides an unexplained invariant violation.
  Batch failures only when evidence shows a shared cause.
- Fix locally reproducible failures and rerun the failed check. Label
  pre-existing or flaky failures with the evidence that separates them from the
  change.

## Finish the loop

Before commit or submission:

1. Review the complete diff against the request; remove scope creep and
   accidental edits.
2. Identify the checks and real-artifact proof that cover the changed behavior.
3. Run the proportionate local set and record outcomes, not just commands.
4. Report unavailable proof caused by secrets, infrastructure, authority, or
   unreasonable cost. Do not imply it passed.
5. Do not submit a known-failing change unless Greg explicitly accepts the gap.

Use repository-owned deslop and strict review workflows when the change is
non-trivial or risky. Treat their findings as evidence to evaluate, not churn to
apply mechanically.

## CI and post-submit behavior

- On CI failure, inspect the failed evidence and map it to a local reproduction
  or concrete hypothesis before editing. After two unsuccessful repair
  iterations with broken CI or unresolved actionable review feedback, stop the
  push loop, summarize the hypothesis/validation matrix, and obtain new evidence
  before another submission.
- Immediately after an authorized PR open or update, check for obvious
  submission failure, initial CI scheduling, and actionable feedback. Continue
  monitoring only when Greg asked for ongoing PR ownership.
- State exactly what was observed, inferred, and left to remote CI, including
  any behavior regression.
