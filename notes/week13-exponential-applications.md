# Week 13 · 指数增长、衰减与牛顿冷却定律（7.4）

[返回笔记目录](../README.md) · [Week 12 指数变化与分离变量](week12-separable-equations.md) · [用相线分析冷却](week13-autonomous-equations.md)

题目给两个时刻的数据时，先确定**哪个量在按固定比例变化**。酵母和放射性衰减用当前量，牛顿冷却定律用物体与环境的温差。写好随时间变化的式子，再用数据求常数或所需时间。

| 英文术语 | 中文 | 读题提示 |
| --- | --- | --- |
| **unlimited population growth** | 无限制种群增长 | 假设相对增长率为正常数 |
| **relative growth rate / rate constant** | 相对增长率 / 变化率常数 | $`y'/y=k`$，单位是时间单位的倒数 |
| **doubling time** | 倍增时间 | 目标量是初始量的两倍 |
| **radioactive decay / half-life** | 放射性衰减 / 半衰期 | 每过一个半衰期，当前剩余量减半 |
| **surrounding medium / ambient temperature** | 周围介质 / 环境温度 | 牛顿冷却模型中环境温度按常量处理 |
| **Newton's law of cooling** | 牛顿冷却定律 | 变化率与相对于环境的温差有关 |

## 1. 把变化比例换成指数模型

> 课件 [第 2 页](../references/week13/page-002.webp) · [第 3 页](../references/week13/page-003.webp) · [第 4 页](../references/week13/page-004.webp)

若 $`y'=ky`$、$`y(0)=y_0>0`$，则 $`y(t)=y_0e^{kt}`$。若已知经过 $`T>0`$ 时间后变成原来的 $`r>0`$ 倍，或已知要达到的目标 $`y_*`$，有

```math
k=\frac{\ln r}{T},\qquad
t=\frac{\ln(y_*/y_0)}{k}\quad(k\ne0).
```

**酵母例题。** 按题干用克和分钟，$`y(0)=29,\ y(30)=37`$，所以 $`k=\ln(37/29)/30`$。倍增的目标是 58 克，满足题设的低于 100 克条件。用未舍入的 $`k`$ 算得 $`t=30\ln2/\ln(37/29)\approx85.36`$ 分钟，课件约为 85.38 分钟，取整后均约为 85 分钟。第 3 页右图的轴标用小时和毫克，这道题的代入以文字题干为准。

**每年减少 20%。** 一年后的保留比例为 $`0.8`$，所以 $`k=\ln0.8`$，数量为 $`10000(0.8)^t`$。从 10,000 降到 1,000 的时间是 $`\ln(0.1)/\ln(0.8)\approx10.32`$ 年。这里两个对数都为负，商为正。若题目直接给的是瞬时相对变化率 $`y'/y=-0.2`$，才在指数中用 $`k=-0.2`$。

## 2. 半衰期和测年先把「衰减了多少」换成剩余量

> 课件 [第 5 页](../references/week13/page-005.webp) · [第 6 页](../references/week13/page-006.webp) · [第 7 页](../references/week13/page-007.webp)

本节用 $`\lambda>0`$ 表示衰变常数，讲义在衰变模型中用 $`k>0`$ 表示同一常数。设半衰期为 $`T_{1/2}`$，则

```math
y(t)=y_0e^{-\lambda t},\qquad
e^{-\lambda T_{1/2}}=\frac12,\qquad
T_{1/2}=\frac{\ln2}{\lambda},\qquad
\frac{y(t)}{y_0}=2^{-t/T_{1/2}}.
```

$`\lambda=0.005`$ 每天时，半衰期约 139 天。碳-14 的例题给 $`T_{1/2}=5730`$ 年，并说原有放射性核素已衰减 10%，因此代入剩余比例 $`0.9`$。

```math
2^{-t/5730}=0.9
\quad\Longrightarrow\quad
t=-5730\frac{\ln(0.9)}{\ln 2}\approx871\ \text{years}.
```

## 3. 牛顿冷却定律让温差按指数衰减

> 课件 [第 8 页](../references/week13/page-008.webp) · [第 9 页](../references/week13/page-009.webp)

设物体温度为 $`H(t)`$，环境恒温为 $`H_s`$。温差 $`D=H-H_s`$ 满足 $`D'=H'=-kD`$，因为 $`H_s`$ 的导数是零。温差解出来，再加回环境温度。

```math
H'=-k(H-H_s),\qquad
H(t)=H_s+(H_0-H_s)e^{-kt},\qquad k>0.
```

在煮鸡蛋的例题里，$`H_s=18,\ H(0)=98,\ H(5)=38`$。初始温差为 80，5 分钟时温差为 20，所以 $`e^{-5k}=20/80=1/4`$，即 $`k=\ln4/5`$。到 $`20^\circ\mathrm C`$ 时温差为 2。

```math
e^{-kt}=\frac{2}{80}=\frac1{40},\qquad
t=\frac{5\ln40}{\ln4}\approx13.30\ \text{min}.
```

题目问 **how much longer**，从第 5 分钟开始还需约 **8.30 分钟**。若初温低于环境，温差为负且其绝对值变小，物体就会升温。

**自检**　环境为 20°C，物体刚开始为 60°C，经过一个温差减半的时间后，温度为 40°C，因为初始温差 40°C 减到 20°C，再加回环境温度。
