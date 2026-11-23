# Week 11 · 三角换元（8.4）

[返回笔记目录](../README.md) · [Week 7 换元](week7-substitution-area-between-curves.md) · [Week 10 三角积分](week10-integration-parts-trig.md)

根号里的二次式可以借助三角恒等式变成完全平方。做题时先检查能否直接凑微分，再决定是否做三角换元。

| 英文术语 | 中文 | 读题提示 |
| --- | --- | --- |
| **trigonometric substitution** | 三角换元 | 用三角函数表示原变量，再改写被积式 |
| **reference triangle** | 参考直角三角形 | 根据已知的三角比恢复其他比值 |
| **domain restriction** | 定义域限制 | 选定角度区间，使换元可逆，并判断根式化简的符号 |
| **complete the square** | 配方 | 含一次项的二次式，先改写成平方加减常数 |
| **limits of integration** | 积分上下限 | 换成角度变量后，用对应的新上下限 |
| **semiaxis** | 半轴 | 椭圆方程中 $`a,b`$ 是半轴长，整条轴长为 $`2a,2b`$ |

## 1. 看根式选换元，也要看绝对值

> 课件 [第 2 页](../references/week11/page-002.webp) · [第 3 页](../references/week11/page-003.webp) · [第 5 页](../references/week11/page-005.webp)

下表设 $`a>0`$，角度采用弧度。

| 根式 | 换元与微分 | 根式化简 |
| --- | --- | --- |
| $`\sqrt{a^2-x^2}`$ | $`x=a\sin\theta`$，$`dx=a\cos\theta\,d\theta`$ | $`\theta\in[-\pi/2,\pi/2]`$ 时，$`\cos\theta\ge0`$，结果是 $`a\cos\theta`$ |
| $`\sqrt{a^2+x^2}`$ | $`x=a\tan\theta`$，$`dx=a\sec^2\theta\,d\theta`$ | $`\theta\in(-\pi/2,\pi/2)`$ 时，$`\sec\theta>0`$，结果是 $`a\sec\theta`$ |
| $`\sqrt{x^2-a^2}`$ | $`x=a\sec\theta`$，$`dx=a\sec\theta\tan\theta\,d\theta`$ | 先写 $`a\lvert\tan\theta\rvert`$，再按分支决定符号 |

第三行在 $`x\ge a`$ 时选 $`0\le\theta<\pi/2`$，根式为 $`a\tan\theta`$。在 $`x\le-a`$ 时，按课件选 $`\pi/2<\theta\le\pi`$，根式为 $`-a\tan\theta`$。两个分支都用到同一条规则 $`\sqrt{z^2}=\lvert z\rvert`$。

回代时，例如 $`x=a\tan\theta`$ 给出 $`\tan\theta=x/a`$，从 $`1+\tan^2\theta=\sec^2\theta`$ 得到 $`\sec\theta=\sqrt{a^2+x^2}/a`$。参考三角形能帮助恢复边长比，原变量允许为负时，还要按所选角度区间还原符号。

## 2. 配方和凑微分，哪个先做

> 课件 [第 5 页](../references/week11/page-005.webp) · [第 6 页](../references/week11/page-006.webp) · [第 7 页](../references/week11/page-007.webp) · [第 8 页](../references/week11/page-008.webp)

- 遇到 $`\int x/\sqrt{x^2+4}\,dx`$，先看见 $`x\,dx`$，便可直接取 $`u=x^2+4`$，用 $`du=2x\,dx`$。如果分子换成常数 1，凑微分的条件消失，可以试 $`x=2\tan\theta`$。
- 遇到 $`4x^2+9`$，先读成 $`(2x)^2+3^2`$，再令 $`2x=3\tan\theta`$。微分中的系数因此是 $`3/2`$。
- 遇到 $`3-2x-x^2`$，先**配方**成 $`4-(x+1)^2`$，再令 $`x+1=2\sin\theta`$。判断用哪种三角函数时，看配方后的结构。

换元后检查三处：被积式里的 $`x`$、微分 $`dx`$、定积分的上下限。定积分可以全程用新角度计算，也可以先求原函数并回代 $`x`$，再代原上下限。

## 3. 椭圆面积为什么是 $`\pi ab`$

> 课件 [第 4 页](../references/week11/page-004.webp)

椭圆 $`x^2/a^2+y^2/b^2=1`$ 的第一象限边界是 $`y=(b/a)\sqrt{a^2-x^2}`$。利用四个象限对称，将第一象限的面积乘 4。令 $`x=a\sin\theta`$，于是 $`x=0,a`$ 分别对应 $`\theta=0,\pi/2`$。根式贡献 $`a\cos\theta`$，微分也贡献 $`a\cos\theta`$，所以出现 $`\cos^2\theta`$：

```math
A=4\int_0^a \frac{b}{a}\sqrt{a^2-x^2}\,dx
=4ab\int_0^{\pi/2}\cos^2\theta\,d\theta
=4ab\cdot\frac{\pi}{4}=\pi ab.
```

最后一步用 $`\cos^2\theta=(1+\cos 2\theta)/2`$ 降幂。如果题目给整条轴长 $`L,W`$，先各除以 2，得到 $`A=\pi LW/4`$。令 $`a=b=r`$ 时，结果回到圆面积 $`\pi r^2`$。

**自检**　$`\sqrt{x^2-9}`$ 在 $`x<-3`$ 的分支用 $`x=3\sec\theta`$ 后，根式怎么写？按课件选 $`\pi/2<\theta<\pi`$，所以答案是 $`-3\tan\theta`$。
