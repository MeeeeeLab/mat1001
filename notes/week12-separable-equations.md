# Week 12 · 指数变化与可分离微分方程（7.4）

[返回笔记目录](../README.md) · [一阶线性方程](week12-first-order-linear-equations.md)

已知某个量的变化率与当前量成正比时，可写成 $`y'=ky`$。如果方程的右边能拆成一个只含 $`x`$ 的因子和一个只含 $`y`$ 的因子，就可以分离变量。**除以含 $`y`$ 的因子前，先把它的零点记下来。**

| 英文术语 | 中文 | 读题提示 |
| --- | --- | --- |
| **rate of change is proportional to its current value** | 变化率与当前量成正比 | 列式 $`dy/dt=ky`$，$`k`$ 为常数 |
| **rate constant** | 变化率常数 | $`k`$ 的单位是时间单位的倒数 |
| **exponential growth / decay** | 指数增长 / 衰减 | 对正量，$`k>0`$ 增长，$`k<0`$ 衰减 |
| **separable differential equation** | 可分离微分方程 | 右边可写成 $`g(x)h(y)`$ |
| **constant solution / equilibrium solution** | 常数解 / 平衡解 | 把 $`y\equiv c`$ 和 $`y'=0`$ 代回原式核对 |
| **implicit / explicit solution** | 隐式解 / 显式解 | 隐式解把 $`x,y`$ 写在同一关系式里，显式解写成 $`y=F(x)`$ |
| **initial condition / initial value problem** | 初始条件 / 初值问题 | 用给定的 $`y(x_0)=y_0`$ 确定常数，并确定需要的分支 |

## 1. 由变化率推出指数模型

> 课件 [第 16 页](../references/week12/page-016.webp) · [第 17 页](../references/week12/page-017.webp)

对 $`y\ne0`$ 的分支，将 $`dy/dt=ky`$ 除以 $`y`$，两边对时间积分。

```math
\frac{1}{y}\frac{dy}{dt}=k
\quad\Longrightarrow\quad
\ln\lvert y\rvert=kt+C
\quad\Longrightarrow\quad
y=Ae^{kt},\qquad A=\pm e^C.
```

同一个非零解分支上，$`y`$ 的符号固定，把符号并入 $`A`$。除法时跳过的 $`y\equiv0`$ 代回成立，所以允许 $`A=0`$。若初值给在 $`t=t_0`$，整族可直接写成

```math
y(t)=y_0e^{k(t-t_0)},\qquad y(t_0)=y_0.
```

**核验**　求导得到 $`y'=ky`$，代入 $`t=t_0`$ 得到 $`y_0`$。对 $`y_0>0`$ 而言，$`k>0`$ 时越大长得越快，$`k<0`$ 时越小降得越慢。题目若说每过 $`T`$ 个时间单位变为原来的 $`r>0`$ 倍，则 $`e^{kT}=r`$，故 $`k=\ln(r)/T`$。

## 2. 通用分离步骤与为什么可以这样写

> 课件 [第 18 页](../references/week12/page-018.webp)

对 $`y'=g(x)h(y)`$，先从 $`h(c)=0`$ 找常数解 $`y\equiv c`$，按原式和题目的取值条件核对。在 $`h(y)\ne0`$ 的解分支上，把 $`1/h(y)`$ 与 $`dy`$ 放在同一边。

```math
\frac{dy}{h(y)}=g(x)\,dx
\quad\Longrightarrow\quad
\int\frac{dy}{h(y)}=\int g(x)\,dx.
```

这一步可以用链式法则解释。若 $`H'(y)=1/h(y)`$，则 $`\tfrac{d}{dx}H(y(x))=H'(y(x))y'=g(x)`$。对 $`x`$ 积分就得到 $`H(y(x))=G(x)+C`$，其中 $`G'=g`$。左右各有积分常数时，可以合并成一个。解出 $`y`$ 后，检查定义域和分支，再把 $`y,y'`$ 代回原方程。有初值时，还要核对解的区间包含初值点。

## 3. 例 1　题设如何决定对数和解的符号

> 课件 [第 19 页](../references/week12/page-019.webp)

对 $`y'=(1+y)e^x,\ y>-1`$，题设保证 $`1+y>0`$，所以

```math
\int\frac{dy}{1+y}=\int e^x\,dx
\quad\Longrightarrow\quad
\ln(1+y)=e^x+C
\quad\Longrightarrow\quad
y=Ae^{e^x}-1,\qquad A=e^C>0.
```

求导得到 $`Ae^{e^x}e^x`$，等于 $`(1+y)e^x`$。如果题目允许任意实数 $`y`$，非零因子分支积分会出现 $`\ln\lvert1+y\rvert`$，还应把满足原方程的平衡解 $`y\equiv-1`$ 算进去。本题的 $`y>-1`$ 排除了该解。

## 4. 例 2　隐式关系与解的区间

> 课件 [第 20 页](../references/week12/page-020.webp)

对 $`y(x+1)y'=x(y^2+1)`$，先分离，再把 $`x/(x+1)`$ 写成 $`1-1/(x+1)`$。

```math
\frac{y}{1+y^2}\,dy=\frac{x}{x+1}\,dx
\quad\Longrightarrow\quad
\frac12\ln(1+y^2)=x-\ln\lvert x+1\rvert+C.
```

$`1+y^2`$ 始终为正，$`x+1`$ 要排除零点，故解的区间不能跨过 $`x=-1`$。在满足这个隐式等式的可微分支上，对 $`x`$ 求导，再把分母乘回，即可验回原方程。若进一步开平方求显式解，还要选定正负分支，并检查根号内非负及解的可微性。

**自检**　对 $`y'=xy`$、$`y(0)=0`$，除以 $`y`$ 得到的非零解分支不能代入初值。回到原式，$`y\equiv0`$ 同时满足方程和初值。
