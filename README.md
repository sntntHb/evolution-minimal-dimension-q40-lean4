[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25550970.svg)](https://doi.org/10.5281/zenodo.25550970)
# FORM-20857 — Question 40 (`q:mindim`): Minimal Dimension of Evolution Algebras vs. Minimal Graph Vertex Count

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue.svg)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science](https://img.shields.io/badge/unsolved--science-FORM--20857%20PR%20%235037-informational.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5037)

Complete formal resolution in standalone pure Lean 4 (`leanprover/lean4:v4.36.0`, `Init`-only, zero external imports, zero custom axioms) of **Question 40 (`q:mindim`)** from I. Kaygorodov, C. Martín González, and A. Viruel, *"Evolution algebras: a survey of results and a list of open problems"* (`arXiv:2610.22248`, October 2026).

## Problem Statement

> **Question 40 [Minimal dimension]** (`q:mindim`): For a finite group $`G`$ and a field $`K`$, let $`\mu_K(G)`$ be the minimal dimension of an evolution $`K`$-algebra with automorphism group $`G`$. Estimate $`\mu_K(G)`$ and compare it with the minimal number of vertices $`\alpha(G)`$ of a graph with automorphism group $`G`$.

## Summary of Main Results

1. **Sharp upper bound halving the survey's $`2m`$ bound (`large_field_digraph_realization`):** For every finite group $`G`$ and every field $`K`$ with $`|K| \ge \alpha_{\mathrm{dir}}(G) + 2`$ (in particular, every infinite field $`K`$ and every finite field with $`|K| \ge \alpha(G) + 2`$),
   $$`\mu_K(G) \le \mu_K^{\mathrm{perf}}(G) \le \alpha_{\mathrm{dir}}(G) \le \alpha(G).`$$
2. **Universal $`2m`$ upper bound over all fields without strong connectivity (`all_fields_double_digraph_realization`):** For every field $`K`$ (including $`\mathbb{F}_2`$) and every finite group $`G`$,
   $$`\mu_K(G) \le \mu_K^{\mathrm{perf}}(G) \le 2\,\alpha_{\mathrm{dir}}(G) \le 2\,\alpha(G).`$$
3. **Exact classification of dimension 1 (`dim_one_classification`):** $`\mu_K(G) = 1`$ if and only if $`G = \{1\}`$ or ($`K`$ is finite and $`G \cong K^\times`$).
4. **Universal perfect-algebra order bound (`perfect_diag_card_bound`, `perfect_aut_card_bound`):** For every field $`K`$ and every perfect $`n`$-dimensional evolution $`K`$-algebra $`A`$ ($`n \ge 1`$), $`|\mathbf{D}_K(A)| \le 2^n - 1`$ and $`|\operatorname{Aut}_K(A)| \le (2^n - 1)\,n!`$.
5. **Ordered-field lower bound (`ordered_field_perfect_diag_trivial`, `ordered_field_perfect_perm_embed`):** Over any ordered field $`K`$ (such as $`\mathbb{Q}`$ or $`\mathbb{R}`$), every perfect evolution $`K`$-algebra has trivial diagonal automorphism group $`\mathbf{D}_K(A) = \{1\}`$, so $`\operatorname{Aut}_K(A) \hookrightarrow S_n`$ and $`\mu_K^{\mathrm{perf}}(G) \ge \delta(G)`$ (the minimal faithful permutation degree of $`G`$).
6. **Finite-field quadratic-log bound, sharpness, and unbounded separation (`zero_alg_gl_realization`, `finite_field_aut_card_bound`, `finite_field_gl_lower_card`, `gl_factorial_unbounded_ratio`):** Over every finite field $`\mathbb{F}_q`$, $`|G| \le q^{\mu_{\mathbb{F}_q}(G)^2}`$, which is sharp up to a constant factor on $`G = \mathrm{GL}_n(\mathbb{F}_q)`$ (realized by the $`n`$-dimensional zero-product evolution algebra), and yields $`\sup_G \alpha(G)/\mu_{\mathbb{F}_q}(G) = \infty`$.
7. **Factor-of-2 separation over ordered fields and $`\mathbb{F}_2`$ (`undirected_graph_Zp_lower_bound`, `cyclic_evo_ordered_iso_Zp`, `cyclic_evo_F2_iso_Zp`):** For every odd prime $`p \ge 3`$, $`\alpha(\mathbb{Z}_p) \ge 2p`$, whereas $`\mu_K(\mathbb{Z}_p) \le p \le \frac{1}{2}\alpha(\mathbb{Z}_p)`$ (with exact equality $`\mu_K^{\mathrm{perf}}(\mathbb{Z}_p) = p`$ over every ordered field $`K`$).
8. **Unconditional unbounded separation over algebraically closed fields of any characteristic (`cyclic_evo_root_of_unity_order`, `mersenne_prime_divisor_ge`, `perm_order_ge_prime_power_sum`, `mersenne_prime_exponential_separation`, `mersenne_perm_unbounded_ratio`):** Over any field $`K`$ containing primitive $`(2^p - 1)`$-th roots of unity (including $`\mathbb{C}`$ and $`\overline{\mathbb{F}_2}`$), the $`p`$-dimensional cyclic algebra $`C_p`$ has an automorphism of order $`2^p - 1`$, forcing $`\sup_G \alpha(G)/\mu_K(G) = \infty`$ unconditionally (and exponential separation $`\alpha(G_p) \ge 2^p - 1 \ge 2^{\mu_K(G_p)} - 1`$ whenever $`2^p - 1`$ is a Mersenne prime).

## Verification

Run the standalone verification script (requires Python 3 stdlib and Lean 4 `v4.36.0`):

```bash
python verify_all.py
```

## Files

- `MinimalDimension.lean` — Complete self-contained Lean 4 (`Init`-only) formalization and axiom audit.
- `verify_all.py` — Independent computational checks, hygiene audit, and Lean 4 compilation/axiom verifier.
- `lean-toolchain` — Pins `leanprover/lean4:v4.36.0`.
- `REPORT.md` — Detailed technical report and theorem-by-theorem mapping.
- `README.md` — This file.

## Citation & Permanent Archive
- **Zenodo Version DOI (`v1.0.0`):** [`10.5281/zenodo.25550970`](https://doi.org/10.5281/zenodo.25550970)
- **Zenodo Concept DOI (all versions):** [`10.5281/zenodo.25550969`](https://doi.org/10.5281/zenodo.25550969)
