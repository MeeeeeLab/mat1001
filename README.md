# MAT1001：核心知识点与易错辨析

根据此前数学聊天中的疑问，对照上传的 Week 1–13 课件整理，并补全与这些问题相关的核心工具。保留概念辨析；具体作业的题号、数据和长计算省略，小例子只用于说明可迁移的方法。

## 笔记目录

| 笔记 | 核心内容 |
| --- | --- |
| [Week 1：函数基础、重要极限与连续性工具](notes/week1-functions-important-limits.md) | 定义域、复合函数、极限运算法则、夹逼、重要三角极限、连续延拓、介值定理 |
| [Week 2：极限、连续、可导与端点辨析](notes/week2-limits-continuity-differentiability.md) | 极限与导数、左右极限与左右导数、连续三条件、可导与连续、端点约定 |
| [Week 2：渐近线与基础求导法则](notes/week2-asymptotes-derivative-rules.md) | 水平、竖直、斜渐近线，无穷远极限，幂、积、商法则，切线 |
| [Week 3：导数符号、变化率、链式法则与隐函数辨析](notes/week3-rates-chain-rule-implicit.md) | 速度与速率、负号、求导变量、等式求导、先求导再代瞬间值 |
| [Week 3：三角、复合与隐函数求导工具](notes/week3-derivative-toolbox.md) | 六个三角导数、弧度、多层复合、二阶隐函数求导、切线与法线 |
| [Week 4：线性近似、微分与误差](notes/week4-linear-approximation.md) | 近似中心，$`a`$、$`x`$、$`x-a`$，$`\Delta y`$ 与 $`dy`$，常用近似，相对变化 |
| [Week 4：临界点、极值、中值定理与单调性](notes/week4-critical-points-extrema.md) | 临界点、端点、局部与绝对极值、一阶检验、闭区间法、Rolle 与中值定理 |
| [Week 5：凹凸性、拐点、二阶导数与作图](notes/week5-concavity-curve-sketching.md) | 凹凸与单调、切线和割线、近似高低估、拐点候选、二阶检验、高阶补充 |
| [Week 5：最优化建模、端点与物理意义](notes/week5-applied-optimization.md) | 目标与约束、可行域、全局最优、整数与边界、折射与费马原理、利润和平均成本 |
| [Week 5：牛顿法与收敛陷阱](notes/week5-newtons-method.md) | 切线迭代、逐轮计算、循环与错误根、停止条件与局部二次收敛补充 |
| [Week 6：原函数、不定积分与初值](notes/week6-antiderivatives-initial-values.md) | 求导核验、任意常数、反向链式系数、线性运算、初值与运动 |
| [Week 6：有限和与黎曼和](notes/week6-finite-sums-riemann-sums.md) | Σ、等分与不等分、左右中点、Δx 配对、区间识别、位移与路程 |
| [Week 6 高数衔接：怎样寻找原函数](notes/week6-integration-toolkit-supplement.md) | 幂公式例外、第一类换元、三角化简、定积分与原函数的后续联系 |
| [Week 7：定积分、可积性与平均值](notes/week7-definite-integrals-average-value.md) | 黎曼可积、间断与积分、正负面积、平均值与积分中值定理；英语术语表 |
| [Week 7：FTC、变限积分与净变化](notes/week7-fundamental-theorem-net-change.md) | FTC1/2、上下限求导、链式法则、净变化、位移与路程；英语术语表 |
| [Week 7：换元、对称性与两曲线间面积](notes/week7-substitution-area-between-curves.md) | 换元完整性、积分限、三角恒等式、奇偶、竖片与横片、反射换元；英语术语表 |
| [Week 8：截面与旋转体体积](notes/week8-volumes-cross-sections.md) | 截面、半径、圆盘与圆环、柱壳补充；英语读题 |
| [Week 8：弧长与旋转曲面面积](notes/week8-arc-length-surface-area.md) | 弧长微元、根号与绝对值、侧面积；英语读题 |
| [Week 8：功与液体压力](notes/week8-work-fluid-forces.md) | 弹簧、提绳、抽水、液体力、单位检查；英语读题 |
| [Week 9：反函数与反函数求导](notes/week9-inverse-functions.md) | 单射、定义域限制、对应点斜率；英语读题 |
| [Week 9：指数、对数与三角积分](notes/week9-logarithms-exponentials.md) | 对数定义域、凑微分、变量幂求导；英语读题 |
| [Week 9：未定式与洛必达](notes/week9-indeterminate-forms-lhopital.md) | 判型、停止条件、重要极限、泰勒对照；英语读题 |
| [Week 10：反三角函数与复合上限](notes/week10-inverse-trig.md) | 主值、Theorem 1、配方、积分参数订正；英语读题 |
| [Week 10：增长率比较](notes/week10-growth-rates.md) | 同阶、大 O、小 o、洛必达；英语读题 |
| [Week 10：分部积分与三角积分](notes/week10-integration-parts-trig.md) | 选 u、端点项、递推、降幂及积化和差；英语读题 |
| [Week 11 · 三角换元](notes/week11-trigonometric-substitution.md) | 三类根式、角度区间与绝对值、椭圆面积、配方 |
| [Week 11 · 有理函数与部分分式](notes/week11-partial-fractions.md) | 真分式、重复与不可约因式、四次和五次分母、求系数 |
| [Week 11 · 数值积分](notes/week11-numerical-integration.md) | 左右端点、中点、梯形、辛普森及误差上界 |
| [Week 12 · 反常积分](notes/week12-improper-integrals.md) | 双侧拆分、两类 p 型积分、直接比较与极限比较 |
| [Week 12 · 指数变化与可分离微分方程](notes/week12-separable-equations.md) | 指数增长与衰减、平衡解、分离变量、隐式解 |
| [Week 12 · 初值问题、斜率场与欧拉法](notes/week12-slope-fields-eulers-method.md) | 代入核验、画方向场、欧拉递推和误差 |
| [Week 12 · 一阶线性微分方程](notes/week12-first-order-linear-equations.md) | 标准形式、积分因子、通解与特解 |
| [Week 13 · 指数增长、衰减与牛顿冷却定律](notes/week13-exponential-applications.md) | 比例与速率、倍增时间、半衰期、温差模型 |
| [Week 13 · 线性阻力运动与混合问题](notes/week13-resistance-mixtures.md) | 滑行距离、进出流量、可变体积和积分因子 |
| [Week 13 · 自治方程、相线与稳定性](notes/week13-autonomous-equations.md) | 平衡解、相线、凹凸、冷却与终端速度 |
| [Week 13 · 逻辑斯蒂增长与环境承载量](notes/week13-logistic-growth.md) | 相对增长率、长期趋势、S 形曲线与增长最快点 |
| [国内高数补充](notes/domestic-calculus-supplement.md) | 无穷小的阶、指数型重要极限、等价替换、指数对数求导、洛必达、低阶泰勒、单调有界数列；Week 5–6 补充见相应主题笔记 |

连续性在 Week 1，导数及可微性在 Week 2；为了方便辨析，相关概念仍放在同一篇中。相关变化率在 Week 3 末尾预告、Week 4 正式展开，保留在原变化率笔记中。

## 后续课件笔记的默认格式

- 结合此前疑问，突出重点、易错点和可复用的方法。
- **重点标注专业术语英语词汇**：正文首次出现时给出英文与中文，各主题附术语速查表和易混辨析，方便全英考试读题。
- 课件内容附实际页码与预览；超出课件的高数补充明确标记，并提供来源。
- 按主题合并整理，核验公式和链接后同步本仓库。

## 怎样使用页码链接

每个编号知识点开头都有**课件定位**或**来源定位**。点击课件页码，直接打开对应页的独立图片预览；页码采用原 PDF 从 1 开始的实际页面顺序。页内保留原课件内容和批注。

[查看全部已引用课件页面](references/README.md)。课件未直接收录的推论会注明“补充”；国内高数补充提供相应高校资料或教材来源链接。

## 最容易记错的几句话

- 极限看函数值趋向哪里；导数看差商趋向哪里。
- 可导一定连续；连续不一定可导。
- 左右极限相等，只解决双侧极限是否存在；还不能保证连续或可导。
- 端点按定义域和课件的单侧导数约定处理。
- 分母为零只给竖直渐近线的候选位置，约分后可能只是一个空点。
- 复合求导要保留内层，再乘内层导数；求时间变化率要看清 $`dx/dt`$。
- 线性近似用中心处的 $`f'(a)`$；$`dy`$ 估计变化量，新值还要加回 $`f(a)`$。
- 临界点只是极值的候选位置；闭区间求绝对极值还要比较端点。
- 等价替换遇到相减先检查主项是否抵消；洛必达每用一次都检查条件。

## Week 5 易错提醒

- $`f'>0`$ 看上升，$`f''>0`$ 看斜率增加；二者不同。
- $`f''=0`$ 不保证拐点；拐点也不要求二阶导数存在。
- 二阶极值检验先要求驻点；检验失败不等于没有极值。
- 最优化先定可行域；内部驻点不自动是全局最优。
- 牛顿法求零点，可能循环、发散或收敛到其他根。

## Week 6 易错提醒

- 原函数靠求导验证；一般不定积分要保留任意常数。
- 除以常数内层系数，不等于能除以任意内层导数。
- 等分区间的总长度 = 段数 × Δx；和式前的系数还可能含函数常数。
- 左和与上和不是同一概念，单调性决定左右估计方向。
- 不等分黎曼和要看最长小段趋于零，不能只看段数增加。
- 累积速度得到位移，累积速率得到路程。

## Week 7 易错提醒

- 可积不要求处处连续；某一种取样和收敛也不单独保证可积。
- 平均值是积分除以区间长度；连续性保证取到平均值。
- FTC1 求导、FTC2 求值；变下限求导带负号，复合限还要乘导数。
- 定积分与总面积、位移与路程，分别区分有符号累积与绝对量。
- 换元后的表达式、微分、积分限要使用同一变量。
- 区域对 x 积分上减下，对 y 积分右减左。

仓库现址：[MeeeeeLab/mat1001](https://github.com/MeeeeeLab/mat1001)。

更新：2026-12-11。
