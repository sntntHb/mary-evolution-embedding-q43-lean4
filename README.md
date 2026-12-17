# Complete Resolution of the $m$-ary Evolution Algebra Embedding Problem

[![Verify Lean 4](https://github.com/sntntHb/mary-evolution-embedding-q43-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/mary-evolution-embedding-q43-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25311530.svg)](https://doi.org/10.5281/zenodo.25311530)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234983-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4983)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Standalone Lean 4 (`v4.36.0`, `Init`-only, zero external imports) formalization and independent Python verification resolving the embedding question for finite-dimensional commutative $m$-ary algebras into $m$-ary evolution algebras:

- **Question 43 (first part, `q:mary`)** of I. Kaygorodov, C. Martín González, and A. Viruel, *"Evolution algebras: a survey of results and a list of open problems"*, `arXiv:2610.22248` (October 2026);
- **Question 4.7** of C. Costoya, A. Fernández Ouaridi, and A. Viruel, *"Commutative algebras are ideals of evolution algebras"*, `arXiv:2609.32784` (September 2026).

## Main Mathematical Result

Let $K$ be an arbitrary field (of arbitrary characteristic), $`m \ge 2`$, and $`n \ge 1`$.

Contrary to the expectation in `arXiv:2609.32784` that the answer is affirmative over all fields (or obstructed by small characteristic $`\operatorname{char} K \le m`$), the characteristic is **completely irrelevant**. The exact sharp obstruction is **field cardinality**:

- **Theorem 1 (`mary_ideal_embedding`) — Universal Ideal Embedding for $`|K| \ge m`$:**
  If $`|K| \ge m`$ (in particular, if $K$ is infinite of any characteristic, or finite of order $`q \ge m`$), then every $n$-dimensional commutative $m$-ary $K$-algebra $A$ embeds as an ideal into a finite-dimensional $m$-ary evolution $K$-algebra $E$ of dimension $`\binom{n + m - 1}{m}`$, with $`E^{[m]} \subseteq \iota(A)`$.
- **Corollary (`binary_ideal_embedding_all_fields`):**
  For $m = 2$, every field satisfies $`|K| \ge 2`$, recovering the binary embedding theorem with dimension bound $`\binom{n + 1}{2} = n(n + 1)/2`$ over every field, including characteristic $2$.
- **Theorem 2 (`mary_evo_universal_identity`) — Universal Identity for $|K| = q < m$:**
  If $K$ is a finite field of cardinality $q < m$, then every $m$-ary evolution $K$-algebra $E$ (of arbitrary finite or infinite dimension) satisfies
  $$\mu_E(\underbrace{x, \dots, x}_{q}, \underbrace{y, \dots, y}_{m - q}) = \mu_E(x, \underbrace{y, \dots, y}_{m - 1})$$
  for all $`x, y \in E`$.
- **Theorem 3 (`mary_nonembeddable_counterexample`) — Sharp Non-Embeddability:**
  If $|K| = q < m$ and $`n \ge 2`$, there is an explicit $n$-dimensional commutative $m$-ary $K$-algebra violating this identity, which embeds into no $m$-ary evolution $K$-algebra of any (finite or infinite) dimension.
- **Theorems 4a & 4b (`mary_embedding_iff`, `mary_embedding_arb_iff`) — Exact Dichotomy:**
  For $`m \ge 2`$ and $`n \ge 2`$, every $n$-dimensional commutative $m$-ary $K$-algebra embeds into an $m$-ary evolution $K$-algebra (finite-dimensional as an ideal, or arbitrary-dimensional) if and only if $`|K| \ge m`$.
- **Theorem 5 (`mary_dim_one_always_embeds`) — Dimension-1 Edge Case:**
  For $n = 1$, every $1$-dimensional commutative $m$-ary $K$-algebra is already a $1$-dimensional $m$-ary evolution algebra.

*Note on scope:* Question 43 of `arXiv:2610.22248` also asks an open-ended follow-up ("Which results on graphs, automorphism group schemes and universality extend?"), which remains a broader research program beyond the concrete embedding question resolved here.

## Files

- `MAryEvolutionEmbedding.lean` — complete standalone Lean 4 (`v4.36.0`, `Init`-only) formalization (3,500 lines, zero custom axioms, zero warnings).
- `lean-toolchain` — pins `leanprover/lean4:v4.36.0`.
- `verify_all.py` — portable Python 3 stdlib-only verification script.
- `REPORT.md` — full technical report, proof architecture, and axiom audit.

## Reproduction

```bash
lean MAryEvolutionEmbedding.lean
python3 verify_all.py
```
