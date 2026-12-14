# Visualise HTML Explainer Skill

Standalone vision (no associated GitHub issue).

## Outcome and Motivation

When explaining concepts, math, system architectures, benchmarks, or experimental results, coding agents often fall back to long chat walls of text, brittle ASCII art, boxed dashboards, or mechanical AI filler (such as stamping `"Meaning that..."` onto every sentence or metric).

This vision adds an on-demand `visualise` skill to PCE that directs agents to produce compact, offline HTML pages pairing concise plain prose, native MathML, and simple, programmatically measured didactic visuals—maximizing understanding in the smallest HTML page (*“teach me, do not bore me”*).

## Settled Decisions

### 1. Skill surface, installation, and trigger

- **Skill surface:** Add `skills/visualise/SKILL.md`, link it through `scripts/install.py` into all four supported tool skill directories (`~/.claude/skills`, `~/.codex/skills`, `~/.prime/agent/skills`, and `~/.gemini/skills`), document it in `README.md`, and cover it in `tests/test_skill_contracts.py` and `tests/test_install.py`.
- **Strictly on-demand:** Do **not** add an ambient pointer to the `<!-- pce:guidance -->` section in `~/.prime/agent/AGENTS.md` or `~/.gemini/AGENTS.md`. Routine chat responses stay unaffected unless the user asks for a visual explanation.
- **Relationship to `plot-style`:** Keep `visualise` self-contained with its own lightweight baseline palette and figure conventions, and instruct the agent to defer chart and SVG figure styling to `plot-style` whenever that skill is installed in the environment (while Section 3 continues to govern the HTML page shell). Do not depend on `~/uzh-results` or any external repository being present.

### 2. Output location, packaging, and chat reply

- **Universal output root:** Across all harnesses (including Antigravity), write outputs to `~/artifacts/YYYY-MM-DD-<slug>/index.html` with a sibling `figures/` directory (`*.svg`, `*.png` referenced via relative paths), unless the user explicitly specifies another path.
- **Runtime creation only:** Agents create `~/artifacts/YYYY-MM-DD-<slug>/` on demand at runtime. `scripts/install.py` / `./install.sh` must **not** create `~/artifacts/`.
- **Brief chat reply:** Point to the generated `index.html` with a clickable `file://` link and highlight only the key takeaway or open decision. Do not repeat the document in chat, and do **not** emit an `open <path>` command.

### 3. Page aesthetic and offline self-containedness

- **Minimal editorial palette and geometry:** Plain white `#FFFFFF` background, dark ink `#111111`, muted secondary text `#555E68`, Alpine Teal `#007B72` accent, Terracotta `#C46237` contrast, Purple `#6056A4` context, and `#E5E8EC` hairlines.
- **Layout and type:** Single readable prose column (`~760px` max width), wide figure breakout (`~960px`) for diagrams and multi-panel plots, minimal hairline tables and quiet code blocks, system sans-serif body text with monospace for code and figure labels.
- **Zero boxes or dashboard clutter:** No bordered cards, metric grids, TL;DR boxes, dark callout banners, or boxed badges.
- **Strictly offline (zero CDN):** All CSS, HTML, and assets must render offline with zero external network requests. Render displayed equations using native HTML MathML (`<math display="block">`).

### 4. Didactic visuals, programmatic precision, and verification

- **Broad topic scope:** Cover concepts, math, code/system architecture, benchmarks, and empirical results.
- **Balance words and visuals:** Avoid both walls of text and pages stuffed with redundant figures. Tight prose and purposeful visuals should work together to explain the most with the smallest HTML page.
- **Minimal text on figures:** Simple conceptual illustrations and diagrams should visually show ideas rather than pack sentences into boxes. Keep node labels and verb-labeled connectors terse.
- **Programmatic graphics only:** Never fall back to ASCII box-drawing diagrams and never pull in Mermaid. Generate SVGs and data plots with code (for example Python scripts) that measures and computes layout geometry, grids, spacing, and text fit beforehand rather than hand-eyeballing coordinates.
- **Mandatory figure-level PNG verification:** Render every generated SVG to PNG (`resvg-py`, e.g., via `uv run --no-project --with resvg-py`, or another available local rasterizer if `resvg-py` is unavailable) and visually inspect every generated PNG or Matplotlib plot before finishing to verify zero clipped text, overlaps, or legend collisions. If a harness lacks both rasterization and image-reading capability, note the unverified figure explicitly as a caveat rather than claiming it was inspected.

### 5. Interactivity (“mit Gefühl”)

- **Static by default:** Favor static didactic figures.
- **Restrained selective interactivity:** Add a small interactive control (for example, one parameter slider tied to a curve or equation, or clicking a node/step to isolate a path) only when manipulating a variable teaches cause-and-effect faster than a static graphic. Any interactive piece must preserve the same plain white, zero-chrome aesthetic.

### 6. Writing, anti-slop, and evidence discipline

- **Direct, objective prose:** Write simply, concisely, and approachably. Lead with the core mental model; skip throat-clearing intros and prompt restatements.
- **Replace formulaic `"Meaning that..."` glosses:** Interpret a number, equation, or figure only when its practical implication is not already obvious, stating the concrete consequence or mechanism—never stamping formulaic `"Meaning that..."` filler or restating the same sentence.
- **Ban common AI-slop habits:** Avoid promotional adjectives (*powerful, seamless, robust, modern, clean*), sycophancy, rhetorical filler questions (*“So why does this matter?”*), throat-clearing transitions (*“Let’s dive in”*, *“In conclusion”*), and redundant recap sections.
- **Grounded evidence:** Plot real data directly from source files (never invent or guess values), reuse real experiment figures into `figures/` when they back a claim, explicitly label any illustrative walkthrough as illustrative/not measured data, ground real codebase or diff claims in `file:line` references, separate aggregate/population results from single case studies, and state caveats and failure modes plainly.

## Explicit Exclusions

- No global `AGENTS.md` guidance pointer for `visualise`.
- No hard dependency on `~/uzh-results` or `plot-style`, and no copying or moving `plot-style` into PCE.
- No `~/artifacts/` directory creation inside `scripts/install.py` or `install.sh`.
- No `open <path>` command in chat replies.
- No external CDN dependencies (no KaTeX CDN, Mermaid.js, web fonts, or Three.js).
- No multi-theme switching, dark-mode toggles, entrance animations, or boxed dashboard chrome.
- No mandatory full-page headless browser screenshot pipeline (figure-level PNG inspection is the required baseline; optional headless capture applies only if an interactive widget is added and browser tooling is available).
- No new runtime dependencies, compiled tooling, CI workflows, or generated state tracked in PCE.

## Repository Facts

- `scripts/install.py` defines the explicit `skills` tuple linked into `~/.claude/skills`, `~/.codex/skills`, `~/.prime/agent/skills`, and `~/.gemini/skills`, and separately manages the `<!-- pce:guidance -->` section in `~/.prime/agent/AGENTS.md` and `~/.gemini/AGENTS.md`.
- `tests/test_skill_contracts.py` asserts the exact set of directories in `skills/`, their `SKILL.md` frontmatter (`name: <skill>`), and that all relative markdown links across `skills/`, `README.md`, and `AGENTS.md` resolve.
- `tests/test_install.py` exercises `./install.sh` with isolated temporary `HOME` directories to verify unrelated user state is preserved.
- `README.md` documents PCE's skills.

## Success Criteria

- `skills/visualise/SKILL.md` exists with valid `name: visualise` frontmatter and concise, self-contained instructions covering all settled decisions.
- `scripts/install.py` symlinks `visualise` into all four supported tool skill directories without changing `AGENTS.md` guidance or creating `~/artifacts/`.
- `README.md` documents `visualise` as an on-demand skill.
- `tests/test_skill_contracts.py` and `tests/test_install.py` cover `visualise`, including verifying `AGENTS.md` guidance stays unchanged and unrelated `HOME` state is preserved.
- `python3 -m unittest discover -s tests -v` passes from the repository root.

## Open to Implementation

- Exact wording, section structure, and length of `skills/visualise/SKILL.md`, and whether a tiny companion reference file inside `skills/visualise/` adds clarity or keeping everything in one lean `SKILL.md` is cleaner.
- Same-day slug collision handling inside `~/artifacts/` (for example appending `-2`, `-3`).
- Exact frontmatter `description` phrasing so natural prompts (“visualise”, “show me in HTML”, etc.) match on demand.
- Exact test assertions added to `tests/test_skill_contracts.py` and `tests/test_install.py`.
