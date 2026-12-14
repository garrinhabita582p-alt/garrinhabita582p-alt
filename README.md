### Notes & Formal Verification

Exploring AI-assisted formal theorem proving (`Lean 4.36.0` + `Mathlib` + agentic proof workflows), where every proof is machine-checked against the standard Lean kernel axioms (`propext`, `Quot.sound`, `Classical.choice`).

#### Verified Upstream Contributions — [CGandGameEngineLearner/goldbach-proofs](https://github.com/CGandGameEngineLearner/goldbach-proofs)

Authoritatively verified via clean-room `Leck` kernel replay and merged into `main` (Strong Goldbach & Quadratic Primes tracks; see also catalogue statement review [PR #8823](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/8823)):

| Module | Mathematical Summary | Upstream Commit |
| :--- | :--- | :--- |
| `Conjectures.Goldbach.Ogp12FiPrimes` | Level-of-distribution asymptotic main theorem ($\theta < 1/8$, divisor weights $d(q)^C$, arbitrary $(\log X)^{-J}$ saving) for primes $p = u^2 + v^2$ with prime $u$ in arithmetic progressions (8-file modular proof, 3,049 lines; Jacobi two-square deduplication, 2D Tonelli/Fubini & radial Abel summation) | [`0fc613eafe`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/0fc613eafec7b9e2e3ea6c816b21283373710a93) · [#10851](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10851) |
| `Conjectures.Goldbach.Ms06ShortScaleGramDualityAndPerronFordKernel` | Discrete Halász–Montgomery / Schur dual second-moment Gram bound over separated frequencies & three-regime short-scale ($W \in [\tfrac{1}{2}\exp(L^{0.98}), 2x]$) Perron–Ford oscillatory kernel decay | [`2b4c317f52`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/2b4c317f52a6968155fb40641fffde6ccd2e6380) · [#10611](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10611) |
| `Conjectures.QuadraticPrimes.FiConicOperatorSpectralNorm` | Exact $\mathbb{F}_p^2$ circle-intersection counts across all configurations, explicit $(10 + A + B)\,p^{-1/8}$ conic averaging operator $L^2$ spectral-norm bound, and $k$-fold tensor-product error propagation | [`6191ea0444`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/6191ea04443391cd18ad3a70b34e255c20c69a07) · [#10576](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10576) |
| `Conjectures.Goldbach.Ms04GaussianUnitCompatibilityAndModpConic` | Twisted fourth-root-of-unity sums, exact $\mathbb{F}_p^2$ conic point count $v^2 = u(u + 1)$ ($p - 1$ points), and $\zeta^2 = -1$ square compatibility for $p \equiv 1 \pmod 8$ | [`cc32a180e1`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/cc32a180e1a15462c8c451db2add245708bec025) · [#10600](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/10600) |
| `Conjectures.Goldbach.R32SumfreeMax15` | Maximal sum-free subset cardinality $\mu(\mathbb{Z}/15\mathbb{Z}) = 6$ and explicit extremal characterization via Chinese Remainder fiber decomposition | [`fe3bdf19af`](https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/fe3bdf19af09eab755cc40038ca9000154584b04) · [#8907](https://github.com/CGandGameEngineLearner/goldbach-proofs/pull/8907) |

#### Reproducible Archive

- **[lean4-number-theory-proofs](https://github.com/garrinhabita582p-alt/lean4-number-theory-proofs)** — Standalone `Lean 4.36.0` package (`lake build`) containing pure-`Mathlib` formalizations together with verbatim multi-module Goldbach proof archives.
