# SVM scratch notes (hard ↔ soft margin, dual)

Raw ideas dumped during a conversation, not yet written up as a real page section.
To be turned into proper `supervised-learning/svm.html` content later (or a new page,
e.g. "hard margin & the dual") — don't publish this file as-is.

## Hard margin → soft margin

- Soft margin relaxes the hard-margin constraint by introducing a slack variable per point:
  `y_i (w^T x_i + b) >= 1` becomes `y_i (w^T x_i + b) >= 1 - xi_i`, `xi_i >= 0`.
- Open question / to verify: why can't `xi_i` just be chosen freely (e.g. made huge) to satisfy
  the constraint trivially? Working theory: it's only safe because the objective also adds a
  cost `C * sum_i xi_i` for using slack — the constraint alone doesn't pin `xi_i` down, the cost
  term is what keeps it from being abused. Confirm this reasoning before writing it up.

## Soft margin → hard margin (the reverse direction)

- Pushing `C -> infinity` should recover the hard-margin solution: violations become infinitely
  expensive, so the optimizer is forced back to `xi_i = 0` for all `i`. Hard margin = the
  `C -> infinity` limit of soft margin. (Sanity-check this claim with the actual KKT conditions
  before writing it up as fact.)

## Collapsing the two soft-margin constraints into one: hinge loss

- Soft margin's two constraints (`y_i f(x_i) >= 1 - xi_i` and `xi_i >= 0`) together are
  equivalent to one equality: `xi_i = max(0, 1 - y_i f(x_i))` — exactly the hinge loss.
- Substituting this back removes the constraints entirely, turning the constrained minimization
  into an unconstrained one:
  `min_w  1/2 ||w||^2 + C * sum_i max(0, 1 - y_i f(x_i))`.
- This now has the shape of regularized empirical risk minimization (loss term + regularization
  term) instead of a constrained QP — one minimization problem instead of a minimization problem
  with constraints.

## Support vectors: hard vs soft

- Hard margin: SVs are exactly the points lying ON the margin hyperplane.
- Open question: why do we need (at least) 3 support vectors in the 2D case for hard margin?
  Possibly a general "need >= d+1 SVs in d dimensions to pin down the max-margin hyperplane"
  result — not derived yet, need to check this properly.
- Soft margin: points that lie *inside* the margin (`xi_i > 0`) are also support vectors, not
  just points exactly on the margin boundary.

## Primal -> dual (both hard and soft margin)

- Both derived via Lagrange multipliers: form the Lagrangian, then use the stationarity
  conditions (`dL/dw = 0`, `dL/db = 0`, and `dL/dxi = 0` for the soft-margin case) to eliminate
  the primal variables and get the dual.
- Important parameter-count point: the hard-margin primal has `p` parameters (`w` in `R^p`, the
  feature-space dimension), while the dual has `n` parameters (one Lagrange multiplier `alpha_i`
  per training point, `i = 1..n`). This matters a lot when `p` is large (e.g. after a kernel
  feature map), since the dual's size depends only on `n`, not `p`.

## Whiteboard: the full flow (from a photographed board, 2026-12-18)

Five boxes, left to right / top to bottom:

```
Primal Hard margin --[C -> inf, introduce slack]--> Primal Soft margin --[xi^(i)=max(0,1-y^(i)f(x^(i)))]--> Soft ERM  (lambda = 1/C)
      |  dualization / Lagrange multipliers              |  dualization / Lagrange multipliers
      v                                                   v
   Dual Hard  -------------------------------------->  Dual Soft   (same dual objective, + box constraint 0<=alpha_i<=C)
```

- **Primal Hard margin:** `argmin_{theta,theta0} ||theta||^2` s.t. `y^(i) f(x^(i)) >= 1  for all i`. SV -> lies on the margin hyperplane.
- **Primal Soft margin:** `argmin_{theta,theta0} ||theta||^2 + C * sum_i xi^(i)` s.t. `y^(i) f(x^(i)) >= 1 - xi^(i)`, `xi^(i) >= 0`, for all i.
- **Soft ERM:** `argmin_{theta,theta0,lambda} ||theta||^2 + C * sum_i L_hinge(y^(i), f(x^(i)))`, with `lambda = 1/C` (the hinge-loss-as-regularized-risk form from the section above).

## Dual hard margin

- `argmax_{alpha in R^n}  sum_i alpha_i - 1/2 sum_i sum_j alpha_i alpha_j y^(i) y^(j) <x^(i), x^(j)>`
- s.t. `sum_i alpha_i y^(i) = 0`, `alpha_i >= 0` for all i.
- Recovery: `theta_hat = sum_i alpha_hat_i y^(i) x^(i)` (theta0_hat recovered separately, from any SV).
- SV check is just reading off alpha: `alpha_hat_i > 0 -> SV`, `alpha_hat_i = 0 -> non-SV`.
- Why this works: a Lagrange multiplier `alpha_i > 0` means the corresponding constraint is
  *active* — alpha > 0 marks the "active" data points, which are exactly the SVs here. In the
  hard-margin case there are no margin violations, so every SV found this way really does sit
  exactly on the margin hyperplane.

## Dual soft margin

- Same dual objective as dual hard margin, but `alpha_i` gets a new box constraint:
  `0 <= alpha_i <= C` for all i (instead of just `alpha_i >= 0`). That's the entire change going
  from dual hard to dual soft.
- Now there *are* margin violators, so the three-way split below replaces the simple
  SV/non-SV check from the hard case.

## KKT-style classification of points (dual soft margin)

Three cases, by alpha value — kept to the point (per request: terms + a short explanation each):

| alpha_i      | status          | slack        | margin (`y f(x)`) |
|--------------|-----------------|--------------|--------------------|
| `= 0`        | non-SV          | `xi^(i) = 0` | `>= 1` |
| `0 < . < C`  | SV, on margin   | `xi^(i) = 0` | `= 1` |
| `= C`        | SV, violator    | `xi^(i) >= 0`| `<= 1` |

- Subtlety (true in primal and dual, not just soft margin): lying exactly on the margin
  (`y f(x) = 1`) does not by itself force a point to be a SV — many points can sit on the margin
  without being support vectors. Being a SV is about `alpha_i > 0` (dual) / the constraint
  actually binding with a nonzero multiplier, not just geometric position.

## Geometric intuition: slack value along the margin axis

Walking a point from the correct-side margin toward and past the decision boundary (for either
class, `+` or `-`):

- On its own margin (`y f(x) = 1`): `xi = 0`.
- On the decision boundary (`y f(x) = 0`): `xi = 1`.
- One full margin-width past the boundary, on the wrong side (`y f(x) = -1`): `xi = 2`.

(`xi = 1 - y f(x)`, clipped at 0 — these are just that formula evaluated at `y f(x) = 1, 0, -1`.)

## To do later

- Write this up as a proper section/page under Support Vector Machines — probably before the
  slack-variables section already in `svm.html` (motivation for soft margin comes first,
  logically), covering: hard margin recap, soft margin + slack as constraint relaxation, the
  hinge-loss reformulation, support-vector characterization in both cases, and the primal -> dual
  derivation via Lagrange multipliers (stationarity conditions, parameter count `p` vs `n`,
  dual hard vs dual soft, the alpha-based SV classification table).
- Resolve the open questions above (slack-variable cost reasoning, 3-SVs-in-2D claim) before
  publishing anything based on them.
- Also build a "big picture" overview for SVM, same treatment as
  `supervised-learning/information-theory-map.html` (a node/edge concept map, plain HTML divs
  over a lines-only SVG, not `foreignObject` — see DESIGN.md for why). Nodes: Primal Hard margin,
  Primal Soft margin, Soft ERM, Dual Hard, Dual Soft — same five boxes as the whiteboard diagram
  above, edges labeled with the transition formulas (`C -> inf` / introduce slack, the hinge-loss
  substitution, dualization via Lagrange multipliers, the `0 <= alpha <= C` box constraint). This
  is meant to work the same way the information-theory map does: one diagram that "completely
  encapsulates" the hard/soft/dual relationships for a quick refresher.
