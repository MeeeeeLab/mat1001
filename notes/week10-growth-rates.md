# Week 10：增长率比较、O 与 o

[返回目录](../README.md) · [Week 9 洛必达使用条件](week9-indeterminate-forms-lhopital.md)

| 英文术语 | 中文 | 读题提示 |
| --- | --- | --- |
| **grows faster / slower than** | 增长更快 / 更慢 | 先看要求的趋近方向 |
| **grows at the same rate** | 同阶增长 | 本课件要求比值趋于有限正数 |
| **for sufficiently large x** | 对充分大的 x | 允许忽略起初有限的范围 |
| **little-oh / smaller order** | 小 o / 更低的阶 | 比值趋于 0 |
| **big-oh / at most the order of** | 大 O / 至多同阶 | 只要求最终有常数上界 |
| **bounded above** | 有上界 | 可以有振荡，不需要收敛 |

## 1. 用比值比较，不看某一段谁更高

> **课件：** [第 21 页](../references/week10/page-021.webp)、[第 22 页](../references/week10/page-022.webp)。

对充分大的 $`x`$，设 $`f,g`$ 为正。若 $`f/g\to0`$，则 $`f`$ 比 $`g`$ 慢；若 $`f/g\to+\infty`$，则 $`f`$ 比 $`g`$ 快；若趋于有限正数，两者同阶。只有比值趋于 1 才称渐近等价。例如 $`2x`$ 和 $`x`$ 同阶但不渐近等价。

常见顺序：$`\ln x`$ 比任意固定正幂 $`x^p`$ 慢，$`x^p`$ 又比固定底数 $`a>1`$ 的 $`a^x`$ 慢。比较 $`\ln x/x^p`$ 可用一次洛必达得 $`1/(p x^p)\to0`$。比较 $`x^p/a^x`$ 可先取对数，得到 $`p\ln x-x\ln a\to-\infty`$，再取指数。

## 2. 大 O 是上界，小 o 更强

> **课件：** [第 24 页](../references/week10/page-024.webp)、[第 25 页](../references/week10/page-025.webp)。

对充分大的 $`x`$，若 $`f(x)\le M g(x)`$，其中 $`M>0`$ 固定，则 $`f=O(g)`$。若 $`f/g\to0`$，则 $`f=o(g)`$，也一定是 $`O(g)`$。例如 $`x=O(x)`$ 但 $`x\ne o(x)`$；而 $`x^2=o(x^3)`$。

**与数据结构的联系（补充）：** 说一个运行时间是 $`O(n^2)`$，只给了上界；即使实际是线性的也成立。说 $`\Theta(n^2)`$ 才表示同时有同阶下界；比值不必收敛。自拟反例：$`f(x)=x(2+\sin x)`$ 与 $`g(x)=x`$ 互为大 O，但比值振荡，不能按课件的比值定义断言同阶增长。

**自检：** 题目问 `at most the order of` 时，证明比值最终有上界就够，还是必须求出极限？
