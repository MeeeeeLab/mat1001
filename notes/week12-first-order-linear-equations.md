# Week 12 · 一阶线性微分方程（16.2）

[返回笔记目录](../README.md) · [可分离微分方程](week12-separable-equations.md) · [Week 10 分部积分](week10-integration-parts-trig.md)

看到 $`y'`$ 和 $`y`$ 都只出现一次幂、系数只含 $`x`$，先试着把式子改写成 $`y'+P(x)y=Q(x)`$。一阶线性方程用**积分因子（integrating factor）**把左边合成一个乘积的导数。

| 英文术语 | 中文 | 读题提示 |
| --- | --- | --- |
| **first-order linear differential equation** | 一阶线性微分方程 | $`y,y'`$ 不互乘，不放在正弦、指数等非线性函数里 |
| **standard form** | 标准形式 | 先把 $`y'`$ 的系数化为 1，再把含 $`y`$ 项移到左边 |
| **continuous coefficients** | 连续系数 | 在同一解区间上，$`P(x),Q(x)`$ 都连续 |
| **integrating factor** | 积分因子 | 由左边的 $`P(x)`$ 决定，乘在方程的每一项上 |
| **product rule** | 乘积法则 | $`(\mu y)'=\mu y'+\mu' y`$ |
| **find the particular solution satisfying …** | 求满足给定条件的特解 | 通解算出后代入初值确定常数 |

## 1. 先读准标准形式中的 P 和 Q

> 课件 [第 35 页](../references/week12/page-035.webp) · [第 36 页](../references/week12/page-036.webp)

例如题目给 $`xy'=x^2+3y,\ x>0`$。除以 $`x`$，把含 $`y`$ 的项移到左边，得

```math
y'-\frac3x y=x,\qquad P(x)=-\frac3x,\qquad Q(x)=x.
```

读 $`P`$ 时把负号一起带上。$`P,Q`$ 可以是非线性的 $`x`$ 函数，例如 $`\sin x`$。这里的“线性”描述的是方程包含未知函数 $`y`$ 和导数 $`y'`$ 的方式。比如 $`y'=x(1+y^2)`$ 可分离，但由于有 $`y^2`$，它不属于本节的一阶线性形式。指数模型 $`y'=ky`$ 两种方法都能求。

## 2. 积分因子来自乘积法则

> 课件 [第 37 页](../references/week12/page-037.webp) · [第 38 页](../references/week12/page-038.webp)

设 $`P,Q`$ 在所求区间连续，要让乘积法则的第二项正好是 $`\mu P y`$，就选 $`\mu'=\mu P`$。可以取正的积分因子 $`\mu(x)=e^{\int P(x)\,dx}`$，其中指数里任取 $`P`$ 的一个原函数即可。方程乘上它后，

```math
\begin{aligned}
\mu y'+\mu P y &= \mu Q,\\
(\mu y)' &= \mu Q,\\
y &= \frac{1}{\mu}\left(\int \mu Q\,dx+C\right).
\end{aligned}
```

最后一行的积分号表示选定的一个原函数，$`C`$ 是通解里的任意常数。指数中的原函数加常数只会给 $`\mu`$ 多乘一个正的常数，求解时这个倍数可以消去。给定初值 $`y(x_0)=y_0`$ 时，还可以直接从 $`x_0`$ 积到 $`x`$，用 $`\mu(x)y(x)=\mu(x_0)y_0+\int_{x_0}^{x}\mu(t)Q(t)\,dt`$ 确定解。

## 3. 例 1　化标准式后求通解

> 课件 [第 39 页](../references/week12/page-039.webp)

接第 1 节的 $`y'-3y/x=x`$。在 $`x>0`$ 上，$`\mu=e^{-3\ln x}=x^{-3}`$。右边同样乘 $`x^{-3}`$，所以

```math
(x^{-3}y)'=x^{-2}
\quad\Longrightarrow\quad
x^{-3}y=-x^{-1}+C
\quad\Longrightarrow\quad
y=-x^2+Cx^3,\qquad x>0.
```

核验 $`y'=-2x+3Cx^2`$，代入 $`y'-3y/x`$ 后含 $`C`$ 的项相消，结果为 $`x`$。

## 4. 例 2　积分因子与分部积分结合

> 课件 [第 40 页](../references/week12/page-040.webp)

求 $`3xy'-y=\ln x+1,\ x>0`$ 且 $`y(1)=-2`$ 的解。先除以 $`3x`$，得到 $`P=-1/(3x)`$、$`Q=(\ln x+1)/(3x)`$ 和 $`\mu=x^{-1/3}`$。

```math
(x^{-1/3}y)'=\frac13(\ln x+1)x^{-4/3}.
```

右边积分时取 $`u=\ln x+1`$、$`dv=\frac13x^{-4/3}\,dx`$，故 $`v=-x^{-1/3}`$。分部积分给出

```math
\begin{aligned}
x^{-1/3}y
&=-x^{-1/3}(\ln x+1)+\int x^{-4/3}\,dx+C\\
&=-x^{-1/3}(\ln x+4)+C,\\
y&=-\ln x-4+Cx^{1/3}.
\end{aligned}
```

代入初值有 $`-2=-4+C`$，所以 $`y=2x^{1/3}-\ln x-4`$。求导得 $`y'=\tfrac23x^{-2/3}-1/x`$，代回得到 $`3xy'-y=\ln x+1`$，且 $`y(1)=-2`$。

**自检**　把 $`2y'-6y=4x`$ 化成标准形式。应有 $`P=-3`$、$`Q=2x`$、$`\mu=e^{-3x}`$，相乘后右边为 $`2xe^{-3x}`$。
