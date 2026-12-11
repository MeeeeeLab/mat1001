# Week 13 · 线性阻力运动与混合问题（16.3）

[返回笔记目录](../README.md) · [Week 12 一阶线性微分方程](week12-first-order-linear-equations.md) · [相线与终端速度](week13-autonomous-equations.md)

两类应用都要先说清未知函数的含义和单位。运动题可先由净力求速度，再积分求位移。混合题把溶质总量作为未知函数，用流入和流出的溶质速率列方程。

| 英文术语 | 中文 | 读题提示 |
| --- | --- | --- |
| **resistance proportional to velocity** | 阻力与速度成正比 | 选定正向以后，阻力的带符号值为 $`-kv`$ |
| **coast / displacement** | 惯性滑行 / 位移 | 位置的导数是速度，求位移时积速度 |
| **well-mixed solution** | 充分混合的溶液 | 出口的溶质浓度等于罐内当时的浓度 |
| **amount / concentration** | 总量 / 浓度 | 罐内溶质量 $`y`$ 除以体积 $`V`$ 得浓度 |
| **inflow rate / outflow rate** | 流入体积速率 / 流出体积速率 | 例如 L/min，乘浓度后才得到 kg/min |
| **arrival rate / departure rate** | 溶质流入速率 / 流出速率 | 总量的导数等于前者减后者 |

## 1. 只有线性阻力时，先求速度再求位移

> 课件 [第 10 页](../references/week13/page-010.webp) · [第 11 页](../references/week13/page-011.webp)

质量 $`m>0`$ 为常数，若滑行方向上的净力为 $`-kv`$（$`k>0`$），由牛顿第二定律得 $`mv'=-kv`$。取 $`v(0)=v_0>0,\ s(0)=0`$，则

```math
v(t)=v_0e^{-(k/m)t},\qquad
s(t)=\int_0^t v(u)\,du=\frac{mv_0}{k}\bigl(1-e^{-(k/m)t}\bigr).
```

**滑冰例题。** $`m=90\ \text{kg}`$，$`k=5\ \text{kg/s}`$，初速 3.3 m/s，目标速度 0.3 m/s。

```math
3.3e^{-t/18}=0.3
\quad\Longrightarrow\quad
t=18\ln11\approx43.16\ \text{s},\qquad
\lim_{t\to\infty}s(t)=\frac{90(3.3)}5=59.4\ \text{m}.
```

**课件笔误。** 第 11 页第一行计算把 $`3.3e^{-t/18}`$ 中的 3.3 写成了 33。题干、代入数据和下一行 $`e^{-t/18}=1/11`$ 都对应 3.3。

模型中的速度对每个有限的 $`t`$ 都大于 0，但趋于 0。课件所问的「停下前滑行多远」用总位移的极限回答。到达 0.3 m/s 时的位移则为 $`59.4(1-1/11)=54.0`$ m。

## 2. 混合题先写体积，再列溶质收支

> 课件 [第 12 页](../references/week13/page-012.webp) · [第 13 页](../references/week13/page-013.webp)

设流入、流出的体积速率分别为常数 $`q_{\mathrm{in}},q_{\mathrm{out}}`$，来液的溶质浓度为 $`c_{\mathrm{in}}`$，罐内溶质总量为 $`y(t)`$。在罐中尚有溶液且未溢出的模型区间内，

```math
V(t)=V_0+(q_{\mathrm{in}}-q_{\mathrm{out}})t,\qquad
\frac{dy}{dt}=q_{\mathrm{in}}c_{\mathrm{in}}-q_{\mathrm{out}}\frac{y(t)}{V(t)}.
```

流入和流出项的单位都是质量/时间。例如 $`(\mathrm{L/min})(\mathrm{kg/L})=\mathrm{kg/min}`$。罐内浓度随时间变，用当前的 $`y(t)/V(t)`$。两种体积流速相等时，才可以直接把 $`V(t)`$ 换成常数 $`V_0`$。

## 3. 储罐例题的积分因子和初值

> 课件 [第 13 页](../references/week13/page-013.webp) · [第 14 页](../references/week13/page-014.webp)

初始体积为 10,000 L，初始添加剂为 50 kg。来液以 200 L/min 输入，浓度为 0.2 kg/L，混合液以 220 L/min 流出。因此 $`V(t)=10000-20t`$，且模型用在 $`0\le t<500`$ 分钟。

```math
y'+\frac{220}{V(t)}y=40,\qquad y(0)=50.
```

**课件笔误。** 第 13 页流出项的中间一行误乘了 200。根据出口 220 L/min 的条件，流出项应为 $`220y/V(t)`$，与同一页最后列出的方程一致。

因 $`V'=-20`$，积分 $`220/V`$ 得 $`-11\ln V`$。取积分因子 $`\mu=V^{-11}`$，两边同乘后再积分。

```math
(V^{-11}y)'=40V^{-11}
\quad\Longrightarrow\quad
V^{-11}y=0.2V^{-10}+C
\quad\Longrightarrow\quad
y=0.2V+CV^{11}.
```

代入 $`y(0)=50`$ 得 $`C=-1950/10000^{11}`$。所以 20 分钟时

```math
y(20)=0.2(9600)-1950\left(\frac{9600}{10000}\right)^{11}
\approx675.43\ \text{kg}.
```

若题目改问浓度，再除以 9600 L，约为 0.07036 kg/L。公式可用初值 $`2000-1950=50`$ 和导数代回原方程两步核验。

**自检**　若来液为清水，流入的体积速率可以大于零，而溶质流入项等于零。流出项仍按罐内浓度乘流出体积速率。
