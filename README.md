# Non-Existence of Uniform $S$-Pure-Injective Envelopes (Pandey & Pandey 2026, Problem 11.5, Lean 4)

[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25543368.svg)](https://doi.org/10.5281/zenodo.25543368)
[![Dependencies](https://img.shields.io/badge/Dependencies-Init--only-brightgreen.svg)](UspureInjectiveEnvelopes.lean)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science PR #4992](https://img.shields.io/badge/unsolved--science-PR%20%234992-purple.svg)](https://github.com/Okidoki9903/unsolved-science/pull/4992)

This repository contains a self-contained mathematical resolution and standalone pure Lean 4 (`v4.36.0`, `Init`-only) formalization of **Problem 11.5 (Part 1: Theory of $u$-$S$-Pure-Injective Modules and Existence of $u$-$S$-Pure-Injective Envelopes)** from:

> R. J. Pandey and A. K. Pandey, *Purity in Module Theory and Its Relatives: A Survey of Foundations, Recent Advances and Open Problems*, Scholars Journal of Physics, Mathematics and Statistics **13**(10) (2026), 331–349, DOI: [10.36347/sjpms.2026.v13i10.002](https://doi.org/10.36347/sjpms.2026.v13i10.002) (catalog ID `FORM-20821`).

## Problem Statement (Section 11, Problem 11.5, p. 344)

> **Problem 11.5 (A Spectrum for Uniform $S$-Purity).**
> Develop a theory of $u$-$S$-pure-injective modules. Do $u$-$S$-pure-injective envelopes exist? Is there a topological space whose closed subsets correspond to the classes closed under products, direct limits and $u$-$S$-pure submodules?

## Summary of Results

We resolve the first two parts of Problem 11.5 (the foundational theory of $u$-$S$-pure-injective modules and the direct question "Do $u$-$S$-pure-injective envelopes exist?") with a **negative answer**: **$u$-$S$-pure-injective envelopes (and even preenvelopes) do NOT exist in general**, even over the commutative Noetherian UFD $R = \mathbb{Z}[x]$ with the multiplicative subset $S = \{x^n : n \in \mathbb{N}\}$ of non-zero-divisors.

1. **Three-Way Equivalence (`usPureInjective_iff_pext_and_factors`)**: For any pure embedding $u : E \hookrightarrow PE$ into a pure-injective module $PE$, the pure-extension definition of $u$-$S$-pure-injectivity, the $`\operatorname{Pext}_R^1`$ annihilation definition, and the factorization of $`s \cdot \mathrm{id}_E`$ through $u$ (suggested in the Approach to Problem 11.5) are all equivalent.
2. **Closure & Dichotomy Theorems**:
   - Every pure-injective module and every $u$-$S$-torsion module is $u$-$S$-pure-injective.
   - The class of $u$-$S$-pure-injective modules is closed under direct summands and finite direct sums.
   - For a **fixed** $s \in S$, the class of $s$-pure-injective modules **is** closed under arbitrary direct products (`fixedSPureInjective_directProd`). In particular, whenever $S$ has a weakly absorbing element $`s_0 \in S`$ (every $s \in S$ divides $`s_0`$ in $R$), $u$-$S$-pure-injective modules are closed under arbitrary direct products (`usPureInjective_directProd_of_weaklyAbsorbing`).
3. **General Preenvelope Obstruction (`preenveloping_imp_closed_under_prod`)**: Any class $\mathcal{C}$ of $R$-modules closed under direct summands that is preenveloping must be closed under arbitrary direct products.
4. **Explicit Counterexample (`counterexample_prod_not_usPureInjective`, `not_preenveloping_usPureInjective`, `not_enveloping_usPureInjective`)**:
   - Over $R = \mathbb{Z}[x]$ with $S = \{x^n : n \in \mathbb{N}\}$, set $`E_n = (\mathbb{Z}[x]/(x^{n+1}))^{(\mathbb{N})}`$ for each $n \in \mathbb{N}$.
   - Each $`E_n`$ is $u$-$S$-torsion ($`x^{n+1} E_n = 0`$), hence $u$-$S$-pure-injective.
   - The canonical inclusion $`E_m \hookrightarrow (\mathbb{Z}[x]/(x^{m+1}))^{\mathbb{N}}`$ is Cohn-pure (`sumToProd_isPureMono`), yet $`x^m \cdot \mathrm{id}_{E_m}`$ does not extend to the product (proved via the $2$-adic element $`w_j = 2^j \cdot 1`$, leading to $2^M(1 + 2c) = 0$ in $\mathbb{Z}$).
   - Consequently $`P = \prod_{n \in \mathbb{N}} E_n`$ is not $u$-$S$-pure-injective, so the class of $u$-$S$-pure-injective $\mathbb{Z}[x]$-modules is neither preenveloping nor enveloping.
5. **Definition-Robustness (`not_enveloping_any_sandwiched_class`)**: The exact same counterexample rules out preenvelopes and envelopes for **any** summand-closed class $\mathcal{C}$ of $\mathbb{Z}[x]$-modules sandwiched between $u$-$S$-torsion modules and $u$-$S$-pure-injective modules (covering both the $\operatorname{Pext}^1$ definition and stronger $u$-$S$-pure-extension definitions).

The third part of Problem 11.5 (whether there exists a topological space whose closed subsets correspond to classes closed under products, direct limits, and $u$-$S$-pure submodules) remains open.

## Files

- `UspureInjectiveEnvelopes.lean`: Standalone pure Lean 4 (`v4.36.0`, `Init`-only, 1,165 lines) formalization with zero external imports, zero custom axioms, zero warnings, and zero errors.
- `lean-toolchain`: Pins `leanprover/lean4:v4.36.0`.
- `verify_all.py`: Portable Python 3 stdlib-only verification script.
- `REPORT.md`: Detailed technical report with theorem inventory, proof architecture, and verification results.
- `LICENSE`: MIT License.

## Verification

```bash
lean UspureInjectiveEnvelopes.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25543368](https://doi.org/10.5281/zenodo.25543368)
- **Concept DOI (all versions):** [10.5281/zenodo.25543367](https://doi.org/10.5281/zenodo.25543367)
- **Zenodo Record:** https://zenodo.org/record/25543368
