# Week 8：弧长与旋转曲面面积

[返回目录](../README.md)

## 英语读题速查

| 英文 | 中文 | 易混提示 |
| --- | --- | --- |
| **arc length / length of a curve** | 弧长 | 沿曲线走过的长度 |
| **line segment / chord** | 线段 / 弦 | 两端点直线距离 |
| **smooth / continuously differentiable** | 光滑 / 连续可微 | 本节使用连续一阶导数条件 |
| **vertical tangent** | 竖直切线 | 可考虑把 x 写成 y 的函数 |
| **differential arc length** | 弧长微元 | $`ds`$ 与 $`dx`$ 通常不同 |
| **surface of revolution** | 旋转曲面 | 旋转一条曲线得到的面 |
| **surface area / lateral surface area** | 表面积 / 侧面积 | 注意是否含底面 |
| **frustum / slant height** | 截体（本节为圆台）/ 斜高 | 斜高不是竖直高度 |
| **excluding the base** | 不包含底面 | 要算侧面，不加底面积 |

## 1. 弧长不是曲线下面积，也不是端点直线距离

> **课件定位：** [第 20 页](../references/week8/page-020.webp)。

对 $`a<b`$ 且 $`f'`$ 在 $`[a,b]`$ 连续的曲线 $`y=f(x)`$：


```math
L=\int_a^b\sqrt{1+[f'(x)]^2}\,dx.
```


每小段用斜线段长度逼近，来自勾股定理。被积式使用导数，不是 $`f(x)^2`$。弧长至少为端点直线距离，也至少为水平跨度；这些是算后检查，不是通用求值公式。

## 2. 根号下凑成平方后，仍要检查绝对值

> **课件定位：** [第 22 页](../references/week8/page-022.webp)。

$`\sqrt{q(x)^2}=\lvert q(x)\rvert `$，不是无条件等于 $`q(x)`$。课件中正区间上的 $`x^2/4+1/x^2`$ 为正，所以可以去绝对值；其他区间需另查符号。

先完整求导，再平方、加 1、化简。不要把 $`\sqrt{1+u^2}`$ 拆成 $`1+\lvert u\rvert `$。

## 3. dy 形式与弧长微元：改写必须连端点一起改

> **课件定位：** [第 23 页](../references/week8/page-023.webp)、[第 25 页](../references/week8/page-025.webp)。

对 $`x=g(y)`$、$`g'`$ 连续、$`c<d`$：


```math
L=\int_c^d\sqrt{1+[g'(y)]^2}\,dy.
```


若原 $`dy/dx`$ 在端点无界，可考虑改用这一形式，检查新函数及导数是否满足条件；分支不唯一时需要分段。

沿 x 增大方向，$`ds=\sqrt{1+(dy/dx)^2}\,dx`$。用长度元素理解时，$`ds`$ 非负；反向走曲线不能把长度积分算成负数。

## 4. 旋转曲面面积：周长乘弧长微元

> **课件定位：** [第 28 页](../references/week8/page-028.webp)、[第 29 页](../references/week8/page-029.webp)、[第 31 页](../references/week8/page-031.webp)。

对相应光滑曲线绕轴生成且不重复覆盖的曲面，基本结构是 $`S=\int2\pi r\,ds`$。课件的非负函数绕坐标轴公式为：


```math
S_x=\int_a^b2\pi f(x)\sqrt{1+[f'(x)]^2}\,dx,
```



```math
S_y=\int_c^d2\pi g(y)\sqrt{1+[g'(y)]^2}\,dy.
```


半径仍是到轴的非负距离。不能漏掉弧长因子而写成 $`\int2\pi f(x)\,dx`$，也不能用体积的 $`\pi r^2`$ 代替周长。

绕其他平行轴时，用到该轴的距离替换半径；若曲线旋转后重复覆盖同一面，不能盲目把重叠部分重复计入。

## 5. 侧面积与总表面积要看题目措辞

> **课件定位：** [第 32 页](../references/week8/page-032.webp)。

课件圆锥例子明确写 lateral surface area，excluding the base，所以不加底面积。若题目要封闭立体的 total surface area，需要按边界补上相应底面、端面等。

**补充自拟检验：** 半径 $`r`$、高 $`h`$ 的圆柱侧面，$`ds=dx`$，得 $`S=2\pi rh`$；圆盘截面体积则是 $`V=\pi r^2h`$。二者单位分别是平方、立方单位。

**国内高数衔接：** [同济大学几何应用资料](https://gaoshutongbu.tongji.edu.cn/info/1059/1217.htm)供练习；[OpenStax §2.4](https://openstax.org/books/calculus-volume-2/pages/2-4-arc-length-of-a-curve-and-surface-area)用于核对条件。这里以“微小长度/面积贡献”统一理解公式，不额外背未经条件检查的变式。

**自检：** 弧长、旋转曲面面积、旋转体体积，分别积分什么？题目说 excluding the base，会影响哪一步？
