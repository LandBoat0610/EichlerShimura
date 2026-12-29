# 数域上一个 Eichler–Shimura 型命题的两个障碍

[论文 PDF](./EichlerShimura.pdf) · [TeX 源码](./EichlerShimura.tex) · [Lean 检查](./EichlerShimuraChecks.lean) · [English](./README.md)

*研究草稿 · 2026 年 12 月 29 日 · 由 AI 生成 · 未经同行评审*

一个有理的权二 Hecke 特征系统，何时来自椭圆曲线或具有四元数乘法的阿贝尔曲面？本文针对两篇文献中用普通上同调表述的猜想给出反例，进而研究**中心特征平凡的尖点新形式**所满足的修正版命题。

| 结果 | 适用范围与证明条件 |
| --- | --- |
| [两类反例](./EichlerShimura.tex#L101-L110) | **无条件。** 边界上的系统能通过原文的非平凡性检验；另有尖点系统因中心特征非平凡而不满足点数公式。 |
| [二面体型新形式](./EichlerShimura.tex#L355-L364) | **对任意数域无条件成立。** 可用奇异模数区分椭圆曲线与四元数乘法曲面。 |
| [一般新形式](./EichlerShimura.tex#L271-L294) | **以假设 5.1 为前提。** 推导适用于任意数域，包括所有全实数域。 |

## 修正后的命题

设 $`K`$ 为任意数域，$`\pi`$ 是 $`\mathrm{GL}_2(\mathbb A_K)`$ 上平行权二的**尖点自守表示**，**中心特征平凡**，算术归一化的 Hecke 特征值 $`a_v`$ 为有理数，导子为 $`\mathfrak n`$。记 $`q_v`$ 为剩余域 $`k_v`$ 的大小。

在[假设 5.1](./EichlerShimura.tex#L274-L285) 下，定理 5.2 给出一个在 $`K`$ 上单纯的阿贝尔簇 $`A`$，在 $`K`$-同源意义下唯一。其维数 $`d`$ 为 1 或 2：

- **至少有一个实嵌入**：$`A`$ 必为椭圆曲线。
- **没有实嵌入**：$`A`$ 可以是椭圆曲线，也可以是阿贝尔曲面。后一种情形下，$`\mathrm{End}_K^0(A)`$ 是 $`\mathbb Q`$ 上的不定四元数除代数。

对 $`\pi`$ 采用酉归一化时，结论为

```math
\mathfrak f_A=\mathfrak n^d,\qquad L(A,s)=L(s-\tfrac12,\pi)^d.
```

这里的等式在**每个局部因子**上都成立，包括坏约化素位。特别地，

```math
\lvert A(k_v)\rvert=(1+q_v-a_v)^d \qquad (v\nmid\mathfrak n).
```

即使只知道几乎所有素位的上述点数，也足以确定这个单阿贝尔簇的同源类（[引理 5.5](./EichlerShimura.tex#L337-L342)）。

**全实数域。** 在同一假设下，可推出 [Freitas–Siksek 猜想 1](https://arxiv.org/html/1307.3162v3#Thmconj1) 中有理系数、平凡特征的 Hilbert 新形式情形。既不要求数域次数为奇数，也不要求某个有限素位的局部分量属于离散系列（对照[定理 8](https://arxiv.org/html/1307.3162v3#Thmthm8)）。

**二面体型。** 若新形式由二次扩张上的特征自守诱导而来，[定理 6.1](./EichlerShimura.tex#L355-L434) 直接证明了所需的几何实现与局部比较。设 $`M`$ 为相关的虚二次域。所得对象是椭圆曲线，当且仅当 $`K`$ 包含一个对应于极大整环 $`\mathcal O_M`$ 的奇异模数，即具有该整环复乘的椭圆曲线的 $`j`$ 不变量。

## 为什么需要这两个条件？

本文按 [Şengün–Siksek 猜想 4.1](https://doi.org/10.4171/CMH/437) 和 [Sahoo 猜想 2.8](https://arxiv.org/html/2608.28117v2#S2.Thmthm8) 对**普通上同调**中特征系统的定义来检验点数公式。若在每个好素位 $`v`$ 都有 $`a_v=\pm(q_v+1)`$，则称系统平凡。即使允许各素位独立选取正负号，下面两个有理新系统仍然是非平凡的。

### 1. 边界上的系统也能通过非平凡性检验

[定理 1.1 和例 2.1](./EichlerShimura.tex#L101-L161) 从任一非平凡二次理想类特征 $`\chi`$ 构造一级系统 $`a_v=q_v+\chi(v)`$。在 $`\mathbb Q(\sqrt{10})`$ 上，范数为 2 的素理想处的特征值是 1，不是 $`\pm3`$。但主素理想 $`(7)`$ 的范数为 49，特征值为 50。公式预言椭圆曲线在 $`\mathbb F_{49}`$ 上的点数为**零**：$`1+49-50=0`$。可是椭圆曲线至少有单位元。

无穷多个主素理想都会导致同样的矛盾。这并不反驳全实域上的 Hilbert 新形式猜想，因为这个系统来自边界，而非尖点形式。

### 2. 有理尖点形式的行列式也可能不符合点数公式

[定理 1.2](./EichlerShimura.tex#L230-L256) 在 $`\mathbb Q(\sqrt{-14})`$ 上构造了一个水平为 $`(7)`$ 的尖点新系统。它的中心特征 $`\eta`$ 是非平凡的非分歧二次特征，因此 Frobenius 的行列式是 $`q_v\eta(v)`$，不总是 $`q_v`$。

[引理 4.2](./EichlerShimura.tex#L205-L215) 只用点数就能推出矛盾。设 $`G`$ 表示范数为 5 的素位的 Frobenius 元在所求阿贝尔簇的 3 进 Tate 模上的作用。由切博塔廖夫密度定理延拓点数恒等式，可得

```math
\det(1-G)=6^d,\qquad \det(1-G^2)=16^d.
```

第一个行列式能被 3 整除。由于 $`1-G^2=(1-G)(1+G)`$，第二个也应被 3 整除，但它并不能。这个论证不预设欧拉因子相等。

[推论 4.3](./EichlerShimura.tex#L259-L269) 解释了为什么这些反例本身并不推翻上述文献中关于费马型方程的结论。

## 一般情形依赖哪些结果？

**本文的推导。** 假设 5.1 要求有两个不同辅助素数对应的二维 Galois 表示，它们在几乎所有素位给出相同的预期 Frobenius 多项式。只需其中一个表示是某个阿贝尔簇的 Tate 模中的绝对不可约成分。两个表示的局部比较合起来覆盖所有有限素位，包括坏素位的单值算子。[第 5 节](./EichlerShimura.tex#L296-L342) 从 Frobenius 迹确定自同态代数的中心，在有实嵌入时排除二维情形，并利用 Rosati 对合判定四元数代数在实处的类型。

**外部结果。** [命题 7.1](./EichlerShimura.tex#L452-L491) 说明，**若以下两项陈述按第 7 节指定的经典数学含义成立**，则可推出假设 5.1。两项陈述均来自匿名项目 [constantterm/gln，版本 `9924a35`](https://github.com/constantterm/gln/tree/9924a353b78b2920c20fdf585ae0e302d6206451)：

- [Results.words](https://github.com/constantterm/gln/blob/9924a353b78b2920c20fdf585ae0e302d6206451/Results/Main.lean#L111-L120) 给出自守表示与局部参数的不同定义之间的对应。
- [Results.weights_zero_one_iff_abelian_varieties](https://github.com/constantterm/gln/blob/9924a353b78b2920c20fdf585ae0e302d6206451/Results/Main.lean#L211-L221) 提供[几何对应](https://github.com/constantterm/gln/blob/9924a353b78b2920c20fdf585ae0e302d6206451/Challenge.lean#L19316-L19341)和[逐素位局部比较](https://github.com/constantterm/gln/blob/9924a353b78b2920c20fdf585ae0e302d6206451/Challenge.lean#L29333-L29385)。

对于非二面体型形式，本文没有独立证明这些前提。[上游验证记录](https://math.mit.edu/~drew/gln/)针对的是该项目的 Lean 证明，不验证其定义与经典数学对象之间的等价性，也不验证本文的证明。

## 如何复现

[独立 Lean 文件](./EichlerShimuraChecks.lean) 使用 Lean 4.12.0，检查几何格计数之后的二元类群模型、维数为 1 和 2 时的模 3 矛盾，以及秩的算术推论。它**没有形式化本文的主定理**。编译论文需 XeLaTeX 和 Latin Modern 字体。

```sh
lean EichlerShimuraChecks.lean
xelatex -halt-on-error EichlerShimura.tex
xelatex -halt-on-error EichlerShimura.tex
```

欢迎指正或提供更早的文献。本文不主张首创。
