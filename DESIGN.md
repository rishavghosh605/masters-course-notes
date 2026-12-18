# Design

## Mode

Read. Every surface in this repo is a lecture/topic note: the visitor is here to understand something, not to be persuaded or to operate a tool. Precision and restraint outrank expression.

## Visual world

- **Base system:** Pico.css (classless, via CDN `@picocss/pico@2`). Typography, spacing scale, light/dark theming, and form-element defaults all come from it — pages are written as plain semantic HTML (`<h1>`, `<p>`, `<article>`, `<table>`), never class soup.
- **Color strategy:** Functional Duo ("Cool Duo", confirmed after trying a warm/parchment direction first and a pure single-accent direction — both rejected as either too warm or too flat/"dead"). Two hues carry real meaning rather than decoration: a confirmed variable or set gets its own hue, and where two variables combine, the color is their natural blend. Current mapping: `--hue-blue` (`#2563EB` light / `#3B82F6` dark) for one named entity, `--hue-green` (`#16A34A` / `#22C55E`) for the other, `--hue-teal` (`#0D9488` / `#14B8A6`) for their intersection/overlap. A `neutral` slate tone (derived from `--pico-color`) is used when a selection spans everything (no single hue applies). Background stays a clean cool near-white/slate, not warm — e.g. Pico's own light/dark surfaces, not an invented parchment tint.
- **Color intensity — "UML-diagram" level, not highlighter-level:** every hue is applied via `color-mix()` at low strength against `var(--pico-card-background-color)` — ~10% tint at rest, ~22% when active/selected — with a thin (~32%-opacity) stroke at rest that becomes a solid full-hue stroke only when active. This mirrors how UML/diagramming tools shade class boxes: soft pastel fills, a crisp but not heavy outline. Never use a hue at full saturation as a fill; full saturation is reserved for strokes/borders and only in the active state.
- **Dark/light:** automatic via `prefers-color-scheme` (Pico's default) plus a `@media (prefers-color-scheme: dark)` block that swaps the three `--hue-*` custom properties to their brighter dark-mode variants — never hardcoded canvas colors. No manual toggle yet — add one only if a page specifically needs to override the system preference.
- **Type:** Pico's system font stack. No display face has been introduced — nothing on these pages needs a typographic point of view beyond clear hierarchy.
- **Diagrams:** hand-built inline SVG, colored from CSS custom properties (never literal hex) so they stay legible in both themes automatically. A region/element tied to a specific named entity keeps that entity's hue even at rest (soft tint); the active/selected state deepens the same hue rather than switching to a generic accent color.
- **"Not considered" vs. "not the current focus":** these are visually distinct. A region/entity that's simply not the active selection keeps its normal soft rest tint. A region/entity the current formula or state doesn't involve *at all* (e.g. Y's exclusive region when showing H(X), which depends only on X) gets a true blank state — no fill, no stroke — rather than a dimmed or desaturated version of its usual color. Only the entity's outer outline (if one exists) remains, as a ghost of its shape. Don't conflate "unselected" with "irrelevant."
- **Motion:** one authored transition per interactive surface (e.g. region highlight fill/stroke, ~240ms, `cubic-bezier(0.16, 1, 0.3, 1)`), never scroll-reveal or per-section entrance animation. This is a reference document, not a landing page.

## Component language

- **Breadcrumb:** plain text, `Course › Topic`, muted color, no pill/badge/eyebrow styling.
- **Cards:** a single bordered container (`1px solid var(--pico-muted-border-color)`, `var(--pico-border-radius)`) used sparingly to group one interactive unit (e.g. a diagram), never as a generic icon+heading+text grid.
- **Interactive list items:** real `<button>` elements (keyboard/focus accessible), full border + background tint on active state — never a one-sided accent bar.
- **Focus/selection:** `:focus-visible` gets a 2px `--pico-primary` outline; `::selection` is tinted from the accent, not left as browser default.

## Established so far

Built: `supervised-learning/information-theory.html` — entropy/mutual-information relations taught through one shared two-circle information diagram, regions highlighted per selected formula.

Built: `supervised-learning/information-theory-map.html` — a wider concept map (entropy, joint/conditional entropy, mutual information, cross-entropy, KL divergence) with each edge labeled by the formula relating the two nodes it connects. Implementation note: built as plain absolutely-positioned HTML overlaid on a lines-only SVG, not `<foreignObject>` — KaTeX inside `foreignObject` rendered inconsistently (silent truncation) in testing, so node/label text stays in regular HTML. The canvas has a fixed pixel width and scrolls horizontally rather than shrinking on narrow viewports, to keep formula text legible (same pattern worth reusing for any future wide/dense diagram).

## Open / unresolved

- Cross-page navigation, search, and per-course index conventions are a separate pending decision (see `_scratch-decisions.html` at repo root) — not yet reflected in any shipped page, so no page should assume a specific nav chrome.
- No code-syntax-highlighting convention chosen yet (no code blocks have appeared in content so far).
