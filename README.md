# 《共享一个指标要付出多少？》

**从 Strassen 渐近谱到算术张量几何**

> *Lecture notes on Strassen's asymptotic spectrum and arithmetic tensor geometry, compiled by GPT-6.3-Astra.*

这是一份 **64 页、约 2.6 万汉字的中文数学专题讲义**。

讲义从矩阵的行列消元开始，一直讲到 Dedekind 黎曼假设、$abc$ 猜想与 Schanuel 猜想的证明机制。

- **[阅读完整讲义 PDF（64 页）](./strassen.pdf)**
- [查看可编辑 LaTeX 源码](./strassen.tex)

讲义包含完整的基础定理推导、几何插图、代表性证明、12 道习题及解答、工具索引和原始文献索引。

---

## 一、这场数学突破的本质是什么？

我认为，理解这批研究最好的切入点是下面这条发展路线。

$$
\boxed{
\begin{gathered}
\text{张量的可转化性} \\
\downarrow \\
\text{Strassen 渐近谱对偶} \\
\downarrow \\
\text{信息熵与谱点} \\
\downarrow \\
\text{非正曲率与欧氏张量几何} \\
\downarrow \\
\text{算术张量几何} \\
\downarrow \\
\text{乘积公式、周期与 Hodge 过滤}
\end{gathered}
}
$$

Strassen 在 1986—1991 年间发展了渐近谱理论，最初的动力是理解矩阵乘法复杂性。此后，这一框架逐渐被推广到信息论、组合数学、量子信息和计算复杂性。([math.ias.edu](https://www.math.ias.edu/~avi/PUBLICATIONS/Wigderson_Zuiddam_Final_2025.pdf))

OpenAI 在 2026 年 11 月 24 日公布的研究发展了欧氏张量几何。12 月 12 日公布的十二篇新研究稿又将它扩展到算术张量几何、超越数论、丢番图几何和黎曼假设。([raw.githubusercontent.com](https://raw.githubusercontent.com/openai/math/main/history.md))

这条路线最为深刻的地方，在于它让我们能够回答一个异常普遍的问题。

> 一个数学对象究竟携带了多少无法通过局部操作廉价制造的信息？

一旦能够严格定义这种信息量，许多存在性问题就可以通过上下界矛盾来解决。

---

## 二、整套理论的四次关键飞跃

### 第一次飞跃：从张量的转化到实数的比较

设有两个张量 $A, B$。

我们希望知道，能否通过各个维度上的独立线性映射，把 $B$ 转化成 $A$。

记作

$$
A \preceq B.
$$

单份张量的转化问题十分困难。Strassen 将问题放到大量独立重复的极限中，允许次指数级的额外开销。

然后考虑满足以下条件的实值函数。

$$
\begin{aligned}
\varphi(A \oplus B) &= \varphi(A) + \varphi(B), \\
\varphi(A \otimes B) &= \varphi(A)\varphi(B), \\
A \preceq B &\Longrightarrow \varphi(A) \leq \varphi(B).
\end{aligned}
$$

再加上归一化条件，这样的函数称为**谱点**。

Strassen 对偶定理给出

$$
\boxed{
A \lesssim B
\iff
\forall \varphi \in \mathcal{X}, \quad
\varphi(A) \leq \varphi(B)
}
$$

于是，一个关于巨大张量幂的存在性问题，被转化为一族实数不等式。([arxiv.org](https://arxiv.org/abs/1709.07851))

进一步，张量的渐近秩与渐近次秩分别满足

$$
\boxed{
\widetilde{R}(T) = \max_{\varphi \in \mathcal{X}} \varphi(T)
}
$$

$$
\boxed{
\widetilde{Q}(T) = \min_{\varphi \in \mathcal{X}} \varphi(T)
}
$$

一个衡量制造张量所需的资源，一个衡量可以从中提取的资源。

**讲义第 3—9 页给出了这一对偶定理的证明。**

### 第二次飞跃：从抽象谱点到真正的几何空间

这是 OpenAI 新研究中尤其值得深入理解的一步。

设两个位置 $x, y$ 共享一个二元指标。

对应张量为

$$
\Delta_{xy}(2) = e_0 \otimes e_0 + e_1 \otimes e_1.
$$

取谱点的对数值 $H$，定义

$$
d(x, y) = H(\Delta_{xy}(2)).
$$

为什么这个量会成为距离？

因为如果已有连接 $x, y$ 和 $y, z$ 的两条线，在中间点实施局部收缩，就能得到一条连接 $x, z$ 的线。

单调性立即给出

$$
d(x, z) \leq d(x, y) + d(y, z).
$$

**三角不等式竟然直接来自张量的局部线性操作。**

OpenAI 的欧氏谱定理进一步建立了相容的几何谱值系统，使任意有限站点集合 $S$ 共享一个 $q$ 值指标的代价满足

$$
\boxed{
H(\Delta_S(q)) = W(S)\log_2 q
}
$$

其中

$$
W(S) = \sqrt{2\pi}\,\mathbb{E}_g \max_{x \in S} \langle g, x \rangle
$$

是归一化均宽。论文给出了任意实 Hilbert 空间版本，官方 Lean 清单覆盖了任意有限维欧氏空间的版本。([raw.githubusercontent.com](https://raw.githubusercontent.com/openai/math/main/preprints/Euclidean-geometry-in-the-asymptotic-spectrum-of-tensors-November-24-2026/build/intro.tex))

在平面上，这个量尤其直观。

| 共享位置 | 每比特代价 |
| :--- | ---: |
| 一个点 | $0$ |
| 相距 $d$ 的两个点 | $d$ |
| 边长为 $a, b, c$ 的三角形 | $(a + b + c)/2$ |
| 边长为 1 的正方形 | $2$ |
| 单位 $n$ 维立方体的所有顶点 | $n$ |

由此，我们甚至可以计算复制信息的几何代价。

假设原来的两个点是

$$
A = (-1, 0), \qquad B = (1, 0).
$$

现在把同一个比特复制给第三个点

$$
C = (0, h).
$$

新增代价为

$$
\begin{aligned}
\Delta H
&= \frac{|AC| + |BC| - |AB|}{2} \\
&= \sqrt{1 + h^2} - 1 \\
&= \frac{h^2}{\sqrt{1 + h^2} + 1} \\
&\sim \frac{h^2}{2}.
\end{aligned}
$$

这里出现了一个极其重要的现象。

**位置移动了一阶距离，信息代价却只增加二阶小量。**

后续许多证明都会精心设计几何配置，使得收益是一阶的，而付出的额外成本只有二阶。

讲义第 14—23 页进一步解释了联合凸性、外代数构造、CAT(0) 几何、均宽刚性、网络压缩及欧氏空间存在性的对角化证明。

### 第三次飞跃：从几何信息量到计算复杂性的精确指数

考虑矩阵乘法张量

$$
M_n = \sum_{i,j,k=1}^{n} e_{ij} \otimes e_{jk} \otimes e_{ki}.
$$

观察三个指标的出现方式。

- $i$ 由第一、第三方共享。
- $j$ 由第一、第二方共享。
- $k$ 由第二、第三方共享。

所以矩阵乘法张量恰好对应三角形上的三条独立信息线。

设三条边的总长度为 $P$，三方共享一个公共比特的代价为 $D$。

如果矩阵乘法存在秩为 $r$ 的分解，那么

$$
P \log n \leq D \log r.
$$

结合 Strassen 对偶定理，可以得到

$$
\boxed{\omega = \max_{\text{谱点}} \frac{P}{D}}
$$

这就把矩阵乘法复杂性转化成了一个几何极值问题。([raw.githubusercontent.com](https://raw.githubusercontent.com/openai/math/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/build/intro.tex))

#### 为什么普通欧氏几何只能得到 2？

因为欧氏三角形的共享代价为半周长。

$$
D = \frac{P}{2}.
$$

所以

$$
\frac{P}{D} = 2.
$$

#### 那么 $9/4$ 从哪里来？

考虑三条臂长均为 1 的临界三叉配置，三个端点之间的距离都是 2，总和为 6。

如果该配置的三方共享代价达到

$$
D = \frac{8}{3},
$$

那么

$$
\boxed{\frac{6}{8/3} = \frac{9}{4}}.
$$

真正困难的部分在于证明这一临界谱值能够达到，并排除更大的比值。

上界使用多项式乘法张量的退化、部分直和不等式与离散凹性。下界引入球面张量、网络压缩和列表元素互异问题。OpenAI 的正式范围文件将任意域上的方阵指数 $9/4$ 和矩形乘法指数列为已形式化结果。([arxiv.org](https://arxiv.org/abs/2610.30054))

**讲义第 24—31 页专门处理这一问题。** 其中第 26—29 页连续推导了方阵指数上界，包含两种关键卷积退化的具体构造。

### 第四次飞跃：从欧氏张量几何到算术张量几何

这一步解释了为什么一套研究矩阵乘法的工具，最后能够进入数论。

从一个简单矩阵开始。

$$
T_m =
\begin{pmatrix}
1 & 0 \\
0 & p^m
\end{pmatrix}.
$$

在有理数域上，

$$
\operatorname{rank}(T_m) = 2.
$$

模 $p$ 后，

$$
\operatorname{rank}(T_m \bmod p) = 1.
$$

无论 $m = 1$ 还是 $m = 10000$，普通矩阵秩都会给出相同答案。

可是数论恰恰需要知道一个数被素数整除了多少次。

OpenAI 的算术张量几何引入局部谱值。把两个位置放在单位距离处，得到

$$
\boxed{
P_p(T_m) = \ln(1 + p^{-m\lambda})
}
$$

其中 $\lambda > 0$。

取 $p = 2, \lambda = 1$，就有

| $m$ | 模 2 的秩 | 局部谱值 |
| ---: | ---: | ---: |
| 1 | 1 | 0.4055 |
| 2 | 1 | 0.2231 |
| 3 | 1 | 0.1178 |
| 5 | 1 | 0.0308 |
| 10 | 1 | 0.0010 |

这个新量能够连续地感知整除深度。([raw.githubusercontent.com](https://raw.githubusercontent.com/openai/math/main/preprints/Adelic-comparison-for-tensors-and-Hodge-filtrations-December-11-2026/build/main.tex))

进一步，经典数论有一个基本恒等式，即乘积公式。

$$
\sum_v n_v \ln |a|_v = 0.
$$

算术张量几何将这一思想推广到多指标张量。

令

$$
G_v(T) = H(T) + \lambda \ln F_v(T) - P_v(T),
$$

其中 $H$ 是全局几何谱值，$F_v$ 是相应地方的系数范数。

全局与局部比较定理给出

$$
\boxed{
G_v(T) \geq 0, \qquad
\sum_v n_v \mathbb{E} G_v(T) \leq \lambda h(T)
}
$$

其中 $h(T)$ 是张量的算术高度。对于非零标量，这项比较恢复经典乘积公式。([raw.githubusercontent.com](https://raw.githubusercontent.com/openai/math/main/preprints/Adelic-comparison-for-tensors-and-Hodge-filtrations-December-11-2026/build/main.tex))

有了这个工具，数学家就可以同时利用一个对象在实数、复数和各个素数处所携带的信息。

这正是从计算复杂性进入算术几何的关键一步。

---

## 三、它们怎样用于重大猜想？

讲义选择了六条具有代表性的证明路线。

| 数学问题 | 核心工具 | 讲义页码 |
| :--- | :--- | ---: |
| 矩阵乘法指数 | 谱对偶、卷积退化、三叉几何、网络压缩 | 24—31 |
| 向日葵猜想 | 共享标签、均宽、逐列筛选 | 32 |
| VP 与 VNP 分离 | 正交方向、低秩切割、几何扰动 | 33 |
| $abc$ 猜想 | 算术比较、Witt 向量、位置标记、四点几何 | 43—48 |
| Dedekind 黎曼假设 | 素数计数、整除重数、独立数位、谱值差额 | 49—51 |
| Schanuel 猜想 | Hodge 过滤、周期、单值群、平均消失阶 | 52—54 |

不同应用采用了不同的数学构造，但它们在证明结构上有着惊人的共同性。

### $abc$ 猜想

从假想反例构造一个张量 $X_m$，其中有一个特殊块可以出现在 $m$ 个位置之一。

算术比较给出

$$
H(X_m) \leq m H(U) + O(1).
$$

另一方面，剩余域中的解码器能够识别特殊块的位置。这意味着它还携带了额外的位置信息，几何估计迫使其代价增加正比于 $\log m$ 的量。

常数级上界与发散的额外收益发生冲突。([raw.githubusercontent.com](https://raw.githubusercontent.com/openai/math/main/preprints/The-abc-conjecture-December-11-2026/build/main.tex))

### 黎曼假设

假设存在偏离临界线的非平凡零点。显式公式将这种偏离转化成特定区间中的加权素数过剩。

算术论证进而推出，对所有满足条件的张量族，

$$
e(T) \leq o(1).
$$

几何构造却能给出一个满足相同条件的张量族，使得

$$
e(T) \geq c_0 A - o(A), \qquad A \to \infty.
$$

两边使用相同的谱值系统，因而产生矛盾。([raw.githubusercontent.com](https://raw.githubusercontent.com/openai/math/main/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/build/main.tex))

### Schanuel 猜想

张量几何经过全局与局部比较、Hodge 过滤和周期理论，最终给出多项式平均消失阶的上界

$$
\overline{\operatorname{ord}} \leq C d.
$$

假如预期的群结构不存在，局部代数几何中的维数计数却要求

$$
\overline{\operatorname{ord}} \geq L d - O_L(1).
$$

先取 $L > C$，再让 $d$ 足够大，就得到矛盾。([raw.githubusercontent.com](https://raw.githubusercontent.com/openai/math/main/preprints/Schanuels-conjecture-December-11-2026/build/main.tex))

这三条路线共同体现了一种证明思想。

**先把猜想失败所提供的额外结构，转化为某种信息量的严格节省。再证明同一个对象能够解码出足够多的独立信息，从而排除这种节省。**

---

## 四、建议的学习顺序

如果你希望真正掌握这套数学工具，我建议按照以下顺序阅读。

| 阶段 | 阅读内容 | 学习目标 |
| :--- | :--- | :--- |
| 第一遍 | 第 3—17 页 | 理解谱对偶、熵、均宽和复制不等式 |
| 第二遍 | 第 18—31 页 | 理解欧氏谱存在性与矩阵乘法指数 |
| 第三遍 | 第 32—42 页 | 掌握网络下界、双误差与算术乘积公式 |
| 第四遍 | 第 43—54 页 | 研究三大数论应用的证明结构 |
| 第五遍 | 第 55—64 页 | 建立工具之间的联系，完成习题，回查原文 |

尤其推荐仔细研究**第 20、26、35、44、45 页**。这些页面分别讲解复制引理、部分直和、双误差下的秩保持，以及各个赋值处选择不同分解的合法性。它们都是具有独立价值、能够迁移到其他数学问题中的证明技巧。

---

## 关于新研究的可靠性

这批结果非常新，需要区分研究稿、Lean 形式化命题以及独立核验的覆盖范围。

OpenAI 官方将这些材料定位为处于不同验证阶段的研究成果。MIT 的 Andrew Sutherland 已公开独立复核记录，其中经典及有效 $abc$、黎曼假设相关检查通过，复 Schanuel 的九项列名检查也已通过，其公开页面仍标记一项全依赖重放正在运行。一般 Hodge 比较定理等中间成果尚未全部纳入独立的 Comparator 命题。([raw.githubusercontent.com](https://raw.githubusercontent.com/openai/math/main/README.md))

讲义中区分了可逐行复算的证明、引用的深定理和长篇证明的路线说明，没有自行重跑这些 Lean 工程。PDF 已完成编译和页面检查。交互实验通过了 3417 组参数计算测试，受当前环境限制，未完成浏览器端到端操作验证。

**[打开 64 页完整教材讲义](./strassen.pdf)**

希望这份讲义最终能够帮助你建立一种新的数学直觉。研究一个复杂对象时，除了询问它由什么构成、满足哪些方程，还可以询问它能够制造什么、能够从中提取什么，以及所有这些操作必须共同遵守怎样的信息量约束。
