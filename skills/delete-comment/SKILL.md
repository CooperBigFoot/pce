---
name: delete-comment
description: Audit and remove inline code comments in a chosen scope on demand.
---

# Delete Comment

Audit and delete unnecessary inline and block code comments in a target scope without altering code behavior.

## Scope

Accept a target scope from the user—a file, directory, or the whole repository. If the user has not specified a scope, ask what to target before making any edits. Stay strictly within the chosen scope and preserve unrelated changes.

## What to keep and what to delete

Preserve only:

- Docstrings on user-facing functions.
- Mechanical directives genuinely required by tools, linters, or typecheckers (such as `# noqa`, `# type: ignore`, or `@ts-expect-error`).
- File headers explicitly required by the target repository.

Audit all other inline and block code comments in scope across four categories and delete them:

- **Tautology:** Comments that restate what the code already says.
- **Stale:** Comments that contradict the code or describe outdated behavior.
- **Excuse:** Comments that apologize for or justify a hack, workaround, or technical debt.
- **Decision Record:** Comments that explain a non-obvious constraint, historical choice, or design trade-off.

Delete comments across all four categories, including Excuse and Decision Record comments. Do not create ADRs, automatically file GitHub issues, or add lint rules.

## Workflow

Once the scope is clear, edit files directly—do not stop for a separate audit-and-confirm gate. Remove comments cleanly (avoid leaving stray trailing spaces or broken blank lines) without changing executable logic.

After editing, run relevant existing tests, linters, or typechecks for the affected scope to verify that removing comments broke nothing (such as accidentally dropping a required tool directive). If a check fails because a required directive was removed, restore that directive and re-verify.

Report a concise summary covering:

- Scope processed and net lines shed.
- Verification commands run and their results.
- Notable hacks (**Excuse**) and non-obvious constraints (**Decision Record**) surfaced during removal so the user can decide whether any follow-up is warranted.
