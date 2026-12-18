# CLAUDE.md

This repo (`masters-course-notes`) is a personal set of notes from the owner's Master's courses at LMU, written as static HTML and deployed via GitHub Pages. It's meant to be genuinely useful to other students who find it, not just a personal scratchpad.

Read `PRODUCT.md` and `DESIGN.md` before any UI work — they're the living record of product intent and the committed visual system, maintained by the **impeccable** skill (`.claude/skills/impeccable`). Keep them in sync with reality; don't let this file duplicate or drift from them.

## Structure

```
index.html                              # root contents page — lists every course
<course-slug>/index.html                # course contents page — lists every topic/lecture in that course
<course-slug>/<topic-slug>.html         # one lecture/topic note, self-contained
assets/site.css                         # shared color tokens, breadcrumb, contents-list, footer styles
```

One top-level folder per course (kebab-case, e.g. `supervised-learning/`). Each course folder is self-contained: its own `index.html`, its own `assets/` subfolder for images/PDFs if a lecture needs them. No per-semester nesting, no `docs/` subfolder — GitHub Pages serves straight from the repo root.

## Adding a new course

1. Create `<course-slug>/` with an `index.html` (copy an existing course index as a template: breadcrumb back to root, `<h1>`, one-paragraph description, a `.contents-list`).
2. Add one `<li>` to the root `index.html`'s `.contents-list` linking to `<course-slug>/index.html`.

## Adding a new lecture/topic to an existing course

1. Create `<course-slug>/<topic-slug>.html`.
2. Link `../assets/site.css` (plus Pico.css and KaTeX from CDN — see an existing page's `<head>` for the exact tags).
3. Breadcrumb at the top: `Course Notes › <Course Name> › <Topic Name>` — link the first two steps, leave the current page as plain text.
4. Footer at the bottom: a link back to the course index, consistent with other lecture pages.
5. Add one `<li>` to that course's `index.html` `.contents-list` linking to the new page.

## Design system (do not reinvent per page)

- **No build step, no framework.** Plain hand-written HTML/CSS/JS. Every external dependency loads via CDN (Pico.css, KaTeX so far).
- **Pico.css (classless)** is the base: write plain semantic HTML (`<article>`, `<h2>`, `<table>`) and let it handle typography/spacing/dark-mode. Don't fight it with custom class soup.
- **`assets/site.css`** holds everything meant to be shared: the `--hue-blue` / `--hue-green` / `--hue-teal` color tokens (plus their dark-mode variants), breadcrumb (`.crumb`), contents list (`.contents-list`), and page footer (`footer.page-footer`) styles. Reuse these classes rather than redefining similar CSS inline in a new page.
- **Color is functional, not decorative**, and kept soft ("UML-diagram" level, not highlighter-level): ~10% tint at rest, ~22% when active/selected, via `color-mix()` against `var(--pico-card-background-color)` — never a hue at full saturation as a fill. A hue is assigned to a specific variable/entity (e.g. X = blue, Y = green, their overlap/intersection = teal); a neutral slate tone is used when something spans more than one entity. See `DESIGN.md` for the full rationale and the rejected alternatives (warm/parchment, single-accent).
- **Dark/light** is automatic via `prefers-color-scheme`, never hardcoded. No manual toggle currently exists.
- **Math** renders with KaTeX (self-hosted via CDN, not MathJax) using `$...$` / `$$...$$` delimiters.
- **Navigation is currently just breadcrumb + footer back-links** — there is no persistent sidebar and no search yet. If a course grows large enough that this stops scaling, that's a real decision to make with the user first (see `_scratch-decisions.html` if it still exists — it has the fuller list of deferred site-wide decisions like search/Pagefind and sidebar nav), not something to silently add.

## Verification before calling UI work done

Use the impeccable skill's scripts, not ad hoc judgment:

```
.claude/skills/impeccable/scripts/impeccable shot <page.html>      # screenshot desktop + mobile
.claude/skills/impeccable/scripts/impeccable detect --json <page.html>  # mechanical design-quality check
```

Both should be clean (or any finding consciously accepted) before considering a page finished.
