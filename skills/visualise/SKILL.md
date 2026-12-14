---
name: visualise
description: Create compact, offline HTML visual explainers pairing concise prose, native MathML, and programmatically measured didactic figures on demand. Use when asked to visualise, explain visually, or present a concept, math, architecture, benchmark, or result in HTML.
---

# Visualise

Produce compact, offline HTML explainers that maximize understanding in the smallest page (*“teach me, do not bore me”*). Use this skill on demand for concepts, math, code or system architecture, benchmarks, and empirical results.

Balance words and visuals: avoid both walls of text and pages stuffed with redundant figures. Tight prose and purposeful visuals should carry different parts of the explanation rather than repeating each other.

## Output location and chat reply

- Across all harnesses (including Antigravity), write the page to `~/artifacts/YYYY-MM-DD-<slug>/index.html` with a sibling `figures/` directory (`*.svg`, `*.png` referenced via relative paths such as `figures/diagram.svg`), unless the user explicitly specifies another path.
- Create `~/artifacts/YYYY-MM-DD-<slug>/` on demand at runtime. If that directory already exists for the same day and slug, append `-2`, `-3`, etc. instead of overwriting it, unless the user explicitly asked to update an existing explainer.
- Keep the chat reply brief: point to the generated `index.html` with a clickable `file://` link and highlight only the key takeaway or open decision. Do not repeat the document in chat, and do **not** emit an `open <path>` command.

## Page aesthetic and offline self-containedness

- **Strictly offline (zero CDN):** All HTML, CSS, local figures, and any small inline JS must render offline with zero external network requests. Never load KaTeX CDN, Mermaid.js, web fonts, or Three.js.
- **Native MathML:** Render displayed equations using native HTML MathML (`<math display="block">`).
- **Minimal editorial palette:** Plain white `#FFFFFF` background, dark ink `#111111`, muted secondary text `#555E68`, Alpine Teal `#007B72` accent, Terracotta `#C46237` contrast, Purple `#6056A4` context, and `#E5E8EC` hairlines.
- **Layout and type:** Single readable prose column (`~760px` max width), wide figure breakout (`~960px`) for diagrams and multi-panel plots, minimal hairline tables, and quiet code blocks. Use system sans-serif for body text and monospace for code and figure labels.
- **Zero boxes or dashboard clutter:** Do not add bordered cards, metric grids, TL;DR boxes, dark callout banners, boxed badges, multi-theme switching, dark-mode toggles, or entrance animations.

## Didactic visuals and verification

- **Defer figure styling to `plot-style` when installed:** This skill is self-contained with the baseline palette and figure conventions above. Whenever a `plot-style` skill is installed in the environment, defer chart and SVG figure styling to `plot-style` while keeping the HTML page shell governed by the aesthetic rules above. Never assume `plot-style`, `~/uzh-results`, or any external repository is present.
- **Minimal text on figures:** Show ideas visually instead of packing sentences into boxes. Keep node labels and verb-labeled connectors terse.
- **Programmatic graphics only:** Never fall back to ASCII box-drawing diagrams and never pull in Mermaid. Generate SVGs and data plots with code (for example Python scripts) that measures and computes layout geometry, grids, spacing, and text fit beforehand rather than hand-eyeballing coordinates.
- **Mandatory figure-level PNG verification:** Render every generated SVG to PNG (`resvg-py`, for example via `uv run --no-project --with resvg-py`, or another available local rasterizer if `resvg-py` is unavailable) and visually inspect every generated PNG or Matplotlib plot before finishing to confirm zero clipped text, overlaps, or legend collisions.
- **Honest verification caveat:** If the harness lacks both rasterization and image-reading capability, explicitly note the unverified figure as a caveat in the chat reply rather than claiming it was inspected. Full-page headless browser screenshots are not a baseline requirement; capture one only optionally when an interactive widget is added and browser tooling is available.

## Interactivity (“mit Gefühl”)

- Default to static didactic figures.
- Add a small interactive control (for example, one parameter slider tied to a curve or equation, or clicking a node or step to isolate a path) only when manipulating a variable teaches cause-and-effect faster than a static graphic.
- Preserve the same plain white, zero-chrome aesthetic for any interactive element.

## Writing, anti-slop, and evidence discipline

- **Direct, objective prose:** Write simply, concisely, and approachably. Lead with the core mental model; skip throat-clearing introductions and prompt restatements.
- **No formulaic `"Meaning that..."` glosses:** Interpret a number, equation, or figure only when its practical implication is not already obvious, stating the concrete consequence or mechanism—never stamping `"Meaning that..."` filler or restating the same sentence.
- **No AI-slop habits:** Avoid promotional adjectives (*powerful, seamless, robust, modern, clean*), sycophancy, rhetorical filler questions (*“So why does this matter?”*), throat-clearing transitions (*“Let’s dive in”*, *“In conclusion”*), and redundant recap sections.
- **Grounded evidence:**
  - Plot real data directly from source files; never invent or guess values.
  - Reuse real experiment figures into `figures/` when they back a claim.
  - Explicitly label any illustrative walkthrough or synthetic example as illustrative / not measured data.
  - Ground real codebase or diff claims in `file:line` references.
  - Separate aggregate or population results from single case studies.
  - State caveats and failure modes plainly.
