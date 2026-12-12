# Ali Uyar

Principal AI Engineer in Vienna working on AI evaluation, alignment, security, mechanistic interpretability, and machine-checked mathematics.

**[aliuyar.dev](https://aliuyar.dev/)** · **[AI Research](https://aliuyar.dev/research/)** · **[Mathematics](https://aliuyar.dev/math/)** · **[ORCID](https://orcid.org/0009-0005-7490-8446)** · **[contact@aliuyar.dev](mailto:contact@aliuyar.dev)**

---

### AI Research

Empirical and systems research asking whether claims about models hold up under harder tests ([full index & interactive plates](https://aliuyar.dev/research/)):

- **[Multilingual representations & fMRI](https://aliuyar.dev/research/language-neutral-or-language-specific/)** ([`10.5281/zenodo.19185476`](https://doi.org/10.5281/zenodo.19185476) · [Paper 2](https://aliuyar.dev/research/inside-the-multilingual-transformer/)) — Across `94` listeners in `3` languages (`XLM-R`, `NLLB-200`), the shared cross-lingual component predicts semantic regions better than language-specific residuals in `6/6` tests, sitting mainly on the attention side (`9/12` winning taps across ROIs, none FFN).
- **[Criterion fidelity in LLM judges](https://aliuyar.dev/research/criterion-fidelity-in-llm-judges/)** ([`10.5281/zenodo.19332782`](https://doi.org/10.5281/zenodo.19332782)) — On BioRubric, ordinary accuracy hides path dependence: `0.78` accuracy vs. `0.50` criterion fidelity (`Qwen2.5-14B-Instruct`) and `0.73` vs. `0.22` (`Llama-3.1-8B-Instruct`).
- **[Selective revocation and replay](https://aliuyar.dev/research/selective-revocation-and-replay/)** ([`10.5281/zenodo.18967060`](https://doi.org/10.5281/zenodo.18967060)) — Post-compromise recovery for persisted agent memory reaches `0` residual attack success and `0.75` retention on retrieval memory while cutting recovery cost from `17` to `9` extra LLM calls.

---

### Machine-Checked Mathematics

AI-assisted optimization and formalization pipelines directed by the author, checked with Lean 4.34.0 or 4.35.0 and its external kernel checker (`leanchecker`, standard axioms only) or standalone exact-arithmetic verifiers. All original preprints await independent peer review.

| Problem | Result | Verification | Paper & DOI |
| :--- | :--- | :--- | :--- |
| Three-dimensional Lieb–Thirring ratio | R₁,₃ < 1.129971171275825 for the full eigenvalue sum, about 2.142% below the Read–Schulz bound. | Analytical proof · [exact Python checks](https://github.com/aliuyar1234/verified-math-bounds/tree/main/173-lieb-thirring-3d-constant) · no Lean formalization | [Paper](https://aliuyar.dev/math/lieb-thirring-3d-constant-113/) · [`10.5281/zenodo.25121253`](https://doi.org/10.5281/zenodo.25121253) |
| Fourier entropy on product spaces | Weighted thresholds satisfy ℋ⁺ ≤ (35/4)(D − V) for all biases. Three families refute the spectral-superset endpoint bound. | Analytical proof · [exact Python checks](https://github.com/aliuyar1234/verified-math-bounds/tree/main/184-fourier-entropy-influence) · no Lean formalization | [Paper](https://aliuyar.dev/math/fourier-entropy-influence-product-spaces/) · [`10.5281/zenodo.25115632`](https://doi.org/10.5281/zenodo.25115632) |
| Total coloring of finite simple graphs | χ″(G) ≤ χ′(G) + 3 ≤ Δ(G) + 4 while keeping any proper vertex coloring from that palette | [Lean 4.35.0](https://github.com/aliuyar1234/verified-math-bounds/tree/main/164-total-coloring-delta-plus-four/lean) · `leanchecker` · standard axioms only | [Paper](https://aliuyar.dev/math/total-coloring-delta-plus-four-lean4/) · [`10.5281/zenodo.25112355`](https://doi.org/10.5281/zenodo.25112355) |
| Total coloring for large maximum degree | $\chi''(G)\le\Delta+3$ for $\Delta\ge 2^{10^{12}}$, saving one color over [Paper 1](https://doi.org/10.5281/zenodo.25112355) | Written proof · [exact Python checks](https://github.com/aliuyar1234/verified-math-bounds/tree/main/164-total-coloring-delta-plus-three) · no Lean formalization | [Paper 2](https://aliuyar.dev/math/total-coloring-delta-plus-three-large-degree/) · [`10.5281/zenodo.25112476`](https://doi.org/10.5281/zenodo.25112476) |
| Complex Grothendieck constant (Haagerup 1987) | `K_G(ℂ) ≤ 1.40457 < γ†⁻¹` · `1.40095 < K_G(ℂ) < 1.4045024` (prior `1.404899`, HJM 2026) | Lean 4.34.0 disproof (1,361 modules) + exact Python/C++17/GMP enclosure | [Paper](https://aliuyar.dev/math/haagerup-complex-grothendieck-disproof/) · [`10.5281/zenodo.24869134`](https://doi.org/10.5281/zenodo.24869134) |
| [Rota’s Basis Conjecture in Rank Five](https://aliuyar.dev/math/rota-basis-conjecture-rank-5/) | Five disjoint transversal bases in every rank-five matroid | Written proof and [19 main certificates](https://github.com/aliuyar1234/verified-math-bounds/releases/tag/rota-rank5-v1) · human review pending | [Paper](https://aliuyar.dev/math/rota-basis-conjecture-rank-5/) · [`10.5281/zenodo.25110577`](https://doi.org/10.5281/zenodo.25110577) |
| Fuglede’s conjecture on cyclic groups $\mathbb Z_{p^n m}$ and $\mathbb Z_{p^n q^a m}$ | Spectral ⇔ tile for one repeated prime and square-free coprime cofactor. For two repeated primes, tile ⇒ spectral always and the converse holds under explicit prime bounds. | Lean 4.34.0 · `leanchecker` · explicit common complements | [Paper](https://aliuyar.dev/math/fuglede-cyclic-groups-pnm-lean4/) · [`10.5281/zenodo.25109611`](https://doi.org/10.5281/zenodo.25109611) |
| Erdős covering-system minimum modulus (#2) | Tightens bound to `m ≤ 13,224` (Dai–Li–Li–Yi Nov. 2026: `13,999` theorem / `13,278` remark; Hough 2015: `10¹⁶`) | Pure core Lean 4.34.0 (zero Mathlib, 12,392 modules) · [EPAD #2](https://erdosproblemaday.com/problem/2) (statement & C++ boundary reproduced) | [Paper](https://aliuyar.dev/math/covering-systems-minimum-modulus-13224/) · [`10.5281/zenodo.24908412`](https://doi.org/10.5281/zenodo.24908412) |
| Marton / PFR conjecture over `𝔽₂ⁿ` | Covering `C₁₈ ≤ 4.998086352 < 5` (`c_KL < 4`; prior `5.2868`) | Lean 4.34.0 (1,562 modules) | [Paper](https://aliuyar.dev/math/marton-pfr-exponent-below-5/) · [`10.5281/zenodo.24866019`](https://doi.org/10.5281/zenodo.24866019) |
| Erdős minimum overlap problem (1955, #36) | `μ ≥ 0.380635951724713` (continuous & all finite `N`; best lower bound Dec. 5–7 until Samar's `0.38063623`; White 2022 `0.379005`) | Lean 4.34.0 (760 modules) · [EPAD #36](https://erdosproblemaday.com/day/36-minimum-overlap-reader-bound-checked-and-the-record-race) (statement & Python verifier reproduced) | [Paper](https://aliuyar.dev/math/erdos-minimum-overlap-bound/) · [`10.5281/zenodo.24864869`](https://doi.org/10.5281/zenodo.24864869) |

- **[Seven-Colorability of $K_7$-Minor-Free Graphs](https://aliuyar.dev/math/hadwiger-k7-minor-free-7-colorable/)** — Seven colors suffice conditional on the cited results, including Dvořák’s preprint. Six remain open. [GitHub · 471 exact inequalities](https://github.com/aliuyar1234/verified-math-bounds/tree/main/185-hadwiger-k7-minor) · [`10.5281/zenodo.25109654`](https://doi.org/10.5281/zenodo.25109654)

Additional Lean 4 proofs and exact certificates in the [mathematics archive](https://aliuyar.dev/math/) cover edge Folkman `Fₑ(3,3;4) ≤ 652` (first machine-checked bound below the published `786`, independently built and verified from source on [EPAD #582](https://erdosproblemaday.com/day/582-edge-folkman-number-at-most-483-three-new-bounds-checked); Dhir Nov. 2026 preprint reaches `483`), [Dudeney no-three-in-line](https://aliuyar.dev/math/dudeney-no-three-in-line-156308/) (`C₉₈ ≥ 1.56308`, [`10.5281/zenodo.25109236`](https://doi.org/10.5281/zenodo.25109236)), Tuza (`< 2.70`), Vizing (`≥ 0.6985`), the ambidextrous moving sofa (`≤ 1.652`), Hadwiger illumination (`H₄ ≤ 92`), and intersecting Ryser (`r = 6`).

### Core Repositories

- **[`verified-math-bounds`](https://github.com/aliuyar1234/verified-math-bounds)** — 35 original preprints across harmonic analysis, functional analysis, spectral PDEs, convex & discrete geometry, number theory, matroid theory, and graph theory (35 Zenodo DOIs, exact certificates, Lean 4 proofs, and covering-system and matroid certificates on Releases).
- **[`verified-combinatorics`](https://github.com/aliuyar1234/verified-combinatorics)** — 18 original combinatorics preprints with Lean 4 formalizations and exact certificates (incl. `Fₑ(3,3;4) ≤ 652`, Ryser `r = 6`, Caccetta–Häggkvist, Turán `K₄⁽³⁾⁻`).
- **[`lean4-landmark-formalizations`](https://github.com/aliuyar1234/lean4-landmark-formalizations)** — Direct Lean 4 proofs of published theorems (incl. Aharoni–Berger infinite Menger, Gromov's polynomial growth, and Guth–Katz distinct distances) formalized against external `FormalConjectures` statements ([Compendium DOI `10.5281/zenodo.24765189`](https://doi.org/10.5281/zenodo.24765189); independent CI archive on [Left to Solve](https://lefttosolve.com/a/aliuyar1234)).
