<!-- ===== PDF PAGE 61 ===== -->

$$\nabla \cdot \boldsymbol{v} = \frac{\partial v_r}{\partial r} + \frac{1}{r}\frac{\partial v_\theta}{\partial \theta} + \frac{v_r}{r} = 0 \qquad \text{(C2.3.11)}$$

速度分量与流函数的关系为

$$v_r = \frac{1}{r}\frac{\partial \Psi}{\partial \theta}, \quad v_\theta = -\frac{\partial \Psi}{\partial r} \qquad \text{(C2.3.12)}$$

2. 流函数等值线

由（C2.3.11）式，流函数的全微分式为

$$d\Psi = \frac{\partial \Psi}{\partial x}dx + \frac{\partial \Psi}{\partial y}dy = -v\,dx + u\,dy \qquad \text{(C2.3.13)}$$

令 $\Psi(x, y, t) = $常数，由（C2.3.13）式可得

$$-v\,dx + u\,dy = 0 \quad \text{或} \quad \frac{dx}{u} = \frac{dy}{v} \qquad \text{(C2.3.14)}$$

上式即流线方程（B2.3.4）式的平面形式。它说明流函数的等值线 $\Psi = C$ 就是流线，取不同的 $C$ 值可得一簇流线。

（C2.3.8）式中速度矢量与径矢的点积为零表明，在无旋流场中等势线处处与速度矢量垂直，由于流线处处与速度矢量相切，因此流线与等势线处处正交，构成流网，如图 2.3.2 所示。

在图 C2.3.3 中，设过 $A, B$ 两点的流线分别为 $\Psi = \Psi_A, \Psi = \Psi_B$。在 $A, B$ 两点任意连线 $AB$ 上取一微分线元 $ds$，按不可压缩流体连续性原理，流过 $ds$（设厚度为 1）的流量 $dQ$ 等于流过两投影线段 $dx, dy$ 的流量之和，并利用（C2.3.13）式

图 C2.3.2

图 C2.3.3

$$dQ = u\,dy - v\,dx = \frac{\partial \Psi}{\partial y}dy + \frac{\partial \Psi}{\partial x}dx = d\Psi$$

沿 $AB$ 线积分

> 原书整页图（PDF 第 61 页）：

![整页图](pages/p061.png)


---

<!-- ===== PDF PAGE 62 ===== -->

$$Q = \int_A^B dQ = \int_{\Psi_A}^{\Psi_B} d\Psi = \Psi_B - \Psi_A \qquad \text{(C2.3.15)}$$

上式表明流过 $A, B$ 两点任意连线的流量等于这两点流函数值之差。

[例 C2.3.2] 90°角域流：速度势和流函数

已知：90°角域流的速度分布式为：$u = kx, v = -ky$（$k$ 为常数）。

试：（1）判断该流场是否存在速度势，若存在请确定其形式并画等势线图；

（2）判断该流场是否存在流函数，若存在请确定其形式并画流线图。

解：（1）先计算速度旋度

$$\frac{\partial v}{\partial x} - \frac{\partial u}{\partial y} = 0$$

说明流场是无旋的，存在速度势 $\Phi(x, y)$，由（C2.3.2）式

$$\frac{\partial \Phi}{\partial x} = u = kx, \quad \Phi = \frac{1}{2}kx^2 + f(y)$$

$$\frac{\partial \Phi}{\partial y} = f'(y) = v = -ky, \quad f(y) = -\frac{1}{2}ky^2 + C$$

上式中 $C$ 为常数。速度势函数为

$$\Phi = \frac{1}{2}k(x^2 - y^2) + C \qquad \text{(a)}$$

等势线方程为 $x^2 - y^2 = $常数，在 $xy$ 平面上是分别以第一、三象限角平分线和第二、四象限角平分线为渐近线的双曲线族，如图 CE2.3.2 中的虚线所示。

图 CE2.3.2

（2）再计算速度散度

$$\nabla \cdot \boldsymbol{v} = \frac{\partial u}{\partial x} + \frac{\partial v}{\partial y} = k - k = 0$$

说明该流场是不可压缩平面流动，存在流函数 $\Psi(x, y)$，由（C2.3.11）式

$$\frac{\partial \Psi}{\partial y} = u = kx, \quad \Psi = kxy + g(x)$$

$$\frac{\partial \Psi}{\partial x} = ky + g'(x) = -v = ky, \quad g'(x) = 0, \quad g(x) = C$$

> 原书整页图（PDF 第 62 页）：

![整页图](pages/p062.png)


---

<!-- ===== PDF PAGE 63 ===== -->

上式中 $C$ 为常数，流函数为

$$\Psi = kxy + C \qquad \text{(b)}$$

流线方程为 $xy = $常数，在 $xy$ 平面上是分别以 $x, y$ 轴为渐近线的双曲线族，如图 CE2.3.2 中的实线所示。$x, y$ 轴也是流线，称其为零流线。流线族与等势线族正交。

[例 C2.3.2A] 任意角域流：流函数

试利用坐标变换将例 C2.3.2 中的流函数变为极坐标形式，并推广至任意角域流。

解：直角坐标与极坐标的变换关系为

$$x = r\cos\theta, \quad y = r\sin\theta$$

将上两式代入例 C2.3.2 中的（b）式，可得

$$\Psi = kr^2\cos\theta\sin\theta + C$$

设 $x$ 轴（$\theta = 0$）为零流线，由 $\Psi = 0$ 可得 $C = 0$。则极坐标形式的流函数为

$$\Psi = Ar^2\sin 2\theta \qquad \text{(c)}$$

上式中 $A$ 为常数。（c）式为 90°角域流流函数的极坐标形式，可将其推广到任意夹角为 $\alpha$ 的角域流（图 CE2.3.2Aa）

$$\Psi = Ar^n\sin n\theta$$

指数 $n$ 与 $\alpha$ 的关系为 $\alpha = \pi/n$，见下表（图 CE2.3.2Ab）

| $n$ | $1/2$ | $2/3$ | $1$ | $3/2$ | $2$ | $3$ |
|---|---|---|---|---|---|---|
| $\alpha$ | $2\pi$ | $3\pi/2$ | $\pi$ | $2\pi/3$ | $\pi/2$ | $\pi/3$ |

图 CE2.3.2A

> 原书整页图（PDF 第 63 页）：

![整页图](pages/p063.png)


---

<!-- ===== PDF PAGE 64 ===== -->

## C2.4 平面势流与基本解

由开尔文定理可知，在满足体积力有势、流体正压和无黏性条件下，原来静止的流体开始运动后始终保持为无旋流动。而满足无旋条件必存在速度势，因此这种流动被称为势流。在局部范围内大气属于正压流体（低速流动时为不可压缩流体），水则属于不可压缩流体。它们在重力场中流动时，在边界层外满足环量守恒定理的条件，因此可用势流理论求解。不可压缩平面无旋流动简称为平面势流。在求解二元机翼、圆柱绕流等问题中，平面势流解在理论和实际应用上具有重要意义。

平面势流满足平面无旋流条件和不可压缩流体连续性方程：

$$\frac{\partial v}{\partial x} - \frac{\partial u}{\partial y} = 0 \qquad \text{(C2.4.1)}$$

$$\frac{\partial u}{\partial x} + \frac{\partial v}{\partial y} = 0 \qquad \text{(C2.4.2)}$$

因此在平面势流中既存在速度势，也存在流函数。

将速度势关系式

$$u = \frac{\partial \Phi}{\partial x}, \quad v = \frac{\partial \Phi}{\partial y} \qquad \text{(C2.3.2)}$$

代入（C2.4.2）式

$$\frac{\partial u}{\partial x} + \frac{\partial v}{\partial y} = \frac{\partial}{\partial x}\left(\frac{\partial \Phi}{\partial x}\right) + \frac{\partial}{\partial y}\left(\frac{\partial \Phi}{\partial y}\right) = 0$$

可得

$$\frac{\partial^2 \Phi}{\partial x^2} + \frac{\partial^2 \Phi}{\partial y^2} = \nabla^2 \Phi = 0 \qquad \text{(C2.4.3)}$$

$\nabla^2$ 称为拉普拉斯算子。将流函数关系式

$$u = \frac{\partial \Psi}{\partial y}, \quad -v = \frac{\partial \Psi}{\partial x} \qquad \text{(C2.3.10)}$$

代入（C2.4.1）式

$$\frac{\partial v}{\partial x} - \frac{\partial u}{\partial y} = \frac{\partial}{\partial x}\left(-\frac{\partial \Psi}{\partial x}\right) - \frac{\partial}{\partial y}\left(\frac{\partial \Psi}{\partial y}\right) = 0$$

可得

$$\frac{\partial^2 \Psi}{\partial x^2} + \frac{\partial^2 \Psi}{\partial y^2} = \nabla^2 \Psi = 0 \qquad \text{(C2.4.4)}$$

（C2.4.3）和（C2.4.4）式均为拉普拉斯方程，说明平面势流中的速度势和流函

> 原书整页图（PDF 第 64 页）：

![整页图](pages/p064.png)


---

<!-- ===== PDF PAGE 65 ===== -->

数均是调和函数，求解平面势流问题归结为给定边界条件下求解拉普拉斯方程。拉普拉斯方程的特点是其解叠加后仍满足方程，因此可挑选一些代表简单流动的解作为基本解，如若干个基本解叠加后满足给定的边界条件，则叠加后的解就是所求问题的解。以下为常用的基本解。

### C2.4.1 均流

全流场等速分布的直线流动称为均流，均流中各点速度大小相同，方向一致。设均流速度为 $U$，方向沿 $x$ 轴正向（图 C2.4.1），速度分布为

$$u = U, \quad v = 0 \qquad \text{(C2.4.5)}$$

由（C2.3.2）式

$$\frac{\partial \Phi}{\partial x} = U, \quad \frac{\partial \Phi}{\partial y} = 0$$

可解得

$$\Phi = Ux \qquad \text{(C2.4.6a)}$$

上式中已假设积分常数为零。

由（C2.3.11）式

$$\frac{\partial \Psi}{\partial x} = 0, \quad \frac{\partial \Psi}{\partial y} = U$$

可解得

$$\Psi = Uy \qquad \text{(C2.4.6b)}$$

流线 $y = C$ 和等势线 $x = C$ 分别为平行于 $x$ 轴和 $y$ 轴的直线（图 C2.4.1）。

以上结果可推广到一般情况。设均流速度与 $x$ 轴成 $\alpha$ 角（图 C2.4.2），速度势和流函数分别为

$$\Phi = U(x\cos\alpha + y\sin\alpha) \qquad \text{(C2.4.7a)}$$

$$\Psi = U(y\cos\alpha - x\sin\alpha) \qquad \text{(C2.4.7b)}$$

图 C2.4.1

图 C2.4.2

> 原书整页图（PDF 第 65 页）：

![整页图](pages/p065.png)


---

<!-- ===== PDF PAGE 66 ===== -->

在极坐标系 $(r, \theta)$ 中，图 C2.4.1 中均流的速度势和流函数分别表示为

$$\Phi = Ur\cos\theta \qquad \text{(C2.4.8a)}$$

$$\Psi = Ur\sin\theta \qquad \text{(C2.4.8b)}$$

### C2.4.2 点源与点汇

流体从一点流出，沿径向均匀地向各个方向的流动，称为点源（图 C2.4.3a）；流体沿径向均匀地从各个方向流入一点的流动称为点汇（图 C2.4.3b）。单位厚度的流量 $Q$ 称为点源（$Q > 0$）或点汇的（$Q < 0$）的强度。

图 C2.4.3

在极坐标系 $(r, \theta)$ 中，设点源或点汇位于原点，由流量的定义 $Q = 2\pi r v_r$，及（C2.3.6）式

$$\frac{\partial \Phi}{\partial r} = v_r = \frac{Q}{2\pi r}, \quad \frac{1}{r}\frac{\partial \Phi}{\partial \theta} = v_\theta = 0$$

可解得

$$\Phi = \frac{Q}{2\pi}\ln r \qquad \text{(C2.4.9a)}$$

令 $\Phi = $常数，等势线为 $r = $常数，它代表以原点为中心的同心圆（图 C2.4.3 中虚线）。当点源或点汇不在原点时，（C2.4.9a）式中的 $r$ 应取为相对于点源或点汇的距离。

由（C2.3.12）式

$$\frac{1}{r}\frac{\partial \Psi}{\partial \theta} = v_r = \frac{Q}{2\pi r}, \quad -\frac{\partial \Psi}{\partial r} = v_\theta = 0$$

可解得

$$\Psi = \frac{Q}{2\pi}\theta \qquad \text{(C2.4.9b)}$$

> 原书整页图（PDF 第 66 页）：

![整页图](pages/p066.png)


---

<!-- ===== PDF PAGE 67 ===== -->

令 $\Psi = $常数，流线为 $\theta = $常数，它代表过原点的放射状直线（图 C2.4.3 中实线）。当点源或点汇不在原点时，（C2.4.9b）式中的 $\theta$ 应取为相对于点源或点汇的辐角。

### C2.4.3 点涡

一根无限长的直涡线，在与其垂直的平面内诱导的流场称为点涡场，又称为势涡或环流。在点涡场的极坐标系 $(r, \theta)$ 中，设涡线位于原点，诱导速度只有 $v_\theta$。根据斯托克斯定理，沿以 $r$ 为半径的圆周的速度环量等于该圆周内的涡通量，当涡线的涡量不变时，沿任意圆周的速度环量 $\Gamma$ 为常数

$$\Gamma = \oint_L \boldsymbol{v} \cdot d\boldsymbol{r} = \int_0^{2\pi} v_\theta r\,d\theta = 2\pi r v_\theta = \text{常数}$$

称 $\Gamma$ 为涡线的强度（逆时针为正）。由上式可得

$$v_\theta = \frac{\Gamma}{2\pi r} \qquad \text{(C2.4.10)}$$

由上式可知，对点涡流，$v_\theta$ 与 $r$ 成反比（图 C2.4.4）。

由（C2.3.6）式

$$\frac{\partial \Phi}{\partial r} = v_r = 0, \quad \frac{1}{r}\frac{\partial \Phi}{\partial \theta} = v_\theta = \frac{\Gamma}{2\pi r}$$

可解得

$$\Phi = \frac{\Gamma}{2\pi}\theta \qquad \text{(C2.4.11a)}$$

令 $\Phi = $常数，等势线为 $\theta = $常数，它代表由原点发出的放射状直线（图 C2.4.4 中虚线）。

由（C2.3.12）式

$$\frac{1}{r}\frac{\partial \Psi}{\partial \theta} = v_r = 0, \quad \frac{\partial \Psi}{\partial r} = -v_\theta = -\frac{\Gamma}{2\pi r}$$

可解得

$$\Psi = -\frac{\Gamma}{2\pi}\ln r \qquad \text{(C2.4.11b)}$$

图 C2.4.4

令 $\Psi = $常数，流线为 $r = $常数，它代表以原点为中心的同心圆（图 C2.4.4 中实线）。

### C2.4.4 偶极子

设在坐标原点有一强度为 $Q$ 的点汇，在 $(-\delta, 0)$ 点有一强度相同的点源

> 原书整页图（PDF 第 67 页）：

![整页图](pages/p067.png)


---

<!-- ===== PDF PAGE 68 ===== -->

（图 C2.4.5）。流场中任一点 $P(r, \theta)$ 的流函数为点汇和点源的流函数之叠加，按（C2.4.9b）式为

$$\Psi = -\frac{Q}{2\pi}(\theta - \theta_1) \qquad \text{(C2.4.12)}$$

上式中 $\theta_1$ 为点源和 $P$ 点连线与 $x$ 轴的夹角。当点源与点汇很接近时，由几何关系 $OB = \delta\sin\theta_1$，可得

$$\theta - \theta_1 = \frac{\delta\sin\theta_1}{r}$$

图 C2.4.5

当点源与点汇无限接近时，$\delta \to 0, \theta_1 \to \theta$，形成偶极子流。由（C2.4.12）式可得

$$\Psi = -\lim_{\delta \to 0}\frac{Q}{2\pi} \cdot \frac{\delta\sin\theta_1}{r} = -\frac{Q}{2\pi} \cdot \frac{\delta\sin\theta}{r}$$

设 $Q\delta = M = $常数，称为偶极矩，代表偶极子的强度，方向以从点汇指向点源为正。可得偶极子流的流函数为

$$\Psi = -\frac{M}{2\pi}\frac{\sin\theta}{r} \qquad \text{(C2.4.13a)}$$

利用点源与点汇的势函数叠加并取极限，可得偶极子流的势函数为

$$\Phi = \frac{M}{2\pi}\frac{\cos\theta}{r} \qquad \text{(C2.4.13b)}$$

偶极子流场中任一点的速度分量为

$$v_r = \frac{\partial \Phi}{\partial r} = -\frac{M}{2\pi}\frac{\cos\theta}{r^2}, \quad v_\theta = \frac{1}{r}\frac{\partial \Phi}{\partial \theta} = -\frac{M}{2\pi}\frac{\sin\theta}{r^2} \qquad \text{(C2.4.14)}$$

在直角坐标系 $xy$ 中

$$\Phi = \frac{M}{2\pi}\frac{x}{x^2+y^2} \qquad \text{(C2.4.15a)}$$

$$\Psi = -\frac{M}{2\pi}\frac{y}{x^2+y^2} \qquad \text{(C2.4.15b)}$$

令 $\Phi = C$（常数），可得等势线方程为

$$\frac{x}{x^2+y^2} = C \quad \text{或} \quad \left(x - \frac{1}{2C}\right)^2 + y^2 = \frac{1}{4C^2} \qquad \text{(C2.4.16)}$$

等势线是一簇圆心位于 $x$ 轴上，且与 $y$ 轴相切于原点的圆（图 C2.4.6 中虚线）。

令 $\Psi = C$（常数），可得流线方程为

图 C2.4.6

> 原书整页图（PDF 第 68 页）：

![整页图](pages/p068.png)


---

<!-- ===== PDF PAGE 69 ===== -->

$$\frac{y}{x^2+y^2} = C \quad \text{或} \quad x^2 + \left(y - \frac{1}{2C}\right)^2 = \frac{1}{4C^2} \qquad \text{(C2.4.17)}$$

流线是一簇圆心位于 $y$ 轴上，且与 $x$ 轴切于原点的圆（图 C2.4.6 中实线）。

[例 C2.4.4] 兰金半体绕流：均流+点源

已知：位于原点的强度为 $Q(Q > 0)$ 的点源与沿 $x$ 方向速度为 $U$ 的均流叠加成一平面流场。

求：（1）流函数与速度势函数；（2）速度分布式；（3）流线方程；（4）画出物面流线（包含物面线）及附近的流线图。

解：（1）流函数与速度势函数的极坐标形式分别为

$$\Psi = Ur\sin\theta + \frac{Q}{2\pi}\theta \qquad \text{(a)}$$

$$\Phi = Ur\cos\theta + \frac{Q}{2\pi}\ln r \qquad \text{(b)}$$

（2）速度分布式为

$$v_r = \frac{\partial \Phi}{\partial r} = U\cos\theta + \frac{Q}{2\pi r} \qquad \text{(c)}$$

$$v_\theta = \frac{1}{r}\frac{\partial \Phi}{\partial \theta} = -U\sin\theta \qquad \text{(d)}$$

（3）流线方程为

$$\Psi = Ur\sin\theta + \frac{Q}{2\pi}\theta = C \qquad \text{(e)}$$

常数 $C$ 取不同值代表不同的流线，其中通过驻点 $A$ 的物面流线为绕流物体的轮廓线。

（4）零流线的左半支是负 $x$ 轴的一部分（$\theta = \pi$），驻点 $A(-b, 0)$ 由（c）式决定

$$v_{r,\theta=\pi} = \left(U\cos\theta + \frac{Q}{2\pi r}\right)_{\theta=\pi} = -U + \frac{Q}{2\pi b} = 0$$

$$b = \frac{Q}{2\pi U} \qquad \text{(f)}$$

通过驻点 $A(-b, 0)$ 的右半部分物面流线由 $A$ 点的流函数值决定

$$Ur\sin\theta + \frac{Q}{2\pi}\theta = \Psi_{A,\theta=\pi} = \frac{Q}{2}$$

物面流线方程为

> 原书整页图（PDF 第 69 页）：

![整页图](pages/p069.png)


---

<!-- ===== PDF PAGE 70 ===== -->

$$r = \frac{Q}{2\pi U}\frac{\pi-\theta}{\sin\theta} = \frac{b(\pi-\theta)}{\sin\theta} \qquad \text{(g)}$$

物面流线及附近的流线如图 CE2.4.4 所示，右半部分所围区域称为兰金（Rankine）半体，在无穷远处 $\theta \to 0$ 和 $2\pi$，物面流线的两支趋于平行。由（g）式可确定两支与 $x$ 轴的距离分别为

$$|y_0| = |(r\sin\theta)_{\theta=0,2\pi}| = |[b(\pi-\theta)]_{\theta=0,2\pi}| = b\pi$$

图 CE2.4.4

[例 C2.4.4A] 兰金卵体绕流：均流+点源+点汇

已知：在 $xy$ 坐标系中分别位于 $(-a, 0), (a, 0)(a > 0)$ 两点，强度分别为 $\pm Q(Q > 0)$ 的点源和点汇与沿 $x$ 方向速度为 $U$ 的均流叠加成一平面流场。

求：（1）流函数与速度势函数；（2）速度分布式；（3）流线方程；（4）画出零流线（包含物面线）及附近的流线图。

解：（1）流函数与速度势函数的极坐标形式分别为

$$\Psi = \Psi_1 + \Psi_2 + \Psi_3 = Ur\sin\theta + \frac{Q}{2\pi}\theta_1 - \frac{Q}{2\pi}\theta_2 = Ur\sin\theta + \frac{Q}{2\pi}(\theta_1 - \theta_2) \qquad \text{(a)}$$

$$\Phi = \Phi_1 + \Phi_2 + \Phi_3 = Ur\cos\theta + \frac{Q}{2\pi}\ln r_1 - \frac{Q}{2\pi}\ln r_2 = Ur\cos\theta + \frac{Q}{2\pi}\ln\frac{r_1}{r_2} \qquad \text{(b)}$$

上式中 $r_1, r_2, \theta_1, \theta_2$ 分别为流场中任一点与点源和点汇的距离和方位角（图 CE2.4.4Aa）。

图 CE2.4.4A

> 原书整页图（PDF 第 70 页）：

![整页图](pages/p070.png)


---

<!-- ===== PDF PAGE 71 ===== -->

（2）速度分布的直角坐标形式为

$$u = u_1 + u_2 + u_3 = U + \frac{Q}{2\pi r_1}\cos\theta_1 - \frac{Q}{2\pi r_2}\cos\theta_2 \qquad \text{(c)}$$

$$v = v_1 + v_2 + v_3 = \frac{Q}{2\pi r_1}\sin\theta_1 - \frac{Q}{2\pi r_2}\sin\theta_2 \qquad \text{(d)}$$

（3）流线方程的极坐标形式为

$$\Psi = Ur\sin\theta + \frac{Q}{2\pi}(\theta_1 - \theta_2) = C \qquad \text{(e)}$$

常数 $C$ 取不同值代表不同的流线。

（4）正负 $x$ 轴为零流线的一部分。设前后驻点为 $(-l, 0), (l, 0)(l > a)$，对后驻点 $\theta_1 = \theta_2 = 0, r_1 = l+a, r_2 = l-a$，速度为零，由（c）式

$$u = U + \frac{Q}{2\pi}\left(\frac{1}{l+a} - \frac{1}{l-a}\right) = U + \frac{Q}{2\pi}\frac{-2a}{l^2-a^2} = 0$$

可确定 $l$

$$l = \left(\frac{Qa}{\pi U} + a^2\right)^{1/2} = a\left(\frac{Q}{\pi Ua} + 1\right)^{1/2} \quad \text{或} \quad \frac{l}{a} = \left(\frac{Q}{\pi Ua} + 1\right)^{1/2} \qquad \text{(f)}$$

为确定中部零流线组成的兰金卵体的宽度 $2h$，由（e）式

$$\Psi = Ur\sin\theta + \frac{Q}{2\pi}(\theta_1 - \theta_2) = 0, \quad r = \frac{Q(\theta_2 - \theta_1)}{2\pi U\sin\theta} \qquad \text{(g)}$$

在 $y$ 轴上 $\theta = \pi/2, \theta_2 = \pi - \theta_1, r = h$，由（g）式

$$h = \frac{Q[(\pi-\theta_1)-\theta_1]}{2\pi U} = \frac{Q}{2U} - \frac{Q\theta_1}{\pi U}, \quad \theta_1 = \frac{\pi}{2} - \frac{Uh\pi}{Q} \qquad \text{(h)}$$

$h$ 可由下列方程求解

$$h = a\tan\theta_1 = a\tan\left(\frac{\pi}{2} - \frac{Uh\pi}{Q}\right) = a\cot\frac{Uh\pi}{Q}$$

或

$$\frac{h}{a} = \cot\frac{Uh\pi}{Q} \qquad \text{(i)}$$

零流线及附近的流线如图 CE2.4.4Ab 所示。

讨论：当 $a \to 0$，且 $Qa \to M$（有限值）时，即点源与点汇形成偶极子，由（f）式可确定 $l \to \sqrt{M/(\pi U)}$；由（i）式可确定 $h \to l$，卵形趋于圆形。

> 原书整页图（PDF 第 71 页）：

![整页图](pages/p071.png)


---

<!-- ===== PDF PAGE 72 ===== -->

## C2.5 绕圆柱的平面势流

### C2.5.1 无环量圆柱绕流

设一半径为 $a$ 的无限长圆柱的圆心位于坐标原点，均流 $u = U$ 绕圆柱流动，如图 C2.5.1 所示。由例 C2.4.4A 可知，该绕流场相当于用位于原点的一偶极子流与均流叠加而成的流场，只要选择适当的偶极矩 $M$ 和均流速度大小，使一条流线（零流线）与圆柱表面正好重合即可。

图 C2.5.1

该流场用极坐标形式表达较为简单。由（C2.4.8b）和（C2.4.13a）式

$$\Psi = Ur\sin\theta - \frac{M}{2\pi}\frac{\sin\theta}{r} = \left(U - \frac{M}{2\pi r^2}\right)r\sin\theta$$

为确定零流线，令 $\Psi = 0, r = a$，由上式可得零流线与圆柱面重合的条件为

$$M = 2\pi a^2U \qquad \text{(C2.5.1)}$$

由此可确定流场的流函数

$$\Psi = U\left(1 - \frac{a^2}{r^2}\right)r\sin\theta \qquad \text{(C2.5.2a)}$$

用类似方法也可确定势函数

$$\Phi = U\left(1 + \frac{a^2}{r^2}\right)r\cos\theta \qquad \text{(C2.5.2b)}$$

流线族 $\Psi = C$ 如图 C2.5.1 所示。

1. 速度分布

$$v_r = \frac{\partial \Phi}{\partial r} = U\left(1 - \frac{a^2}{r^2}\right)\cos\theta \qquad \text{(C2.5.3a)}$$

$$v_\theta = \frac{1}{r}\frac{\partial \Phi}{\partial \theta} = -U\left(1 + \frac{a^2}{r^2}\right)\sin\theta \qquad \text{(C2.5.3b)}$$

> 原书整页图（PDF 第 72 页）：

![整页图](pages/p072.png)


---

<!-- ===== PDF PAGE 73 ===== -->

在圆柱表面 $r_s = a$，速度分布为

$$v_{rs} = 0 \qquad \text{(C2.5.4a)}$$

$$v_{\theta s} = -2U\sin\theta \qquad \text{(C2.5.4b)}$$

在圆柱的前后驻点 $A$ 和 $B$ 上（$\theta = 180°$ 和 $\theta = 0°$），速度为 $v_\theta = 0$；在上下侧点 $C$ 和 $D$ 上（$\theta = \pm 90°$），速度分别为 $v_\theta = \mp 2U$，速度绝对值等于来流速度之两倍，是最大速度点（图 C2.5.1）。

2. 压强分布

由伯努利—拉格朗日积分（C2.2.8）式，取无穷远点和圆柱表面上任意点，利用（C2.5.4）式

$$p_{\infty} + \frac{1}{2}\rho U^2 = p_s + \frac{1}{2}\rho v_{\theta s}^2 = p_s + \frac{1}{2}\rho U^2 \cdot 4\sin^2\theta$$

得

$$p_s = p_{\infty} + \frac{1}{2}\rho U^2(1 - 4\sin^2\theta) \qquad \text{(C2.5.5)}$$

上式表明，圆柱表面的压强分布关于 $x, y$ 轴对称（图 C2.5.2），前后驻点 $A, B(\theta = 180°, 0)$ 的压强最大

$$p_{s,\max} = p_{\infty} + \frac{1}{2}\rho U^2 \qquad \text{(C2.5.6)}$$

图 C2.5.2

上下侧点 $C, D(\theta = \pm 90°)$ 的压强最小

$$p_{s,\min} = p_{\infty} - \frac{3}{2}\rho U^2 \qquad \text{(C2.5.7)}$$

沿圆柱表面对压强积分，压强合力为零，称为达朗贝尔佯缪，这是不考虑黏性的结果。

[例 C2.5.1] 圆柱绕流：验证流函数为调和函数

已知：无环量平面势流圆柱（半径为 $a$）绕流的流函数为

$$\Psi = U\left(1 - \frac{a^2}{r^2}\right)r\sin\theta$$

求：验证流函数满足拉普拉斯方程。

解：拉普拉斯方程的柱坐标形式为

$$\nabla^2\Psi = \frac{1}{r}\frac{\partial}{\partial r}\left(r\frac{\partial\Psi}{\partial r}\right) + \frac{1}{r^2}\frac{\partial^2\Psi}{\partial\theta^2} = 0 \qquad \text{(a)}$$

> 原书整页图（PDF 第 73 页）：

![整页图](pages/p073.png)


---

<!-- ===== PDF PAGE 74 ===== -->

$$\frac{\partial\Psi}{\partial r} = U\sin\theta + U\frac{a^2}{r^2}\sin\theta$$

$$\frac{1}{r}\frac{\partial}{\partial r}\left(r\frac{\partial\Psi}{\partial r}\right) = \frac{1}{r}\frac{\partial}{\partial r}\left(rU\sin\theta + rU\frac{a^2}{r^2}\sin\theta\right) = \frac{U}{r}\left(1-\frac{a^2}{r^2}\right)\sin\theta \qquad \text{(b)}$$

$$\frac{\partial\Psi}{\partial\theta} = U\left(1-\frac{a^2}{r^2}\right)r\cos\theta$$

$$\frac{1}{r^2}\frac{\partial^2\Psi}{\partial\theta^2} = \frac{U}{r^2}\left(1-\frac{a^2}{r^2}\right)r(-\sin\theta) = -\frac{U}{r}\left(1-\frac{a^2}{r^2}\right)\sin\theta \qquad \text{(c)}$$

将（b），（c）代入（a）式，（a）式成立。

[例 C2.5.1A] 圆柱绕流：表面压强系数分布

已知：无黏流体圆柱绕流表面压强分布式为

$$p_s = p_{\infty} + \frac{1}{2}\rho U^2(1 - 4\sin^2\theta)$$

求：圆柱表面压强系数表达式并作图示意。

解：按（B3.7.8）式的定义，平面势流绕流圆柱的表面压强系数为

$$C_p = \frac{p_s - p_{\infty}}{\frac{1}{2}\rho U^2} = 1 - 4\sin^2\theta$$

$C_p-\theta$ 曲线如图 CE2.5.1Ab 所示，在前后驻点 $A, B(\theta = 180°, 0°)$ 上 $C_p = 1$；在侧点 $C, D(\theta = 90°, 270°)$ 上 $C_p = -3$。图中虚线为在实际流体中不同 $Re$ 时测得的压强系数曲线。为什么实际的压强系数曲线与无黏性流体模型不同，将在 C4.7.2 中再作解释。

图 CE2.5.1A

> 原书整页图（PDF 第 74 页）：

![整页图](pages/p074.png)


---

<!-- ===== PDF PAGE 75 ===== -->

### C2.5.2 有环量圆柱绕流

在上述无环量圆柱绕流中，在原点再叠加一个顺时针的点涡，强度为 $\Gamma$，可形成有环量的圆柱绕流平面势流。由均流、偶极子和点涡三个基本解叠加可求得流函数和势函数分别为

$$\Psi = U\left(1-\frac{a^2}{r^2}\right)r\sin\theta + \frac{\Gamma}{2\pi}\ln r \qquad \text{(C2.5.8a)}$$

$$\Phi = U\left(1+\frac{a^2}{r^2}\right)r\cos\theta - \frac{\Gamma}{2\pi}\theta \qquad \text{(C2.5.8b)}$$

1. 速度分布

$$v_r = \frac{\partial \Phi}{\partial r} = U\left(1-\frac{a^2}{r^2}\right)\cos\theta \qquad \text{(C2.5.9a)}$$

$$v_\theta = \frac{1}{r}\frac{\partial \Phi}{\partial \theta} = -U\left(1+\frac{a^2}{r^2}\right)\sin\theta - \frac{\Gamma}{2\pi r} \qquad \text{(C2.5.9b)}$$

在圆柱表面上，$r_s = a$，可得

$$v_{rs} = 0 \qquad \text{(C2.5.10a)}$$

$$v_{\theta s} = -2U\sin\theta - \frac{\Gamma}{2\pi a} \qquad \text{(C2.5.10b)}$$

上式中 $v_{\theta s}$ 比（C2.5.4）式多一项由环量引起的顺时针方向速度，使上半圆周的速度增大，下半圆周的速度减小，并使前后驻点下移。前驻点 $A$ 的辐角 $\theta_{cr}$ 称为驻点位置临界角（图 C2.5.3a），由下式确定

$$-2U\sin\theta_{cr} - \frac{\Gamma}{2\pi a} = 0$$

环量与驻点临界角的关系为

$$\Gamma = -4\pi aU\sin\theta_{cr} \qquad \text{(C2.5.11a)}$$

或

$$\sin\theta_{cr} = -\frac{\Gamma}{4\pi aU} \qquad \text{(C2.5.11b)}$$

随着环量的增大，$\theta_{cr}$ 角增大，至 $\theta_{cr} = \frac{3}{2}\pi$ 时，$A, B$ 两点重合（图 C2.5.3b），环量值为

$$\Gamma = 4\pi aU \qquad \text{(C2.5.12)}$$

> 原书整页图（PDF 第 75 页）：

![整页图](pages/p075.png)


---

<!-- ===== PDF PAGE 76 ===== -->

当环量继续增大，即 $\Gamma > 4\pi aU$，驻点脱离圆柱面进入流场中，称为自由驻点（图 C2.5.3c）。

图 C2.5.3

2. 压强分布

由伯努利—拉格朗日积分（C2.2.8）式和（C2.5.10b）式，圆柱表面的压强分布为

$$p = p_{\infty} + \frac{1}{2}\rho U^2 - \frac{1}{2}\rho\left(-2U\sin\theta - \frac{\Gamma}{2\pi a}\right)^2$$

$$= p_{\infty} + \frac{1}{2}\rho U^2\left(1 - 4\sin^2\theta - \frac{2\Gamma\sin\theta}{\pi aU} - \frac{\Gamma^2}{4\pi^2a^2U^2}\right) \qquad \text{(C2.5.13)}$$

上式中后两项是由环量引起的，沿单位长圆柱表面积分上式可得压强合力（步骤略）在 $x, y$ 方向的分量分别为

$$F_x = 0 \qquad \text{(C2.5.14a)}$$

$$F_y = \rho U\Gamma \qquad \text{(C2.5.14b)}$$

上式表明，$x$ 方向压强合力仍为零，但 $y$ 方向产生了升力，大小为 $\rho U\Gamma$。

## C2.6 机翼升力

### C2.6.1 人类对机翼升力的认识

鸟的自由翱翔激励着人类产生飞向天空的遐想。人们认为，要像鸟一样实现飞翔，必须要有一对翅膀。从 16 世纪起，学者们开始思考鸟靠翅膀飞行的原理。达·芬奇在其论文《论鸟的飞行》中认为，鸟逆风飞行时不扑动翅膀是得益于下面气流的托力；17 世纪意大利学者波莱里在其著作《动物的运动》中也认为鸟的翱翔飞行是上升气流造成的。说明早期的普遍认识即是"气流从下方冲击翅膀，支托起鸟的重量"。从 18 世纪起，大胆的实践家

> 原书整页图（PDF 第 76 页）：

![整页图](pages/p076.png)


---

<!-- ===== PDF PAGE 77 ===== -->

们开始装上人工翅膀，冒着生命危险从山冈和高楼上迎风跳下，试验一次次失败，但前仆后继从未中断。

从 19 世纪起，出现了一批认真从事科学实验的飞行实验家。他们通过反复实验确信在飞行器上安装固定机翼并提供动力能够实现飞行。他们模仿翅膀设计了机翼模型，建立了实验室，发明了风洞或旋臂机对各种机翼模型进行测试和改进。被英国人誉为"航空之父"的乔治·凯利用旋臂机对一块斜平板（具有攻角）进行了测试，他在论文《论空中航行》中声称，只要"给一块斜平板提供动力，使之在空气中产生升力并支持一定重量"就能实现机械飞行。另一位英国人菲利普斯通过风洞实验发现，向上凸起的弧形面即使前后缘处于同一高度（攻角为零）也能产生升力，而且比斜平板更优越。经过一个世纪的探索，至 20 世纪初，莱特兄弟终于让第一架载人动力飞机飞上了天。即使如此，他们还是没有搞清楚鸟类翅膀产生升力的科学原理。英国人理查德·费里斯在其名著《怎样飞行》中表述了疑惑："飞机的上表面必须外凸才能获得升力效应。这是飞机设计中的一个谜，至今没有人能解释。"由于缺乏理论的指导，当时飞行器的性能无法得到实质性改进，无论在飞行速度、高度、距离方面都不及鸟类，离人类对飞机的要求差得很远。

1. 牛顿正弦平方定律

很长一段时期内科学界被一种悲观情绪笼罩着，即对飞机普遍持怀疑态度，其根源可追溯到 18 世纪的牛顿。牛顿在《自然哲学的数学原理》（1726）中首次用动量定律计算了物体在流体中运动时所受到的阻力。牛顿的追随者们按他的方法计算了一块面积为 $S$，攻角为 $\alpha$ 的斜平板，在密度为 $\rho$ 的流体中以速度 $U$ 沿水平作定常运动时受到的升力为 $F = \rho S U^2\sin^2\alpha$。此式称为牛顿正弦平方定律。在用它估算机翼的升力时，由于攻角很小，为了获得足够大的升力必须设计面积巨大的机翼。另一方面斜平板的升力与阻力比为 $\cot\alpha$，也是小量，为了使斜平板升空，必须配置巨大的推进发动机。这两点都是不现实的。

牛顿正弦平方定律吓退了一大批学者，让他们认为人类要想实现动力飞行是不可能的，其中包括大科学家开尔文勋爵。他对英国航空学会写信说："除了气球以外，我不相信比空气重的飞行器能取得什么结果，对此我一点信心也没有。"另一位大科学家亥姆霍兹也持相同观点。据说在一次考试中，一名学生因表达了相信动力飞行可能实现的观点，亥姆霍兹给他的成绩为不及格。

事实上，许多飞行实验家通过实验发现升力与攻角的正弦成正比，而不

> 原书整页图（PDF 第 77 页）：

![整页图](pages/p077.png)


---

<!-- ===== PDF PAGE 78 ===== -->

是与攻角的正弦平方成正比。有人因此抱怨牛顿耽误了人类飞行事业的发展。后来冯·卡门在 1953 年为纪念动力飞行 50 周年所写的书中说了公道话："我个人并不相信牛顿的影响会造成这么大的恶果。我认为在我们所谈论的那个时代，真正对飞行发生兴趣的人们绝大多数都是不相信任何理论的。人们也没有因此而停止对机翼升力的理论探索，只不过要寻找另外的突破口。"

2. 马格努斯效应

建立机翼升力理论的突破口是马格努斯效应的发现。马格努斯效应是指：当一个物体在沿某方向运动的同时发生绕另一方向的旋转时，在与由这两个方向矢量组成的平面的垂直方向上将产生一个横向力，使物体的轨迹发生偏移。网球的飘球、足球的香蕉球、棒球的下坠球等都验证了马格努斯效应；炮兵们也发现从刻有膛线的炮膛里射出的炮弹常常偏离计算的抛物线轨道。

早在 1671 年牛顿就注意到网球的飘球现象。他在一封信中解释道："我经常看到用球拍斜击网球时使其走一条曲线。球拍的斜击让球既旋转又前进，这种复合运动造成球两侧附近的空气受到较强烈的压缩和打击，于是空气做出相应的反弹。"1805 年英国枪炮工程师罗宾斯在其发表的《空气的阻力》论文中把子弹偏离抛物线轨道的原因归究于子弹的旋转增加了空气阻力。直到 1853 年，德国柏林大学的物理学教授马格努斯（H. Magnus，1802—1870）在一份学会纪要上发表了他的实验发现：一个两端装有锥形轴承的铜质圆柱可绕轴旋转，将圆柱置于两个可自由转动的悬臂之间（图 C2.6.1）；让吹风机的气流沿悬臂方向吹过圆柱，并借助弦线让圆柱高速旋转；结果圆柱总是朝转轴的侧向偏转，偏转的方向取决于圆柱旋转的方向，此现象被称为马格努斯效应。

图 C2.6.1

马格努斯效应的发现引起了科学界的关注。英国物理学家瑞利在 1878 年发表的论文《论网球的不规则运动》中作了理论解释。他将绕圆柱的流动抽象为均流与环流叠加的力学模型，环流是圆柱带动周围流体一起旋转形成的。当旋转的方向矢量与运动方向不一致时，一侧的流体速度增加，另一侧减小。根据伯努利定律形成两侧的压力差，这就是引起圆柱偏转的升力。

> 原书整页图（PDF 第 78 页）：

![整页图](pages/p078.png)


---

<!-- ===== PDF PAGE 79 ===== -->

亥姆霍兹、开尔文也把注意力集中在环流上，引入了环量和涡量概念，建立了在一定条件下沿封闭流体线环量守恒定理（1869）。遗憾的是这些学者都没有将马格努斯效应引用到机翼的升力机理上，因为他们都不清楚固定的机翼何以产生环流。

工程界也对马格努斯效应发生了兴趣，其中最著名的是德国工程师弗莱特纳设计制造了用旋转圆筒代替布帆的船。他特地咨询了哥廷根大学的普朗特团队，后者在风洞里测试了旋转圆筒的侧向力，确认若将旋转圆筒装在船上，其侧向推动力将比相同面积的布帆大好几倍。弗莱特纳还接受了普朗特的建议，在圆筒两端设置了突出的环形板，形成所谓弗莱特纳转子，并于 1922 年取得了专利。弗莱特纳在实船上沿轴线前后安装了两个用电驱动的可旋转的弗莱特纳转子，仅靠转子的马格努斯力可推动和操纵船前进。1924 年第一艘弗莱特纳转子船下水试航成功，当时冯·卡门亲自坐过这艘船。1926 年该船横渡大西洋抵达纽约。由于弗莱特纳转子船造价昂贵无法在商业上推广，但将其作为柴油机船的辅助设备是可行的，在有风时启动转子推进可节约 30% 的燃料。2010 年德国一艘排水量达 10 万 t、柴油机功率为 3.5 MW，装有 4 个高达 27 m、直径 4 m 的弗莱特纳转子的货船下水，满载货物从德国的恩登开到爱尔兰的都柏林。在造船和航空业中开发运用马格努斯效应的努力从未停止，在资源匮乏、提倡绿色能源的今天仍具有潜在的应用价值。

## C2.6.2 机翼环流理论的建立

马格努斯效应的发现距离机翼升力理论仅一步之遥，完成关键性跨越的应归功于三个人：英国工程师兰彻斯特、德国数学家库塔和俄国物理学家茹科夫斯基。

兰彻斯特（F. W. Lanchester，1868—1946）是一个富有传奇色彩的人物，在不同领域都取得业界公认的成就。在大学毕业后他长期从事汽车技术研究和开发工作，取得众多发明专利。27 岁时发明制造了英国第一辆 4 轮汽车，并成立了自己的公司。46 岁时发表一系列有关空战方面的论文，被世界公认为军事运筹学的奠基者之一。美国运筹学会在约翰·霍普金斯大学建立了以兰彻斯特命名的奖金，每年颁给最优秀的运筹学论文的作者。由于在汽车、航空领域的卓越贡献，兰彻斯特先后被授予英国皇家航空协会金质奖章、机械工程师学会瓦特奖章、美国古根海姆金质奖章等。

兰彻斯特被公认为机翼升力环流理论的最先发现者。在大学毕业后他最先感兴趣的是飞行器。他制作大量飞机模型进行弹力实验，1894 年制成

> 原书整页图（PDF 第 79 页）：

![整页图](pages/p079.png)


---

<!-- ===== PDF PAGE 80 ===== -->

了全尺寸的飞机样机，只因缺乏匹配的轻型发动机而错失了首次动力飞行的机会。他潜心研究机翼的升力机理，为此不厌其烦地到海边观察海鸥的飞翔，特别是滑翔时翅膀的姿态，还测量了海鸥的重心和浮力中心。经过深思熟虑后他终于悟出上凸的翼型产生升力的根本原因是尾涡引起了环流的形成，环流导致上翼面低压和下翼面高压，因此产生升力。1894 年他在伯明翰自然科学史学会的会议上阐述了自己的观点，并未引起重视。同年，他把机翼升力环流理论的论文投寄给伯明翰自然历史与哲学学会，1897 年又写论文《鸟的翱翔和机械飞行的可能性》投寄给英国物理学会，均遭到拒绝。两个古板的学会都严肃警告他：一个工程师不应该有这种疯子的想法。直到莱特兄弟飞机上天后的 1907 年，兰彻斯特才得以发表两卷本专著：《空气动力学》和《滑翔力学》。书中论述了机翼的环流理论，涉及机翼的升力和摩擦阻力，还首次提出机翼附着涡、有限翼展的翼梢涡概念。但当时的英国学术界非常保守，兰彻斯特的著作没有在英国引起注意，却在德国受到了重视。1908 年兰彻斯特应邀到哥廷根大学讲学，与普朗特进行了学术交流。

另一位发现机翼升力环流原理的是德国年轻的数学家库塔（M. W. Kutta，1867—1944）。在德国工程师李林塔尔载人滑翔机飞行试验（1890—1896）并最后死于飞行事故的感人事迹的激励下，库塔决定对李林塔尔偏爱的带有尖锐尾缘的弯曲翼型进行研究。他在慕尼黑大学的博士论文中对其作了理论探讨和计算。他首先确认机翼环流是由翼型上下表面气流速度不同引起的，推测尖锐尾缘决定了环流的大小，认为上下表面的气流在尾缘汇合且速度相等是确定环流的条件。1902 年库塔以题为"流动流体中的升力"的简报形式发表了这个发现，该条件后来被称为"库塔条件"。他还建立了机翼升力与环流的定量关系，只不过仅写在申请博士后资格提交的论文中，当时未公开发表。直到 1910 年才发表在慕尼黑皇家巴伐利亚科学院的公开文献中。

俄国数学与物理学家茹科夫斯基（N. Joukowsky，1847—1921）也发现了机翼升力与环流之间的定量关系。茹科夫斯基深深迷恋于航空学，除了理论研究外他还在自己制造的风洞里做实验研究。茹科夫斯基并不知道库塔的工作，独立地发展了定量计算机翼升力的理论。在 1906 年发表的论文中包括著名的茹科夫斯基变换、茹科夫斯基翼型和机翼升力公式等。后人将他和库塔的理论称为"库塔—茹科夫斯基定理"。该理论主要适用于二维机翼，即翼展无限长的等截面机翼。

由上述三人共同建立的翼型升力环流理论的简要表述是：翼型在静止的空气中启动后，尖锐尾缘处出现初始启动涡，根据开尔文环量守恒定律在

> 原书整页图（PDF 第 80 页）：

![整页图](pages/p080.png)


---

### 附注

#### (a) 取回方式与 QA 解决说明

- 取回方式：重建稿。Gemini 对话（https://gemini.google.com/app/6524082508f8813b）未能经 browser.open 取回（只返回登录页）；按 skel-p61-80.md 作底本、按浏览器任务回传的逐页修改清单（按页编号齐全，含具体公式与数值）＋qa-p61-80.md 重建，并逐页对照原图 pages/p061.png–p080.png 核实全部正文、公式与数值。日后经浏览器取回对话原文再核对一次。
- 111 条全部解决：疑似误读 49 条＋公式不确定 62 条（逐条按页＋式号对应本地 QA 文件核实后删除；浏览器任务用的云盘旧版 QA 题头 1,446 条与本地 1,256 条不符，以本地文件为准）。
- PDF 73“佯缪/佯谬”结论：原图 p073.png 放大核实，原书印“佯缪”（糸旁），按原书印法保留“佯缪”，记入附注 (b)（原书印“佯缪”，疑为“佯谬”之误）。Gemini 全文写“佯谬”系其自行改字，不采纳。

#### (b) 原书照录的印误与怪癖（均未擅自改正）

- PDF 61 正文“构成流网，如图 2.3.2 所示”——书印“图 2.3.2”，图题为“图 C2.3.2”，疑为漏印 C，按原书印法保留。
- PDF 73“称为达朗贝尔佯缪”——书印“佯缪”，疑为“佯谬”之误，按原书印法保留。
- PDF 62 例 C2.3.2（2）“存在流函数 Ψ(x, y)，由（C2.3.11）式”——书印引用（C2.3.11）式，照录。
- PDF 66“单位厚度的流量 Q 称为点源（Q > 0）或点汇的（Q < 0）的强度”——书印句法如此，照录。
- PDF 78“把子弹偏离抛物线轨道的原因归究于子弹的旋转增加了空气阻力”——书印“归究于”，照录。
- PDF 71 讨论“由（f）式可确定 l → √(M/(πU))”——书印根号写法如此，照录。

#### (c) 其他约定与边界说明

- QR 动画 / 图片 / 演示文稿行（如 PDF 65“动画：C2.4.1 均流”、PDF 77“图片：C2.6.1 牛顿正弦平方定律”、PDF 80“演示文稿：C2.6.7 机翼周围流场”）未转录正文，沿用第 1、2、3 块惯例（各块校对稿亦无此类行）；图内标注（如 PDF 63 图 CE2.3.2A 内各分图 n、α 标注、PDF 74 图 CE2.5.1A 内坐标与虚线标注）未转录，以各页整页图为准。
- PDF 63 n–α 对照表已按原书转成 Markdown 表（n：1/2、2/3、1、3/2、2、3；α：2π、3π/2、π、2π/3、π/2、π/3）。
- 上边界：PDF 60 末“在极坐标 (r, θ) 平面上，不可压缩流体的连续性方程为（参见附录 C）”未完，PDF 61 开头直接续接（C2.3.11）式；衔接无断句、无重复。下边界：PDF 80 末“根据开尔文环量守恒定律在”断句，续接 PDF 81，未跨页补写。
- 正文“……”0 处；20 个 PDF PAGE 标记、20 个整页图链接、19 个页间 --- 均在附注之前。
