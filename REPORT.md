# Technical Report: Resolution of the $m$-ary Evolution Algebra Embedding Problem

## 1. Problem Identification and Open Status

- **Target:** Question 43 (first part, `\label{q:mary}`) of I. Kaygorodov, C. Martín González, and A. Viruel, *"Evolution algebras: a survey of results and a list of open problems"*, `arXiv:2610.22248` (October 2026), originating as Question 4.7 of C. Costoya, A. Fernández Ouaridi, and A. Viruel, *"Commutative algebras are ideals of evolution algebras"*, `arXiv:2609.32784` (September 2026).
- **Verbatim question:** "Does every finite-dimensional commutative $m$-ary algebra embed into an $m$-ary evolution algebra?"
- **Literature status (verified through December 2026):** Open. In `arXiv:2609.32784`, the authors noted that their binary ($m = 2$) Waring-decomposition arguments appeared to extend at least over fields of characteristic $0$ or characteristic $p > m$, and stated that they expected an affirmative answer in general.
- **Disjointness:** Strictly disjoint from all previously resolved problems in `arXiv:2610.22248` (Conjectures 3–9, 11; Questions 9, 10, 11, 26, 31, 42; and `sec:questions` yes/no items).
- **Status:** **SOLVED_PART** (complete resolution of the concrete first question of Question 43 / full resolution of Question 4.7 of `arXiv:2609.32784`; the open-ended second sentence of Question 43 asking which results on graphs, automorphism group schemes, and universality extend remains a broader research program).

## 2. Main Results

Let $K$ be an arbitrary field (of arbitrary characteristic), $`m \ge 2`$, and $`n \ge 1`$.

### 2.1 Surprising Characteristic-Free Dichotomy

The characteristic of $K$ plays **no role** in the embedding problem. Instead, the exact sharp threshold is the **cardinality** $|K|$:

1. **Affirmative Regime ($`|K| \ge m`$, Theorem `mary_ideal_embedding`):**
   Every $n$-dimensional commutative $m$-ary $K$-algebra $A$ embeds **as an ideal** into a finite-dimensional $m$-ary evolution $K$-algebra $E$ of dimension $`N = \binom{n + m - 1}{m}`$, with $`E^{[m]} \subseteq \iota(A)`$.
   - Works in **every characteristic**, including $`\operatorname{char} K = p \le m`$ (for instance, $m = 3$ over $`\mathbb{F}_4`$ of characteristic $2$, or $m = 3$ over $`\mathbb{F}_3`$ of characteristic $3$, or any $`m \ge 2`$ over any infinite field of any characteristic).
   - For $m = 2$, every field satisfies $`|K| \ge 2`$, yielding Corollary `binary_ideal_embedding_all_fields` with dimension bound $`\binom{n + 1}{2} = n(n + 1)/2`$ over all fields including characteristic $2$.

2. **Negative Regime ($|K| = q < m$, Theorems `mary_evo_universal_identity` & `mary_nonembeddable_counterexample`):**
   When $K$ is a finite field of order $q < m$:
   - Every $m$-ary evolution $K$-algebra $E$ of **arbitrary (finite or infinite) dimension** satisfies the universal identity
     $$\mu_E(\underbrace{x, \dots, x}_{q}, \underbrace{y, \dots, y}_{m - q}) = \mu_E(x, \underbrace{y, \dots, y}_{m - 1}) \qquad \forall x, y \in E,$$
     because in $`\mathbb{F}_q`$ we have $`a^q = a`$ and $`b^{m - q} = b^{m - 1}`$ for all $`a, b \in \mathbb{F}_q`$ (since $`q \ge 2`$ and $m - 1 = (m - q) + (q - 1)$ with $`m - q \ge 1`$).
   - For every $`n \ge 2`$, the explicit commutative $m$-ary $K$-algebra `counterexampleAlg` with product
     $$\mu(x_1, \dots, x_m)_0 = \sum_{\mathrm{type}(i_1, \dots, i_m) = (q, m - q, 0, \dots, 0)} \prod_{k = 1}^{m} (x_k)_{i_k}$$
     (and $0$ in coordinates $`j \ge 1`$) evaluates to $`e_0`$ on $`(e_0^{\times q}, e_1^{\times (m - q)})`$ and to $0$ on $`(e_0, e_1^{\times (m - 1)})`$, so it embeds into **no** $m$-ary evolution $K$-algebra of any dimension.

3. **Exact Characterization (`mary_embedding_iff`, `mary_embedding_arb_iff`, `mary_dim_one_always_embeds`):**
   - For $`m \ge 2`$ and $`n \ge 2`$: every $n$-dimensional commutative $m$-ary $K$-algebra embeds into a finite-dimensional $m$-ary evolution $K$-algebra (as an ideal) $`\iff`$ every such algebra embeds into some arbitrary-dimensional $m$-ary evolution $K$-algebra $`\iff`$ $`|K| \ge m`$.
   - For $n = 1$: every $1$-dimensional commutative $m$-ary $K$-algebra is already a $1$-dimensional $m$-ary evolution algebra.

## 3. Proof Architecture

The key insight bypassing characteristic restrictions is to avoid polarization ($`m! \neq 0`$) and work directly with the orbit-sum basis $`S_\alpha`$ of symmetric $m$-linear forms on $`K^n`$:
$$\prod_{k = 1}^{m} L_c(x^{(k)}) = \sum_{|\alpha| = m} c^\alpha S_\alpha(x^{(1)}, \dots, x^{(m)}), \qquad L_c(x) = \sum_{i = 1}^{n} c_i x_i.$$
The coefficient of $`S_\alpha`$ is the pure monomial $`c^\alpha = \prod_{i = 1}^{n} c_i^{\alpha_i}`$ with **no multinomial coefficients**.

1. **Univariate Lagrange Interpolation & Matrix Inversion:** Given $m$ distinct points $`t_0, \dots, t_{m - 1} \in K`$, the Lagrange polynomials $`L_k`$ of degree $< m$ satisfy $`L_k(t_r) = \delta_{k, r}`$. Since a left inverse of a square matrix over a field is also a right inverse (`right_inv_of_left_inv`), we obtain $`\sum_k t_k^e \operatorname{coeff}_d(L_k) = \delta_{e, d}`$ for all $e, d < m$.
2. **Multivariate Grid Orthogonality & Boundary Correction:** Taking the $n$-fold tensor product on the grid $`S^n`$ ($`m^n`$ points) handles every multi-index $`\alpha`$ with $`\alpha_i < m`$ for all $i$; the $n$ pure-power multi-indices $`m e_i`$ are handled by the standard basis vectors $`e_1, \dots, e_n`$, yielding an explicit left inverse $`U V = I_D`$ for $`D = \binom{n + m - 1}{m}`$ over $`M = m^n + n`$ points.
3. **Basis Extraction:** By finite-dimensional linear dependence (`linDep_of_gt`), redundant rows of $V$ are eliminated inductively (`basis_extract`), reducing $`M = m^n + n`$ down to **exact** dimension $`N = D = \binom{n + m - 1}{m}`$.
4. **Injectivity without Characteristic Assumptions:** If $`\iota(u) = \iota(v)`$, then $`L_{c^{(r)}}(u - v) = 0`$ for all $`r = 1, \dots, N`$. Pairing with the dual row for the pure-power multi-index $`m e_i`$ yields $`(u_i - v_i)^m = 0`$ in $K$, whence $`u_i = v_i`$.
5. **Finite-Field Obstruction:** Fermat's Little Theorem $`a^{q - 1} = 1`$ for $`a \in K^\times`$ is proved from first principles (`field_pow_card_sub_one`) via the bijection $`x \mapsto a x`$ on $`K^\times`$, yielding the universal identity on arbitrary-dimensional `ArbMAryEvoAlg`.

## 4. Formal Verification Summary

- **File:** `MAryEvolutionEmbedding.lean` (3,500 lines, standalone Lean 4 `v4.36.0`, `Init`-only, zero imports).
- **Compilation:** `lean MAryEvolutionEmbedding.lean` exits with code `0`, **zero errors**, **zero warnings**, in ~30 seconds.
- **Axioms verified via `#print axioms`:**
  - `MAryEvolutionEmbedding.mary_ideal_embedding`: `[propext, Classical.choice, Quot.sound]`
  - `MAryEvolutionEmbedding.binary_ideal_embedding_all_fields`: `[propext, Classical.choice, Quot.sound]`
  - `MAryEvolutionEmbedding.mary_evo_universal_identity`: `[propext, Classical.choice, Quot.sound]`
  - `MAryEvolutionEmbedding.mary_nonembeddable_counterexample`: `[propext, Classical.choice, Quot.sound]`
  - `MAryEvolutionEmbedding.mary_embedding_iff`: `[propext, Classical.choice, Quot.sound]`
  - `MAryEvolutionEmbedding.mary_embedding_arb_iff`: `[propext, Classical.choice, Quot.sound]`
  - `MAryEvolutionEmbedding.mary_dim_one_always_embeds`: `[propext, Quot.sound]`
- **Independent Python verification (`verify_all.py`):** Passes all 40 finite-field rank tests (including $`\mathbb{F}_4`$ of characteristic $2$), all 4 end-to-end explicit ideal embeddings ($`\mathbb{F}_4`$, $`\mathbb{F}_3`$, $`\mathbb{F}_2`$, $`\mathbb{Q}`$), all 4 finite-field universal-identity and counterexample checks, and the static hygiene audit.
