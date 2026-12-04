### Aditya Reddy Pullagurla

[decomposition.ai](https://decomposition.ai) · [ORCID 0009-0005-2870-4637](https://orcid.org/0009-0005-2870-4637) · [hello@decomposition.ai](mailto:hello@decomposition.ai)

Independent mathematics research at **[decomposition.ai](https://decomposition.ai)** across discrete and convex geometry, extremal combinatorics, finite and spectral geometry, algebraic complexity, quantum information, and formal verification. Every preprint is accompanied by standalone exact-arithmetic checkers or Lean 4 formalizations checkable from scratch.

---

#### Selected Research

| Area | Result | Links |
|---|---|---|
| Chromatic numbers | Upper bounds for $\chi(\mathbb{R}^n)$: $\chi(\mathbb{R}^5) \le 124$ (confirmed by Ivanov), $\chi(\mathbb{R}^6) \le 320$, $\chi(\mathbb{R}^7) \le 832$, $\chi(\mathbb{R}^{10}) \le 31{,}213$, and $\chi(\mathbb{R}^n) < 3^n$ ($n = 11\text{–}14$) | [paper](https://decomposition.ai/papers/chi-r10-31213/) · Under review at *Discrete & Computational Geometry* |
| Extremal combinatorics | Order-$7$ flag-algebra upper bound $\pi(K_5^{(4)}) < 0.69888$ (previous best: $751/1020 \approx 0.7363$, Sidorenko 2021) | [paper](https://decomposition.ai/papers/k5-4-turan-order7/) · [doi](https://doi.org/10.5281/zenodo.24832680) |
| Convex geometry (Lean 4) | Hadwiger's covering problem for centrally symmetric bodies: in $\mathbb{R}^3$, parallelepipeds need $c(K) = 8$ and every other body needs $c(K) \le 6$; in $\mathbb{R}^4$, $H_4^s \le 46$; explicit near-cube radius $1/(8n)$ | [3D](https://decomposition.ai/papers/three-pairs-symmetric-3d/) · [4D](https://decomposition.ai/papers/hadwiger-symmetric-4d-46/) · [near-cube](https://decomposition.ai/papers/hadwiger-near-cube-explicit/) |
| Constant width | Illumination and X-ray upper bounds: $I(K) = c(K) = 4$ in $\mathbb{R}^3$; $X(W) = 4,\; I(W) \le 8$ in $\mathbb{R}^4$; $X(W) \le 12,\; I(W) \le 24$ in $\mathbb{R}^5$ | [3D](https://decomposition.ai/papers/constant-width-3d-illumination/) · [4D](https://decomposition.ai/papers/constant-width-4d-xray-illumination/) · [5D](https://decomposition.ai/papers/constant-width-5d-illumination/) |
| Spectral geometry | Genus-$14$ Hurwitz surfaces in $\mathcal{T}_{14}$: $X^{(1)}$ is a strict local maximum of $\lambda_1$ ($m_1 = 12$) and $X^{(3)}$ is a saddle point ($m_1 = 7$) | [paper](https://decomposition.ai/papers/genus14-hurwitz-lambda1-dichotomy/) · [doi](https://doi.org/10.5281/zenodo.24834842) |
| Finite geometry & coding | Every $(q+1)$-arc in $\mathrm{PG}(p,q)$ is a normal rational curve for primes $p \ge 5$ and $q = p^h \ge 2p+3$ (extending $k \le p$ to $k \le p+1$ for $q = p^2$ and $q = 125$); Chowdhury's Conjecture 1.14 proved in characteristic $3$ | [paper](https://decomposition.ai/papers/segre-arcs-p-plus-1/) · [doi](https://doi.org/10.5281/zenodo.24834840) |
| Lattice coverings & Borsuk | Thinner lattice sphere coverings in dimensions $8\text{–}15$ with exact polar-polytope verification; explicit Borsuk bounds $b(6) \le 28$, $b(11\text{–}13) \le 551, 1105, 2137$ through $d = 24$ | [coverings](https://decomposition.ai/papers/lattice-coverings-11-15/) · [Borsuk](https://decomposition.ai/papers/borsuk-explicit-bounds/) |
| Algebraic complexity | Bilinear rank bounds over small finite fields ($\mu_2(8) \ge 22$, $\mu_4(5) = 11$, $\mu_5(6) = 13$, $R_{\mathbb{F}_3}(D_6) \ge 14$), twisted $7$-point convolution rank $14$ over $\mathbb{F}_5$ and $5$-adic rings, and Frobenius-invariant gap $25 > 23$ in $\mathbb{F}_{7^{10}}$ | [finite fields](https://decomposition.ai/papers/ff-ranks-small-extensions/) · [Frobenius](https://decomposition.ai/papers/frobenius-rank-f7-10/) |
| Quantum information & control | $36$-term product stabilizer decomposition of $|N\rangle^{\otimes 8}$ ($\gamma_N \le (1+\log_3 2)/4$), Rydberg CZ Pontryagin extremal $\Omega_0 T^* \in [7.611389105, 7.611389110]$, and Lean 4 no-go for $|\mathrm{AME}(4,3)\rangle$ on $K_4$ pair sources | [Norrell](https://decomposition.ai/papers/qutrit-norrell-stabilizer-rank/) · [Rydberg](https://decomposition.ai/papers/rydberg-cz-pontryagin-extremal/) · [AME(4,3)](https://github.com/barangaroo/photonic-ame43-k4-lean) |

Full archive of preprints, formal proofs, bounds tables, and verification scripts: **[decomposition.ai](https://decomposition.ai)**

#### Public Verification Repositories

- [**photonic-ame43-k4-lean**](https://github.com/barangaroo/photonic-ame43-k4-lean): Lean 4 formalization proving no ancilla-free photonic pair-source graph on $K_4$ produces $|\mathrm{AME}(4,3)\rangle$.
- [**openai-math-lean-replays**](https://github.com/barangaroo/openai-math-lean-replays): Clean-room Lean 4 replays with recorded toolchains, axioms, and build logs.
- **optimizationproblems**: Merged independent replay entries on [teorth/optimizationproblems](https://github.com/teorth/optimizationproblems) (`#394`, `#399`, `#407`).

#### Software

- [**Crosstabs**](https://www.crosstabs.com): Browser-based statistical crosstabulation for `.sav` files with significance tests, PowerPoint export, an [MCP server](https://www.crosstabs.com/mcp), and a [Codex plugin](https://github.com/barangaroo/crosstabs-codex-plugin).
- [**Displacement AI**](https://displacement.ai): Task-level observatory tracking AI automation and augmentation using O\*NET and BLS data.

<sub>Text and code in research preprints are produced with substantial help from AI systems; every published Lean proof builds without `sorry` under standard axioms, and computational results ship with standalone exact-arithmetic verifiers.</sub>
