# Two obstructions to an Eichler–Shimura statement over number fields

[Read the paper (PDF, 20 pages)](./EichlerShimura.pdf) · [TeX source](./EichlerShimura.tex) · [Lean checks](./EichlerShimuraChecks.lean) · [中文版](./README.zh-CN.md)

An abelian variety always has a rational point: its identity. Yet two formulations of an Eichler–Shimura-type conjecture predict **zero points** for a level-one example over $\mathbb Q(\sqrt{-5})$. This note explains how a boundary class passes the stated test for nontriviality, then shows why restricting to cusp forms alone does not fix the problem.

> **Status:** AI-generated research draft, 29 December 2026. Not peer reviewed. The counterexamples concern the statements **as written**, not the classical Eichler–Shimura theorem or the usual conjecture for cuspidal forms with trivial central character. No priority claim is made.

## Which statement is being tested?

- **Şengün–Siksek (2018),** [§2, footnote 1 and Conjecture 4.1](https://ems.press/content/serial-article-files/43465?nt=1), pp. 362–365. The published definition uses both signs; [arXiv v3](https://arxiv.org/html/1609.04458v3#S2) uses only the plus sign.
- **Sahoo (2026),** [Definition 2.1 and the following paragraph](https://arxiv.org/html/2608.28117v2#S2.Thmthm1) and [Conjecture 2.8](https://arxiv.org/html/2608.28117v2#S2.Thmthm8). This restates Conjecture 4.1 with rationality explicit.

Both definitions start with Hecke operators on **ordinary cohomology**. The note assumes rational eigenvalues throughout and calls a system trivial if $a_v=\pm(q_v+1)$ at every good prime, with either sign allowed at each prime. Here $q_v$ is the size of the residue field $k_v$.

For a nontrivial new system, the predicted point count is

$$
\lvert B(k_v)\rvert=(1+q_v-a_v)^d.
$$

Here $d=1$ for an elliptic curve or $d=2$ for a fake elliptic curve (a simple abelian surface with indefinite quaternionic multiplication over the base field). Only the first alternative is allowed if the base field has a real place.

## Two tests of the formula

**1. A boundary class passes the nontriviality test.** [Theorem 1.1 and Example 2.1](./EichlerShimura.tex#L101-L161) construct level-one systems from a nontrivial quadratic ideal class character $\chi$. Take $a_v=q_v+\chi(v)$ over $\mathbb Q(\sqrt{-5})$. At the prime of norm 2 the eigenvalue is 1, not $\pm3$. At the principal prime of norm 5 it is 6. The formula then predicts $(1+5-6)^d=0$, but the identity is always a rational point. Infinitely many principal primes give the same contradiction.

**2. Cuspidality does not force trivial central character.** [The proof of Theorem 1.2](./EichlerShimura.tex#L196-L256) uses a rational cuspidal system over $\mathbb Q(\sqrt{-14})$ of level $(7)$ with nontrivial unramified quadratic central character. The note checks minimality across cohomological degrees. Let $G$ be the action of a norm-5 Frobenius on the proposed variety’s 3-adic Tate module. Extending the point-count identity by Chebotarev density would give $\det(1-G)=6^d$ and $\det(1-G^2)=16^d$. Since $1-G^2=(1-G)(1+G)$, the second determinant would have to be divisible by 3. It is not. No equality of Euler factors is assumed.

## What survives after changing the hypotheses?

For **cuspidal** forms of parallel weight two with **trivial central character** and rational Hecke eigenvalues, the draft gives two results:

- [Theorem 6.1](./EichlerShimura.tex#L355-L434) gives an unconditional argument in the **dihedral case** over arbitrary number fields. The elliptic alternative occurs exactly when the base field contains a singular modulus for the maximal order of the associated imaginary quadratic field.
- [Theorem 5.2](./EichlerShimura.tex#L271-L294) is **conditional in general** on the Tate realization and local comparisons in Hypothesis 5.1. [Section 7](./EichlerShimura.tex#L441-L491) discusses a possible source of this input in [constantterm/gln](https://github.com/constantterm/gln/tree/9924a353b78b2920c20fdf585ae0e302d6206451), assuming the stated classical interpretations. Neither counterexample nor the dihedral argument depends on that project.

The examples do not refute a Fermat-type conclusion. [Corollary 4.3](./EichlerShimura.tex#L259-L269) explains why these particular obstructions are excluded by suitable residual hypotheses.

## Earlier work and a useful cross-check

- **Why impose rationality?** Without it, even the classical weight-two newform [LMFDB 23.2.a.a](https://www.lmfdb.org/ModularForm/GL2/Q/holomorphic/23/2/a/a/) gives an irrational value for $3-a_2$. Both examples in this draft survive the rationality requirement.
- [Özman–Siksek, §7](https://arxiv.org/html/2003.11289v2#S7) describe the intended input as a cusp form. [Freitas–Siksek, Theorem 8](https://arxiv.org/html/1307.3162v3#Thmthm8) record known totally real cases. [Cremona et al., Theorem A and §8](https://arxiv.org/html/1907.12103v2#Thmtheorem1x1) treat trivial-character Bianchi examples.
- For the boundary calculation, compare [Barrera Salazar–Palacios, Proposition 2.11](https://arxiv.org/html/2412.18045v1#S2.Thmtheorem11). For self-twists and quartic twists, see Cremona–Thalagoda–Yasaki, [Example 2.2](https://arxiv.org/html/2502.00141v2#S2.Thmtheorem2) and [§4.3](https://arxiv.org/html/2502.00141v2#S4.SS3).
- **Do not confuse the twist with its starting form.** [LMFDB 2.0.56.1-49.1-a](https://www.lmfdb.org/ModularForm/GL2/ImaginaryQuadratic/2.0.56.1/49.1/a/) is the trivial-character CM base change, not the counterexample. At the prime over 2 it has eigenvalue $+1$. The order-four class character in §4.3 takes value $-1$ on that ideal class, so the twisted eigenvalue is $-1$.

## Reproduce the checks

The [standalone file](./EichlerShimuraChecks.lean) was checked with Lean 4.12.0. It imports only `Lean`. It checks a two-class model **after** the lattice count, a mod-3 contradiction for dimensions 1 and 2, and rank arithmetic. It does **not** formalize the main theorems.

```sh
lean --version
lean EichlerShimuraChecks.lean
```

To rebuild the paper, use XeLaTeX with the Latin Modern fonts. The bibliography is included in the source.

```sh
xelatex -halt-on-error EichlerShimura.tex
xelatex -halt-on-error EichlerShimura.tex
```

Corrections and references to earlier results are welcome. Please identify the relevant statement, hypotheses and page or section.
