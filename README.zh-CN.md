# 数域上一个 Eichler–Shimura 型命题的两个障碍

[论文 PDF（20 页）](./EichlerShimura.pdf) · [TeX 源码](./EichlerShimura.tex) · [Lean 检查](./EichlerShimuraChecks.lean) · [English](./README.md)

阿贝尔簇至少有一个有理点：它的单位元。但在 $\mathbb Q(\sqrt{-5})$ 上的一个一级例子中，按两篇文献的表述，猜想给出的点数却是 **0**。本文解释了边界上同调为何能通过原文的非平凡性检验，再用一个尖点形式说明：只补上尖点性，问题仍然存在。

> **状态：**2026 年 12 月 29 日的 AI 生成研究草稿，未经同行评审，不主张首创。反例针对下列文献的**字面表述**，不推翻经典 Eichler–Shimura 定理，也不反驳通常要求尖点性和平凡中心特征的版本。

## 检验的是哪条猜想？

- **Şengün–Siksek（2018）**：[第 2 节、脚注 1 和猜想 4.1](https://ems.press/content/serial-article-files/43465?nt=1)，第 362–365 页。期刊版判断平凡性时有正负号，[arXiv v3](https://arxiv.org/html/1609.04458v3#S2) 只有正号。
- **Sahoo（2026）**：[定义 2.1 及其后说明](https://arxiv.org/html/2608.28117v2#S2.Thmthm1)、[猜想 2.8](https://arxiv.org/html/2608.28117v2#S2.Thmthm8)。这是对前一猜想的重述，明确要求 Hecke 特征值为有理数。

两篇文献都从**普通上同调**上的 Hecke 算子出发。本文始终要求特征值有理，并允许每个好素位分别取正负号：若在所有好素位都有 $a_v=\pm(q_v+1)$，则称系统平凡。这里 $q_v$ 是剩余域 $k_v$ 的大小。

对于非平凡的新系统，猜想预言存在满足下式的阿贝尔簇：

$$
\lvert B(k_v)\rvert=(1+q_v-a_v)^d.
$$

其中 $d=1$ 对应椭圆曲线，$d=2$ 对应假椭圆曲线（在基域上单纯、具有不定四元数乘法的阿贝尔曲面）。基域有实嵌入时只允许前者。

## 两个反例各说明什么？

**1. 非平凡性检验不能排除边界上同调。** [定理 1.1 和例 2.1](./EichlerShimura.tex#L101-L161) 利用非平凡二次理想类特征 $\chi$ 构造一级系统。取 $K=\mathbb Q(\sqrt{-5})$，令 $a_v=q_v+\chi(v)$。在范数为 2 的素理想处，特征值为 1，不是 $\pm3$；在范数为 5 的主素理想处，特征值为 6。于是公式给出 $(1+5-6)^d=0$，与单位元存在矛盾。这样的主素理想有无穷多个，排除有限多个素位也无济于事。

**2. 尖点形式也可能有非平凡中心特征。** [定理 1.2 的证明](./EichlerShimura.tex#L196-L256) 在 $\mathbb Q(\sqrt{-14})$ 上构造了层为 $(7)$ 的有理尖点系统，中心特征是非平凡的非分歧二次特征。稿件还在所有上同调次数间检查了层的极小性。设 $G$ 是范数为 5 的素位的 Frobenius 元在所求阿贝尔簇的 3 进 Tate 模上的作用。用切博塔廖夫密度定理延拓点数恒等式后，应有 $\det(1-G)=6^d$ 和 $\det(1-G^2)=16^d$。由于 $1-G^2=(1-G)(1+G)$，后者也应被 3 整除，但它并不被 3 整除。这里并未预设欧拉因子相等。

## 修正假设后能证明多少？

改为平行权二、Hecke 特征值有理、**尖点且中心特征平凡**的形式后，草稿给出：

- [定理 6.1](./EichlerShimura.tex#L355-L434)：对任意数域上的**二面体型**形式给出无条件论证。椭圆曲线情形出现，当且仅当基域含有相关虚二次域极大整环的一个奇异模数，即相应复乘椭圆曲线的 $j$ 不变量。
- [定理 5.2](./EichlerShimura.tex#L271-L294)：**一般情形仍有条件**，依赖假设 5.1 的 Tate 模实现与局部比较。[第 7 节](./EichlerShimura.tex#L441-L491) 讨论如何在指定的经典数学解释下，从 [constantterm/gln](https://github.com/constantterm/gln/tree/9924a353b78b2920c20fdf585ae0e302d6206451) 的若干陈述获得这些输入。两个反例和二面体型论证均不依赖该项目。

这些反例不推翻相关的费马型方程结论。[推论 4.3](./EichlerShimura.tex#L259-L269) 解释了为什么适当的剩余表示条件能排除本文的两类障碍。

## 已有工作与核对线索

- **为什么要加有理性？** 如果不加，经典的权二新形式 [LMFDB 23.2.a.a](https://www.lmfdb.org/ModularForm/GL2/Q/holomorphic/23/2/a/a/) 就使预言的点数 $3-a_2$ 成为无理数。本文的两个反例在加上有理性后仍然成立。
- [Özman–Siksek 第 7 节](https://arxiv.org/html/2003.11289v2#S7) 已用尖点形式描述原本意图。[Freitas–Siksek 定理 8](https://arxiv.org/html/1307.3162v3#Thmthm8) 记载了全实域上的已知情形。[Cremona 等人的定理 A 和第 8 节](https://arxiv.org/html/1907.12103v2#Thmtheorem1x1) 研究平凡特征的 Bianchi 新形式。
- 边界上同调可对照 [Barrera Salazar–Palacios 命题 2.11](https://arxiv.org/html/2412.18045v1#S2.Thmtheorem11)。自扭与四阶扭转可对照 Cremona–Thalagoda–Yasaki 的[例 2.2](https://arxiv.org/html/2502.00141v2#S2.Thmtheorem2) 和[第 4.3 节](https://arxiv.org/html/2502.00141v2#S4.SS3)。
- **别把扭转前的形式当作反例。** [LMFDB 2.0.56.1-49.1-a](https://www.lmfdb.org/ModularForm/GL2/ImaginaryQuadratic/2.0.56.1/49.1/a/) 是平凡特征的复乘基变换形式。它在 2 上方的素理想处取值 $+1$。第 4.3 节的四阶类群特征在该理想类上取值 $-1$，所以扭转后的特征值是 $-1$。

## 如何复现

[独立检查文件](./EichlerShimuraChecks.lean) 已用 Lean 4.12.0 运行通过，只导入 `Lean`。它检查格计数完成后的二元类群模型、维数 1 和 2 时的模 3 矛盾以及秩的算术推论，**没有形式化论文的主定理**。

```sh
lean --version
lean EichlerShimuraChecks.lean
```

论文使用 XeLaTeX 和 Latin Modern 字体，参考文献已包含在源文件中。

```sh
xelatex -halt-on-error EichlerShimura.tex
xelatex -halt-on-error EichlerShimura.tex
```

欢迎指出错误或提供更早的文献。请尽量标明命题、假设和页码或章节，便于逐项核对。
