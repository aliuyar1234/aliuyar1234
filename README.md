# Ali Uyar

Principal AI Engineer in Vienna working on AI evaluation, alignment, security, mechanistic interpretability, and machine-checked mathematics.

**[aliuyar.dev](https://aliuyar.dev/)** · **[AI Research](https://aliuyar.dev/research/)** · **[Mathematics](https://aliuyar.dev/math/)** · **[contact@aliuyar.dev](mailto:contact@aliuyar.dev)**

---

### AI Research

Empirical and systems work asking whether claims about models hold up under harder tests ([full index & interactive plates](https://aliuyar.dev/research/)):

- **Multilingual representations & fMRI** — Across 94 listeners in English, French, and Chinese (XLM-R, NLLB-200), the shared cross-lingual component predicts semantic cortex better than language-specific residuals in 6/6 tests, carried predominantly by attention states.
- **Evaluation & step verification** — Criterion-fidelity checks for LLM judges, step-level vs. outcome-level hidden-state verifiers, and evidence-sufficiency probes.
- **Agent safety, memory & interpretability** — First-unsafe-step counterfactual DPO against metric gaming, selective revocation and replay after prompt injection, and matched-control calibration for mechanistic interpretability claims.

---

### Machine-Checked Mathematics

Proofs and certificates are built with AI-assisted optimization and formalization pipelines directed by the author and verified by Lean 4.34.0 + `leanchecker` (standard axioms only) or standalone exact-arithmetic scripts.

| Problem | Result | Verification | Paper & DOI |
| :--- | :--- | :--- | :--- |
| Complex Grothendieck constant (Haagerup 1987) | `K_G(ℂ) ≤ 1.40457 < γ†⁻¹` · `1.40095 < K_G(ℂ) < 1.4045024` | Lean 4.34.0 disproof (1,361 modules) + exact Python/C++17/GMP enclosure | [Paper](https://aliuyar.dev/math/haagerup-complex-grothendieck-disproof/) · [`10.5281/zenodo.24869134`](https://doi.org/10.5281/zenodo.24869134) |
| Erdős covering-system minimum modulus (#2; Hough 2015) | Tightens bound to `m ≤ 13,224` | Pure core Lean 4.34.0 (zero Mathlib, 12,392 modules) | [Paper](https://aliuyar.dev/math/covering-systems-minimum-modulus-13224/) · [`10.5281/zenodo.24908412`](https://doi.org/10.5281/zenodo.24908412) |
| Marton / PFR conjecture over `𝔽₂ⁿ` | Covering `C₁₈ ≤ 4.998086352 < 5` (`c_KL < 4`) | Lean 4.34.0 (1,562 modules) | [Paper](https://aliuyar.dev/math/marton-pfr-exponent-below-5/) · [`10.5281/zenodo.24866019`](https://doi.org/10.5281/zenodo.24866019) |
| Erdős minimum overlap problem (1955, #36) | `μ ≥ 0.380635951724713` (continuous & all finite `N`) | Lean 4.34.0 (760 modules) | [Paper](https://aliuyar.dev/math/erdos-minimum-overlap-bound/) · [`10.5281/zenodo.24864869`](https://doi.org/10.5281/zenodo.24864869) |
| Edge Folkman number `Fₑ(3,3;4)` (#582) | `Fₑ(3,3;4) ≤ 652` (first machine-checked bound below published 786; Dhir preprint 483) | Pure core Lean 4.34.0 (zero Mathlib, 456 modules; v1 cert checked on EPAD #582) | [Paper](https://aliuyar.dev/math/edge-folkman-652/) · [`10.5281/zenodo.24887817`](https://doi.org/10.5281/zenodo.24887817) |
| Tuza (1981) & Vizing (1963) | `τ(G) < 2.70 ν(G)` · `γ(G □ H) ≥ 0.6985 γ(G)γ(H)` | Exact integer / rational Farkas certificates + written proofs | [Tuza](https://aliuyar.dev/math/tuza-conjecture-below-27-10/) · [Vizing](https://aliuyar.dev/math/vizing-conjecture-domination-product/) |
| Ambidextrous moving sofa & Hadwiger `ℝ⁴` | `C₄₁b ≤ 1.652` · `H₄ ≤ 92` | Lean 4.34.0 | [Sofa](https://aliuyar.dev/math/ambidextrous-moving-sofa-1652/) · [Hadwiger](https://aliuyar.dev/math/hadwiger-illumination-dimensions-4-to-8/) |
| Intersecting Ryser (`r = 6`) & Caccetta–Häggkvist | `τ ≤ 5` at `r = 6` · `δ⁺ ≥ (1453/4292)n` | Lean 4.34.0 | [Ryser](https://aliuyar.dev/math/ryser-conjecture-intersecting/) · [C–H](https://aliuyar.dev/math/caccetta-haggkvist-all-orders/) |

### Core Repositories

- **[`verified-math-bounds`](https://github.com/aliuyar1234/verified-math-bounds)** — 27 original preprints across functional analysis, spectral PDEs, convex geometry, number theory, and graph theory (27 Zenodo DOIs, exact certificates, Lean 4 proofs, and covering-system certificate archives on Releases).
- **[`verified-combinatorics`](https://github.com/aliuyar1234/verified-combinatorics)** — 18 original combinatorics preprints with Lean 4 formalizations and exact certificates (incl. `Fₑ(3,3;4) ≤ 652`, Ryser `r = 6`, Caccetta–Häggkvist, Turán `K₄⁽³⁾⁻`).
- **[`lean4-landmark-formalizations`](https://github.com/aliuyar1234/lean4-landmark-formalizations)** — Direct Lean 4 proofs of published theorems (incl. Aharoni–Berger infinite Menger, Gromov's polynomial growth, and Guth–Katz distinct distances) formalized against external `FormalConjectures` statements ([Compendium DOI `10.5281/zenodo.24765189`](https://doi.org/10.5281/zenodo.24765189); independent CI archive on [Left to Solve](https://lefttosolve.com/a/aliuyar1234)).
