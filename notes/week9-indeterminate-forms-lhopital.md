# Week 9：未定式与洛必达法则

[返回目录](../README.md) · [国内高数补充](domestic-calculus-supplement.md)

| 英文术语 | 中文含义 | 读题提示 |
| --- | --- | --- |
| **indeterminate form** | 未定式 | 只描述各部分的极限形式，未给出答案 |
| **numerator / denominator** | 分子 / 分母 | 分别求导，且核对分母导数 |
| **quotient rule** | 商法则 | 求商的导数，与洛必达不同 |
| **one-sided / two-sided limit** | 单侧 / 双侧极限 | 双侧需两边一致 |
| **apply repeatedly** | 重复使用 | 每次重新检查条件 |
| **common denominator** | 公分母 | 差式常先通分 |
| **take logarithms / exponentiate** | 取对数 / 取指数 | 幂式先取对数，最后恢复原量 |
| **Cauchy's Mean Value Theorem** | 柯西中值定理 | 课件用于说明洛必达的依据 |

## 1. 先判型，再决定能不能用

> **课件：** [第 47 页](../references/week9/page-047.webp)、[第 49 页](../references/week9/page-049.webp)。

课件使用的条件：在相应趋近方向的去心邻域内，$`f,g`$ 可导、$`g'`$ 不为零，原商有定义；分子分母同时趋于 0，或分别趋于带符号的无穷；若导数之商有有限极限或趋于正、负无穷，则：


```math
\lim\frac{f(x)}{g(x)}=\lim\frac{f'(x)}{g'(x)}.
```


这是极限关系，不是函数恒等式，也不是把整个分式按商法则求导。$`0/0`$ 和 $`\infty/\infty`$ 是未定式，不是数值。若导数之商无极限，只说明这一条判据不能给结论，不能倒推原极限不存在。

## 2. 每一步重判，能代入就停

> **课件：** [第 50 页](../references/week9/page-050.webp)、[第 51 页](../references/week9/page-051.webp)。

例如 $`(1-\cos x)/(x+x^2)`$ 在 $`x\to0`$ 时为 $`0/0`$。一次洛必达后是 $`\sin x/(1+2x)`$，此时极限为 $`0/1=0`$。若再求一次导会得到错误的 $`1/2`$。

双侧极限还要看符号：$`\sin x/x^2`$ 在 0 右侧趋于 $`+\infty`$、左侧趋于 $`-\infty`$，所以双侧极限不存在。

## 3. 乘积、差、幂先改写

> **课件：** [第 53 页](../references/week9/page-053.webp)、[第 54 页](../references/week9/page-054.webp)、[第 55 页](../references/week9/page-055.webp)。

| 形式 | 先做什么 |
| --- | --- |
| $`0\cdot\infty`$ | 将一个因子移到分母，检查改写后的商 |
| $`\infty-\infty`$ | 先通分、提因子或乘共轭，视结构而定 |
| $`1^\infty,\ 0^0,\ \infty^0`$ | 正底数时设 $`y=u^v`$，计算 $`\ln y=v\ln u`$ 的极限，再取指数 |

幂式求得 $`\ln y\to L`$ 后，原答案是 $`e^L`$；若 $`L=-\infty`$ 或 $`+\infty`$，原极限分别为 0 或 $`+\infty`$。趋近时底数需保持正，不能只看到极限底数为 0 就直接取对数。

## 4. 第二个重要极限与线性近似的联系

> **课件：** [第 38 页](../references/week9/page-038.webp)、[第 56 页](../references/week9/page-056.webp)。

由 $`\ln x`$ 在 1 的导数定义，$`\ln(1+h)/h\to1`$。对正底数幂先取对数、再用指数函数的连续性：


```math
(1+h)^{1/h}=\exp\!\left(\frac{\ln(1+h)}{h}\right)\longrightarrow e.
```


同一个结论也能用洛必达算对数后的商。写证明时先得到商的极限，再取指数，避免预先假设原幂的极限已经存在。英文题若写 **show that**，需要写出推导；可用 **as required** 或 **Q.E.D.** 收尾。

## 5. 国内高数补充：等价无穷小遇到相减先看抵消

> **补充来源：** [国内高数笔记：等价无穷小与低阶泰勒](domestic-calculus-supplement.md)，内附广州大学及同济大学资料；[OpenStax 洛必达法则](https://openstax.org/books/calculus-volume-1/pages/4-8-lhopitals-rule)。泰勒对照不在本周课件；对应洛必达例题在[第 50 页](../references/week9/page-050.webp)，理论背景见[第 58 页](../references/week9/page-058.webp)。

虽然 $`\sin x\sim x`$，但不能把 $`x-\sin x`$ 逐项替换成 0。主项相消后要保留下一阶：$`\sin x=x-x^3/6+o(x^3)`$，所以 $`(x-\sin x)/x^3\to1/6`$，与课件逐次洛必达一致。

**自检：** 先写出型，再选方法。若一次求导后已变成 $`0/1`$，还应继续洛必达吗？
