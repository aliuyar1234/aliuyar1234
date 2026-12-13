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

These AI-assisted preprints await independent human peer review.

| Paper | Result | Source |
| :--- | :--- | :--- |
| [Haagerup’s complex Grothendieck conjecture](https://aliuyar.dev/math/haagerup-complex-grothendieck-disproof/) | The bound K<sub>G</sub>(ℂ) ≤ 1.40457 refutes the proposed equality. | [Lean 4](https://github.com/aliuyar1234/verified-math-bounds/tree/main/142-complex-grothendieck/lean) |
| [Total coloring](https://aliuyar.dev/math/total-coloring-delta-plus-four-lean4/) | Every finite simple graph admits a total coloring with Δ + 4 colors. | [Lean 4](https://github.com/aliuyar1234/total-coloring-delta-plus-four-lean4) |
| [Rota’s basis conjecture in rank five](https://aliuyar.dev/math/rota-basis-conjecture-rank-5/) | Reorder any five bases so every column is a basis. | [Lean 4](https://github.com/aliuyar1234/verified-math-bounds/tree/main/189-rota-basis-conjecture/lean) |
| [Fuglede’s conjecture on $\mathbb{Z}_{p^n m}$](https://aliuyar.dev/math/fuglede-cyclic-groups-pnm-lean4/) | For square-free m coprime to p, a nonempty set is spectral exactly when it tiles. | [Lean 4](https://github.com/aliuyar1234/fuglede-cyclic-pnm-lean4) |
| [Herzog–Schönheim](https://aliuyar.dev/math/herzog-schonheim-five-primes/) | If the group order has at most five distinct prime divisors, every nontrivial coset partition has a repeated index (CFSG-free). | [Lean 4](https://github.com/aliuyar1234/herzog-schonheim-five-primes-lean4) |

The [full mathematics archive](https://aliuyar.dev/math/) includes papers, DOIs and the scope of each verification.

### Core Repositories

- [verified-math-bounds](https://github.com/aliuyar1234/verified-math-bounds) — Preprints, Lean proofs and exact arithmetic certificates.
- [verified-combinatorics](https://github.com/aliuyar1234/verified-combinatorics) — Combinatorics papers, formal proofs and computational checks.
- [lean4-landmark-formalizations](https://github.com/aliuyar1234/lean4-landmark-formalizations) — Lean formalizations of published theorems checked against external statements on [Left to Solve](https://lefttosolve.com/a/aliuyar1234).
