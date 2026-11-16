# Week 10：反三角函数、求导与积分

[返回目录](../README.md) · [Week 9 反函数](week9-inverse-functions.md)

**先判断题目要什么：** 求反三角函数值，先找主值区间内的角；求导，先找内层；求积分，先把分母整理成标准形。遇到变上限求导，直接用微积分基本定理和链式法则。

| 英文术语 | 中文 | 读题提示 |
| --- | --- | --- |
| **inverse trigonometric function** | 反三角函数 | 输入比值，输出选定范围内的角 |
| **principal value / principal branch** | 主值 / 主分支 | 输出角必须在指定范围内 |
| **restrict the domain** | 限制定义域 | 让原函数一对一 |
| **reciprocal** | 倒数 | 与反函数不同 |
| **chain rule** | 链式法则 | 复合求导要乘内层导数 |
| **complete the square** | 配方 | 把二次式改写为常数与平方的和或差 |
| **variable upper limit** | 变上限 | 先代上限，再乘上限的导数 |

## 1. 反三角函数在问「哪个角」

> **课件：** [第 2 页](../references/week10/page-002.webp)、[第 3 页](../references/week10/page-003.webp)、[第 5 页](../references/week10/page-005.webp)、[第 8 页](../references/week10/page-008.webp)。

三角函数周期重复，所以要先限制原函数的定义域，再把它反过来。$`\sin^{-1}x`$ 在这里表示 $`\arcsin x`$，而 $`1/\sin x=\csc x`$。

| 函数 | 输入范围 | 输出角范围 |
| --- | --- | --- |
| $`\arcsin x`$ | $`[-1,1]`$ | $`[-\pi/2,\pi/2]`$ |
| $`\arccos x`$ | $`[-1,1]`$ | $`[0,\pi]`$ |
| $`\arctan x`$ | $`\mathbb R`$ | $`(-\pi/2,\pi/2)`$ |
| $`\operatorname{arccot}x`$ | $`\mathbb R`$ | $`(0,\pi)`$ |
| $`\operatorname{arcsec}x`$ | $`\lvert x\rvert\ge1`$ | $`[0,\pi]\setminus\{\pi/2\}`$ |
| $`\operatorname{arccsc}x`$ | $`\lvert x\rvert\ge1`$ | $`[-\pi/2,\pi/2]\setminus\{0\}`$ |

后面三项按本课件的分支约定。例：$`\arcsin(\sin(5\pi/6))=\pi/6`$，因为正弦值是 $`1/2`$，主分支返回 $`\pi/6`$。反过来，$`\sin(\arcsin x)=x`$ 在 $`[-1,1]`$ 全部成立。[第 7 页](../references/week10/page-007.webp) 的余角关系是 $`\arcsin x+\arccos x=\pi/2`$；按主值定义可推广到整个 $`[-1,1]`$。

**求主值只做两步。** 以 $`\arccos(-1/2)`$ 为例：先找余弦为 $`-1/2`$ 的角，再从 $`[0,\pi]`$ 中挑出 $`2\pi/3`$。写 $`-2\pi/3`$ 虽然余弦值也对，但不在主值区间。区别在于：反三角函数只返回一个角；若题目要解 $`\cos\theta=-1/2`$ 的所有实数解，则还要考虑所有符合条件的角和周期。

## 2. 「Theorem 1」指什么？先回到原函数，再取斜率倒数

> **课件：** [第 10 页](../references/week10/page-010.webp)、[第 11 页](../references/week10/page-011.webp)、[第 12 页](../references/week10/page-012.webp)、[第 15 页](../references/week10/page-015.webp)；定理原文见 [Week 9 第 10 页](../references/week9/page-010.webp)。

这里的 Theorem 1 是反函数求导定理。令 $`y=\arcsin u`$，则 $`\sin y=u`$。对 $`x`$ 求导得 $`\cos y\,y'=u'`$；由于主值在对应区间内且 $`\lvert u\rvert<1`$，$`\cos y=\sqrt{1-u^2}>0`$。用相同的反函数思路可得到其余公式。

把定理写成「对应点」更容易读懂：若 $`x_0=f(y_0)`$，反函数在 $`x_0`$ 的斜率是 $`1/f'(y_0)`$（在定理条件下，原斜率非零）。比如求 $`\arcsin`$ 在 $`1/2`$ 的斜率，先找 $`y_0=\pi/6`$，再用 $`1/\cos(\pi/6)=2/\sqrt3`$。这里不能把 $`1/2`$ 直接代进余弦。

反正切也一样。令 $`y=\arctan u`$，由 $`\tan y=u`$ 得 $`\sec^2 y\,y'=u'`$，而 $`\sec^2y=1+\tan^2y=1+u^2`$。所以反正切导数的分母是 $`1+u^2`$，没有根号。

| 复合函数 | 对 x 求导 | 公式条件（u 可导） |
| --- | --- | --- |
| $`\arcsin u,\ \arccos u`$ | $`\dfrac{u'}{\sqrt{1-u^2}},\ -\dfrac{u'}{\sqrt{1-u^2}}`$ | $`\lvert u\rvert<1`$ |
| $`\arctan u,\ \operatorname{arccot}u`$ | $`\dfrac{u'}{1+u^2},\ -\dfrac{u'}{1+u^2}`$ | 任意实数 u |
| $`\operatorname{arcsec}u,\ \operatorname{arccsc}u`$ | $`\dfrac{u'}{\lvert u\rvert\sqrt{u^2-1}},\ -\dfrac{u'}{\lvert u\rvert\sqrt{u^2-1}}`$ | $`\lvert u\rvert>1`$ |

例如 $`(\arcsin(x^2))'=2x/\sqrt{1-x^4}`$，适用于 $`\lvert x\rvert<1`$。反三角函数能在端点取值，并不代表上述求导公式在端点也成立；也不要把 $`\operatorname{arcsec}`$ 分母的绝对值去掉。

## 3. 积分反着认公式：配方、定正参数、查系数

> **课件：** [第 16 页](../references/week10/page-016.webp)、[第 18 页](../references/week10/page-018.webp)。

取 $`a>0`$，常用原函数为：

```math
\int\frac{du}{\sqrt{a^2-u^2}}=\arcsin(u/a)+C,\qquad
\int\frac{du}{a^2+u^2}=\frac1a\arctan(u/a)+C.
```

第一式要求 $`\lvert u\rvert<a`$。同表的第三式在 $`\lvert u\rvert>a`$ 的各区间成立：

```math
\int\frac{du}{u\sqrt{u^2-a^2}}=\frac1a\operatorname{arcsec}\!\left(\frac{\lvert u\rvert}{a}\right)+C.
```

**课件勘误：** 第 16 页总说明写 $`a\ne0`$，但第一式若用 $`\arcsin(u/a)`$，必须取 $`a>0`$；若保留任意非零参数，第一式右边改为 $`\arcsin(u/\lvert a\rvert)+C`$。例如 $`a=-2,u=0`$ 时，原被积式为 $`1/2`$，而 $`\arcsin(u/a)`$ 在该点的导数为 $`-1/2`$。

**配方例：** 求 $`\int dx/(x^2+4x+8)`$。先把分母写成 $`(x+2)^2+4`$，所以 $`u=x+2`$、$`du=dx`$、$`a=2`$。套反正切公式：

```math
\int\frac{dx}{x^2+4x+8}
=\int\frac{du}{4+u^2}
=\frac12\arctan\!\left(\frac{x+2}{2}\right)+C.
```

求导时外面的 $`1/2`$ 再乘内层的 $`1/2`$，得 $`\tfrac14/[1+(x+2)^2/4]=1/[(x+2)^2+4]`$，正好回到原式。看到常数是 4，要识别 $`a^2=4`$，不要把 $`a`$ 也取成 4。

## 4. 你问的复合上限：不用先求原函数

> **前置复习：** [Week 7 第 23 页：FTC1](../references/week7/page-023.webp)、[第 26 页：复合上限](../references/week7/page-026.webp)。以下小例子为两周内容的结合。

记 $`A(s)=\int_0^s f(t)\,dt`$，则 $`A'(s)=f(s)`$。上限是 $`x^2`$ 时，整个函数是 $`A(x^2)`$。所以在 $`f`$ 连续且相关区间有定义时：

```math
\frac{d}{dx}\int_0^{x^2} f(t)\,dt=2x\,f(x^2).
```

例如 $`f(t)=1/(1+t^2)`$，答案是 $`2x/(1+x^4)`$。另一条核验路线是先得到 $`\arctan(x^2)`$，再求导，结果相同。若上下限都随 $`x`$ 变化，上限项减下限项，各自乘相应的导数。

**上下限都变的完整写法。** 若 $`f`$ 连续，且 $`u,v`$ 可导，在积分有定义的范围内，把积分写成 $`A(v(x))-A(u(x))`$。上减下来自积分的拆分，每项都用一次链式法则：

```math
\frac{d}{dx}\int_{u(x)}^{v(x)} f(t)\,dt
=f(v(x))v'(x)-f(u(x))u'(x).
```

例如 $`\int_x^{x^2} \frac{dt}{1+t^2}`$ 的导数为 $`\frac{2x}{1+x^4}-\frac{1}{1+x^2}`$。$`t`$ 只是积分变量；外层对 $`x`$ 求导，不需要先对被积函数求导。

**自检（先遮住答案）：** $`\arcsin(\sin(3\pi/4))`$ 返回哪个角？为何？  
**答案：** $`\pi/4`$。$`\sin(3\pi/4)=\sin(\pi/4)`$，只有后者在反正弦主值区间。
