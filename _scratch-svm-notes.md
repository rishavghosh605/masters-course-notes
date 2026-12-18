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

## To do later

- Write this up as a proper section/page under Support Vector Machines — probably before the
  slack-variables section already in `svm.html` (motivation for soft margin comes first,
  logically), covering: hard margin recap, soft margin + slack as constraint relaxation, the
  hinge-loss reformulation, support-vector characterization in both cases, and the primal -> dual
  derivation via Lagrange multipliers (stationarity conditions, parameter count `p` vs `n`).
- Resolve the two open questions above (slack-variable cost reasoning, 3-SVs-in-2D claim) before
  publishing anything based on them.
