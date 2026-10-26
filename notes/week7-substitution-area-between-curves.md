# Week 7：换元法、对称性与两曲线间面积

[返回目录](../README.md) · [Week 6 原函数工具](week6-integration-toolkit-supplement.md)

本周正式讲换元法与三角恒等变换，承接此前“复杂三角函数如何找原函数”的疑问。保留通用方法，省略具体作业的长计算。

## 考试术语速查

| 英文术语 | 中文含义 | 读题提示 |
| --- | --- | --- |
| **substitution / change of variables** | 换元 | 函数表达式、微分与积分限对应变换 |
| **Substitution Rule** | 换元法则 | 反向链式法则 |
| **back-substitute** | 回代原变量 | 不定积分完成后通常换回 $`x`$ |
| **transform the limits** | 变换积分限 | $`x=a,b`$ 对应 $`u=g(a),g(b)`$ |
| **trigonometric identity** | 三角恒等式 | identity 是恒等式，不是方程的一组解 |
| **even / odd function** | 偶函数 / 奇函数 | even 对应 $`f(-x)=f(x)`$ |
| **symmetric interval** | 对称区间 | 如 $`[-a,a]`$，不只是任意闭区间 |
| **area between curves** | 两曲线间面积 | 通常要先判上下或左右边界 |
| **bounded above / below by** | 上方 / 下方以……为边界 | 描述区域时用；不是在说函数本身有界 |
| **upper / lower curve** | 上 / 下边界曲线 | 对 $`x`$ 积分取上减下 |
| **right-hand / left-hand curve** | 右 / 左边界曲线 | 对 $`y`$ 积分取右减左 |
| **vertical / horizontal slice** | 竖向 / 横向切片 | 对应 $`dx`$ / $`dy`$ |
| **point of intersection** | 交点 | 积分限可能来自交点，但也要看其他边界 |
| **extraneous root** | 增根 | 平方等变形后须代回原式检查 |

## 1. 换元是反向链式法则，不是只改一个字母

> **课件定位：** [第 38 页：du](../references/week7/page-038.webp)、[第 40 页：定理](../references/week7/page-040.webp)、[第 41 页：步骤](../references/week7/page-041.webp)。

换元（**substitution**）取 $`u=g(x)`$，则 $`du=g'(x)\,dx`$。当 $`g`$ 可导、外层 $`f`$ 在相关值域连续时，用


```math
\int f(g(x))g'(x)\,dx=\int f(u)\,du=F(g(x))+C,\qquad F'=f.
```


步骤：选 $`u`$ → 写 $`du`$ → 把整个被积表达式化为 $`u`$ → 积分 → 不定积分换回原变量 → 求导检查。

如果替换后还混着无法解释的 $`x`$ 与 $`u`$，说明换元尚未完成；不能只把根号或三角内层改名而保留原 $`dx`$。

## 2. 缺少常数因子可补偿，缺少变量因子不可凭空补出

> **课件定位：** [第 39 页：常数补偿](../references/week7/page-039.webp)、[第 44 页：非线性内层的导数因子](../references/week7/page-044.webp)。

例如 $`\int\cos(3x+1)\,dx=\frac13\sin(3x+1)+C`$。乘入 3 的同时要在外面除以 3，保持表达式不变。

而 $`\int\cos(x^2)\,dx`$ 不能直接“除以内层导数 $`2x`$”。正确匹配的形式是 $`\int2x\cos(x^2)\,dx=\sin(x^2)+C`$。除以变量会在求导时产生额外项。

## 3. 多出来的 x 也要一起换，不能扔掉

> **课件定位：** [第 45 页：剩余因子改写](../references/week7/page-045.webp)。

若取 $`u=2x+1`$，则不仅 $`dx=du/2`$，还要把其他 $`x`$ 改写为 $`(u-1)/2`$。一个合法换元应覆盖全部表达式。

例：$`\int x\sqrt{2x+1}\,dx=\frac14\int(u-1)\sqrt u\,du`$。两个 $`1/2`$ 来自不同位置：一个来自 $`x`$，一个来自 $`dx`$。

## 4. 三角积分先分清幂、复合与倍角

> **课件定位：** [第 46 页：降幂与倍角](../references/week7/page-046.webp)。


```math
\sin^2x=\frac{1-\cos2x}{2},\qquad
\cos^2x=\frac{1+\cos2x}{2}.
```


因此 $`\int\sin^2x\,dx=x/2-\sin2x/4+C`$。$`\sin^2x`$ 可以降幂，但 $`\sin(x^2)`$ 不能套这个恒等式；$`\sin(2x)`$ 则直接用常数内层公式。

一般顺序：能化简先化简，再找内层与导数因子；每个负号和常数系数都可用求导检验。

## 5. 定积分换元：表达式、微分、上下限同时对应

> **课件定位：** [第 49 页：定理](../references/week7/page-049.webp)、[第 50 页：两种算法](../references/week7/page-050.webp)、[第 51 页：变换积分限](../references/week7/page-051.webp)。

若 $`g'`$ 在 $`[a,b]`$ 连续，且 $`f`$ 在 $`g([a,b])`$ 上连续，则


```math
\int_a^bf(g(x))g'(x)\,dx=\int_{g(a)}^{g(b)}f(u)\,du.
```


两种一致的做法：①全部换为 $`u`$ 后用 $`u`$ 的上下限；②先求不定积分，换回 $`x`$ 后用原来的 $`a,b`$。不能用 $`u`$ 的原函数代 $`x`$ 的端点。

若 $`g(a)>g(b)`$，保留反向积分限是合法的；若调换顺序，就要加负号。不可为了“上限比下限大”而漏掉符号。

这里的复合形式在上述条件下不要求 $`g`$ 单调；但若换元过程中要用反函数表示 $`x`$，就要另外处理可逆区间和分支。

## 6. 奇偶性简化：先检查对称区间和可积性

> **课件定位：** [第 52 页](../references/week7/page-052.webp)。

对 $`a>0`$ 且函数在 $`[-a,a]`$ 连续（也可推广至黎曼可积）的情形：


```math
f\text{ 为奇函数}\Rightarrow\int_{-a}^af=0,
\qquad f\text{ 为偶函数}\Rightarrow\int_{-a}^af=2\int_0^af.
```


偶函数不要求非负；翻倍的是带符号积分。区间不对称就不能直接使用。奇函数积分为零也不代表总面积为零。

**补充警示：** $`1/x`$ 虽是奇函数，但在 $`[-1,1]`$ 不属于普通黎曼可积，不能据此写积分为 0。对称主值是另外一种概念，本周不展开。

## 7. 面积对 x 积分：每条竖片都是上减下

> **课件定位：** [第 55 页：面积公式](../references/week7/page-055.webp)、[第 57 页：边界变化需分段](../references/week7/page-057.webp)。

如果 $`a<b`$，上下边界连续且 $`f(x)\ge g(x)`$，则 $`A=\int_a^b[f(x)-g(x)]\,dx`$。每条竖片（**vertical slice**）按上减下；不管两条曲线是否都在横轴下方，规则不变。

先画区域或判断大小，找交点及边界切换位置，再决定积分限。两曲线交换上下位置时分段，或写成 $`\int_a^b\lvert f-g\rvert \,dx`$；不要先做有符号积分再把最终答案取绝对值。

交点是重要候选，但区域可能还被坐标轴、竖线等围成，不能只看两曲线交点就遗漏其他边界。

## 8. 面积对 y 积分：每条横片都是右减左

> **课件定位：** [第 58 页：横向切片](../references/week7/page-058.webp)、[第 59 页：减少分段](../references/week7/page-059.webp)。

若 $`c<d`$，右、左边界写成 $`x=R(y),x=L(y)`$，则 $`A=\int_c^d[R(y)-L(y)]\,dy`$。每条横片（**horizontal slice**）按右减左；上下限此时是 **y 的范围**，不是沿用 x 的范围。

选变量看哪个方向的切片更容易描述边界、分段更少。把 $`y=\sqrt x`$ 改写成 $`x=y^2`$ 时保留 $`y\ge0`$；代数改写不能丢掉原分支限制。

## 9. 国内高数补充：区间反射换元，不靠死背新公式

> **补充来源：** [同济大学“定积分的换元法”](https://gaoshutongbu.tongji.edu.cn/info/1059/1214.htm)供延伸练习；[OpenStax §5.5](https://openstax.org/books/calculus-volume-1/pages/5-5-substitution)核对换元条件。以下是由[第 49 页](../references/week7/page-049.webp)自行推导的应用，课件未单列。

对连续函数 $`f`$，作 $`u=a+b-x`$，有


```math
\int_a^b f(x)\,dx=\int_a^b f(a+b-u)\,du.
```


原因是新上下限从 $`b`$ 到 $`a`$，而 $`dx=-du`$，两次反向抵消。若 $`f(x)+f(a+b-x)=K`$，把两种积分表示相加得 $`\int_a^bf=K(b-a)/2`$。

这个结论先要检查恒等关系和积分存在，不能只因图形“看起来对称”就使用。$`[-a,a]`$ 上的奇偶公式可视作反射换元的特例。

## 自检

1. 换元后出现 $`u`$ 的原函数和 $`x`$ 的积分限，哪里没有完成？
2. 两条曲线都在横轴下方时，上减下是否要反过来？
3. 一块区域用竖片要分两段、用横片只需一段，你会如何选择？先写边界，不急着积分。

[定积分与平均值](week7-definite-integrals-average-value.md) · [FTC 与净变化](week7-fundamental-theorem-net-change.md)
