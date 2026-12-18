# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Static HTML/CSS/JS, no build step, no framework. Hand-written per-lecture/topic HTML files. Pico.css (classless) via CDN for base typography/layout/dark-mode; KaTeX via CDN for math rendering. Deployed as a static site via GitHub Pages.

## Users

The repo owner: a Master's student at LMU, writing personal notes while taking graduate courses, with the notes made public so other students can benefit from them. Secondary audience: other students/peers browsing a specific course's notes for reference.

## Product Purpose

A personal, per-course study-notes site (`masters-course-notes`). Each course gets its own top-level section; each page covers one lecture/topic. Purpose is twofold: (1) help the author learn and later review material, and (2) make notes genuinely useful to other students who find the repo/site.

## Positioning

Not a commercial product — personal academic notes made public, not competing for attention; success is "a student trying to understand this topic finds this page clear."

## Operating Context

Authored by hand, one HTML file per lecture/topic, grouped under a top-level folder per course (e.g. `supervised-learning/`). Content is often math/formula-heavy (e.g. information theory) and benefits from diagrams that make formulaic relationships concrete rather than abstract. Deployed statically via GitHub Pages, no backend.

## Capabilities and Constraints

- No build tooling or framework — plain HTML/CSS/JS only, meant to be opened and edited directly.
- External libraries loaded via CDN only (confirmed so far: Pico.css, KaTeX).
- Cross-course site navigation/index conventions (sidebar vs flat index, search, overall folder scheme) are still an open decision pending the repo owner's answers on a separate decisions page — individual lecture pages should stay self-contained and not assume a specific nav chrome yet.
- Must read legibly in both light and dark mode (`prefers-color-scheme`).

## Evidence on Hand

First concrete content page in progress: "Information Theory" lecture note under course "Supervised Learning" — explains entropy/mutual-information formulas (H(X), H(Y), H(X,Y), H(X|Y), H(Y|X), I(X;Y)) through one shared two-circle information (Venn) diagram, reused and reinterpreted per formula rather than redrawn.

## Product Principles

- Plain, hand-editable HTML over tooling/frameworks — optimize for "open a file and edit it."
- One honest diagram reused and reinterpreted beats many redundant diagrams, when the underlying relationships are the same thing viewed differently.
- Legible in both light and dark mode by default.
- Read-mode surface (the visitor is here to understand something) — portfolio-quality polish, but clarity and restraint over decoration.

## Accessibility & Inclusion

No specific standard confirmed yet beyond ordinary web accessibility defaults.
