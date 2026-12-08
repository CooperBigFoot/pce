# No Inline Comments Rule and `delete-comment` Skill

Standalone vision (no associated GitHub issue).

## Outcome and Motivation

AI writes and reads the codebase directly. Inline code comments add noise, go stale, excuse hacks, and can mislead AI agents rather than helping them.

This vision delivers two lean additions to PCE:

1. **A going-forward rule against inline comments** across PCE-guided code and test implementation and review.
2. **A standalone `delete-comment` skill** for auditing and removing existing inline comments in a chosen scope on demand.

## Settled Decisions

### 1. Going-forward no-inline-comments rule

- **Core rule:** Do not write inline or block comments in new or modified code (i.e., any non-docstring code comments, whether end-of-line or standalone). Rely on clear naming and structure instead, and never use comments to excuse a hack or workaround.
- **Allowed exceptions:**
  - Docstrings on user-facing functions.
  - Mechanical directives genuinely required by tools, linters, or typecheckers (for example `# noqa`, `# type: ignore`, `@ts-expect-error`) and file headers explicitly required by the target repository.
- **Existing comments:** Leave pre-existing comments alone during normal coding and review. The rule applies going forward to newly added comments only, with no unrelated cleanup.
- **Placement and review enforcement:**
  - Add the rule to `skills/test-first-development/SKILL.md` so it applies to all code and test implementation and review—both inside `implement-vision` and during ad-hoc coding via global `AGENTS.md`.
  - Add a brief mention to `skills/implement-vision/SKILL.md` review criteria so independent PR reviewers explicitly flag newly added unnecessary inline comments.

### 2. `delete-comment` skill

- **Skill surface:** Add `skills/delete-comment/SKILL.md`, link it through `scripts/install.py` into all supported tool skill directories alongside the other PCE skills, document it in `README.md`, and cover it in the test suite.
- **Target scope:** Accept a scope from the user (file, directory, or whole repository). If no scope is given, ask the user what to target before editing.
- **Categorization and actions:** Audit comments in scope across four categories—**Tautology**, **Stale**, **Excuse**, and **Decision Record**:
  - Preserve docstrings on user-facing functions, required tool/linter/typechecker directives, and repository-required file headers.
  - Delete inline comments across all four categories (including Excuse and Decision Record comments).
  - Do **not** create ADRs or automatically file GitHub issues.
- **Execution flow:** Edit directly once the scope is clear (no separate audit-then-confirm gate). Run relevant existing tests or checks to verify that removing comments did not break anything (such as accidentally dropping a required directive). Report a concise summary including lines shed and any notable hacks ("excuses") or non-obvious constraints ("decision records") surfaced during removal.

## Explicit Exclusions

- No ADR workflow or ADR creation.
- No automatic GitHub issue filing for "excuse" comments.
- No lint-rule or ratcheting linter setup in target repositories.
- No cleanup of pre-existing comments during normal implementation outside `delete-comment`.
- No new dependencies, runtime machinery, or changes to PCE's lean skills-only repository boundaries.

## Repository Facts

- `skills/test-first-development/SKILL.md` is loaded via global `AGENTS.md` (`~/.prime/agent/AGENTS.md` and `~/.gemini/AGENTS.md`, managed by `scripts/install.py`) whenever code or tests are implemented or reviewed, and `skills/implement-vision/SKILL.md` also requires following it.
- `scripts/install.py` defines the explicit `skills` tuple linked into `~/.claude/skills`, `~/.codex/skills`, `~/.prime/agent/skills`, and `~/.gemini/skills`.
- `tests/test_skill_contracts.py` asserts the exact set of skill directories in `skills/`, their `SKILL.md` frontmatter (`name: <skill>`), and that all relative markdown links resolve.
- `tests/test_install.py` tests `./install.sh` using isolated temporary `HOME` directories.

## Success Criteria

- `skills/test-first-development/SKILL.md` clearly states the no-inline-comments rule, its allowed exceptions (user-facing function docstrings, required tool directives, repo-required headers), and that pre-existing comments are left alone.
- `skills/implement-vision/SKILL.md` includes newly added unnecessary inline comments in its independent review criteria.
- `skills/delete-comment/SKILL.md` exists with valid frontmatter and lean, self-contained instructions matching the settled scope, categorization, direct-edit flow, verification, and summary behavior.
- `scripts/install.py` installs `delete-comment` alongside the existing PCE skills while preserving unrelated user state, and `README.md` documents the new skill.
- `python3 -m unittest discover -s tests -v` passes from the repository root, including updated contract and isolated-`HOME` installer tests covering `delete-comment`.

## Open to Implementation

- Exact wording and sentence placement within `skills/test-first-development/SKILL.md`, `skills/implement-vision/SKILL.md`, and `skills/delete-comment/SKILL.md`.
- How `README.md` groups or describes `delete-comment` relative to the existing workflow and supporting skills.
- Exact test assertions added to `tests/test_skill_contracts.py` and `tests/test_install.py`.
