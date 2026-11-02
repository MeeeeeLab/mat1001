# Week 8：截面、圆盘与圆环体积

[返回目录](../README.md) · [Week 7 面积与换元](week7-substitution-area-between-curves.md)

## 英语读题速查

| 英文 | 中文 | 读题提示 |
| --- | --- | --- |
| **solid / volume** | 立体 / 体积 | 体积单位是立方单位 |
| **cross-section / cross-sectional area** | 截面 / 截面积 | 一个是图形，一个是面积函数 |
| **perpendicular to / parallel to** | 垂直于 / 平行于 | 决定切片方向 |
| **altitude / vertex** | 高 / 顶点 | down from the vertex 从顶点向下量 |
| **square base / on a side** | 正方形底面 / 边长 | 3 m on a side 是边长 3 m |
| **solid of revolution / axis of revolution** | 旋转体 / 旋转轴 | about the line 指绕该直线 |
| **disk / washer** | 圆盘 / 圆环 | washer 在此不是洗衣机 |
| **outer / inner radius** | 外 / 内半径 | 比较到轴的距离 |
| **bounded by / revolved about** | 由……围成 / 绕……旋转 | 先找区域，再找轴 |
| **Cavalieri's principle** | 卡瓦列里原理 | 等高且各高度截面积相同则等体积 |

## 1. 从黎曼和到体积：截面积乘厚度

> **课件定位：** [第 5 页](../references/week8/page-005.webp)、[第 6 页](../references/week8/page-006.webp)。

垂直于 x 轴切片，截面积为 $`A(x)`$，薄片体积近似 $`A(x)\Delta x`$。在截面积可积等条件下：


```math
V=\int_a^b A(x)\,dx.
```


积分对象是面积，不是边长。先画一片，确定截面形状，再由长度求 $`A`$。若正方形截面边长为 $`s(x)`$，则 $`A=s^2`$；若给的是对角线 $`d`$，则 $`A=d^2/2`$（几何补充推导）。

检验单位：面积 × 厚度 = 体积。积分限沿切片厚度的方向取，不能把纵坐标端点拿来配 $`dx`$。

## 2. 卡瓦列里原理比较截面积，不要求截面形状相同

> **课件定位：** [第 8 页](../references/week8/page-008.webp)。

在同一高度范围内，若两立体每一高度的截面积相同，则体积积分相同。只知道总体高度和某一层面积相同不够，必须对每层都成立。

## 3. 圆盘法：半径是到旋转轴的距离

> **课件定位：** [第 9 页](../references/week8/page-009.webp)、[第 12 页：非坐标轴旋转](../references/week8/page-012.webp)、[第 13 页](../references/week8/page-013.webp)、[第 15 页](../references/week8/page-015.webp)。

截面为实心圆盘时 $`A=\pi R^2`$。绕水平轴用垂直该轴的竖片，通常配 $`dx`$；绕竖直轴用横片，通常配 $`dy`$。

绕 $`y=k`$ 的半径是 $`\lvert y-k\rvert `$，绕 $`x=h`$ 则是 $`\lvert x-h\rvert `$。例如课件绕 $`y=1`$ 的半径为 $`\sqrt x-1`$，不是 $`\sqrt x`$。必须先确认旋转区域确实填满从轴到边界的径向区间，才能用实心圆盘。

## 4. 圆环法是平方差，不是差的平方

> **课件定位：** [第 16 页](../references/week8/page-016.webp)、[第 18 页：对 y 积分](../references/week8/page-018.webp)。


```math
A=\pi(R^2-r^2),\qquad R\ge r\ge0.
```


$`\pi(R-r)^2`$ 是另一只圆的面积，不能用来表示圆环。内半径为 0 时圆环法退化成圆盘法。

外半径是到轴更远的边界，不一定是图上更高的曲线。若轴穿过区域或边界关系改变，先确定旋转后的截面是否有孔，必要时分段；不能不看图就套“上平方减下平方”。

## 5. 统一检查变量、半径和积分限

> **课件定位：** [第 5 页流程](../references/week8/page-005.webp)、[第 15 页](../references/week8/page-015.webp)、[第 18 页](../references/week8/page-018.webp)。

1. 标出区域、轴和一条典型切片。
2. 写出半径或截面边长；所有量改成所选变量的函数。
3. 找切片扫过的区间，处理必要分段。
4. 积分并检查非负性、立方单位和数量级。

换元后表达式、微分、上下限也必须同步，这与 Week 7 的换元原则相同。这里不照抄具体作业的长计算。

## 6. 国内高数补充：微元法与柱壳法的衔接

> **延伸练习：** [同济大学“定积分在几何中的应用”](https://gaoshutongbu.tongji.edu.cn/info/1059/1217.htm)。**柱壳法超出本次课件，来源：** [OpenStax §2.3](https://openstax.org/books/calculus-volume-2/pages/2-3-volumes-of-revolution-cylindrical-shells)，无对应 PPT 页。

国内高数常用“微元法”组织应用题：选微小部分，写它对总量的贡献，再累加。圆盘/圆环使用垂直旋转轴的片；柱壳使用平行于轴的条。

在壳层不重复覆盖、半径和高度非负、所需函数可积的适当情形下，柱壳体积微元为 $`dV=2\pi r h\,dt`$。它可能减少反解函数或分段，但不是本周课件必学公式，先掌握截面法。

**自检：** 一道题给 square cross-sections，给定长度是边长还是对角线？绕 $`y=2`$ 时，为什么不能直接用函数值当半径？
