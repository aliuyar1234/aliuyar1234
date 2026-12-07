# Ali Uyar

Principal AI Engineer in Vienna working on AI evaluation, alignment, security, mechanistic interpretability, and computer-assisted / machine-checked mathematics.

**[aliuyar.dev](https://aliuyar.dev/)** · **[Mathematics Archive](https://aliuyar.dev/math/)** · **[AI Research](https://aliuyar.dev/research/)** · **[Left to Solve](https://lefttosolve.com/a/aliuyar1234)** · **[contact@aliuyar.dev](mailto:contact@aliuyar.dev)**

---

### Selected Mathematical Results

| Problem | Result | Verification | Paper & DOI |
| :--- | :--- | :--- | :--- |
| Complex Grothendieck constant (Haagerup 1987) | `1.40095 < K_G(ℂ) < 1.4045024 < 1.4045759` | End-to-end Lean 4.34.0 disproof (`K_G(ℂ) ≤ 1.40457 < γ†⁻¹`, `leanchecker` exit 0, 1,361 modules) + exact Python/C++/GMP certs | [Paper](https://aliuyar.dev/math/haagerup-complex-grothendieck-disproof/) · [`10.5281/zenodo.24869134`](https://doi.org/10.5281/zenodo.24869134) |
| Erdős minimum modulus (1950, #2) | Every distinct covering system has `m ≤ 13,224` (pure Lean 4) | End-to-end pure Lean 4.34.0 (zero Mathlib, `leanchecker` exit 0, 12,392 modules; submitted to *JAR*) + v1 C++20 cert | [Paper](https://aliuyar.dev/math/covering-systems-minimum-modulus-13224/) · [`10.5281/zenodo.24908412`](https://doi.org/10.5281/zenodo.24908412) |
| Marton / PFR conjecture over `𝔽₂ⁿ` | Covering `C₁₈ ≤ 4.998086352 < 5` (`c_KL ≤ 3.998086352 < 4`) | End-to-end Lean 4.34.0 (covering `< 5` & `c_KL < 4`; `leanchecker` exit 0, 1,562 modules) | [Paper](https://aliuyar.dev/math/marton-pfr-exponent-below-5/) · [`10.5281/zenodo.24866019`](https://doi.org/10.5281/zenodo.24866019) |
| Erdős minimum overlap problem (1955, #36) | `μ ≥ 0.380635951724713` (continuous & all-`N` discrete) | End-to-end Lean 4.34.0 (`leanchecker` exit 0, 760 modules) | [Paper](https://aliuyar.dev/math/erdos-minimum-overlap-bound/) · [`10.5281/zenodo.24864869`](https://doi.org/10.5281/zenodo.24864869) |
| Edge Folkman number `F_e(3,3;4)` (#582) | `F_e(3,3;4) ≤ 652` (pure Lean 4; published prior 786, Dhir preprint 483) | End-to-end pure Lean 4.34.0 (zero Mathlib, `leanchecker` exit 0; v1 independently checked by EPAD #582) | [Paper](https://aliuyar.dev/math/edge-folkman-652/) · [`10.5281/zenodo.24887817`](https://doi.org/10.5281/zenodo.24887817) |
| Tuza's conjecture (1981) | `τ(G) ≤ 2.6999613 ν(G) < 2.70 ν(G)` | Exact integer Farkas certificate + written proofs | [Paper](https://aliuyar.dev/math/tuza-conjecture-below-27-10/) · [`10.5281/zenodo.24852117`](https://doi.org/10.5281/zenodo.24852117) |
| Vizing's conjecture (1963) | `γ(G □ H) ≥ 1397/2000 = 0.6985 γ(G)γ(H)` | Exact rational Farkas certificate (+ `≥ 7/10` packing regime) | [Paper](https://aliuyar.dev/math/vizing-conjecture-domination-product/) · [`10.5281/zenodo.24852112`](https://doi.org/10.5281/zenodo.24852112) |
| Ambidextrous moving sofa & Hadwiger `ℝ⁴` | `C₄₁b ≤ 413/250 = 1.652` · `H₄ ≤ 92` | End-to-end Lean 4.34.0 (`leanchecker` exit 0, standard axioms) | [Sofa](https://aliuyar.dev/math/ambidextrous-moving-sofa-1652/) · [Hadwiger](https://aliuyar.dev/math/hadwiger-illumination-dimensions-4-to-8/) |
| Intersecting Ryser (`r = 6`) & Caccetta–Häggkvist | `τ ≤ 5` at `r = 6` · `δ⁺ ≥ (1453/4292)n` | End-to-end Lean 4.34.0 (`leanchecker` exit 0, standard axioms) | [Ryser](https://aliuyar.dev/math/ryser-conjecture-intersecting/) · [C–H](https://aliuyar.dev/math/caccetta-haggkvist-all-orders/) |

---

### Core Repositories

- **[`verified-math-bounds`](https://github.com/aliuyar1234/verified-math-bounds)** — 27 original preprints across functional analysis, spectral PDEs, convex geometry, number theory, and graph theory (27 Zenodo DOIs, exact certificates, 3.25M lines of Lean 4 across 22 projects, incl. Track 160 shards on Releases).
- **[`verified-combinatorics`](https://github.com/aliuyar1234/verified-combinatorics)** — 18 original combinatorics manuscripts with Lean 4 formalizations and exact certificates (incl. `F_e(3,3;4) ≤ 652`, Ryser `r = 6`, Caccetta–Häggkvist, Turán `K₄⁽³⁾⁻`).
- **[`lean4-landmark-formalizations`](https://github.com/aliuyar1234/lean4-landmark-formalizations)** — 201 merged Lean 4 PRs in [Left to Solve’s open-math-agents](https://github.com/lefttosolve2/open-math-agents) (snapshot: 2026-12-06) (the earlier compendium covers 21 credited root problems, incl. Aharoni–Berger infinite Menger, Gromov's polynomial growth, and Guth–Katz distinct distances; [Compendium DOI `10.5281/zenodo.24765189`](https://doi.org/10.5281/zenodo.24765189)).

### AI Research

Empirical and systems work on LLM judge fidelity, step-level reasoning verification, counterfactual DPO against agent metric gaming, selective revocation after prompt injection, mechanistic interpretability control calibration, and multilingual transformer-to-fMRI alignment (94 listeners, 3 languages across XLM-R and NLLB-200) — full index, interactive figures, and PDFs at **[aliuyar.dev/research](https://aliuyar.dev/research/)**.
