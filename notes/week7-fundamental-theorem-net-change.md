# Week 7：微积分基本定理、变限积分与净变化

[返回目录](../README.md)

Week 6 的原函数与黎曼和在这里正式连接起来。FTC 编号按本课件：FTC1 是变上限积分求导，FTC2 是原函数代端点。

## 考试术语速查

| 英文术语 | 中文含义 | 读题提示 |
| --- | --- | --- |
| **Fundamental Theorem of Calculus (FTC)** | 微积分基本定理 | 本课件 Part 1 求导，Part 2 求积分值 |
| **Evaluation Theorem** | 定积分求值定理 | 原函数上限值减下限值 |
| **antiderivative** | 原函数 | $`F'=f`$；不要误用 $`f`$ 的端点值 |
| **accumulation function** | 累积函数 | 如 $`A(x)=\int_a^x f(t)\,dt`$；解释性补充术语 |
| **dummy variable** | 占位变量 | 如被积式中的 $`t`$，不是外部自变量 $`x`$ |
| **variable upper / lower limit** | 变化的积分上限 / 下限 | variable 在这里意为“变化的” |
| **chain rule** | 链式法则 | 上限为 $`g(x)`$ 时乘 $`g'(x)`$ |
| **net change** | 净变化量 | 末值减初值；不是末值本身 |
| **rate of change** | 变化率 | 对变化率积分得到净变化 |
| **displacement** | 位移 | 累积带符号速度 |
| **total distance traveled** | 总路程 | 累积速率 $`\lvert v\rvert `$ |

## 1. 固定上下限给一个数，变上限定义一个函数

> **课件定位：** [第 23 页：FTC1](../references/week7/page-023.webp)。

设 $`f`$ 在 $`[a,b]`$ 连续，定义累积函数（**accumulation function**）$`A(x)=\int_a^x f(t)\,dt`$。这里 $`t`$ 只是占位变量（**dummy variable**），$`x`$ 决定累积到哪里。FTC1 给出 $`A'(x)=f(x)`$（区间内部），并且 $`A`$ 在闭区间连续。

不必先求出显式原函数，便能求 $`A'`$。$`f`$ 不必非负；$`A`$ 累积的是有符号的量。也不要误写成 $`A'(x)=f'(x)`$。

## 2. 上限是复合函数，要乘上限的导数

> **课件定位：** [第 25 页：例子](../references/week7/page-025.webp)、[第 26 页：链式法则](../references/week7/page-026.webp)。

在 $`f`$ 连续、$`g`$ 可导且相关积分有定义的条件下：


```math
\frac d{dx}\int_a^{g(x)} f(t)\,dt=f(g(x))g'(x).
```


例如 $`\frac d{dx}\int_0^{x^2}\cos t\,dt=2x\cos(x^2)`$。代入上限只是第一步，不能漏掉 $`2x`$。所有相关区间须落在 $`f`$ 的连续范围内。

## 3. 下限变化先反向；上下限都变就两项相减

> **课件定位：** [第 25–26 页：变下限](../references/week7/page-025.webp)、[第 26 页](../references/week7/page-026.webp)。两限同变公式是由课件性质得到的补充推论。


```math
\frac d{dx}\int_{g(x)}^a f(t)\,dt=-f(g(x))g'(x),
```


```math
\frac d{dx}\int_{u(x)}^{v(x)}f(t)\,dt
=f(v(x))v'(x)-f(u(x))u'(x).
```


条件同前：$`f`$ 在覆盖所需积分区间的区间连续，$`u,v`$ 可导。例如 $`\int_x^{x^2}\cos t\,dt`$ 的导数是 $`2x\cos(x^2)-\cos x`$。

**易错提醒：** 这些公式针对被积函数仅依赖积分变量 $`t`$ 的形式。若被积式还显含外部参数 $`x`$，不能只代上下限；例如 $`\int_0^1x\,dt=x`$，对 $`x`$ 求导为 1，虽然两个端点都固定。

## 4. FTC2：求原函数后，上限值减下限值

> **课件定位：** [第 27 页：FTC2](../references/week7/page-027.webp)。

若 $`f`$ 在 $`[a,b]`$ 连续且 $`F'=f`$，则


```math
\int_a^b f(x)\,dx=F(b)-F(a).
```


比较的是**原函数**在两个端点的值，不是 $`f(b)-f(a)`$。任意常数在相减时消去，定积分数值后不再加 $`C`$。

算完可用符号与范围快速检查：非负函数在正向区间上的积分应非负；第 7 周第一篇中的上下界估计也可排除明显错误。

若被积函数在区间内有奇点，不能直接跨过去套公式。比如 $`1/x^2`$ 在 $`[-1,1]`$ 内有奇点，直接代 $`-1/x`$ 会给出负数，这是越过适用条件的信号；反常积分另有定义。

## 5. 净变化与总变化：位移和路程的区别

> **课件定位：** [第 29 页：净变化定理](../references/week7/page-029.webp)、[第 30 页：物理解释](../references/week7/page-030.webp)、[第 31 页：速度变号](../references/week7/page-031.webp)。

在可应用 FTC 的条件下，$`Q(b)-Q(a)=\int_a^bQ'(t)\,dt`$。积分得到净变化（**net change**），末值还要加回初值 $`Q(a)`$。

| 已知量 | 所求量 | 表达式，$`a<b`$ |
| --- | --- | --- |
| 速度 $`v=s'`$ | 位移 | $`\int_a^b v(t)\,dt`$ |
| 速度 $`v`$ | 总路程 | $`\int_a^b\lvert v(t)\rvert \,dt`$ |
| 初始位置 $`s(a)`$ 和速度 | 最终位置 | $`s(a)+\int_a^b v(t)\,dt`$ |

路程题先找速度零点及变号，分段处理绝对值；不能把净位移最后取绝对值就当成总路程。

## 6. 国内高数衔接：积分上限函数的增减与凹凸

> **补充推论：** 由[第 23 页 FTC1](../references/week7/page-023.webp)结合 Week 4–5 导数判别得到。参考[OpenStax §5.3](https://openstax.org/books/calculus-volume-1/pages/5-3-the-fundamental-theorem-of-calculus)；不把推论假装成新的课件原句。

对 $`A(x)=\int_a^xf(t)\,dt`$：$`f>0`$ 的区间上 $`A`$ 递增，$`f<0`$ 时递减；如果进一步 $`f`$ 可导，则 $`A''=f'`$，由 $`f`$ 的增减判断 $`A`$ 的凹凸。

注意层次：判断 $`A`$ 的极值候选看 $`f=A'`$；判断 $`A`$ 的凹凸看 $`f'=A''`$。$`f(c)=0`$ 仍只是 $`A`$ 的驻点条件，是否极值还要检查变号。

## 自检

1. 不求 $`\int\cos(t^2)\,dt`$，能否直接求 $`\frac d{dx}\int_0^x\cos(t^2)\,dt`$？
2. 把这个上限从 $`x`$ 改为 $`x^2`$，答案需要怎样调整？
3. 已知某段速度为负但加速度为正，累积位置函数在下降还是上升？凹凸又怎样？

[定积分与平均值](week7-definite-integrals-average-value.md) · [换元与面积](week7-substitution-area-between-curves.md)
