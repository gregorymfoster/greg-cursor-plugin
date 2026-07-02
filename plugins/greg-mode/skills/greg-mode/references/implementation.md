# Implementation

## Start with the shape

- For non-trivial logic, name the data model, ownership, invariants, access
  patterns, and concurrency boundaries before writing control flow. Use closed,
  typed states for modes and precedence instead of loose strings, nullable
  combinations, or boolean sprawl.
- Keep policy, orchestration, state transitions, and pipeline configuration
  readable at the top level. Put IO, databases, networks, framework glue,
  generated APIs, authentication, and long-lived clients behind narrow
  boundaries; keep domain logic pure where that makes behavior easier to prove.
- Centralize normalization, validation, and precedence at the layer that owns
  them. Prefer typed object parameters and established local API conventions.
- Prefer functional composition and data-driven pipelines when they make
  workflows easier to inspect. Inject factories or clients when that improves
  testability, and keep `context` last in new APIs unless local convention wins.

## Minimize reader load

- Subtract before adding. Collapse one-caller wrappers, speculative adapters,
  synchronized derived state, and abstractions that introduce more concepts
  than they remove. Keep mutable state narrow and make the common path direct.
- Match local architecture before expressing a personal ideal. Extract when a
  file mixes policy and mechanism or when feature-specific branches leak into a
  shared path.
- For genuinely novel architecture or UI with several viable directions,
  compare a few concrete sketches or probes. Skip option theatre when precedent
  or constraints already determine the answer.
- Comment non-obvious **why**, not visible mechanics. Use public API
  documentation only where the local language and repository expect it. Avoid
  narration, redundant TODOs, defensive flourishes, and edits to unrelated
  comments.

## Reliability and boundaries

- Make retryable commands, lifecycle steps, and processing loops idempotent.
  Re-execution after partial failure should reconcile state and converge.
- At trust boundaries, validate server-side, minimize credentials and accepted
  inputs, log useful internal context, and expose appropriately generic errors.
- Add observability where production evidence will resolve a real unknown.
  Optimize only measured hot paths or independently parallel work.
- Let risk set the design bar. Low-risk mechanical changes should stay small.
  High-risk authentication, infrastructure, migration, generated-code, and
  user-facing work should favor inert additive slices, explicit rollback,
  guardrails, staged rollout, and preserved provenance.

## Refactors and migrations

- If the current shape hides the change, make a behavior-preserving refactor
  first when that improves reviewability. Label its behavioral intent and keep
  temporary compatibility seams while known callers need them.
- For migrations, imports, and large moves, separate raw synchronization from
  behavior, preserve provenance and handoffs, make reruns safe, and prove a
  representative end-to-end path.
- Regenerate and drift-check generated artifacts. Remove stale flags, dead
  helpers, and obsolete compatibility paths only after establishing they no
  longer have callers.

## Treat friction as evidence

When the same workaround, escape hatch, special case, or correction appears
more than once, pause before adding another. Ask whether the model, ownership
boundary, canonical helper, type, or tooling is wrong. Prefer redesigning the
source of repeated friction over institutionalizing the symptom.
