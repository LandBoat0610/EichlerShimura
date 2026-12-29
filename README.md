# Two obstructions to an Eichler–Shimura statement over number fields

[Paper (PDF)](./EichlerShimura.pdf) · [TeX source](./EichlerShimura.tex) · [Lean checks](./EichlerShimuraChecks.lean) · [简体中文](./README.zh-CN.md)

*Research draft · 29 December 2026 · AI-generated · Not peer reviewed*

When does a rational weight-two Hecke eigensystem come from an elliptic curve or a quaternionic abelian surface? This note gives two counterexamples to formulations using ordinary cohomology. It then studies the corrected question for **cuspidal newforms with trivial central character**.

| Result | Scope |
| --- | --- |
| [Two counterexamples](./EichlerShimura.tex#L101-L110) | **Unconditional.** A boundary system passes the stated nontriviality test. A cuspidal system fails the point-count formula for a different reason. |
| [Dihedral newforms](./EichlerShimura.tex#L355-L364) | **Unconditional over every number field.** A singular modulus distinguishes the elliptic and quaternionic cases. |
| [General newforms](./EichlerShimura.tex#L271-L294) | **Conditional on Hypothesis 5.1.** The deduction covers every number field, including all totally real fields. |

## The corrected statement

Let $`K`$ be a number field and $`\pi`$ a **cuspidal** representation of $`\mathrm{GL}_2(\mathbb A_K)`$ of parallel weight two, with **trivial central character**, rational arithmetic Hecke eigenvalues $`a_v`$ and conductor $`\mathfrak n`$. Write $`q_v`$ for the size of the residue field $`k_v`$.

Under [Hypothesis 5.1](./EichlerShimura.tex#L274-L285), Theorem 5.2 gives a $`K`$-simple abelian variety $`A`$, unique up to $`K`$-isogeny. Its dimension $`d`$ is either one or two:

- **At least one real place:** $`A`$ is an elliptic curve.
- **No real places:** $`A`$ is an elliptic curve or an abelian surface whose algebra $`\mathrm{End}_K^0(A)`$ is an indefinite quaternion division algebra over $`\mathbb Q`$.

In the unitary normalization of $`\pi`$, the conclusion is

```math
\mathfrak f_A=\mathfrak n^d,\qquad L(A,s)=L(s-\tfrac12,\pi)^d.
```

The equality holds **factor by factor**, including at primes of bad reduction. In particular,

```math
\lvert A(k_v)\rvert=(1+q_v-a_v)^d \qquad (v\nmid\mathfrak n).
```

Even these point counts at almost all places determine the simple variety up to isogeny ([Lemma 5.5](./EichlerShimura.tex#L337-L342)).

**Totally real fields.** The same hypothesis yields [Freitas–Siksek, Conjecture 1](https://arxiv.org/html/1307.3162v3#Thmconj1) for rational Hilbert newforms with trivial character. It requires neither odd field degree nor a discrete-series component at a finite place (compare [Theorem 8](https://arxiv.org/html/1307.3162v3#Thmthm8)).

**Dihedral forms.** For forms induced from a character of a quadratic extension, [Theorem 6.1](./EichlerShimura.tex#L355-L434) proves the required realization and local comparison directly. The elliptic case occurs exactly when $`K`$ contains a singular modulus for the maximal order of the associated imaginary quadratic field $`M`$: the $`j`$-invariant of an elliptic curve with full CM by $`\mathcal O_M`$.

## Why the hypotheses matter

The note tests [Şengün–Siksek, Conjecture 4.1](https://doi.org/10.4171/CMH/437) and [Sahoo, Conjecture 2.8](https://arxiv.org/html/2608.28117v2#S2.Thmthm8) using their definitions on **ordinary cohomology**. Both examples have rational eigenvalues and survive the test that declares a system trivial when $`a_v=\pm(q_v+1)`$ at every good prime, even if the sign varies with $`v`$.

### 1. A boundary system can pass the test

[Theorem 1.1 and Example 2.1](./EichlerShimura.tex#L101-L161) construct the level-one system $`a_v=q_v+\chi(v)`$ from any nontrivial quadratic ideal class character $`\chi`$. Over $`\mathbb Q(\sqrt{10})`$, the eigenvalue at the prime of norm 2 is 1, not $`\pm3`$. But the principal prime $`(7)`$ has norm 49 and eigenvalue 50. The formula predicts **zero points** over $`\mathbb F_{49}`$: $`1+49-50=0`$. Every elliptic curve has an identity point.

Infinitely many principal primes give the same contradiction. This is not a counterexample to the Hilbert newform conjecture: the system comes from the boundary, not from a cusp form.

### 2. A rational cusp form can have the wrong determinant

[Theorem 1.2](./EichlerShimura.tex#L230-L256) constructs a cuspidal new system of level $`(7)`$ over $`\mathbb Q(\sqrt{-14})`$ with nontrivial unramified quadratic central character $`\eta`$. The Frobenius determinant is $`q_v\eta(v)`$, not always $`q_v`$.

[Lemma 4.2](./EichlerShimura.tex#L205-L215) rules out even the point counts alone. By Chebotarev density, they would force a norm-5 Frobenius acting by $`G`$ on the proposed variety’s 3-adic Tate module to satisfy

```math
\det(1-G)=6^d,\qquad \det(1-G^2)=16^d.
```

The first determinant is divisible by 3, so the second must be too, since $`1-G^2=(1-G)(1+G)`$. It is not. This argument does not assume equality of Euler factors.

[Corollary 4.3](./EichlerShimura.tex#L259-L269) explains why these examples do not by themselves refute the cited applications to Fermat-type equations.

## What the general argument uses

**The paper’s deduction.** Hypothesis 5.1 asks for two-dimensional Galois representations at two distinct auxiliary primes with the expected Frobenius polynomials almost everywhere. Only one needs to occur as an absolutely irreducible constituent of the Tate module of an abelian variety. Together the two local comparisons cover every finite place, including monodromy at bad primes. [Section 5](./EichlerShimura.tex#L296-L342) recovers the center of the endomorphism algebra from the Frobenius traces, uses a real place to rule out dimension two, and uses the Rosati involution to determine the quaternion algebra’s real type.

**The external input.** [Proposition 7.1](./EichlerShimura.tex#L452-L491) derives Hypothesis 5.1 from two statements in the anonymous [constantterm/gln project, revision `9924a35`](https://github.com/constantterm/gln/tree/9924a353b78b2920c20fdf585ae0e302d6206451), **assuming the classical interpretations specified in §7**:

- [Results.words](https://github.com/constantterm/gln/blob/9924a353b78b2920c20fdf585ae0e302d6206451/Results/Main.lean#L111-L120) relates the automorphic and local conventions.
- [Results.weights_zero_one_iff_abelian_varieties](https://github.com/constantterm/gln/blob/9924a353b78b2920c20fdf585ae0e302d6206451/Results/Main.lean#L211-L221) supplies the [geometric correspondence](https://github.com/constantterm/gln/blob/9924a353b78b2920c20fdf585ae0e302d6206451/Challenge.lean#L19316-L19341) and [local comparisons](https://github.com/constantterm/gln/blob/9924a353b78b2920c20fdf585ae0e302d6206451/Challenge.lean#L29333-L29385).

The note does not independently establish this input for non-dihedral forms. The [upstream verification records](https://math.mit.edu/~drew/gln/) concern that Lean development. They do not verify its interpretation in classical mathematics or the proofs in this paper.

## Reproduce the checks

The [standalone Lean file](./EichlerShimuraChecks.lean) targets Lean 4.12.0. It checks the two-class model after the geometric lattice count, the mod-3 contradiction for dimensions 1 and 2, and the rank arithmetic. It does **not** formalize the main theorems. The paper uses XeLaTeX and Latin Modern fonts.

```sh
lean EichlerShimuraChecks.lean
xelatex -halt-on-error EichlerShimura.tex
xelatex -halt-on-error EichlerShimura.tex
```

Corrections and references to earlier work are welcome. No claim of priority is made.
