<!-- ===== PDF PAGE 81 ===== -->
60
$$\frac{DB}{Dt}=\frac{\partial B}{\partial t}+(\boldsymbol v\cdot\nabla)B=\left(\frac{\partial}{\partial t}+\boldsymbol v\cdot\nabla\right)B \tag{B2.4.8}$$
上式中算子符号 $\nabla$ 定义为
$$\nabla=\frac{\partial}{\partial x}\boldsymbol i+\frac{\partial}{\partial y}\boldsymbol j+\frac{\partial}{\partial z}\boldsymbol k \tag{B2.4.9}$$
设 $B=\boldsymbol v$，$x,y,z$，流场加速度可表为
动画：B2.4.3 迁移加速度
$$\boldsymbol a=\frac{D\boldsymbol v}{Dt}=\frac{\partial\boldsymbol v}{\partial t}+(\boldsymbol v\cdot\nabla)\boldsymbol v \tag{B2.4.10}$$
上式中 $\frac{\partial\boldsymbol v}{\partial t}$ 称为当地加速度，$(\boldsymbol v\cdot\nabla)\boldsymbol v$ 称为迁移加速度。当
$$\frac{\partial\boldsymbol v}{\partial t}=0 \tag{B2.4.11}$$
称流场是定常的。当
$$(\boldsymbol v\cdot\nabla)\boldsymbol v=u\frac{\partial\boldsymbol v}{\partial x}+v\frac{\partial\boldsymbol v}{\partial y}+w\frac{\partial\boldsymbol v}{\partial z}=0 \tag{B2.4.12}$$
称流场是均匀的，简称为均流。
[例B2.4.2] 无黏性流体圆柱定常绕流：迁移加速度
不可压缩无黏性流体以均流速度 $U$ 对半径为 $R$ 的圆柱体作定常平面绕流，试求沿前半支零流线 $AB$（图 BE2.4.2a）的加速度表达式。
(a) 图 BE2.4.2
原书整页图（PDF 第 81 页）：
![整页图](pages/p081.png)
---
<!-- ===== PDF PAGE 82 ===== -->
## B2 流动分析基础
解：取图示坐标系 $Oxy$，$x$ 轴沿零流线方向。按平面势流理论（参见 C2.5），沿 $AB$ 线的速度分布为
$$u=U\left(1-\frac{R^2}{x^2}\right) \tag{a}$$
该流场为定常流场，当地加速度为零，只有迁移加速度。零流线上加速度矢量的 $y$ 方向分量为零，只有 $x$ 方向分量 $a_x$。按（B2.4.5a）式有
$$a_x=u\frac{\partial u}{\partial x}=U\left(1-\frac{R^2}{x^2}\right)\cdot U\frac{2R^2}{x^3}=\frac{2U^2}{R}\left[1-\left(\frac{R}{x}\right)^2\right]\left(\frac{R}{x}\right)^3$$
【注：第二条回复的修改清单把上式末因子排成 $(x/R)^3$，与本式及 $a_x<0$ 的讨论不符；以本条全文渲染为准，合入时请再核对原书。】
引入无量纲坐标、无量纲速度、无量纲加速度：
$$x^*=\frac{x}{R},\quad u^*=\frac{u}{U},\quad a_x^*=\frac{a_x}{U^2/R} \tag{b}$$
由（a）和（b）式可得
$$u^*=1-\frac{1}{(x^*)^2} \tag{c}$$
动画：B2.4.4 无黏流圆柱绕流
$$a_x^*=2\left[\frac{1}{(x^*)^3}-\frac{1}{(x^*)^5}\right] \tag{d}$$
对 $a_x^*$ 求极值
$$\frac{da_x^*}{dx^*}=\frac{d}{dx^*}\left[2\left(\frac{1}{(x^*)^3}-\frac{1}{(x^*)^5}\right)\right]=2\left[-\frac{3}{(x^*)^4}+\frac{5}{(x^*)^6}\right]=0$$
可得 $x^*=-1.29$ 时 $a_{x,\min}^*=-0.372$。无量纲速度和无量纲加速度分布如图 BE2.4.2b 所示。
讨论：本例虽是定常流场，但存在迁移加速度，这是因圆柱体堵塞了均流引起流场不均匀分布造成的。对 $AB$ 线，$-\infty<x\le -R$。由（b）式可知 $a_x<0$，即加速度为负值。说明当流体质点从 $A$ 向 $B$ 运动时速度不断降低；且加速度先逐步减小至极小值（$-0.372$），然后迅速增加至零。$B$ 点为驻点，速度和加速度均为零。由对称性，在零流线的另半支，流体质点处于加速状态；加速度先迅速增至极大值，然后逐步减小至零。沿其他流线的质点速度和加速度除 $x$ 方向分量外，还有 $y$ 方向的分量（参见 C2.5.1）。
### B2.5 一点邻域内相对运动分析
流体质点之间的相对运动与力有关，但本节先不考虑力的作用，纯粹从
原书整页图（PDF 第 82 页）：
![整页图](pages/p082.png)
---
<!-- ===== PDF PAGE 83 ===== -->
B 基础篇
运动学的角度分析一空间点邻域内的流动特征。与固体力学中用位移场计算基元体的应变和旋转角度相对应，在流体力学中用速度场计算一点邻域内的流体应变速率和旋转角度变化速率。
### B2.5.1 亥姆霍兹速度分解定理
为便于理解，以平面流动为例。设在时刻 $t$ 的 $x$-$y$ 平面流场中，点 $M_0(x_0,y_0)$ 的速度为 $\boldsymbol v_{M_0}=u_{M_0}\boldsymbol i+v_{M_0}\boldsymbol j$；$M_0$ 点的邻近点 $M(x_0+dx,y_0+dy)$ 的速度为 $\boldsymbol v_M$（图 B2.5.1）。由于 $dx,dy$ 是小量，可用 $M_0$ 的泰勒展开式表示 $\boldsymbol v_M$（取一阶小量）
图 B2.5.1
$$\boldsymbol v_M=\boldsymbol v_{M_0}+\left(\frac{\partial\boldsymbol v}{\partial x}\right)_{M_0}dx+\left(\frac{\partial\boldsymbol v}{\partial y}\right)_{M_0}dy$$
分量式为
$$u_M=u_{M_0}+\left(\frac{\partial u}{\partial x}\right)_{M_0}dx+\left(\frac{\partial u}{\partial y}\right)_{M_0}dy \tag{B2.5.1a}$$
$$v_M=v_{M_0}+\left(\frac{\partial v}{\partial x}\right)_{M_0}dx+\left(\frac{\partial v}{\partial y}\right)_{M_0}dy \tag{B2.5.1b}$$
在（B2.5.1a）式的右边 $\pm\frac12\left(\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y}\right)dy$，并将 $\left(\frac{\partial u}{\partial x}\right)dx$ 拆成两半；在（B2.5.1b）式右边 $\pm\frac12\left(\frac{\partial u}{\partial y}-\frac{\partial v}{\partial x}\right)dx$，并将 $\left(\frac{\partial v}{\partial y}\right)dy$ 拆成两半，整理后可得
$$u_M=u_{M_0}\underbrace{-\frac12\left(\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y}\right)dy}_{②}+\underbrace{\frac{\partial u}{\partial x}dx}_{③}+\underbrace{\frac12\left(\frac{\partial u}{\partial y}+\frac{\partial v}{\partial x}\right)dy}_{④} \tag{B2.5.2a}$$
$$v_M=v_{M_0}\underbrace{+\frac12\left(\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y}\right)dx}_{②}+\underbrace{\frac{\partial v}{\partial y}dy}_{③}+\underbrace{\frac12\left(\frac{\partial u}{\partial y}+\frac{\partial v}{\partial x}\right)dx}_{④} \tag{B2.5.2b}$$
①②③④
可以证明（参见 B2.5.2，B2.5.3），（B2.5.2）式右边各项依次表示①质点 $M_0$ 的平移速度；② $M$ 点绕 $M_0$ 点旋转引起的相对速度；③两点间线元线应变速率引起的相对速度；④两点间面积元角变形速率引起的相对速度。
（B2.5.2）式是亥姆霍兹速度分解定理的二维表达式，用类似方法可推导三维表达式（参见 B2.5.15 式）。亥姆霍兹速度分解定理表明：$M_0$ 点邻域内另一点 $M$ 的速度 $=$ $M_0$ 点的速度 $+$（流体旋转 $+$ 线应变速率 $+$ 角变形速率）引起的相对速度。
原书整页图（PDF 第 83 页）：
![整页图](pages/p083.png)
---
<!-- ===== PDF PAGE 84 ===== -->
## B2 流动分析基础
### B2.5.2 流体元的变形
#### 1. 线应变速率
仍以平面流动为例。在时刻 $t$ 的 $x$-$y$ 平面流场中，考察图 B2.5.2 所示矩形面积元，边长分别为 $\delta x$ 和 $\delta y$。设速度分量 $u$ 沿 $y$ 方向保持不变，在 $x$ 方向存在速度梯度 $\frac{\partial u}{\partial x}>0$；速度分量 $v$ 等于零。在微小时间段 $\delta t$ 内，面元在 $x$ 方向增加的长度为 $\frac{\partial u}{\partial x}\delta x\,\delta t$。当取 $\delta t\to0$ 时，面元长度 $\delta x$ 的瞬时相对伸长率为
图 B2.5.2
$$\epsilon_{xx}=\lim_{\delta t\to0}\frac{\Delta(\delta x)}{\delta x\,\delta t}=\lim_{\delta t\to0}\frac{\frac{\partial u}{\partial x}\delta x\,\delta t}{\delta x\,\delta t}=\frac{\partial u}{\partial x} \tag{B2.5.3a}$$
$\epsilon_{xx}$ 表示流体面元（在三维流动中是体元）在 $x$ 方向的局部瞬时相对伸长速率，称为线应变速率，简称线应变率。用类似的方法可以导得 $y$ 和 $z$ 方向的线应变率为
$$\epsilon_{yy}=\frac{\partial v}{\partial y} \tag{B2.5.3b}$$
$$\epsilon_{zz}=\frac{\partial w}{\partial z} \tag{B2.5.3c}$$
若矩形流体面元在 $x$ 和 $y$ 方向都有速度梯度，其面积将向两个方向扩张，$\delta t$ 时间内面积的相对扩张速率的时间平均值为
$$\lim_{\delta t\to0}\frac{\Delta(\delta A)}{\delta A\,\delta t}=\lim_{\delta t\to0}\frac{\left[\left(1+\frac{\partial u}{\partial x}\delta t\right)\left(1+\frac{\partial v}{\partial y}\delta t\right)-1\right]\delta x\,\delta y}{\delta x\,\delta y\,\delta t}=\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}+\frac{\partial u}{\partial x}\frac{\partial v}{\partial y}\delta t \tag{B2.5.4}$$
上式右边第 3 项为一阶小量，当 $\delta t\to0$ 时趋于零，因此一点邻域内瞬时面积相对扩张速率（简称面积扩张率）为
$$\lim_{\delta t\to0}\frac{\Delta(\delta A)}{\delta A\,\delta t}=\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y} \tag{B2.5.5}$$
原书整页图（PDF 第 84 页）：
![整页图](pages/p084.png)
---
<!-- ===== PDF PAGE 85 ===== -->
B 基础篇
上式中 $\nabla\cdot\boldsymbol v$ 为场论中的符号，称为速度散度。
将上述分析推广到长方体体积元，若在 3 个方向都有速度梯度，其体积将向 3 个方向膨胀，$\delta t$ 时间内体积的相对膨胀速率的时间平均值为
$$\lim_{\delta t\to0}\frac{\Delta(\delta\tau)}{\delta\tau\,\delta t}=\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}+\frac{\partial w}{\partial z}+\left[\text{含 }\frac{\partial u}{\partial x}\frac{\partial v}{\partial y}\text{ 等的一阶项}\right]\delta t+\left[\text{二阶项}\right](\delta t)^2 \tag{B2.5.6}$$
【注：(B2.5.6) 右边的交叉项在页面提取中排版错乱，无法逐字还原；上式只保留其结构与极限含义，合入时须对照原书 PDF 逐项核对。】
上式右边第 4、第 5 项分别为一阶、二阶小量，当 $\delta t\to0$ 时先后趋于零，因此一点邻域内瞬时体积相对膨胀速率（简称体积膨胀率）为
$$\lim_{\delta t\to0}\frac{\Delta(\delta\tau)}{\delta\tau\,\delta t}=\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}+\frac{\partial w}{\partial z}=\nabla\cdot\boldsymbol v \tag{B2.5.7}$$
上式为速度散度的三维表达式。
[例B2.5.2] 膨胀流动：线应变率与面积扩张率（1）
设平面流场为 $\begin{cases}u=kx\\ v=0\end{cases}\quad(k>0,\text{为常数})$ 试求：（1）流线、线应变率和面积扩张率表达式；（2）设 $k=1$，$t=0$ 时刻边长为 1 的正方形流体面 $abcd$ 位于图 BE2.5.2 所示位置，求 $t'$ 时刻点 $a(1,3)$ 到达点 $a'(3,3)$ 时流体面 $a'b'c'd'$ 的位置和形状。
图 BE2.5.2
解：（1）按（B2.3.4a）式，因 $v=0$，流线微分方程为 $\frac{dx}{u}=\frac{dy}{0}$，积分可得流线方程为 $y=C$（$C$ 为常数），说明流线是平行于 $x$ 轴的直线族。线应变率为 $\epsilon_{xx}=\frac{\partial u}{\partial x}=k,\quad \epsilon_{yy}=\frac{\partial v}{\partial y}=0$，说明 $x$ 方向的线元以恒速率 $k$ 伸长，$y$ 方向的线元长度保持不变。面积扩张率为
原书整页图（PDF 第 85 页）：
![整页图](pages/p085.png)
---
<!-- ===== PDF PAGE 86 ===== -->
## B2 流动分析基础
$$\nabla\cdot\boldsymbol v=\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}=k$$
说明流场中每一点的瞬时面积相对扩张率为常数，任何单位面积的流体面均以恒速率 $k$ 扩张，通常将这种流动称为膨胀流（当 $k<0$ 时为收缩流）。
（2）设 $t=0$ 时，质点位于 $M(x,y)$，$t'$ 时位于 $M'(x',y')$。按（B2.3.2a）式求质点轨迹方程
$$\begin{cases}\dfrac{dx}{dt}=kx\\ \dfrac{dy}{dt}=0\end{cases}\qquad \begin{cases}\displaystyle\int_x^{x'}\frac{dx}{x}=\int_0^{t'}k\,dt\\ y=C\end{cases}\qquad \begin{cases}\ln\dfrac{x'}{x}=kt'\\ y'=y\end{cases}\tag{a,b}$$
对流体面 $abcd$ 和 $a'b'c'd'$ 内所有质点均满足（a），（b）式。现 $t'$ 相同，$x'/x$ 也相同。设 $k=1$，由点 $a$ 和 $a'$，$x'/x=3$，即 $t'=\ln3$，$y'=y$，因此 $M'(x',y')=M'(3,y)$。$abcd$ 和 $a'b'c'd'$ 四角点的坐标分别为 $a(1,3),\;b(2,3),\;c(2,4),\;d(1,4)$；$a'(3,3),\;b'(6,3),\;c'(6,4),\;d'(3,4)$。$a'b'c'd'$ 的位置和形状如图 BE2.5.2 中虚线所示，说明从 $t=0$ 到 $t'$，流体面在 $x$ 方向扩张了 3 倍（此流场纯属假想，很难找到与之相符的实际例子）。
[例B2.5.2A] 角域流：线应变率与面积扩张率（2）
在例 B2.3.2 中速度场为 $\begin{cases}u=kx\\ v=-ky\end{cases}\quad(k\text{为常数})$，流线为双曲线 $xy=C$，称为角域流。现再试求：（1）该流场的线应变率和面积扩张率表达式；动画：B2.5.1 膨胀流动 图 BE2.5.2A（2）设 $k=1$，$t=0$ 时刻边长为 1 的正方形流体面 $abcd$ 位于图 BE2.5.2A 所示位置，求 $t'$ 时刻点 $a(1,3)$ 沿双曲线到达 $a'(3,1)$ 时流体面 $a'b'c'd'$ 的位置和形状，并与例 B2.5.2 作比较。
解：（1）按例 B2.5.2 类似的方法，线应变率为 $\epsilon_{xx}=\frac{\partial u}{\partial x}=k,\quad \epsilon_{yy}=\frac{\partial v}{\partial y}=-k$，说明 $x$ 方向的线元以恒速率 $k$ 伸长，$y$ 方向的线元以恒速率 $k$ 缩短。面积扩张率为
原书整页图（PDF 第 86 页）：
![整页图](pages/p086.png)
---
<!-- ===== PDF PAGE 87 ===== -->
B 基础篇
$$\nabla\cdot\boldsymbol v=\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}=k-k=0$$
说明流场中每一点的瞬时面积扩张率为零，任何流体面在运动过程中面积保持不变（这种流动称为不可压缩流动，参见 B3.1.2）。
（2）按例 B2.5.2 类似的方法求迹线方程。$x$ 方向的分量式与例 B2.5.2 中的（a）式相同，$y$ 方向的分量式与 $x$ 方向分量式仅差一负号，即
$$\ln\frac{x'}{x}=kt' \tag{a}$$
$$\ln\frac{y'}{y}=-kt' \tag{b}$$
设 $k=1$，由点 $a$ 和点 $a'$ 的坐标值可得，$x'/x=3$，由（a）式 $t'=\ln3$。由（b）式 $y'/y=e^{-kt'}=e^{-\ln3}=\frac13$，即 $y'=\frac13y$。在此流场中 $M'(x',y')=M'\left(3,\frac13y\right)$，$abcd$ 和 $a'b'c'd'$ 四角点的坐标分别为 $a(1,3),\;b(2,3),\;c(2,4),\;d(1,4)$；$a'(3,1),\;b'(6,1),\;c'\left(6,\frac43\right),\;d'\left(3,\frac43\right)$。$a'b'c'd'$ 的位置和形状如图 BE2.5.2A 中虚线所示，说明从 $t=0$ 到 $t'$，流体面在 $x$ 方向扩张到 3 倍，同时在 $y$ 方向收缩到 $1/3$，总面积保持不变。事实上，当点 $a$ 沿双曲线运动时，其他各点均沿各自的双曲线迹线运动，但每一瞬时各点的速度与坐标值成比例关系，保证了在每一瞬时流体面的面积保持不变（该流场有物理基础，它是二维驻点流的解）。
#### 2. 角变形速率
在时刻 $t$ 的 $x$-$y$ 平面流场中，考察图 B2.5.3 所示一对正交于 $M$ 点的线元 $MA$ 和 $MB$，长度分别为 $\delta x$ 和 $\delta y$。设速度分量 $u$ 沿 $y$ 方向存在梯度 $\frac{\partial u}{\partial y}$，分量 $v$ 沿 $x$ 方向存在梯度 $\frac{\partial v}{\partial x}$（图 B2.5.3a）。在微小时间段 $\delta t$ 内，$M$ 点邻域内的正交线元 $MA$ 和 $MB$ 分别转过 $\delta\alpha$ 和 $\delta\beta$（图 B2.5.3b）。
$$\delta\alpha=\lim_{\delta t\to0}\frac{\frac{\partial v}{\partial x}\delta x\,\delta t}{\delta x}=\frac{\partial v}{\partial x}\delta t \tag{B2.5.8a}$$
$$\delta\beta=\lim_{\delta t\to0}\frac{\frac{\partial u}{\partial y}\delta y\,\delta t}{\delta y}=\frac{\partial u}{\partial y}\delta t \tag{B2.5.8b}$$
原书整页图（PDF 第 87 页）：
![整页图](pages/p087.png)
---
<!-- ===== PDF PAGE 88 ===== -->
## B2 流动分析基础
(a)(b) 图 B2.5.3 动画：B2.5.2 角变形
定义一点邻域内流体的角变形速率为正交于该点的两线元夹角的瞬时变化率，在 $x$-$y$ 平面内为
$$\dot\gamma_{xy}=\frac{d\gamma_{xy}}{dt}=\lim_{\delta t\to0}\frac{\delta\alpha+\delta\beta}{\delta t}=\frac{\partial v}{\partial x}+\frac{\partial u}{\partial y} \tag{B2.5.9a}$$
$\dot\gamma_{xy}>0$ 表示正交线元的夹角减小。在亥姆霍兹速度分解定理的二维表达式（B2.5.2）的第 4 项中即包含了 $0.5\dot\gamma_{xy}$。按类似定义，$z$-$x$ 平面和 $y$-$z$ 平面内的角变形速率分别为
$$\dot\gamma_{zx}=\frac{\partial u}{\partial z}+\frac{\partial w}{\partial x} \tag{B2.5.9b}$$
$$\dot\gamma_{yz}=\frac{\partial v}{\partial z}+\frac{\partial w}{\partial y} \tag{B2.5.9c}$$
角变形速率又称剪切变形速率，简称角变形率或切变率。
为了与角速度的表达形式相对应，一点邻域内流体的角变形速率还有另一种定义：取正交于该点的两线元的瞬时角变化率的平均值，用 $\epsilon_{ij}\;(i\ne j)$ 表示
$$\epsilon_{xy}=\frac12\dot\gamma_{xy}=\frac12\left(\frac{\partial v}{\partial x}+\frac{\partial u}{\partial y}\right) \tag{B2.5.10a}$$
$$\epsilon_{zx}=\frac12\dot\gamma_{zx}=\frac12\left(\frac{\partial w}{\partial x}+\frac{\partial u}{\partial z}\right) \tag{B2.5.10b}$$
$$\epsilon_{yz}=\frac12\dot\gamma_{yz}=\frac12\left(\frac{\partial w}{\partial y}+\frac{\partial v}{\partial z}\right) \tag{B2.5.10c}$$
上式与（B2.5.9）的定义仅差一个系数 $1/2$。
原书整页图（PDF 第 88 页）：
![整页图](pages/p088.png)
---
<!-- ===== PDF PAGE 89 ===== -->
B 基础篇
### B2.5.3 流体元的旋转
在时刻 $t$ 的 $x$-$y$ 平面流场中，考察图 B2.5.3 所示一对正交线元 $MA$ 和 $MB$ 绕 $M$ 点的旋转运动，规定逆时针方向的旋转为正。由（B2.5.8a）式，$MA$ 绕 $M$ 点旋转角速度为
$$\omega_{MA}=\lim_{\delta t\to0}\frac{\delta\alpha}{\delta t}=\frac{\partial v}{\partial x} \tag{B2.5.11a}$$
由（B2.5.8b）式，$MB$ 绕 $M$ 点的旋转角速度（顺时针方向）为
$$\omega_{MB}=\lim_{\delta t\to0}\frac{-\delta\beta}{\delta t}=-\frac{\partial u}{\partial y} \tag{B2.5.11b}$$
定义一点邻域内流体绕 $z$ 轴旋转角速度为在 $x$-$y$ 平面内正交于该点的两线元绕该点的旋转角速度的平均值，即
$$\omega_z=\frac12\left(\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y}\right) \tag{B2.5.12c}$$
类似地定义流体绕 $x$ 轴和 $y$ 轴的旋转角速度分别为
$$\omega_x=\frac12\left(\frac{\partial w}{\partial y}-\frac{\partial v}{\partial z}\right) \tag{B2.5.12a}$$
$$\omega_y=\frac12\left(\frac{\partial u}{\partial z}-\frac{\partial w}{\partial x}\right) \tag{B2.5.12b}$$
3 个角速度分量 $\omega_x,\omega_y,\omega_z$ 构成流场中一点邻域内的角速度矢量
$$\boldsymbol\omega=\omega_x\boldsymbol i+\omega_y\boldsymbol j+\omega_z\boldsymbol k=\frac12\nabla\times\boldsymbol v \tag{B2.5.13}$$
上式中 $\nabla\times\boldsymbol v$ 是场论中的符号，称为速度旋度，用行列式表示为
$$\nabla\times\boldsymbol v=\begin{vmatrix}\boldsymbol i&\boldsymbol j&\boldsymbol k\\ \frac{\partial}{\partial x}&\frac{\partial}{\partial y}&\frac{\partial}{\partial z}\\ u&v&w\end{vmatrix} \tag{B2.5.14}$$
事实上，关于流场中一点邻域内的旋转角速度更一般的定义应该是：在
原书整页图（PDF 第 89 页）：
![整页图](pages/p089.png)
---
<!-- ===== PDF PAGE 90 ===== -->
## B2 流动分析基础
以该点为中心，以线元 $a$ 为半径的圆周线 $C$ 上，速度切向分量之平均值与半径 $a$ 之比的极限值。设该圆面单位法向矢量 $\boldsymbol n$ 沿 $z$ 轴正向，按速度线积分和斯托克斯公式有
$$\omega_z=\lim_{a\to0}\frac1a\cdot\frac{1}{2\pi a}\oint_C\boldsymbol v\cdot d\boldsymbol r=\frac12(\nabla\times\boldsymbol v)\cdot\boldsymbol n=\frac12\left(\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y}\right) \tag{B2.5.15}$$
（B2.5.15）和（B2.5.12c）式一致，同理可定义 $\omega_x$ 和 $\omega_y$。
现在可以用矩阵的形式写出亥姆霍兹速度分解定理的三维表达式：
$$\begin{bmatrix}u_M\\ v_M\\ w_M\end{bmatrix}=\begin{bmatrix}u_{M_0}\\ v_{M_0}\\ w_{M_0}\end{bmatrix}+\begin{bmatrix}0&-\omega_z&\omega_y\\ \omega_z&0&-\omega_x\\ -\omega_y&\omega_x&0\end{bmatrix}\begin{bmatrix}dx\\ dy\\ dz\end{bmatrix}+\begin{bmatrix}\epsilon_{xx}&0.5\dot\gamma_{xy}&0.5\dot\gamma_{xz}\\ 0.5\dot\gamma_{yx}&\epsilon_{yy}&0.5\dot\gamma_{yz}\\ 0.5\dot\gamma_{zx}&0.5\dot\gamma_{zy}&\epsilon_{zz}\end{bmatrix}\begin{bmatrix}dx\\ dy\\ dz\end{bmatrix} \tag{B2.5.16}$$
①②③
上式中①为平移速度矩阵（矢量）；②为反对称型的旋转角速度矩阵（张量）；③为对称型的变形率矩阵（张量），其中包含了线应变率和角变形率。
必须指出，流体的变形和旋转运动与固体的变形和刚体的旋转运动有本质区别，不能用固体和刚体的运动模式来理解流体的运动。由于流体的易变形性，流体的变形和旋转均以流体质点为中心。从（B2.5.9）和（B2.5.【提取断句：此处页面视图中断句，紧接下一例题，未见完整句，待核对原书。】
[例B2.5.3] 线性剪切流：角变形率与旋转角速度（1）
设平面流场为 $\begin{cases}u=ky\\ v=0\end{cases}\quad(k\text{为常数})$ 试分析该流场的运动学特征。
解：该流场代表了两平行板之间或两同轴圆筒之间狭缝内的黏性流动，称为库埃特流。利用该流动，根据牛顿黏性定律可测量液体的黏度，又称为测黏流。这里仅讨论它的运动学性质（动力学分析见 C3.3）。
流场中的速度分布如图 BE2.5.3 所示。由（B2.3.5a）式流线微分方程为 $\frac{dx}{u}=\frac{dy}{0}$，积分得流线方程为
原书整页图（PDF 第 90 页）：
![整页图](pages/p090.png)
---

<!-- ===== PDF PAGE 91 ===== -->
B 基础篇
70
$$y=C\quad(C\text{为常数})$$
说明流线是平行于 $x$ 轴的直线族。
$x,y$ 方向的线应变率和 $x$-$y$ 平面内的角变形率分别为 图 BE2.5.3
$$\epsilon_{xx}=\frac{\partial u}{\partial x}=0,\quad \epsilon_{yy}=\frac{\partial v}{\partial y}=0,\quad \dot\gamma_{xy}=\frac{\partial v}{\partial x}+\frac{\partial u}{\partial y}=k$$
说明 $x,y$ 方向的线元既不伸长也不缩短，但 $x$-$y$ 平面内互相正交的线元随时间增长夹角不断变化。图 BE2.5.3 中的流场相应于 $k>0$ 的情况，即 $\dot\gamma_{xy}>0$，流体自左向右流动时正交线元的夹角不断减小。流体的旋转角速度为 图 BE2.5.3A
$$\omega_z=\frac12\left(\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y}\right)=-\frac{k}{2}$$
说明一点邻域内的流体作顺时针旋转，实际上正是由于在每条流线上的所有流体元都作顺时针旋转，才形成速度沿 $y$ 方向的线性增加。一点邻域内的面积扩张率为
$$\nabla\cdot\boldsymbol v=\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}=0$$
说明图 BE2.5.3 中正方形流体面在运动过程中面积保持不变，对角线与 $x$ 轴的夹角不断减小，流体面不断拉长和变窄。
[例B2.5.3A] 刚体旋转流：角变形率与旋转角速度（2）
设平面流场为 $\begin{cases}u=-ky\\ v=kx\end{cases}\quad(k\text{为常数})$ 试分析该流场的运动学特性。
解：该流场代表了盛水的圆筒绕中心轴作匀角速度旋转时的流动。若坐标系固定在圆筒轴上，流体相对于坐标系处于平衡状态，称为相对平衡（参见 C1.4.2）。
流场中的速度分布如图 BE2.5.3A 所示。由（B2.3.5a）式流线微分方程为
$$-ky\,dy=kx\,dx$$
积分得流线方程为
$$x^2+y^2=C\quad(C\text{为常数})$$
原书整页图（PDF 第 91 页）：
![整页图](pages/p091.png)
---
<!-- ===== PDF PAGE 92 ===== -->
## B2 流动分析基础
说明流线是一簇同心圆。
$x,y$ 方向的线应变率和 $x$-$y$ 平面内的角变形率分别为
$$\epsilon_{xx}=\frac{\partial u}{\partial x}=0,\quad \epsilon_{yy}=\frac{\partial v}{\partial y}=0,\quad \dot\gamma_{xy}=\frac{\partial v}{\partial x}+\frac{\partial u}{\partial y}=k-k=0$$
说明在 $x,y$ 方向无线变形，在 $x$-$y$ 平面内无角变形。面积扩张率为
$$\nabla\cdot\boldsymbol v=\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}=0$$
说明在流动平面上流体无任何变形，像刚体运动一样。流体元的旋转角速度为
$$\omega_z=\frac12\left(\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y}\right)=\frac12\left[k-(-k)\right]=k$$
说明所有流体元的旋转角速度保持常数，流体像刚体一样绕中心轴做匀角速度旋转，故称为刚体旋转流动，其动力学分析可按静力学方法处理（参见 C1.4）。
### B2.6 几种流动分类
### B2.6.1 层流与湍流
按流体内部流动结构的不同，黏性流体的流动可分为层流与湍流两种状态。
图片：B2.6.1 雷诺
早在 19 世纪初人们就发现，在管道流动中阻力与速度的关系在低速和高速流动中存在明显差别：低速时阻力与速度成正比，而高速时阻力大约与速度的二次方成正比。英国物理学家雷诺认为这【提取断句：此处页面视图中断句，紧接雷诺数公式，未见“认为这是……”的完整句，待核对原书。】
$$Re=\frac{\rho Vd}{\mu} \tag{2.6.1}$$
这是一个无量纲量，$d$ 为圆管直径，$V$ 为平均流速，$\rho$ 和 $\mu$ 分别为流体的密度和黏度。雷诺关于存在两种状态，特别是层流可以转变为湍流的论断被大量实验证实，并开辟了一个至今仍为人类孜孜探求的湍流研究领域。为纪念雷诺的贡献，后人把该参数称为雷诺数。
原书整页图（PDF 第 92 页）：
![整页图](pages/p092.png)
---
<!-- ===== PDF PAGE 93 ===== -->
B 基础篇
72
可以用 3 个有代表性的经典实验来说明层流与湍流的区别及转换关系。第一个实验即是雷诺本人在 1883 年所做的著名实验，实验装置如图 B2.6.1 左图所示。水箱中维持恒定高度的静置水位，使水在【提取断句：此处关于染料/脉线的描述在页面视图中未完整显示，紧接临界雷诺数；修改清单提到的“苯胺染料”“染料色弥散”等词在全文提取中未见对应完整句，待核对原书。】
$$Re_{cr}=2000$$
低于该值时一定是层流态，而高于 $Re=3000$ 时一般是湍流态，中间为转换过渡区。在实验中还发现，即使在圆管的大部分区域成为湍流的情况下，在管的入口处仍是层流，针管喷出的脉线至下游某位置处才突然破碎，该位置随着雷诺数的增大而逐渐向管口移动。这说明在【提取断句：此处页面视图中断句。】
图片：B2.6.2 雷诺实验装置 (a) 层流区 (b) 转换区 (c) 湍流区
图 B2.6.1
第二个实验是哈根（1839）的管流实验。他用三根直径分别是 $2.55\,\text{mm}$，$4.02\,\text{mm}$，$5.91\,\text{mm}$，长度分别是 $47.4\,\text{cm}$，$109\,\text{cm}$，$105\,\text{cm}$ 的黄铜管做定常水流实验。他测量了管两端的压强差 $\Delta p$ 与平均速度 $V$ 的关系，结果如图 B2.6.2 所示。图中 $h_f=\Delta p/(\rho g)$，称为压强损失，代表流动阻力（图 B2.6.1）。在 $OA$ 段 $h_f$ 与 $V$ 呈线性关系，对应于雷诺实验中的层流态；$A$ 到【提取断句：此处页面视图中断句，“$A$ 到 $B$ 的长度视……”未完整显示。】
图片：B2.6.3 雷诺实验显示
原书整页图（PDF 第 93 页）：
![整页图](pages/p093.png)
---
<!-- ===== PDF PAGE 94 ===== -->
## B2 流动分析基础
图 B2.6.2
实验条件不同而不同，在 $B$ 点直线的斜率突然变大，并逐渐弯曲至 $C$ 点，$AC$ 对应于雷诺实验中转捩过渡状态；在 $C$【提取断句：此处“在 $C$ 段”后接句在页面视图中未完整显示。】$h_f$ 与 $V$ 成 $1.75$ 次方 $\sim 2$ 次方关系，对应于雷诺实验中的湍流态。当水流减速时实验点从 $C$ 不按原路返回，而沿另一条曲线回至 $A$ 点，再沿 $AO$ 斜线下降。
$A$ 点称为下临界点，按哈根的实验数据计算相应的雷诺数为 $2100$；$C$ 点称为上临界点，相应的雷诺数为 $4200$（上临界点的数值与实验条件、外界干扰甚至操作步骤均有关）。除了上下临界雷诺数略有所出入外，哈根与雷诺实验结果基本一致。
第三个实验是在现代实验室里用热线测速仪测量流体速度及速度随时间的脉动值，比较它们在层流区、过渡区和湍流区的差别。这种技术最早于 1934 年被德莱顿（H. Dryden）用于风洞测量，后来被用于圆管流【提取断句：此处页面视图中断句。】
图 B2.6.3
在普朗特（1935）对光滑管内湍流流动的理论分析和尼古拉兹（J. Nikuradse, 1933）对粗糙管内湍流流动的实验研究的基础上，穆迪（L. Moody, 1944）制定了商用管道流动阻力系数计【提取断句：此处页面视图中断句，紧接 $Re_{cr}=2300$。】
$$Re_{cr}=2300$$
原书整页图（PDF 第 94 页）：
![整页图](pages/p094.png)
---
<!-- ===== PDF PAGE 95 ===== -->
B 基础篇
### B2.6.2 内流与外流
按流场是否被固体边界包围，黏性流体的流动可分为内流与外流两种形式。
被限制在固体壁面之内的黏性流动称为内流。从固壁上速度为零到流体内部最大速度区形成明显的速度梯度，因此黏性效应不能忽略及壁面黏性切应力成为流动的主要阻力之一是内流的共同特点。
不可压缩黏性流体在管道中作充满内腔的流动是内流的典型例子（图 B2.6.4），也是工程上输运液体和低速气体的主要形式。管流中推动流体运动的主要驱动力是压强梯度，研究沿程压强损失与壁面摩擦力的关系在工程【提取断句：此处页面视图中断句。】$Re=\rho Vd/\mu$ 决定（$d$ 为圆管直径），当雷诺数较大时，还与壁面粗糙度有关（参见 C3.6）。研究可压缩流体在管道中流动的工程背景是气体的高速输运和喷管设计等（图 B2.6.5）。在高速的气体流动中，密度和温度的变化对气体速度【提取断句：此处页面视图中断句。】$Ma=V/c$（$c$ 为声速）。根据马赫数的大小，气体流动可分为亚声速流、跨声速流和超声速流，它们的流动规律有显著差别（参见 C5.2）。
图 B2.6.4 图 B2.6.5
当管内的液体不充满，即存在自由液面时，这种内流称为明渠流（图 B2.6.6），其工程背景是河道和渠道流动及不充满排水管等。大多数明渠的截面是矩形或梯形，由于自由液面上通常是大气，推动液体运动的驱动力是【提取断句：页末断句。】
外流通常是指流体对物体的外部绕流，固体壁面对流动的影响通常局限在有限范围内，流场可以是无界的。外流的主要特点是常将其分为壁面【提取断句：页末断句。】
原书整页图（PDF 第 95 页）：
![整页图](pages/p095.png)
---
<!-- ===== PDF PAGE 96 ===== -->
## B2 流动分析基础
图 B2.6.6 图 B2.6.7
附近的黏性影响区和外部的无黏性区。黏性区范围与流动雷诺数有关，如图 B2.6.8 为流体沿尖锐前缘平板作大雷诺数流动，黏性影响区仅局限在平板附近的薄层内，称为边界层。边界层外可忽略黏性效应，按无黏性流【提取断句：此处页面视图中断句。】
为特征尺度，称为当地雷诺数，$Re_x=\rho Ux/\mu$，$U$ 为来流速度。判别流态的临界雷诺数约为 $Re_{xcr}=3\sim5\times10^5$。外流的另一个重要特点是在非流线型物体后部发生边界层分离现象，形成尾部黏性区。该区对绕流物体后部的压强分布有重要影响，造成由前后压强差引起压差阻力，对钝形物体压差阻力是主要阻力。外流运动将在 C4 章【提取断句：此处页面视图中断句。】
图 B2.6.8
### B2.6.3 有旋流动与无旋流动/涡运动基本概念
笼统地说，有旋流动和无旋流动可按流场中是否有涡旋来区分。
#### 1. 涡运动基本概念
（1）涡与涡量
有旋流动俗称涡旋流动。在“辞海”中“涡”解释为“水的旋流”，因此涡与旋密不可分，涡是流体旋转的标志性特征。德国空气动力学家库奇曼（D. Küchemann）说“涡旋是流体运动的肌腱”；普朗特的学生、著【提取断句：此处页面视图中断句。】
原书整页图（PDF 第 96 页）：
![整页图](pages/p096.png)
---
<!-- ===== PDF PAGE 97 ===== -->
B 基础篇
76
亥姆霍兹是最早系统研究涡旋流动的人。他在 1858 年发表的论文《关于描述涡旋运动的流体动力学方程的积分》中，从运动学和动力学两方面研究了涡旋流动，引入了涡线和涡管强度等概念，提出了著名的速度分【提取断句：此处页面视图中断句。】
在 B2.5.3 中曾用一点邻域的旋转角速度来描述流体元的旋转，但它仅反映局部的旋转，不代表整体的运动。如在例 B2.5.3A 中，围绕中心轴作刚性旋转流的速度分布为 图片：B2.6.5 亥姆霍兹 $\begin{cases}u=-ky\\ v=kx\end{cases}\quad(k\text{为常数})$ 流体元除了局部的旋转（$\omega_z=k$）外，还绕着中心轴作宏观旋转运动，其角速度为 $\omega_2=\frac{v}{x}=\frac{kx}{x}=k$，二者旋转方向一致，总的旋转角速度应为 $\omega=\omega_z+\omega_2=2k$。本例说明，仅用流体元的旋转角速度不能完全反映流场的有旋运动。
亥姆霍兹等人提出用速度旋度来反映流场中的旋转运动，称为涡量，用 $\boldsymbol\Omega$ 表示：
$$\boldsymbol\Omega=\Omega_x\boldsymbol i+\Omega_y\boldsymbol j+\Omega_z\boldsymbol k=\nabla\times\boldsymbol v \tag{2.6.2}$$
根据场论中的规定，$\boldsymbol\Omega$ 的方向与【提取缺字：页面视图中此处缺一词，待核对原书。】的关系按右手法则确定。在直角坐标系中涡量的分量与速度分量的关系为
$$\boldsymbol\Omega=\begin{vmatrix}\boldsymbol i&\boldsymbol j&\boldsymbol k\\ \frac{\partial}{\partial x}&\frac{\partial}{\partial y}&\frac{\partial}{\partial z}\\ u&v&w\end{vmatrix}=\left(\frac{\partial w}{\partial y}-\frac{\partial v}{\partial z}\right)\boldsymbol i+\left(\frac{\partial u}{\partial z}-\frac{\partial w}{\partial x}\right)\boldsymbol j+\left(\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y}\right)\boldsymbol k \tag{2.6.3}$$
涡量与流体元角速度的关系是 $\boldsymbol\Omega=2\boldsymbol\omega$，即方向与角速度矢量一致，大小为角速度的 2 倍。涡量是空间坐标和时间的连续函数，在流场中构成一矢量场，即涡量场。
（2）涡量场的几何描述
亥姆霍兹建议用涡线、涡面和涡管来描述涡量场。涡线定义为任意一点的切线方向与涡量方向一致的瞬时矢量线，如图 B2.6.9 所示。在直角坐标中涡线的方程为
原书整页图（PDF 第 97 页）：
![整页图](pages/p097.png)
---
<!-- ===== PDF PAGE 98 ===== -->
## B2 流动分析基础
图 B2.6.9
$$d\boldsymbol r\times\boldsymbol\Omega=\begin{vmatrix}\boldsymbol i&\boldsymbol j&\boldsymbol k\\ dx&dy&dz\\ \Omega_x&\Omega_y&\Omega_z\end{vmatrix}=0 \tag{2.6.4}$$
行列式展开后可整理为
$$\frac{dx}{\Omega_x(x,y,z)}=\frac{dy}{\Omega_y(x,y,z)}=\frac{dz}{\Omega_z(x,y,z)} \tag{2.6.5}$$
在涡量场中取一非涡线的曲线，过曲线每一点作涡线，组成的曲面称为涡面。在涡量场中取一非涡线的封闭曲线，过曲线每一点的涡线所围成的管状面称为涡管。显然涡量场中的涡线、涡面与涡管相当于速度场中的流线、流面与【提取断句：此处页面视图中断句，应为“流管”，待核对原书。】
涡量 $\boldsymbol\Omega$ 在流场中任意曲面 $A$ 上的积分称为涡通量
$$I=\int_A\boldsymbol\Omega\cdot\boldsymbol n\,dA \tag{2.6.6}$$
上式中 $\boldsymbol n$ 为面积元的外法矢。涡通量相当于速度场中的流量。涡通量的大小表示流过曲面 $A$ 的涡旋强度。若曲面 $A$ 是涡管的横截面，流过截面上的涡通量称为涡管强度。
（3）速度环量与斯托克斯定理
涡量是反映流场是否有旋的特征量，但涡量不能直接测量，为此引入速度环量概念。速度环量被定义为沿流场中任意封闭曲线 $L$ 上的速度线积分，用 $\Gamma$ 表示
$$\Gamma=\oint_L\boldsymbol v\cdot d\boldsymbol r=\oint_L(u\,dx+v\,dy+w\,dz) \tag{2.6.7}$$
速度环量是个标量，其正负号按右手螺旋法则规定：积分沿逆时针方向进行，当速度方向与积分路线一致时为正；否则为负。
[例B2.6.3] 速度环量
设二维流动速度分布为 $\begin{cases}u=2y\\ v=-3x\end{cases}$【注：页面提取中 $v$ 的 $x$ 在个别渲染中缺失，但后文极坐标积分为 $-3\cos\theta\cdot\cos\theta\,d\theta$，可确定为 $v=-3x$。】，试求该流场中沿圆 $x^2+y^2=1$ 的速度环量。
解：由（B2.6.7）式
$$\Gamma=\oint_L u\,dx+v\,dy=\oint_L 2y\,dx-3x\,dy$$
用极坐标积分较为简单，$r=1,\;x=\cos\theta,\;y=\sin\theta$，代入上式可得
原书整页图（PDF 第 98 页）：
![整页图](pages/p098.png)
---
<!-- ===== PDF PAGE 99 ===== -->
B 基础篇
$$\Gamma=\int_0^{2\pi}2\sin\theta\cdot(-\sin\theta)\,d\theta-\int_0^{2\pi}3\cos\theta\cdot\cos\theta\,d\theta=-2\int_0^{2\pi}\sin^2\theta\,d\theta-3\int_0^{2\pi}\cos^2\theta\,d\theta=-2\left[\frac12\theta-\frac14\sin2\theta\right]_0^{2\pi}-3\left[\frac12\theta+\frac14\sin2\theta\right]_0^{2\pi}=-2\pi-3\pi=-5\pi$$
负号说明该速度环量为沿单位圆的顺时针方向。
速度环量也能表示涡旋强度。设流场中封闭曲线 $L$ 内分布有涡量，沿该曲线的速度环量等于曲线包围之面积上的涡通量
$$\Gamma=\oint_L\boldsymbol v\cdot d\boldsymbol r=\int_A\boldsymbol\Omega\cdot\boldsymbol n\,dA \tag{2.6.8}$$
上式称为斯托克斯定理。此定理可用平面流动为例作简要证明。在图 B2.6.10 中的 $x$-$y$ 平面上有一封闭曲线 $L$ 所围的面积域 $A$。先计算 $A$ 中绕正方形微分面积元周线 $abcd$ 的速度环量 $d\Gamma$。设 $a$ 点的速度为 $(u,v)$，面积元边长为 $dx$ 和 $dy$，环量为 图 B2.6.10
$$d\Gamma=u\,dx+\left(v+\frac{\partial v}{\partial x}dx\right)dy-\left(u+\frac{\partial u}{\partial y}dy\right)dx-v\,dy=\left(\frac{\partial v}{\partial x}-\frac{\partial u}{\partial y}\right)dx\,dy=\Omega_z\,dA$$
【注：该式的线性提取曾排成 $\partial u/\partial x\,dy$，MathML 渲染为 $\partial u/\partial y\,dy$，后者与结果一致，以此为准。】
上式表明，沿面积元周线的速度环量等于面积元上的涡通量。将面积 $A$ 划分成无数个面积元，计算沿每个面积元周线上的速度环量然后相加，由于在面积 $A$ 内部的面积元边界上，速度线积分要进行两次，且方向相反，因此相加时相互抵消。只有在边界上的线积分保留下来，总环量即为沿封闭曲线 $L$ 的环量
原书整页图（PDF 第 99 页）：
![整页图](pages/p099.png)
---
<!-- ===== PDF PAGE 100 ===== -->
## B2 流动分析基础
$$\Gamma=\oint_L\boldsymbol v\cdot d\boldsymbol r=\int_A\Omega_z\,dA=\int_A(\boldsymbol\Omega\cdot\boldsymbol n)\,dA$$
【注：第二条回复的修改清单把上式首项误排成 $\Gamma=\oint_L d\Gamma$，全文原文为 $\Gamma=\oint_L\boldsymbol v\cdot d\boldsymbol r$，以全文为准。】
上式表明，沿封闭曲线 $L$ 的速度环量等于曲线包围之面积 $A$ 上的涡通量。上述结论推广到空间任意封闭曲线也适用。
（4）亥姆霍兹第一定理：涡管强度沿涡管守恒
图 B2.6.11 在某瞬时任取一涡管如图 B2.6.11 所示，流体从截面 $A_1$ 流进，从截面 $A_2$ 流出。在涡管表面 $C_S$ 上画一条封闭曲线 $L$，走向是：从 $A_1$ 周线的 $c$ 点开始沿 $A_1$ 的周线顺时针方向回到与 $c$ 点邻近的 $a$ 点，再沿涡管表面画母线到 $A_2$ 的 $b$ 点；沿 $A_2$ 的周线逆时针方向回到与 $b$ 点邻近的 $d$ 点，再沿与 $ba$ 平行的母线返回到 $c$ 点，两条母线 $ab$ 和 $dc$ 无限接近。由于封闭曲线 $L$ 所围的是涡管表面，没有涡线穿过，按斯托克斯定理，沿 $L$ 线的速度环量应为零：$\Gamma_L=0$。分段计算
$$\Gamma_L=-\Gamma_{L_1}+\Gamma_{ab}-\Gamma_{dc}+\Gamma_{L_2}=0$$
因 $\Gamma_{ab}-\Gamma_{dc}=0$，可得 $\Gamma_{L_1}=\Gamma_{L_2}$，即在同一涡管上沿两个截面周线上的速度环量相等。再根据斯托克斯定理，两个截面上的涡通量，即涡管强度也相等。由于两截面是任取的，由此可得：
亥姆霍兹第一定理：在同一瞬时，速度环量与涡管强度沿涡管保持不变。
根据上述定理，涡管不能在流体内部终结，否则终结处涡管强度将趋于无限大。涡管只能终结于固壁或自由面上。涡管可以在流体内部形成首尾相接的环形，称为涡环。如吸烟者吐出的烟圈就形成涡环。
#### 2. 有旋流动与无旋流动
按流场中涡量是否为零，将流动分为有旋流动和无旋流动。
（1）有旋流动
有涡的流动是有旋流动。在涡运动理论中，涡分为分布涡和集中涡两种形态。分布涡描述一个个流体元的涡量分布，形成涡量场（参阅例 B2.6.3A）；集中涡描述的是一群绕公共中心旋转的流体元，形成涡量的聚集结【提取断句：此处页面视图中断句，紧接下例，疑似缺字，待核对原书。】
[例B2.6.3A] 分布涡
对例 B2.5.3 中两平行平板间的线性剪切流计算涡量场。平面流场为 $\begin{cases}u=ky\\ v=0\end{cases}\quad(k\text{为常数})$
原书整页图（PDF 第 100 页）：
![整页图](pages/p100.png)

---

## 附注（校对稿说明与取回记录，不合入正文）

以下为附注，不属于校对正文；合入骨架时不要带入。

### 来源
Gemini 对话 https://gemini.google.com/app/f4d8e34a359cb7fa ，标题“流体力学校对任务第五块”，账号 z8463384@gmail.com；对话附件为上册原书 PDF、下册 PDF、上册骨架 .md、QA-uncertain.md。第一条 Gemini 回复（约 2026-12-03 22:56 回传）为【校对后全文】PDF 81–100，第二条回复为格式自查、修改清单、QA 结论与还剩什么。取回报告：~/workspace/agents/90cd796e-0791-45b5-9b1c-7201b225cb5d/subagent-output/7c428e39-1b28-402f-af91-dc524dbac1e8-result-3d884a6625b8.txt；同目录的 7c428e39-1b28-402f-af91-dc524dbac1e8-context-3e00db8e073d.txt 为同一报告另一份拷贝，落盘时已对照：两份拷贝对照一致。

### 质量说明
- 公式 LaTeX 是浏览器按页面渲染逐式还原的（非 Gemini 源码），符号、上下标、编号与页面一致；个别线性提取与 MathML 渲染不一致处已在文内用【注】标出，未擅自改动正文。
- 页面提取断句处用 […] 或【提取断句，待核对原书】标出，未补写、未猜写；合入时须对照原书 PDF 逐项核对补全。
- 分页标记原文即 HTML 注释形式 <!-- ===== PDF PAGE N ===== -->，与骨架及 p21-40 块惯例一致；每页之间以 --- 分隔，末页 PDF 100 页末无多余 ---；每页末尾尾注为“原书整页图（PDF 第 N 页）：”＋ ![整页图](pages/pNNN.png)，p081–p100 齐全。

### 页码对应
PDF 81=书页 60，PDF 91=书页 70，PDF 93=书页 72，PDF 97=书页 76，PDF 100=书页 79。书页号 60、70、72、76 在文中以孤立数字出现，已按原位置保留。

### 页末说明（PDF 100）
（本块末尾页，页末无多余 ---；Gemini 第二条回复确认：PDF 100 页末尾确实只到 [例B2.6.3A] 的速度场方程组为止，该例的“解：”和“讨论：”均在 PDF 101 页即书页 80 页，与原书分页一致，无缺漏。）

### 文内标记统计（本稿实际计数）
- 【注】共 5 处；【提取断句，待核对原书】共 18 处；【提取缺字】共 1 处；[…] 共 0 处。
- 按页分布：
  - PDF 82：【注】×1
  - PDF 85：【注】×1
  - PDF 90：【提取断句】×1
  - PDF 92：【提取断句】×1
  - PDF 93：【提取断句】×3
  - PDF 94：【提取断句】×3
  - PDF 95：【提取断句】×4
  - PDF 96：【提取断句】×3
  - PDF 97：【提取断句】×1、【提取缺字】×1
  - PDF 98：【注】×1、【提取断句】×1
  - PDF 99：【注】×1
  - PDF 100：【注】×1、【提取断句】×1

### 修改清单（Gemini 第二条回复，按页编号，相对骨架，原文照录）
PDF 81：将骨架中错乱的公式行、算子与方程排版规范为 LaTeX 公式（B2.4.8）–（B2.4.12），修正（B2.4.11）为 $\partial\boldsymbol v/\partial t=0$ 及（B2.4.12）为 $(\boldsymbol v\cdot\nabla)\boldsymbol v=0$。
PDF 82：将例 B2.4.2 推导中的乱码公式修正为规范 LaTeX：$a_x$ 式、无量纲变量（b）、$u^*=1-1/(x^*)^2$（c）、$a_x^*=2[1/(x^*)^3-1/(x^*)^5]$（d）及极值求导式；修正讨论文字中错字与不等号（$-\infty<x\le -R$，$a_x<0$）。
PDF 83：修正节标题错字（B2.5.1 亥姆霍兹速度分解定理）；将骨架中乱码的偏导展开与（B2.5.1a）、（B2.5.1b）、（B2.5.2a）、（B2.5.2b）修正为规范 LaTeX 表达式，并补全下标①②③④。
PDF 84：修正（B2.5.3a）–（B2.5.3c）、（B2.5.4）、（B2.5.5）乱码公式及极限下标 $\delta t\to0$；修正正文错字（“线应变速率，简称线应变率”“时间平均值为”“面积扩张率”）。
PDF 85：修正（B2.5.6）、（B2.5.7）三维体积膨胀率及速度散度公式；修正例 B2.5.2 流线方程 $y=C$ 与线应变率 $\epsilon_{xx}=\partial u/\partial x=k,\ \epsilon_{yy}=\partial v/\partial y=0$。
PDF 86：修正例 B2.5.2 面积扩张率 $\nabla\cdot\boldsymbol v=\partial u/\partial x+\partial v/\partial y=k$ 及轨迹积分式（a）、（b）；修正例 B2.5.2A 题干与线应变率 $\epsilon_{xx}=k,\ \epsilon_{yy}=-k$。
PDF 87：修正例 B2.5.2A 面积扩张率为零、迹线积分（a）、（b）及 $t'=\ln3$、$y'=\frac13y$、四角点坐标（含 $c'(6,4/3),d'(3,4/3)$）；修正角变形速率 $\delta\alpha$、$\delta\beta$ 表达式（B2.5.8a）、（B2.5.8b）。
PDF 88：修正角变形速率定义式（B2.5.9a）–（B2.5.9c）及平均定义式 $\epsilon_{ij}$（B2.5.10a）–（B2.5.10c）。
PDF 89：修正旋转角速度（B2.5.11a）、（B2.5.11b）、（B2.5.12c）、（B2.5.12a）、（B2.5.12b）、角速度矢量 $\boldsymbol\omega$（B2.5.13）及旋度行列式（B2.5.14）。
PDF 90：修正（B2.5.15）极限与斯托克斯公式及亥姆霍兹速度分解定理三维矩阵式（B2.5.16）；修正例 B2.5.3 速度场方程组与流线说明。
PDF 91：修正例 B2.5.3 线应变率、角变形率 $\dot\gamma_{xy}=k$、旋转角速度 $\omega_z=-k/2$、面积扩张率 $\nabla\cdot\boldsymbol v=0$；修正例 B2.5.3A 速度场、微分方程 $-ky\,dy=kx\,dx$ 及流线方程 $x^2+y^2=C$。
PDF 92：修正例 B2.5.3A 应变率、角变形率、面积扩张率及旋转角速度 $\omega_z=k$；修正节标题错字（B2.6 几种流动分类、B2.6.1 层流与湍流）及雷诺数公式（B2.6.1）$Re=\rho Vd/\mu$。
PDF 93：修正正文 OCR 错字（如“苯胺染料”“染料色弥散”“过渡区”“湍流过渡区或湍流放大区”等）；保留 $h_f=\Delta p/(\rho g)$ 表达。
PDF 94：修正正文 OCR 错字（如“转捩过渡状态”“成 1.75 次方～2 次方关系”“德莱顿”“林格伦”“猝发”“重叠”“激光多普勒测速仪”“尼古拉兹”“穆迪”等）。
PDF 95：修正节标题 B2.6.2 内流与外流及正文错字；将雷诺数与马赫数写成规范 LaTeX：$Re=\rho Vd/\mu$、$Ma=V/c$。
PDF 96：修正正文错字与当地雷诺数表达式 $Re_x=\rho Ux/\mu$、$Re_{xcr}=(3\sim5)\times10^5$；修正节标题 B2.6.3 有旋流动与无旋流动/涡运动基本概念及库奇曼（D. Küchemann）名言错字。
PDF 97：修正刚性旋转流速度方程组、宏观旋转角速度 $\omega_2=v/x=kx/x=k$、总角速度 $\omega=\omega_z+\omega_2=2k$、涡量定义（B2.6.2）及旋度行列式展开式（B2.6.3）。
PDF 98：修正涡线方程行列式（B2.6.4）与分量式（B2.6.5）、涡通量（B2.6.6）、速度环量（B2.6.7）及例 B2.6.3 环量积分式。
PDF 99：修正例 B2.6.3 极坐标积分计算过程与结果 $-5\pi$、斯托克斯定理（B2.6.8）及微分面积元环量 $d\Gamma=(\partial v/\partial x-\partial u/\partial y)dx\,dy=\Omega_z dA$。
PDF 100：修正总环量积分式 $\Gamma=\oint_L\boldsymbol v\cdot d\boldsymbol r=\int_A\Omega_z dA=\int_A(\boldsymbol\Omega\cdot\boldsymbol n)dA$、亥姆霍兹第一定理分段环量式及例 B2.6.3A 速度场方程组。

### QA 结论（Gemini 第二条回复，原文照录）
已解决：PDF 82 第 1 条（误读行 a(@)-[eer—©)，对应讨论段 $-\infty<x\le -R$、$a_x<0$，已按原书修正）；PDF 83（节标题 B2.5.1 及分解说明）；PDF 84 两条（线应变率/面积扩张率推导，$\delta t\to0$ 极限）；PDF 85（体积膨胀率与例 B2.5.2）；PDF 86（例 B2.5.2 面积扩张率、轨迹积分及例 B2.5.2A 线应变率）；PDF 87 两条（注：QA 原文串为下册叶栅升力公式误读，上册对应例 B2.5.2A 轨迹与角变形速率（B2.5.8），已按上册原书修正为 $\delta\alpha=\partial v/\partial x\,\delta t$、$\delta\beta=\partial u/\partial y\,\delta t$）；PDF 88 前 2 条（角变形速率（B2.5.9）、$\epsilon_{ij}$（B2.5.10））；PDF 89 第 1 条（旋转角速度（B2.5.11）–（B2.5.12））；PDF 90 前 2 条（$\omega_z$ 积分式（B2.5.15）、矩阵式（B2.5.16）及例 B2.5.3）；PDF 91（例 B2.5.3/3A）；PDF 93 第 1 条（雷诺实验与哈根实验正文）；PDF 97（注：QA 原文串为下册复势公式 $W(z)$，上册对应涡量定义（B2.6.2）与旋度展开（B2.6.3），已按上册原书修正）；PDF 98（涡线方程、涡通量、速度环量及例 B2.6.3）。
【待核对】（Gemini 原话：QA 列表中未见对应原文串，原因可能是 QA 条目缺漏或页码跨卷偏移）：PDF 82 第 2、3 条；PDF 88 第 3 条；PDF 89 第 2、3 条；PDF 90 第 3 条；PDF 93 第 2 条。

### 还剩什么（Gemini 第二条回复第 5 节，原文照录）
1. 分页标记标题格式统一：当前骨架与上一条输出均使用 <!-- ===== PDF PAGE N ===== --> 注释标记，若合入后需统一为 ## PDF PAGE N 标题格式，需在总合入脚本或步骤中统一。
2. 插图与图注细节核对：部分扫描图中的小字号坐标标注、曲线图参数或图内符号（如 PDF 82 页图 BE2.4.2b、PDF 88 页图 B2.5.3、PDF 93–94 页图 B2.6.1–B2.6.3）未逐字核对，建议对照 pages/p081.png～p100.png 整页图人工抽检图内标注与正文对应关系。
3. 习题部分（PDF 105–108 页）未纳入本块：本块范围为 PDF 81–100 页，B2 章习题位于 PDF 105–108 页（属后续区块），不在本块校对范围内。

### 取回说明（取回方原话，合入前务必注意）
【先说明三个取回时的实际情况，合入前务必注意】
1. 分页标记格式与要求不一致：Gemini 上一条全文实际用的是 HTML 注释标记 <!-- ===== PDF PAGE N ===== -->，不是骨架格式 ## PDF PAGE N；每页之间有 --- 分隔（末页 PDF 100 页末无多余 ---）；每页末尾均有“原书整页图（PDF 第 N 页）：”＋ ![整页图](pages/pNNN.png)，p081.png～p100.png 齐全。下面全文为便于合入，统一写成 ## PDF PAGE N 形式，但原文标记实为注释形式。
2. 公式 LaTeX 来源：Gemini 页面上公式是渲染后的数学式，不直接显示 LaTeX 源码；下面公式是我按页面渲染逐式还原的 LaTeX，符号、上下标、编号与页面一致。个别线性提取与 MathML 渲染不一致处已在文内用【注】标出，未擅自改动正文。
3. 页面提取有几处断句：凡正文在页面视图中就是断句、缺字或跳接的，下面用 […] 或【提取断句，待核对原书】标出，不补写、不猜写，见文末“取回时发现的断句/疑点”。
4. 页码对应：PDF 81=书页 60，PDF 91=书页 70，PDF 93=书页 72，PDF 97=书页 76，PDF 100=书页 79。书页号 60、70、72、76 在 Gemini 文中以孤立数字出现，已按原位置保留。

### 取回时发现的断句/疑点（取回方补充，供合入前核对原书，勿直接当作 Gemini 的修改）
1. PDF 82 $a_x$ 末因子、PDF 100 总环量首项：第二条回复修改清单的排版与第一条全文渲染不一致，已在文内注出，以全文为准。
2. PDF 90 末“从（B2.5.9）和（B2.5.…）”后无完整句即接 [例B2.5.3]；PDF 92“雷诺认为这…”、PDF 93 染料实验段与“这说明在…”、PDF 94 第三实验“后来被用于圆管流…”与穆迪“制定了商用管道流动阻力系数计…”、PDF 95 内流/明渠/外流三处、PDF 96 边界层/“外流运动将在 C4 章…”/“普朗特的学生、著…”、PDF 97“提出了著名的速度分…”与涡量方向缺字、PDF 98“流线、流面与…”、PDF 100“形成涡量的聚集结…”等处，在 Gemini 页面视图中均为断句或缺字，无法逐字带回，请对照原书 PDF 补全后再合入；不要把这些断句当作定稿。
3. (B2.5.6) 交叉项、(B2.5.8) 极限中间步骤在页面提取中排版错乱，已按结构保留并标注，合入时须逐项核对原书。
4. PDF 93、94 修改清单提到的“苯胺染料”“林格伦”“猝发”“激光多普勒测速仪”等词，在第一条全文的页面提取中未见对应完整句，二者不一致，合入前请以原书 PDF 为准核对该两页正文是否确实包含这些内容。
对话仍保留在标签 t1，可继续查看原文。

### QA 背景（供合入核对）
- 本块公式存疑共 24 条：PDF 82×3、83、84×2、85、86、87×2、88×3、89×3、90×3、91、93×2、97、98；PDF 81–100 无低置信度页。
- QA 结论中“【待核对】”的 6 条（PDF 82 第 2、3 条；PDF 88 第 3 条；PDF 89 第 2、3 条；PDF 90 第 3 条；PDF 93 第 2 条）仍待合入时对照原书与 QA-uncertain.md 核对。
