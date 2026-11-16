# Week 10：分部积分与三角积分

[返回目录](../README.md) · [Week 7 换元](week7-substitution-area-between-curves.md)

| 英文术语 | 中文 | 读题提示 |
| --- | --- | --- |
| **integration by parts** | 分部积分 | 从乘积求导公式倒推 |
| **choose u and dv** | 选 u 与 dv | u 要求导，dv 要积分 |
| **boundary term** | 端点项 | 定积分分部时，uv 也要代上下限 |
| **reduction formula** | 递推 / 降阶公式 | 将高幂积分化到低幂 |
| **odd / even power** | 奇次幂 / 偶次幂 | 看指数，不是看函数奇偶性 |
| **power-reduction identity** | 降幂恒等式 | 同次偶数幂常用倍角降幂 |
| **product-to-sum identity** | 积化和差公式 | 不同频率的正弦、余弦相乘常用 |

## 1. 换元与分部，先看哪个能降低难度

> **课件：** [第 27 页](../references/week10/page-027.webp)、[第 28 页](../references/week10/page-028.webp)、[第 29 页](../references/week10/page-029.webp)。

若能看出内层和它的导数，先试换元。若看到乘积、又很难直接换元，试把求导会简化的一项选为 $`u`$，把容易积分的部分连同 $`dx`$ 选为 $`dv`$。由 $`(uv)'=u'v+uv'`$：

```math
\int u\,dv=uv-\int v\,du.
```

比如 $`\int\ln x\,dx`$ 可视作 $`\int(\ln x)\cdot1\,dx`$，取 $`u=\ln x,\ dv=dx`$，得到 $`x\ln x-x+C`$（$`x>0`$）。求导是 $`\ln x+1-1=\ln x`$，用它检查符号。

## 2. 可以重复、降阶，或把原积分移回左边

> **课件：** [第 30 页](../references/week10/page-030.webp)、[第 31 页](../references/week10/page-031.webp)、[第 32 页](../references/week10/page-032.webp)。

多项式乘指数，选多项式为 $`u`$ 可以逐步降次数。若两次分部得到原积分，例如 $`\int e^x\cos x\,dx`$，把它当未知量移项再解；过程只保留一个最终积分常数。若看到较低次幂的同类积分，则可整理成递推。

> **定积分端点：** [第 34 页](../references/week10/page-034.webp)。

```math
\int_a^b u\,v'\,dx=[uv]_a^b-\int_a^b v\,u'\,dx.
```

积分限仍是原变量的范围；新积分和端点项都不能漏。**国内高数补充：** [同济大学《高等数学同步课堂》习题选解](https://gaoshutongbu.tongji.edu.cn/xtxj/2.htm) 的“定积分的分部积分法”可用来练端点项和符号。把第 32 页的余弦幂递推应用到 $`[0,\pi/2]`$，端点项两端都为零，得到下面的练习结论（课件未单列）：

```math
I_n=\int_0^{\pi/2}\cos^n x\,dx,\qquad
I_n=\frac{n-1}{n}I_{n-2}\quad(n\ge2,\ n\text{ 为整数}).
```

从 $`I_0=\pi/2`$、$`I_1=1`$ 出发，就能递推出偶数次和奇数次的积分。例如 $`I_4=(3/4)(1/2)I_0=3\pi/16`$。

## 3. 同一角度的正弦余弦幂：看指数奇偶

> **课件：** [第 36 页](../references/week10/page-036.webp)、[第 37 页](../references/week10/page-037.webp)、[第 39 页](../references/week10/page-039.webp)。以下规则适用于非负整数次幂。

| 形式 | 优先策略 |
| --- | --- |
| 正弦幂为奇数 | 留一个 $`\sin x\,dx`$，用 $`u=\cos x`$；注意负号 |
| 余弦幂为奇数 | 留一个 $`\cos x\,dx`$，用 $`u=\sin x`$ |
| 两者都是偶数 | 用 $`\sin^2 x=(1-\cos2x)/2`$、$`\cos^2 x=(1+\cos2x)/2`$ 降幂 |

若两者都奇，任一路线都可以。课件例 $`\sin^3x\cos^2x`$ 换到 $`u=\cos x`$，被积式变成 $`(u^4-u^2)\,du`$；负号来自 $`du=-\sin x\,dx`$。

## 4. 看到根号、正割或不同频率的乘积怎么办

> **课件：** [第 40 页](../references/week10/page-040.webp)、[第 41 页](../references/week10/page-041.webp)、[第 42 页](../references/week10/page-042.webp)、[第 43 页](../references/week10/page-043.webp)、[第 44 页](../references/week10/page-044.webp)。

- **根号：** $`\sqrt{1+\cos4x}=\sqrt2\,\lvert\cos2x\rvert`$。只有在 $`\cos2x\ge0`$ 的区间才直接去绝对值；若跨越变号点就分段。
- **正切与正割：** 尝试留 $`\sec^2x\,dx`$ 配 $`u=\tan x`$，或留 $`\sec x\tan x\,dx`$ 配 $`u=\sec x`$，并用 $`\sec^2x=1+\tan^2x`$ 化简。只剩 $`\sec^3 x`$ 时，可按课件用分部再移项。
- **不同频率：** $`\sin(mx)\cos(nx)=[\sin((m+n)x)+\sin((m-n)x)]/2`$。负频率用奇偶性处理；若出现 $`\cos 0`$，按常数 1 积分。

**自检：** $`\sin^5x\cos^2x`$ 要留哪个因子？若根号化简后区间里 $`\cos2x`$ 会变号，怎样调整积分？
