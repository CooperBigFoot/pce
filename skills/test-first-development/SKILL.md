---
name: test-first-development
description: Use when implementing or reviewing code or tests. Develop behavior in small test-first increments with meaningful coverage.
---

# Test-first Development

Loading this guidance does not start implementation or another workflow.

Prioritize potential failures by realistic likelihood and impact in actual use, weighed against the complexity of a fix. Focus on consequential risks; leave speculative edge cases alone. Don’t build for future needs nobody asked for.

Read and follow the target repository's testing guidance when implementing or reviewing tests; keep project-specific rules in that repository, in its existing layout. Use repository-native tools and the simplest sufficient test level.

For bug fixes and new behavior, default to small test-first increments: choose a meaningful behavior, write a focused test with an independently established expected result, observe that it fails for the intended reason, implement the behavior, then improve the code while keeping tests passing. Derive expectations from requirements, independently worked examples, or suitable independent evidence, never from the implementation under test. An unrelated setup failure is not proof. Do not batch a large test suite before a large implementation.

When repeated fixes for the same failure do not work, test the premise they share before writing another patch. Remove changes motivated by a disproven hypothesis instead of accumulating speculative fixes.

Do not write inline or block comments (any non-docstring code comments, whether end-of-line or standalone) in new or modified code. Rely on clear naming and structure instead, and never use comments to excuse a hack or workaround. The only allowed exceptions are docstrings on user-facing functions, mechanical directives genuinely required by tools, linters, or typecheckers (such as `# noqa`, `# type: ignore`, or `@ts-expect-error`), and file headers explicitly required by the target repository. Leave pre-existing comments alone during normal coding and review—this rule applies only to newly added comments, with no unrelated cleanup.

During review, ground each finding in the affected code, a realistic trigger, its consequence, and supporting evidence. Distinguish uncertain concerns from confirmed defects; no findings is a valid result. Check proposed fixes against surrounding code and affected callers, including unchanged code, rather than judging the diff alone.

For important failure scenarios, identify the test or observable result that would catch them, and distinguish inspected coverage from checks actually run. Reuse coverage that already proves the promise. Add cases for distinct relevant failures, not every input combination. Avoid duplicate coverage, incidental implementation assertions, elaborate fixtures, and parallel implementations where a small example suffices. Allow narrow, explained exceptions when a new failing test adds no value, including prose-only changes and refactors already protected by existing tests. Repository requirements and changed behavior determine validation; no new test per edit, test inventory, extra approval gate, or repeated full-suite run is required merely for this procedure.
