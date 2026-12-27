# Visualise Follow-ups, Technical Illustrations, and Best-of-N Skill

Standalone vision (no associated GitHub issue).

## Outcome and Motivation

Two friction points have surfaced in daily PCE skill use:

1. **`visualise` drops out of HTML mode on follow-ups and collapses visuals into block diagrams.** Because `skills/visualise/SKILL.md` reads like a one-shot document generator and defaults to creating new numbered directories, follow-up questions and clarifications fall back to plain chat. Meanwhile, phrasing that assumes node-and-connector layouts and requires layout-measuring code for every SVG steers agents into box-and-arrow diagrams even when a minimal textbook schematic or conceptual drawing would explain a scientific or technical concept far better.
2. **`implement-vision` has a vague implementation-time experimentation clause where a lean Best-of-N workflow is actually wanted.** The clause in `skills/implement-vision/SKILL.md` encourages ad-hoc prototyping and commits notes into `planning/experimentation/<vision-filename>.md`. What is actually desired when a slice admits meaningfully different approaches is a bounded Best-of-N workflow—try `N` isolated implementations, verify and select the best, and discard the rest—packaged as a standalone, progressively discovered `best-of-n` skill that delegates to the active harness's native parallel/isolated-workspace feature when available and falls back cleanly otherwise.

## Settled Decisions

### 1. `visualise` — Sticky follow-ups with update-in-place default

- **Sticky visual session:** Once `visualise` is invoked in a conversation, keep answering substantive conceptual follow-ups, clarifications, and deeper dives in HTML (with the same brief chat pointer and clickable `file://` link) until the user explicitly asks for plain chat or moves to an unrelated task.
- **Update in place by default:** When a follow-up clarifies, refines, or deepens the current explainer, update the active `~/artifacts/YYYY-MM-DD-<slug>/index.html` (and its sibling `figures/`) in place—refining the unclear section/figure or appending a concise follow-up section—so the user can refresh their open browser tab instead of opening a new folder every turn.
- **Branch on topic pivot and preserve collision safety:** On the initial invocation of a session—or when the topic clearly pivots or the user asks for a separate explainer—create a new dated directory (`~/artifacts/YYYY-MM-DD-<slug>/`, appending `-2`, `-3`, etc. if an unrelated same-day directory with that slug already exists on disk). Update in place only for the active session's explainer or when the user explicitly asks to update an existing explainer.
- **Agent judgment escape hatch:** Keep simple, brief factual clarifications that do not benefit from an HTML or visual update directly in chat.

### 2. `visualise` — Minimal technical textbook illustrations (pure vector SVG)

- **Distinguish visual grammars by subject:** Stop steering every visual toward boxes and arrows. Explicitly separate three figure types:
  - **Textbook schematic / conceptual illustration:** Minimal technical drawings like a textbook explaining difficult concepts (for example, physical cross-sections, hydrological/system reservoirs and fluxes, geometric constructions, coordinate frames, curves and shaded regions, or annotated model schematics) drawn with clean native SVG primitives (lines, Bezier curves, subtle palette fills, dashed reference lines, crisp callout leaders).
  - **Structural diagram:** Boxes and terse verb-labeled connectors *only* when the subject truly is a pipeline, state machine, or software/system topology.
  - **Data plot:** Measured data, distributions, or benchmarks. Defer chart styling to `plot-style` when installed, while keeping conceptual textbook drawings under `visualise`'s own minimal vector conventions (and keeping the HTML page shell governed by `visualise`).
- **Minimal technical drawings only—no decorative art and no raster art:** Do **not** encourage magazine/editorial artwork or image-generator raster illustrations. Keep the existing plain white `#FFFFFF` / ink `#111111` / Alpine Teal `#007B72` / Terracotta `#C46237` / Purple `#6056A4` palette and zero-chrome page rules unchanged.
- **Relax the over-strict layout-script mandate while keeping SVG + PNG verification:**
  - Continue banning ASCII box-drawing diagrams and Mermaid, and explicitly ban raster/base64 images embedded inside SVGs.
  - Allow clean hand-authored native SVGs (with explicit `viewBox`) as well as script-generated SVGs and plots (computing coordinates where math, curves, grids, or data benefit), rather than forcing every conceptual illustration through a Python box-layout script.
  - Keep **mandatory figure-level PNG rasterization and visual inspection** (`resvg-py` or another available local rasterizer, then visually inspecting the rendered PNG) as the verification gate against clipped labels, overlaps, or visual artifacts, along with the existing honest caveat when rasterization and image inspection are unavailable.
- **Preserve unchanged `visualise` boundaries:** Keep `visualise` strictly on-demand (no ambient pointer in `<!-- pce:guidance -->`), offline (zero CDN), native MathML, restrained interactivity (“mit Gefühl”), anti-slop prose and grounded evidence rules, no `open <path>` command, and no `~/artifacts/` creation in the installer.

### 3. Standalone, progressively discovered `best-of-n` skill

- **Skill surface and installation:** Add `skills/best-of-n/SKILL.md` with valid `name: best-of-n` frontmatter, install it via `scripts/install.py` into all four supported tool skill directories (`~/.claude/skills`, `~/.codex/skills`, `~/.prime/agent/skills`, and `~/.gemini/skills`), document it in `README.md`, and cover it in `tests/test_skill_contracts.py` and `tests/test_install.py`.
- **Progressive disclosure (no ambient global pointer):** Keep the YAML `description` concise and third-person, stating both when to use Best-of-N and an explicit negative trigger (*do not use for mechanical tasks with one clear implementation and direct acceptance test*). Do **not** add a `best-of-n` pointer to `<!-- pce:guidance -->` in `~/.prime/agent/AGENTS.md` or `~/.gemini/AGENTS.md`.
- **Lean, principle-driven protocol:** Keep `skills/best-of-n/SKILL.md` short and focused on high-signal invariants rather than heavy ceremony (no `TESTING.md` proof-log templates, rubric version numbers, weighted score sheets, or opaque ID registries):
  - **Selective trigger:** Use only when a task or slice has meaningfully different plausible designs with real trade-offs and checkable criteria; skip for narrow or mechanical work.
  - **Freeze criteria before generation:** Fix acceptance criteria, mandatory failure conditions, and bounded candidate count `N` (default `3`, up to `5` only when warranted) *before* generating any candidate so selection does not become post-hoc rationalization.
  - **Harness-first execution with portable fallback:** Prefer the active harness's native parallel / isolated-workspace feature when available (for example, Antigravity's dynamic workflows or parallel isolated-workspace subagents, or Claude Code's worktree-isolated subagents), letting the harness handle execution, isolation, and candidate diversity across the `N` approaches. When the harness has no native parallel/isolated-workspace runner, fall back to `N` isolated Git worktrees from the same base revision (placed under `<repository>/.worktrees/` when operating under `implement-vision`'s checkout policy). Candidates must not inspect each other's patches, scores, or reasoning.
  - **Execution-first selection and independent evaluation:** Run executable checks/tests on all `N` candidates first and disqualify failures. Evaluate passing candidates against the frozen criteria using a fresh-context evaluator rather than relying solely on a generator grading its own patch. If parts of multiple candidates are combined (**synthesis**), treat the synthesis as a new candidate that must re-run executable checks and evaluation/review. If all `N` candidates fail executable checks, do not select a failing candidate and do not resample unboundedly: surface the failure modes and either repair one informed candidate (re-verified from scratch) or re-scope/escalate.
  - **Selection summary without repo clutter:** Record a concise selection summary—frozen criteria, the `N` approaches tried, executable check outcomes, why the winner was chosen, and why others were discarded—in the PR description and/or completion report. Do **not** commit a `planning/experimentation/<vision-filename>.md` or `TESTING.md` file into the target repository unless the vision or user explicitly asks for a durable ADR or record.

### 4. `implement-vision` and checkout policy integration

- **Replace implementation-time experimentation with progressive link to `best-of-n`:** In `skills/implement-vision/SKILL.md` (`Delegate and implement`), replace the ad-hoc experimentation paragraph (which currently writes to `planning/experimentation/<vision-filename>.md`) with a concise progressive-disclosure link to `../best-of-n/SKILL.md` for slices where multiple plausible approaches warrant Best-of-N selection. Make clear that the winning candidate still goes through `implement-vision`'s normal test-first verification, independent PR review, and target-branch completion verification (Best-of-N replaces neither testing nor independent review).
- **Keep PCE's `experiment vision` workflow untouched:** Do **not** alter the separate `experiment vision` workflow (`grill-me → save-discussion` experiment issue `→ to-vision → implement-vision`), which returns evidence to an open originating discussion without selecting a production design.
- **Update `skills/implement-vision/checkout-preservation.md` for Best-of-N workspaces and discarded candidates:**
  - **Harness-managed workspace placement:** Clarify that the `<repository>/.worktrees/` placement rule governs agent-managed checkouts and worktrees, while harness-managed ephemeral isolated workspaces (whose path and lifecycle are controlled by the harness's native isolation primitive) are permitted alongside the existing initial canonical-clone exception.
  - **Discarded candidate cleanup:** Add a narrow, explicit exception to the unmerged-checkout and local-branch cleanup rules permitting removal of intentionally discarded Best-of-N candidate worktrees and local branches created by the current invocation—including the discarded candidate's own uncommitted edits and unmerged local commits—once selection is decided and its rationale is captured for the PR or completion summary (before or during the final audit), provided ownership is unambiguous and no unrelated user changes exist. Best-of-N candidate branches stay local (never pushed), so remote branch deletion remains strictly governed by the existing post-merge rule. Keep all existing preservation safeguards intact for unrelated user state, uncertain ownership, other runs or humans' checkouts, and all other unmerged work.

## Explicit Exclusions

- No decorative/editorial "art" and no raster/image-generator illustrations in `visualise`.
- No ambient `<!-- pce:guidance -->` entries in global `AGENTS.md` for `visualise` or `best-of-n`.
- No mandatory `TESTING.md` proof logs, numeric scoring sheets, rubric versioning bureaucracy, or default committed `planning/experimentation/<vision-filename>.md` logs.
- No hard coupling to a single harness or user-only slash commands (such as `/boost`); harness-native parallel/isolated execution is preferred when present with a portable fallback.
- No changes to PCE's `experiment vision` workflow.
- No new runtime dependencies, compiled tooling, CI workflows, or generated state tracked in PCE.

## Repository Facts

- `skills/visualise/SKILL.md` currently treats invocations as one-shot, defaults to `-2`/`-3` directories on collision, assumes node-and-connector diagrams, and mandates layout-measuring code for every SVG.
- `skills/implement-vision/SKILL.md` currently holds the implementation-time experimentation clause under `Delegate and implement` (referencing `planning/experimentation/<vision-filename>.md`) while separately handling `experiment vision` workflows in its intro and `Verify completion` sections.
- `skills/implement-vision/checkout-preservation.md` currently requires every agent-created checkout (apart from the initial canonical clone) to live under `<repository>/.worktrees/` and permits cleanup only for verified merged work with no unique source changes, which would conflict with harness-managed isolated workspaces and cleaning up intentionally discarded Best-of-N candidate worktrees and branches.
- `scripts/install.py` defines the explicit `skills` tuple linked into `~/.claude/skills`, `~/.codex/skills`, `~/.prime/agent/skills`, and `~/.gemini/skills`, and separately manages `<!-- pce:guidance -->` in `~/.prime/agent/AGENTS.md` and `~/.gemini/AGENTS.md`.
- `tests/test_skill_contracts.py` asserts the exact set of directories in `skills/`, their `SKILL.md` frontmatter (`name: <skill>`), and that all relative markdown links across `skills/`, `README.md`, and `AGENTS.md` resolve.
- `tests/test_install.py` exercises `./install.sh` with isolated temporary `HOME` directories, verifies the exact symlink matrix and installed relative `.md` links across symlinked skill directories, and checks that `AGENTS.md` guidance stays scoped to `github-writing` and `test-first-development`.
- `README.md` documents PCE's skills and workflows.

## Success Criteria

- `skills/visualise/SKILL.md` makes visual sessions sticky with an update-in-place default (new directory on topic pivot, agent judgment for brief chat clarifications), distinguishes minimal technical textbook schematic drawings from structural diagrams and data plots (strictly native SVG, no decorative or raster art), relaxes the over-strict layout-script requirement while retaining mandatory SVG-to-PNG visual verification, and preserves all existing offline, palette, anti-slop, evidence, and no-`open` constraints.
- `skills/best-of-n/SKILL.md` exists with valid `name: best-of-n` frontmatter (concise positive and negative triggers for progressive disclosure) and lean, harness-first instructions with a portable isolated-worktree fallback, frozen criteria, execution-first fresh evaluation, synthesis-as-new-candidate rule, and PR/completion-summary reporting (no committed proof-log file by default).
- `skills/implement-vision/SKILL.md` replaces its implementation-time experimentation clause with a concise link to `../best-of-n/SKILL.md` while preserving normal testing/independent review requirements and the `experiment vision` workflow.
- `skills/implement-vision/checkout-preservation.md` permits harness-managed ephemeral isolated workspaces alongside the canonical-clone exception while keeping `<repository>/.worktrees/` mandatory for agent-managed checkouts, and explicitly allows cleaning up intentionally discarded local Best-of-N candidate worktrees and local branches created by the current invocation (including their own uncommitted edits and unmerged local commits) once selection is decided and its rationale is captured, without weakening remote-branch rules or any other preservation safeguard.
- `scripts/install.py` symlinks `best-of-n` into all four supported tool skill directories without changing `AGENTS.md` guidance or creating `~/artifacts/`.
- `README.md` documents `best-of-n` and accurately reflects the updated `visualise` and `implement-vision` behavior.
- `tests/test_skill_contracts.py` and `tests/test_install.py` cover `best-of-n` (including installed relative link resolution from `implement-vision` to `../best-of-n/SKILL.md` and confirming `AGENTS.md` guidance omits `best-of-n` and `visualise`).
- `python3 -m unittest discover -s tests -v` passes from the repository root.

## Open to Implementation

- Exact wording, headings, and length of `skills/best-of-n/SKILL.md`, `skills/visualise/SKILL.md`, `skills/implement-vision/SKILL.md`, and `skills/implement-vision/checkout-preservation.md`.
- Exact frontmatter `description` phrasing for `visualise` and `best-of-n` to balance reliable discovery, negative triggers, and compact token cost.
- Whether `README.md` lists `best-of-n` under main skills or supporting guidance to match PCE's grouping cleanly.
- Exact test assertions added to `tests/test_skill_contracts.py` and `tests/test_install.py`.
