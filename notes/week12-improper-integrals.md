# Week 12 · 反常积分（8.8）

[返回笔记目录](../README.md) · [Week 11 数值积分](week11-numerical-integration.md)

遇到**反常积分（improper integral）**，先圈出无穷端和被积函数无界的位置。把每个问题点单独写成极限，再判断极限是否为有限实数。能求原函数时可以直接算，题目只问敛散性时通常可以比较。

| 英文术语 | 中文 | 读题提示 |
| --- | --- | --- |
| **infinite limit of integration** | 无穷积分限 | 上限为 $`\infty`$ 或下限为 $`-\infty`$，属于第一类 |
| **infinite discontinuity / singularity** | 无穷间断 / 奇点 | 检查端点，也检查区间内部 |
| **one-sided limit** | 单侧极限 | 从积分区间这一侧靠近问题点 |
| **converges / diverges** | 收敛 / 发散 | 有限极限对应收敛。趋向无穷或极限不存在都属于发散 |
| **investigate convergence / evaluate** | 判断敛散性 / 求值 | 前者可以用比较法，后者还要给出收敛时的值 |
| **direct comparison test** | 直接比较判别法 | 建立同一段上的不等式 |
| **limit comparison test** | 极限比较判别法 | 比值趋于正的有限常数时，两积分同敛散 |

## 1. 积分限无穷时怎样取极限

> 课件 [第 2 页](../references/week12/page-002.webp) · [第 3 页](../references/week12/page-003.webp) · [第 4 页](../references/week12/page-004.webp)

先截成有限区间。若两端都是无穷，可选任意有限分点 $`c`$，分别取极限。下面最后一式要求左右两项各自收敛。

```math
\begin{aligned}
\int_a^\infty f(x)\,dx &= \lim_{R\to\infty}\int_a^R f(x)\,dx,\\
\int_{-\infty}^b f(x)\,dx &= \lim_{L\to-\infty}\int_L^b f(x)\,dx,\\
\int_{-\infty}^\infty f(x)\,dx &= \int_{-\infty}^c f(x)\,dx+\int_c^\infty f(x)\,dx.
\end{aligned}
```

**例 1（分部积分）**　从 1 积到 $`R`$，取 $`u=\ln x`$，$`dv=x^{-2}\,dx`$，得到

```math
\int_1^R\frac{\ln x}{x^2}\,dx
=\left[-\frac{\ln x+1}{x}\right]_1^R
=1-\frac{\ln R+1}{R}
\quad\Longrightarrow\quad
\int_1^\infty\frac{\ln x}{x^2}\,dx=1.
```

这里 $`\ln R/R\to0`$ 可用洛必达验证。对 $`-(\ln x+1)/x`$ 求导可验回被积函数。

**例 2（双侧无穷）**　$`\int_{-\infty}^{\infty}dx/(1+x^2)`$ 在 0 拆开，用原函数 $`\arctan x`$ 算出两边各为 $`\pi/2`$，故积分为 $`\pi`$。反过来，$`x/(1+x^2)`$ 虽为奇函数，右半边积分趋于 $`+\infty`$，左半边趋于 $`-\infty`$。对称区间 $`[-R,R]`$ 上的积分恒为 0，但按反常积分的定义，全实轴上的积分发散。

## 2. 被积函数在有限点无界时怎样拆分

> 课件 [第 6 页](../references/week12/page-006.webp) · [第 7 页](../references/week12/page-007.webp) · [第 8 页](../references/week12/page-008.webp)

在左端 $`a`$ 无界时从右侧靠近，在右端 $`b`$ 无界时从左侧靠近。奇点 $`c`$ 在区间内部时，两边都要做极限。

```math
\begin{aligned}
\int_a^b f(x)\,dx
&= \lim_{\varepsilon\to0^+}\int_{a+\varepsilon}^b f(x)\,dx
&&\text{(left endpoint)},\\
\int_a^b f(x)\,dx
&= \lim_{\varepsilon\to0^+}\int_a^{b-\varepsilon} f(x)\,dx
&&\text{(right endpoint)},\\
\int_a^b f(x)\,dx
&= \lim_{\varepsilon\to0^+}\int_a^{c-\varepsilon} f(x)\,dx
  +\lim_{\delta\to0^+}\int_{c+\delta}^b f(x)\,dx
&&\text{(interior point)}.
\end{aligned}
```

这些式子分别假定其余区间是正常的。一个单侧极限发散，整题就发散。有多个奇点、两端都无界，或同时有奇点和无穷端时，多选几个普通分点，让每个反常项只处理一个问题点。

**例 3（无界但收敛）**　$`\int_0^3 dx/(x-1)^{2/3}`$ 在 $`x=1`$ 拆开。这里 $`(x-1)^{2/3}=(\sqrt[3]{x-1})^2`$，左右都能在实数范围内计算。

```math
\begin{aligned}
\int_0^1 \frac{dx}{(x-1)^{2/3}}
&=\lim_{b\to1^-}\left[3\sqrt[3]{x-1}\right]_0^b=3,\\
\int_1^3 \frac{dx}{(x-1)^{2/3}}
&=\lim_{a\to1^+}\left[3\sqrt[3]{x-1}\right]_a^3=3\sqrt[3]{2}.
\end{aligned}
```

所以总值为 $`3+3\sqrt[3]{2}`$。作对照，$`\int_0^1 dx/(1-x)`$ 的截断积分为 $`-\ln(1-b)`$，$`b\to1^-`$ 时趋于 $`+\infty`$。

## 3. 无穷远与零点附近的 p 型积分

> 课件 [第 5 页](../references/week12/page-005.webp) · [第 11 页](../references/week12/page-011.webp)。零点端的通用条件由同一个幂函数原函数推得。

| 典型积分 | 收敛条件 | 收敛时的值 |
| --- | --- | --- |
| $`\int_1^\infty x^{-p}\,dx`$ | $`p>1`$ | $`1/(p-1)`$ |
| $`\int_0^1 x^{-p}\,dx`$ | $`p<1`$ | $`1/(1-p)`$ |

$`p\ne1`$ 时，原函数是 $`x^{1-p}/(1-p)`$。在无穷远，要 $`1-p<0`$ 才会趋于 0。在 $`0^+`$，要 $`1-p>0`$ 才会趋于 0。**$`p=1`$ 时两者都发散**，因为要取 $`\ln x`$ 在对应端的极限。若奇点在 $`x=c`$，比较的是距离 $`\lvert x-c\rvert`$ 的幂。

## 4. 怎样确定直接比较的不等式方向

> 课件 [第 9 页](../references/week12/page-009.webp) · [第 10 页](../references/week12/page-010.webp) · [第 11 页](../references/week12/page-011.webp)

在要判断的尾部，若 $`f,g`$ 连续且 $`0\le f(x)\le g(x)`$，则 **大者积分收敛，小者也收敛**。**小者积分发散，大者也发散**。原理是有限截断积分保留原不等式，而且非负函数的截断面积随范围扩大而不减少。遇到有限奇点，同样可以在其单侧截去一小段后比较。

- $`x\ge1`$ 时，$`x^2\ge x`$，所以 $`0\le e^{-x^2}\le e^{-x}`$。积分 $`\int_1^\infty e^{-x}\,dx=e^{-1}`$ 收敛，于是 $`\int_1^\infty e^{-x^2}\,dx`$ 收敛。
- $`x\ge1`$ 时，$`1/\sqrt{x^2-0.1}\ge1/x`$。右边的积分发散，故左边也发散。
- $`0<x\le\pi/2`$ 时，$`0\le\cos x/\sqrt{x}\le1/\sqrt{x}`$。在 0 附近，右边是 $`p=1/2`$ 的收敛型。

## 5. 极限比较怎样判断同敛散

> 课件 [第 12 页](../references/week12/page-012.webp) · [第 13 页](../references/week12/page-013.webp) · [第 14 页](../references/week12/page-014.webp)

如果 $`f,g`$ 在无穷远的尾部为正且连续，且

```math
\lim_{x\to\infty}\frac{f(x)}{g(x)}=L,\qquad 0<L<\infty,
```

它们的反常积分同敛散。因为充分靠后时，$`f(x)`$ 可以被 $`g(x)`$ 的两个正倍数夹住。比值极限等于 0 或无穷时，**不能套用这个双向结论**。

例如 $`f(x)=(1-e^{-x})/x`$ 小于 $`1/x`$，这个不等式配上发散的 $`\int_1^\infty dx/x`$，直接比较无法定论。改算 $`f(x)/(1/x)=1-e^{-x}\to1`$，于是 $`\int_1^\infty f(x)\,dx`$ 发散。另外，$`1/(1+x^2)`$ 与 $`1/x^2`$ 的比值也趋于 1，但从 1 积到无穷的值分别为 $`\pi/4`$ 和 1。比较法判断敛散，要求数值仍需另外算。

**自检**　$`\int_0^\infty x^{-1/2}\,dx`$ 在哪里拆？可在 1 拆。0 附近收敛，无穷端发散，所以整个积分发散。
