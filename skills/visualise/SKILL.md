---
name: visualise
description: Create and iteratively refine compact, offline HTML visual explainers pairing concise prose, native MathML, and minimal technical SVG illustrations or data plots on demand. Use when asked to visualise, explain visually, or present a concept, math, architecture, benchmark, or result in HTML.
---

# Visualise

Produce compact, offline HTML explainers that maximize understanding in the smallest page (*“teach me, do not bore me”*). Use this skill on demand for concepts, math, code or system architecture, benchmarks, and empirical results.

Balance words and visuals: avoid both walls of text and pages stuffed with redundant figures. Tight prose and purposeful visuals should carry different parts of the explanation rather than repeating each other.

## Visual session, output location, and chat reply

- **Sticky visual session:** Once `visualise` is invoked in a conversation, keep answering substantive conceptual follow-ups, clarifications, and deeper dives in HTML (with the same brief chat pointer and clickable `file://` link) until the user explicitly asks for plain chat or moves to an unrelated task.
- **Update in place by default:** When a follow-up clarifies, refines, or deepens the current explainer, update the active `~/artifacts/YYYY-MM-DD-<slug>/index.html` (and its sibling `figures/`) in place—refining the unclear section or figure, or appending a concise follow-up section—so the user can refresh their open browser tab instead of opening a new folder every turn.
- **New directory on initial call or topic pivot:** Across all harnesses (including Antigravity), on the initial invocation of a session—or when the topic clearly pivots or the user asks for a separate explainer—create `~/artifacts/YYYY-MM-DD-<slug>/index.html` on demand with a sibling `figures/` directory (`*.svg`, `*.png` referenced via relative paths such as `figures/diagram.svg`), unless the user explicitly specifies another path. If an unrelated same-day directory with that slug already exists on disk, append `-2`, `-3`, etc. instead of overwriting it. Update in place only for the active session's explainer or when the user explicitly asks to update an existing explainer.
- **Plain chat escape hatch:** Keep simple, brief factual clarifications that do not benefit from an HTML or visual update directly in chat.
- **Brief chat reply:** Point to the generated or updated `index.html` with a clickable `file://` link and highlight only the key takeaway, what changed, or an open decision. Do not repeat the document in chat, and do **not** emit an `open <path>` command.

## Page aesthetic and offline self-containedness

- **Strictly offline (zero CDN):** All HTML, CSS, local figures, and any small inline JS must render offline with zero external network requests. Never load KaTeX CDN, Mermaid.js, web fonts, or Three.js.
- **Native MathML:** Render displayed equations using native HTML MathML (`<math display="block">`).
- **Minimal editorial palette:** Plain white `#FFFFFF` background, dark ink `#111111`, muted secondary text `#555E68`, Alpine Teal `#007B72` accent, Terracotta `#C46237` contrast, Purple `#6056A4` context, and `#E5E8EC` hairlines.
- **Layout and type:** Single readable prose column (`~760px` max width), wide figure breakout (`~960px`) for diagrams and multi-panel plots, minimal hairline tables, and quiet code blocks. Use system sans-serif for body text and monospace for code and figure labels.
- **Zero boxes or dashboard clutter:** Do not add bordered cards, metric grids, TL;DR boxes, dark callout banners, boxed badges, multi-theme switching, dark-mode toggles, or entrance animations.

## Didactic visuals and verification

- **Match visual grammar to the subject:** Do not collapse every concept into boxes and arrows. Choose among three figure types:
  - **Textbook schematic / conceptual illustration:** Minimal technical drawings like a textbook explaining difficult concepts (for example, physical cross-sections, hydrological or system reservoirs and fluxes, geometric constructions, coordinate frames, curves and shaded regions, or annotated model schematics) drawn with clean native SVG primitives (lines, Bezier curves, subtle palette fills, dashed reference lines, crisp callout leaders).
  - **Structural diagram:** Boxes and terse verb-labeled connectors *only* when the subject truly is a pipeline, state machine, or software/system topology.
  - **Data plot:** Measured data, distributions, or benchmarks. Whenever a `plot-style` skill is installed in the environment, defer chart styling to `plot-style` while keeping conceptual textbook drawings under `visualise`'s own minimal vector conventions and keeping the HTML page shell governed by the aesthetic rules above. Never assume `plot-style`, `~/uzh-results`, or any external repository is present.
- **Minimal technical drawings only:** Do **not** generate decorative, magazine, or editorial artwork, and do **not** use raster or image-generator illustrations. Keep figures within the baseline plain white and ink/teal/terracotta/purple palette.
- **Minimal text on figures:** Show ideas visually instead of packing sentences into boxes. Keep labels, callouts, and verb-labeled connectors terse.
- **Pure vector SVG and plots:** Never fall back to ASCII box-drawing diagrams, never pull in Mermaid, and never embed raster or base64 images inside SVGs. Author clean native SVGs (with an explicit `viewBox`) directly when that produces the clearest technical schematic, or generate SVGs and data plots with code (for example Python scripts) whenever math, curves, grids, layout geometry, or data benefit from computed coordinates.
- **Mandatory figure-level PNG verification:** Render every SVG figure (whether hand-authored or script-generated) to PNG (`resvg-py`, for example via `uv run --no-project --with resvg-py`, or another available local rasterizer if `resvg-py` is unavailable) and visually inspect every rendered PNG or Matplotlib plot before finishing to confirm zero clipped labels, overlaps, legend collisions, or visual artifacts.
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
