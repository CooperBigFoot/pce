---
name: best-of-n
description: Run N isolated candidate implementations against frozen acceptance criteria, select the best verified candidate, and discard the rest. Use when a task or slice admits meaningfully different plausible designs with real trade-offs and checkable criteria; do not use for mechanical tasks with one clear implementation and direct acceptance test.
---

# Best-of-N

Use Best-of-N selectively when a task or implementation slice has meaningfully different plausible approaches with real design trade-offs and checkable criteria. Skip it for narrow, mechanical, or single-obvious-path work.

## Freeze criteria before generation

Before generating any candidate, fix:

- **Acceptance criteria:** what a good solution must satisfy (behavior, constraints, simplicity, architectural fit).
- **Mandatory failure conditions:** checks or constraints that immediately disqualify a candidate.
- **Candidate count `N`:** default `3`; use up to `5` only when distinct approaches genuinely warrant the extra cost.

Do not invent or adjust criteria after inspecting candidate patches to rationalize a preferred result.

## Isolate and run candidates

- **Harness-first execution:** Prefer the active harness's native parallel and isolated-workspace feature when available (for example, dynamic workflows or parallel isolated-workspace subagents, or worktree-isolated subagents), letting the harness manage workspace isolation, execution, and candidate diversity across the `N` approaches.
- **Portable Git fallback:** When the harness has no native parallel/isolated-workspace runner, create `N` isolated Git worktrees from the same base revision (placed below `<repository>/.worktrees/` when operating under `implement-vision`'s [checkout and preservation policy](../implement-vision/checkout-preservation.md)). Keep candidate branches local; never push candidate branches.
- **Strict isolation:** Each candidate runs from the same base revision and task specification. Candidates must not inspect each other's patches, test outputs, scores, or reasoning.

## Verify, evaluate, and select

- **Execution first:** Run executable checks and tests on all `N` candidates first. Disqualify any candidate that fails mandatory checks.
- **Fresh-context evaluation:** Evaluate passing candidates against the frozen criteria using a fresh-context evaluator rather than relying solely on a generator grading its own patch.
- **Synthesis is a new candidate:** If you combine parts of multiple candidates, treat the combined result as a new candidate and re-run executable checks and evaluation/review from scratch.
- **If all `N` fail:** Do not select a failing candidate and do not resample unboundedly. Surface the failure modes, then either repair one informed candidate (re-verified from scratch against executable checks and frozen criteria) or re-scope and escalate.

## Cleanup and summary

- Once selection is decided and its rationale is captured, discard the non-winning candidate workspaces and local branches (when operating under `implement-vision`, follow the discarded-candidate rules in [checkout and preservation policy](../implement-vision/checkout-preservation.md)).
- Record a concise selection summary in the PR description and/or completion report: the frozen criteria, the `N` approaches tried, executable check outcomes, why the winner was chosen, and why the others were discarded.
- Do **not** commit a `planning/experimentation/<vision-filename>.md`, `TESTING.md`, or score-sheet file to the target repository unless the vision or user explicitly asks for a durable record or ADR.
- Best-of-N replaces neither normal test-first verification nor independent PR review.
