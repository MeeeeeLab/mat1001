# Week 9：指数、对数与三角积分

[返回目录](../README.md) · [Week 7 换元](week7-substitution-area-between-curves.md)

| 英文术语 | 中文含义 | 读题提示 |
| --- | --- | --- |
| **natural logarithm / natural exponential** | 自然对数 / 自然指数 | $`\ln x`$ 与 $`e^x`$ 互逆 |
| **base / exponent / argument** | 底数 / 指数 / 真数 | 分清哪个量随 x 变化 |
| **change of base** | 换底 | 分母是底数的自然对数 |
| **logarithmic differentiation** | 对数求导法 | 两边取对数，再隐式求导 |
| **antiderivative** | 原函数 | 算完求导验证 |
| **tangent / cotangent** | 正切 / 余切 | 此处 tangent 是函数名，不是切线 |
| **secant / cosecant** | 正割 / 余割 | 此处 secant 是函数名，不是割线 |
| **horizontal / vertical asymptote** | 水平 / 竖直渐近线 | 分别检查无穷远和有限点附近的极限 |

## 1. 自然对数的定义、导数与图像

> **课件：** [第 14 页](../references/week9/page-014.webp)、[第 16 页](../references/week9/page-016.webp)、[第 20 页](../references/week9/page-020.webp)。

对 $`x>0`$，$`\ln x=\int_1^x dt/t`$；微积分基本定理给出 $`(\ln x)'=1/x`$，故它递增；二阶导数为 $`-1/x^2`$，故凹向下。$`x\to0^+`$ 时 $`\ln x\to-\infty`$，竖直渐近线是 $`x=0`$。

## 2. 对数展开先查真数，凑微分时保留绝对值

> **课件：** [第 17 页](../references/week9/page-017.webp)、[第 18 页](../references/week9/page-018.webp)、[第 21 页](../references/week9/page-021.webp)。

$`\ln(uv)=\ln u+\ln v`$、$`\ln(u/v)=\ln u-\ln v`$ 的右边要求 $`u,v>0`$；不能拆 $`\ln(u+v)`$。即使商为正，若分子、分母都负，也不能拆成两个不取绝对值的实对数。


```math
\frac{d}{dx}\ln\lvert u(x)\rvert=\frac{u'(x)}{u(x)},
\qquad
\int\frac{u'(x)}{u(x)}\,dx=\ln\lvert u(x)\rvert+C.
```


在 $`u\ne0`$ 的各区间分别使用。若定积分区间跨越零点，先判断被积函数的奇点及反常积分是否收敛，不能直接跨过去代原函数。

## 3. 复杂三角函数的原函数：把分子凑成分母的导数

> **课件：** [第 21 页](../references/week9/page-021.webp)、[第 24 页](../references/week9/page-024.webp)。

- $`\tan x=\sin x/\cos x`$，分母的导数是 $`-\sin x`$，所以原函数是 $`-\ln\lvert\cos x\rvert+C`$。
- $`\cot x=\cos x/\sin x`$，直接得到 $`\ln\lvert\sin x\rvert+C`$。
- $`\sec x`$：取 $`u=\sec x+\tan x`$，有 $`u'=\sec x\,u`$，故原函数为 $`\ln\lvert u\rvert+C`$。
- $`\csc x`$：取 $`u=\csc x+\cot x`$，有 $`u'=-\csc x\,u`$，故原函数为 $`-\ln\lvert u\rvert+C`$。

公式在无奇点的区间使用。出现 $`\tan(kx)`$ 时别漏 $`1/k`$（$`k\ne0`$）；定积分换元还要同步换上下限。

## 4. 指数与对数互逆，但定义域不能省

> **课件：** [第 28 页](../references/week9/page-028.webp)、[第 41 页](../references/week9/page-041.webp)、[第 43 页](../references/week9/page-043.webp)。

$`\ln(e^x)=x`$ 对所有实数成立；$`e^{\ln x}=x`$ 要求 $`x>0`$。$`e^x`$ 的水平渐近线是 $`y=0`$（$`x\to-\infty`$）。一般底数 $`a>0`$ 时，$`a>1`$ 递增，$`0<a<1`$ 递减；$`a=1`$ 是常数，不可逆。换底 $`\log_a x=\ln x/\ln a`$ 需 $`a>0`$、$`a\ne1`$、$`x>0`$。

## 5. 先区分谁在变，再选求导规则

> **课件：** [第 25 页](../references/week9/page-025.webp)、[第 30 页](../references/week9/page-030.webp)、[第 35 页](../references/week9/page-035.webp)、[第 37 页](../references/week9/page-037.webp)、[第 40 页](../references/week9/page-040.webp)、[第 45 页](../references/week9/page-045.webp)。

| 表达式 | 求导 | 条件 |
| --- | --- | --- |
| $`x^n`$ | $`nx^{n-1}`$ | $`n`$ 固定；任意实数指数统一在 $`x>0`$ 使用 |
| $`a^{u(x)}`$ | $`a^{u(x)}(\ln a)u'(x)`$ | $`a>0`$ 固定；$`a=e`$ 时省去 $`\ln a=1`$ |
| $`\log_a u(x)`$ | $`u'(x)/(u(x)\ln a)`$ | $`u(x)>0`$、$`a>0`$、$`a\ne1`$ |
| $`x^x`$ | $`x^x(\ln x+1)`$ | $`x>0`$；先写成 $`e^{x\ln x}`$ |

对数求导常用于乘积、商和变量幂：令 $`y>0`$，先取 $`\ln y`$ 并化简，再求导得到 $`y'/y`$，最后乘回 $`y`$。对于 $`a>0,a\ne1`$，$`\int a^u\,du=a^u/\ln a+C`$；$`a=1`$ 时直接积分常数 1。

## 6. 课件第 36 页的端点说明需要修正

> **课件：** [第 36 页](../references/week9/page-036.webp)末段。

课件把 $`n=1`$ 也写入“$`x=0`$ 处导数为 0”的范围，但 $`x^1=x`$ 的差商恒为 1。用正侧差商 $`h^{n-1}`$ 检查：$`n>1`$ 时趋于 0；$`n=1`$ 时等于 1。实数幂若只在 $`x\ge0`$ 定义，这里说的是**右导数**；普通双侧导数须有合适的左侧定义并核对左差商。
