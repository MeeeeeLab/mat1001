# Week 7：定积分、可积性与函数平均值

[返回目录](../README.md) · [Week 6 黎曼和](week6-finite-sums-riemann-sums.md)

围绕“和式的极限是什么”“不连续还能积分吗”“average value 是什么”整理。页码均为上传 PDF 的实际页序。

## 考试术语速查

| 英文术语 | 中文含义 | 读题提示 |
| --- | --- | --- |
| **definite integral** | 定积分 | 固定端点时结果是数，不是 $`F(x)+C`$ |
| **integrand** | 被积函数 | $`\int_a^b f(x)\,dx`$ 中的 $`f(x)`$ |
| **limits / bounds of integration** | 积分限 | upper limit 上限，lower limit 下限 |
| **variable of integration** | 积分变量 | 看 $`dx`$、$`dt`$、$`dy`$ 分别对应谁 |
| **Riemann integrable** | 黎曼可积 | 足够细的各种黎曼和有共同极限 |
| **partition / norm of a partition** | 划分 / 划分范数 | 范数是最长小段宽度 |
| **piecewise continuous** | 分段连续 | 不等于处处连续；仍可能可积 |
| **jump discontinuity** | 跳跃间断 | 与 removable discontinuity（可去间断）区分 |
| **signed area / net area** | 有符号面积 / 净面积 | 上方正、下方负，可以抵消 |
| **total area** | 总几何面积 | 非负，不能让正负区域抵消 |
| **average value / mean** | 函数平均值 | 积分除以区间长度，不是端点平均 |
| **Mean Value Theorem for Integrals** | 积分中值定理 | 取到平均高度；不是导数的中值定理 |

## 1. 定积分要求各种足够细的划分、取样都趋于同一个值

> **课件定位：** [第 2 页：定义](../references/week7/page-002.webp)。

若 $`a<b`$，对划分（**partition**）$`P`$ 和取样点（**sample point**）$`c_k`$，考察 $`\sum f(c_k)\Delta x_k`$。当最长小段 $`\lVert P\rVert \to0`$ 时，无论怎样划分、怎样在每段取点，都趋于同一有限值 $`J`$，才定义定积分（**definite integral**）$`\int_a^b f(x)\,dx=J`$。

找到某一种取样序列收敛，不足以单独证明黎曼可积。已知连续等可积条件后，才可放心选最方便的左、右或中点和计算。

积分变量是占位符，$`\int_a^b f(x)\,dx=\int_a^b f(t)\,dt`$；换名字要同时替换函数中的变量与微分，不能改变上下限所代表的数。

## 2. 连续保证可积；不连续不等于不能积分

> **课件定位：** [第 4 页：连续和分段连续](../references/week7/page-004.webp)、[第 5 页：Dirichlet 函数](../references/week7/page-005.webp)。

有限闭区间上的连续函数黎曼可积（**Riemann integrable**）。标准的分段连续函数（**piecewise continuous**，有限分段，各段连续且端点单侧极限有限）也可积；有限个跳跃不妨碍积分。

不能把课件“有限跳跃”的表述扩张为“其余地方即使无界也能直接积分”：例如 $`1/x`$ 在 0 附近无界，不属于闭区间上普通黎曼积分的情形，要另谈反常积分。

Dirichlet 函数在有理点为 1、无理点为 0。每个非零长度小区间都有两类点，所以在 $`[0,1]`$ 上取有理样点和恒为 1，取无理样点和恒为 0，没有共同黎曼积分值。课件第 6 页的 Lebesgue 积分是选读，本篇不展开另一套积分理论。

## 3. 正负面积可以抵消，几何面积不能抵消

> **课件定位：** [第 13 页：跨横轴的有符号面积](../references/week7/page-013.webp)、[第 34 页：正负抵消](../references/week7/page-034.webp)、[第 35 页：面积流程](../references/week7/page-035.webp)。

对 $`a<b`$，定积分累积带符号的量：横轴上方为正、下方为负。总几何面积是 $`\int_a^b\lvert f(x)\rvert \,dx`$，通常不等于 $`\lvert \int_a^b f(x)\,dx\rvert `$。

例如 $`\int_{-1}^1x\,dx=0`$，但总面积为 1。积分为零不代表函数处处为零，也不代表图像没有面积。

面积计算先找零点和其他可能改变符号的位置，按符号拆区间，再把各段面积相加。

## 4. 基本运算法则：上下限方向也带符号

> **课件定位：** [第 7 页：性质表](../references/week7/page-007.webp)。


```math
\int_b^a f=-\int_a^b f,\qquad \int_a^a f=0,
```


```math
\int_a^b(\alpha f+\beta g)=\alpha\int_a^b f+\beta\int_a^b g,
\qquad \int_a^c f+\int_c^b f=\int_a^b f.
```


省略的微分均为同一积分变量；相关函数须在涉及区间可积。区间可加性按方向使用，不是把积分值一律取正。

**补充反例：** 不能将乘积的积分拆成积分的乘积：$`\int_0^1x^2\,dx=1/3`$，但 $`(\int_0^1x\,dx)^2=1/4`$。

## 5. 不会求原函数，也能估计积分的范围

> **课件定位：** [第 7 页：比较与最小最大值估计](../references/week7/page-007.webp)。

若 $`a<b`$，$`m\le f(x)\le M`$，则 $`m(b-a)\le\int_a^b f\le M(b-a)`$。若 $`f\le g`$ 且均可积，则 $`\int_a^b f\le\int_a^b g`$。

方向依赖 $`a<b`$；上下限反过来时要先调整方向。函数有负值时也能比较，不需要先把它变成面积。

## 6. average value 是平均高度，不是两个端点取平均

> **课件定位：** [第 15 页：定义](../references/week7/page-015.webp)。

对 $`a<b`$ 且 $`f`$ 可积，


```math
f_{\mathrm{avg}}=\frac1{b-a}\int_a^b f(x)\,dx.
```


“总累积量 ÷ 区间长度”得到平均高度，与函数值单位相同。它一般不等于 $`[f(a)+f(b)]/2`$，也不等于 $`f((a+b)/2)`$。

**自拟辨析：** $`f(x)=x^2`$ 在 $`[0,1]`$ 的平均值为 $`1/3`$，端点平均为 $`1/2`$，中点函数值为 $`1/4`$，三个量不同。

## 7. 积分中值定理：平均值存在，不等于函数必取到它

> **课件定位：** [第 19 页：定理](../references/week7/page-019.webp)、[第 20 页：不连续反例](../references/week7/page-020.webp)。

如果 $`f`$ 在 $`[a,b]`$ 连续且 $`a<b`$，则至少存在 $`c\in[a,b]`$，使 $`f(c)=f_{\mathrm{avg}}`$，即 $`\int_a^b f=f(c)(b-a)`$。

仅可积时，平均值仍有定义，但未必被取到。课件的跳跃例子只取 0 和 1，平均值为 $`1/2`$，却没有一点函数值等于 $`1/2`$。

不要与拉格朗日中值定理混淆：这里联系的是**函数值与平均高度**；拉格朗日定理联系的是**导数与平均变化率**。也不保证 $`c`$ 唯一或等于中点。

## 8. 国内高数衔接：非负连续函数积分为零，才可推出恒为零

> **补充来源：** [同济大学“定积分的概念与性质”](https://gaoshutongbu.tongji.edu.cn/info/1059/1212.htm)供延伸练习。下述为依据课件比较性质的自行推导；**课件未单列这个结论**，基础见[第 7 页](../references/week7/page-007.webp)。

若 $`f\ge0`$ 且在 $`[a,b]`$ 连续、$`a<b`$，那么 $`\int_a^b f=0`$ 可推出 $`f\equiv0`$。理由：如果某点 $`f(c)>0`$，连续性保证附近一小段上 $`f`$ 都不低于某个正数，从而积分严格为正，矛盾。

连续性不可随意删除：只在某一点取 1、其他点取 0 的函数黎曼积分为 0，却不是恒零。非负条件也不可删除，第 3 节的 $`f(x)=x`$ 就是反例。

## 自检

- “积分为零”“平均值为零”“某处函数值为零”“处处为零”之间，分别需要什么条件才能推出？
- 一个函数只有跳跃间断，为什么仍可能有积分，但不能保证取到平均值？

[微积分基本定理](week7-fundamental-theorem-net-change.md) · [换元与面积](week7-substitution-area-between-curves.md)
