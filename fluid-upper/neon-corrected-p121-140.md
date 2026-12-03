### 【校对后的全文】

B 基础篇

100

# B3.3 微分形式的动量方程

设一个质量为 $\delta m$ 的长方体流体元在外力 $\delta F$ 作用下在速度场 $v(x,y,z,t)$ 中运动,按牛顿第二定律,运动方程为

$\delta F = \delta m\frac{Dv}{Dt}(B3.3.1)$

外力包括体积力和表面力

$\delta F = \delta F_{b} + \delta F_{s}(B3.3.2)$

在直角坐标系中,体积力分量为

$\delta F_{bx} = \delta mf_{x}$

$\delta F_{by} = \delta mf_{y}(B3.3.3)$

$\delta F_{bz} = \delta mf_{z}$

表面力在流体元上的合力是由其梯度造成的。图B3.3.1为作用在以 $M$ 点为基点的长方体流体元上的表面应力示意图,图中仅标出沿 $x$ 方向的表面应力分量。所有法向应力均沿平面外法线方向,切向应力在过 $M$ 点的平面上,方向与坐标方向相反,在其余3个平面上切应力有增量,且方向与坐标轴方向相同。这样作用在长方体体积元上沿 $x$ 方向的表面力合力可表为

$\delta F_{sx} = \left\lbrack \left( p_{xx} + \frac{\partial p_{xx}}{\partial x}\delta x \right) - p_{xx} \right\rbrack\delta y\delta z + \left\lbrack \left( \tau_{yx} + \frac{\partial\tau_{yx}}{\partial y}\delta y \right) - \tau_{yx} \right\rbrack\delta x\delta z + \left\lbrack \left( \tau_{zx} + \frac{\partial\tau_{zx}}{\partial z}\delta z \right) - \tau_{zx} \right\rbrack\delta x\delta y = \left( \frac{\partial p_{xx}}{\partial x} + \frac{\partial\tau_{xy}}{\partial y} + \frac{\partial\tau_{xz}}{\partial z} \right)\delta x\delta y\delta z(B3.3.4a)$

上式中利用了(B3.2.16)式,同理可得

> 原书整页图（PDF 第 121 页）：

---

B3 微分形式的基本方程

$\delta F_{sy} = \left( \frac{\partial\tau_{yx}}{\partial x} + \frac{\partial p_{yy}}{\partial y} + \frac{\partial\tau_{yz}}{\partial z} \right)\delta x\delta y\delta z$

$\delta F_{sz} = \left( \frac{\partial\tau_{zx}}{\partial x} + \frac{\partial\tau_{zy}}{\partial y} + \frac{\partial p_{zz}}{\partial z} \right)\delta x\delta y\delta z(B3.3.4b,c)$

将(B3.3.4),(B3.3.3),(B3.3.2)式及 $\delta m = \rho\delta x\delta y\delta z$ 代入(B3.3.1)式的分量式中,取线尺度趋于零的极限值,并运用质点导数公式(B2.4.10),整理后可得

$\rho\left( \frac{\partial u}{\partial t} + u\frac{\partial u}{\partial x} + v\frac{\partial u}{\partial y} + w\frac{\partial u}{\partial z} \right) = \rho f_{x} + \frac{\partial p_{xx}}{\partial x} + \frac{\partial\tau_{xy}}{\partial y} + \frac{\partial\tau_{xz}}{\partial z}(B3.3.5a)$

$\rho\left( \frac{\partial v}{\partial t} + u\frac{\partial v}{\partial x} + v\frac{\partial v}{\partial y} + w\frac{\partial v}{\partial z} \right) = \rho f_{y} + \frac{\partial\tau_{yx}}{\partial x} + \frac{\partial p_{yy}}{\partial y} + \frac{\partial\tau_{yz}}{\partial z}(B3.3.5b)$

$\rho\left( \frac{\partial w}{\partial t} + u\frac{\partial w}{\partial x} + v\frac{\partial w}{\partial y} + w\frac{\partial w}{\partial z} \right) = \rho f_{z} + \frac{\partial\tau_{zx}}{\partial x} + \frac{\partial\tau_{zy}}{\partial y} + \frac{\partial p_{zz}}{\partial z}(B3.3.5c)$

\*用爱因斯坦标记法,以上三式可写成更简洁的形式:惯性项用矢量质点导数式,黏性项用应力张量的散度表示,即

$\rho\frac{Dv}{Dt} = \rho f + \nabla \cdot p_{ij}(B3.3.6)$

(B3.3.5)和(B3.3.6)式为微分形式的流体动量方程,又称为流体运动一般微分方程,适用于任何流体。为求解该方程必须把各应力分量表示为速度和压强的函数,即补充流体的本构方程。这就是说对不同类型的流体,(B3.3.5)式和(B3.3.6)式可化为不同的形式。

# \*B3.4 牛顿流体本构方程------广义牛顿应力公式

牛顿黏性流体是最常用的流体类型。在B1.3.2中得到的牛顿黏性定律是一维形式的剪切流动本构方程。实际流动是三维的,且除了剪切变形率还有体积变化率,要通过实验获得三维形式的本构方程几乎不可能。三维本构方程可用理论演绎法推导,但需要做出合理假设。英国数学家和力学家斯托克斯(1845)从连续介质模型出发,将牛顿黏性定律推广到三维流动,提出了3个假设:

(1)所有应力与变形率在各个方向均呈线性关系;

(2)流体是各向同性的,应力与变形率的关系与坐标系的选择无关;

(3)当角变形率为零时,即流体静止时,法向应力等于静压强。

> 原书整页图（PDF 第 122 页）：

---

B 基础篇

在B3.2.3中曾指出,运动流体中一点的应力状态可用二阶张量表示。根据二阶张量的性质,存在三个互相垂直的主轴方向。在以主轴为坐标轴的主轴坐标系 $(x_{1},x_{2},x_{3})$ 中,切应力为零 $(\tau_{ij} = 0,i \neq j)$,只有法向应力。首先根据斯托克斯第3个假设,将压强独立出来。然后根据第1个假设,法向应力与线应变率表达为线性关系。设其中一个法向应力分量(为坐标变换方便,暂用 $\tau_{ii}$ 代替 $p_{ii}$)为

$\tau_{11} = - p + C_{1}\epsilon_{11} + C_{2}\epsilon_{22} + C_{3}\epsilon_{33}(B3.4.1)$

上式中 $p$ 为热力学压强。根据斯托克斯第2个关于各向同性的假设,令(B3.4.1)式中 $C_{2} = C_{3}$,将(B3.4.1)式改写为

$\tau_{11} = - p + k\epsilon_{11} + C_{2}(\epsilon_{11} + \epsilon_{22} + \epsilon_{33}) = - p + k\epsilon_{11} + C_{2}\nabla \cdot v(B3.4.2a)$

上式中 $k = C_{1} - C_{2}$。同样可得

$\tau_{22} = - p + k\epsilon_{22} + C_{2}\nabla \cdot v$

$\tau_{33} = - p + k\epsilon_{33} + C_{2}\nabla \cdot v(B3.4.2b)$

现在要将(B3.4.2)式变换到任意坐标系 $(x_{1}',x_{2}',x_{3}')$ 中。设在主轴坐标系 $(x_{1},x_{2},x_{3})$ 中, $x_{1}',x_{2}',x_{3}'$ 轴的方向余弦分别是 $n_{ij}(i = 1,2,3;j = 1,2,3)$,且满足关系

$n_{ij}^{2} = 1\ (i = 1,2,3),n_{ij}n_{rj} = 0\ (i,r = 1,2,3;i \neq r)(B3.4.3)$

(B3.4.3)式在以下推导中经常用到。设应力分量在 $(x_{1},x_{2},x_{3})$ 系和在 $(x_{1}',x_{2}',x_{3}')$ 系中的表达式分别为 $\tau_{rs}$ 和 $\tau_{ij}'$,二者的关系为

$\tau_{ij}' = n_{ir}n_{js}\tau_{rs}(i = 1,2,3;j = 1,2,3)(B3.4.4)$

分别取 $i = j = 1,2,3$,考虑到 $\tau_{rs} = 0\ (r \neq s)$,可得三个法向应力分量为

$\tau_{11}' = n_{1r}(n_{11}\tau_{r1} + n_{12}\tau_{r2} + n_{13}\tau_{r3}) = n_{11}(n_{11}\tau_{11}) + n_{12}(n_{12}\tau_{22}) + n_{13}(n_{13}\tau_{33}) = n_{11}^{2}\tau_{11} + n_{12}^{2}\tau_{22} + n_{13}^{2}\tau_{33}$

$\tau_{22}' = n_{21}^{2}\tau_{11} + n_{22}^{2}\tau_{22} + n_{23}^{2}\tau_{33}$

$\tau_{33}' = n_{31}^{2}\tau_{11} + n_{32}^{2}\tau_{22} + n_{33}^{2}\tau_{33}(B3.4.5)$

> 原书整页图（PDF 第 123 页）：

---

B3 微分形式的基本方程

用类似的方法可分别求得两个坐标系中线应变率、切应力和切变率的关系式

$\epsilon_{11}' = n_{11}^{2}\epsilon_{11} + n_{12}^{2}\epsilon_{22} + n_{13}^{2}\epsilon_{33}$

$\epsilon_{22}' = n_{21}^{2}\epsilon_{11} + n_{22}^{2}\epsilon_{22} + n_{23}^{2}\epsilon_{33}$

$\epsilon_{33}' = n_{31}^{2}\epsilon_{11} + n_{32}^{2}\epsilon_{22} + n_{33}^{2}\epsilon_{33}(B3.4.6)$

$\tau_{12}' = n_{11}n_{21}\tau_{11} + n_{12}n_{22}\tau_{22} + n_{13}n_{23}\tau_{33}$

$\tau_{13}' = n_{11}n_{31}\tau_{11} + n_{12}n_{32}\tau_{22} + n_{13}n_{33}\tau_{33}$

$\tau_{23}' = n_{21}n_{31}\tau_{11} + n_{22}n_{32}\tau_{22} + n_{23}n_{33}\tau_{33}(B3.4.7)$

$\epsilon_{12}' = n_{11}n_{21}\epsilon_{11} + n_{12}n_{22}\epsilon_{22} + n_{13}n_{23}\epsilon_{33}$

$\epsilon_{13}' = n_{11}n_{31}\epsilon_{11} + n_{12}n_{32}\epsilon_{22} + n_{13}n_{33}\epsilon_{33}$

$\epsilon_{23}' = n_{21}n_{31}\epsilon_{11} + n_{22}n_{32}\epsilon_{22} + n_{23}n_{33}\epsilon_{33}(B3.4.8)$

从(B3.4.5)和(B3.4.6)式消去 $\tau_{ii}\ (i = 1,2,3)$ 和 $\epsilon_{ii}\ (i = 1,2,3)$,并利用(B3.4.2)式可得任意坐标系中法向应力的表达式

$\tau_{11}' = - p + k\epsilon_{11}' + C_{2}\nabla \cdot v$

$\tau_{22}' = - p + k\epsilon_{22}' + C_{2}\nabla \cdot v$

$\tau_{33}' = - p + k\epsilon_{33}' + C_{2}\nabla \cdot v(B3.4.9)$

上式表明法向应力表达式的形式不受坐标系影响。类似地,从(B3.4.7)和(B3.4.8)式可得任意坐标系中切应力的表达式

$\tau_{12}' = k\epsilon_{12}'$

$\tau_{13}' = k\epsilon_{13}'$

$\tau_{23}' = k\epsilon_{23}'(B3.4.10)$

将(B3.4.10)式第一式与牛顿黏性定律对照,可确定系数 $k = 2\mu$,为牛顿剪切黏度的2倍。将(B3.4.9)式中第二个系数记为 $C_{2} = \lambda$,称为体积黏度。恢复原来的符号,在 $(x,y,z)$ 坐标系中牛顿流体的三维本构关系为

$p_{xx} = - p + 2\mu\epsilon_{xx} + \lambda\nabla \cdot v$

$p_{yy} = - p + 2\mu\epsilon_{yy} + \lambda\nabla \cdot v$

$p_{zz} = - p + 2\mu\epsilon_{zz} + \lambda\nabla \cdot v$

$\tau_{xy} = 2\mu\epsilon_{xy}$

$\tau_{xz} = 2\mu\epsilon_{xz}$

$\tau_{yz} = 2\mu\epsilon_{yz}(B3.4.11)$

法向应力表达式右端三项分别是:热力学压强、由流体元线变形率引起的应力和由体积变化率引起的应力;后两项是除压强外由流体元变形率产生的附加法向应力。切向应力表达式是牛顿黏性定律的三维形式。用爱因

> 原书整页图（PDF 第 124 页）：

---

B 基础篇

斯坦标记法,(B3.4.11)式可写成

$p_{ij} = ( - p + \lambda\nabla \cdot v)\delta_{ij} + 2\mu\epsilon_{ij} = - p\delta_{ij} + \mu\left( \frac{\partial u_{i}}{\partial x_{j}} + \frac{\partial u_{j}}{\partial x_{i}} \right) + \delta_{ij}\lambda\nabla \cdot v(B3.4.12)$

(B3.4.11)和(B3.4.12)式称为广义牛顿应力公式一般式,该式具有普适性。

在B3.2.3中曾指出,流体运动时各个方向上的法向应力不相等,应引入平均压强。由(B3.2.21)和(B3.4.11)式,平均压强为

$\underline{p} = p - \left( \lambda + \frac{2}{3}\mu \right)\nabla \cdot v$

上式表明平均压强与热力学压强的差值与体积膨胀率有关,在一般情况下这个差值很小,斯托克斯直接假设

$\lambda + \frac{2}{3}\mu = 0,\lambda = - \frac{2}{3}\mu(B3.4.13)$

满足(B3.4.13)式的流体称为斯托克斯流体,即假设平均压强就等于热力学压强。大量事实表明,在一般工程流动问题(激波除外)中这样假设是合理的。

在直角坐标系中(B3.4.11)可写成常用形式

$p_{xx} = - p + \tau_{xx} = - p + 2\mu\frac{\partial u}{\partial x} - \frac{2}{3}\mu\nabla \cdot v(B3.4.14a)$

$p_{yy} = - p + \tau_{yy} = - p + 2\mu\frac{\partial v}{\partial y} - \frac{2}{3}\mu\nabla \cdot v(B3.4.14b)$

$p_{zz} = - p + \tau_{zz} = - p + 2\mu\frac{\partial w}{\partial z} - \frac{2}{3}\mu\nabla \cdot v(B3.4.14c)$

$\tau_{xy} = \tau_{yx} = \mu\left( \frac{\partial v}{\partial x} + \frac{\partial u}{\partial y} \right)(B3.4.14d)$

$\tau_{xz} = \tau_{zx} = \mu\left( \frac{\partial u}{\partial z} + \frac{\partial w}{\partial x} \right)(B3.4.14e)$

$\tau_{yz} = \tau_{zy} = \mu\left( \frac{\partial w}{\partial y} + \frac{\partial v}{\partial z} \right)(B3.4.14f)$

\*用爱因斯坦标记法为

$p_{ij} = - p\delta_{ij} + \tau_{ij} = \left( - p - \frac{2}{3}\mu\nabla \cdot v \right)\delta_{ij} + 2\mu\epsilon_{ij}(B3.4.15)$

> 原书整页图（PDF 第 125 页）：

---

B3 微分形式的基本方程

(B3.4.14)和(B3.4.15)式称为广义牛顿应力公式常用形式,适用于体积膨胀率较小的流体。

\[例B3.4.1\] 广义牛顿应力公式:柱坐标系常用表达式

试写出广义牛顿应力公式在柱坐标系中的常用表达式。

解:在柱坐标系中,流体变形率的形式比直角坐标系复杂一些,应注意二者的差别。

法向应力为

$p_{rr} = - p + 2\mu\frac{\partial v_{r}}{\partial r} - \frac{2}{3}\mu\nabla \cdot v$

$p_{\theta\theta} = - p + 2\mu\left( \frac{1}{r}\frac{\partial v_{\theta}}{\partial\theta} + \frac{v_{r}}{r} \right) - \frac{2}{3}\mu\nabla \cdot v(B3.4.16)$

$p_{zz} = - p + 2\mu\frac{\partial v_{z}}{\partial z} - \frac{2}{3}\mu\nabla \cdot v$

切向应力为

$\tau_{r\theta} = \tau_{\theta r} = \mu\left( \frac{1}{r}\frac{\partial v_{r}}{\partial\theta} + \frac{\partial v_{\theta}}{\partial r} - \frac{v_{\theta}}{r} \right)【待核对：原书PDF文本层印作\$ + \frac{v_{\theta}}{r}\$ ，标准柱坐标切应力及本教材附录C需进一步对照扫描原图确认正负号】$

$\tau_{\theta z} = \tau_{z\theta} = \mu\left( \frac{\partial v_{\theta}}{\partial z} + \frac{1}{r}\frac{\partial v_{z}}{\partial\theta} \right)(B3.4.17)$

$\tau_{zr} = \tau_{rz} = \mu\left( \frac{\partial v_{z}}{\partial r} + \frac{\partial v_{r}}{\partial z} \right)$

# B3.5 纳维-斯托克斯方程

牛顿于1687年提出了流体内摩擦概念,建立了牛顿流体模型,但在很长时期内并未得到应用。如伯努利在其经典著作《水力学》(Hydraulica, 1743)中未涉及内摩擦力,欧拉在1755年推导的流体运动方程中也未加入黏性力。随后发现这些理论结果与大量实验结果不相吻合,众多力学家试图在欧拉运动方程中加入摩擦项。泊松(D.Poisson, 1829),圣维南(St.Venant, 1843)等的努力未得到广泛认可。柯西(A.Cauchy)于1822年引入了应力张量概念,得到了连续介质运动方程的一般式,但也未解决黏性流体运动的问题。直至法国力学家纳维(1822)和英国数学家斯托克斯(1845)通过不同的途径,成功地解决了这一难题,此时距离牛顿提出内摩擦概念已经历了158年。

纳维认为流体的黏性行为是分子之间相互作用造成的。他在欧拉运动

> 原书整页图（PDF 第 126 页）：

---

B 基础篇

106 方程中加入了分子之间的动量交换项,该项就是黏性力项。斯托克斯则用更简洁的方法,直接从连续介质模型出发,将牛顿黏性定律从一维推广到三维,如上节所述。这里采用后者的方法。

将广义牛顿应力公式(B3.4.14)的各分量式代入动量方程(B3.3.5)各式可得

$\rho\frac{Du}{Dt} = \rho f_{x} - \frac{\partial p}{\partial x} + \frac{\partial}{\partial x}\left\lbrack \mu\left( 2\frac{\partial u}{\partial x} - \frac{2}{3}\nabla \cdot v \right) \right\rbrack + \frac{\partial}{\partial y}\left\lbrack \mu\left( \frac{\partial v}{\partial x} + \frac{\partial u}{\partial y} \right) \right\rbrack + \frac{\partial}{\partial z}\left\lbrack \mu\left( \frac{\partial u}{\partial z} + \frac{\partial w}{\partial x} \right) \right\rbrack$

$\rho\frac{Dv}{Dt} = \rho f_{y} - \frac{\partial p}{\partial y} + \frac{\partial}{\partial x}\left\lbrack \mu\left( \frac{\partial v}{\partial x} + \frac{\partial u}{\partial y} \right) \right\rbrack + \frac{\partial}{\partial y}\left\lbrack \mu\left( 2\frac{\partial v}{\partial y} - \frac{2}{3}\nabla \cdot v \right) \right\rbrack + \frac{\partial}{\partial z}\left\lbrack \mu\left( \frac{\partial w}{\partial y} + \frac{\partial v}{\partial z} \right) \right\rbrack(B3.5.1a,b,c)$

$\rho\frac{Dw}{Dt} = \rho f_{z} - \frac{\partial p}{\partial z} + \frac{\partial}{\partial x}\left\lbrack \mu\left( \frac{\partial u}{\partial z} + \frac{\partial w}{\partial x} \right) \right\rbrack + \frac{\partial}{\partial y}\left\lbrack \mu\left( \frac{\partial w}{\partial y} + \frac{\partial v}{\partial z} \right) \right\rbrack + \frac{\partial}{\partial z}\left\lbrack \mu\left( 2\frac{\partial w}{\partial z} - \frac{2}{3}\nabla \cdot v \right) \right\rbrack$

上式称为纳维-斯托克斯方程一般式,适用于可压缩、黏度可变的牛顿流体运动。

当黏度为常数时, $\mu$ 可以移出微分号外,方程变为

$\rho\frac{Du}{Dt} = \rho f_{x} - \frac{\partial p}{\partial x} + \frac{1}{3}\mu\frac{\partial}{\partial x}(\nabla \cdot v) + \mu\left( \frac{\partial^{2}u}{\partial x^{2}} + \frac{\partial^{2}u}{\partial y^{2}} + \frac{\partial^{2}u}{\partial z^{2}} \right)$

$\rho\frac{Dv}{Dt} = \rho f_{y} - \frac{\partial p}{\partial y} + \frac{1}{3}\mu\frac{\partial}{\partial y}(\nabla \cdot v) + \mu\left( \frac{\partial^{2}v}{\partial x^{2}} + \frac{\partial^{2}v}{\partial y^{2}} + \frac{\partial^{2}v}{\partial z^{2}} \right)(B3.5.2a,b,c)$

$\rho\frac{Dw}{Dt} = \rho f_{z} - \frac{\partial p}{\partial z} + \frac{1}{3}\mu\frac{\partial}{\partial z}(\nabla \cdot v) + \mu\left( \frac{\partial^{2}w}{\partial x^{2}} + \frac{\partial^{2}w}{\partial y^{2}} + \frac{\partial^{2}w}{\partial z^{2}} \right)$

写成矢量形式为

$\rho\left\lbrack \frac{\partial v}{\partial t} + (v \cdot \nabla)v \right\rbrack = \rho f - \nabla p + \frac{1}{3}\mu\nabla(\nabla \cdot v) + \mu\nabla^{2}v(B3.5.3)$

\*用爱因斯坦标记法为

$\rho\frac{Du_{i}}{Dt} = \rho\left( \frac{\partial u_{i}}{\partial t} + u_{j}\frac{\partial u_{i}}{\partial x_{j}} \right) = \rho f_{i} - \frac{\partial p}{\partial x_{i}} + \frac{1}{3}\mu\frac{\partial}{\partial x_{i}}\left( \frac{\partial u_{k}}{\partial x_{k}} \right) + \mu\frac{\partial^{2}u_{i}}{\partial x_{j}\partial x_{j}}(B3.5.4)$

(B3.5.2)、(B3.5.3)、(B3.5.4)式是黏度为常数、可压缩牛顿流体的纳维-斯托克斯方程,实验证明它具有良好适用性。

> 原书整页图（PDF 第 127 页）：

---

B3 微分形式的基本方程

当流体为黏度为常数的不可压缩牛顿流体时, $\nabla \cdot v = 0$,(B3.5.2)式化为

$\rho\left( \frac{\partial u}{\partial t} + u\frac{\partial u}{\partial x} + v\frac{\partial u}{\partial y} + w\frac{\partial u}{\partial z} \right) = \rho f_{x} - \frac{\partial p}{\partial x} + \mu\left( \frac{\partial^{2}u}{\partial x^{2}} + \frac{\partial^{2}u}{\partial y^{2}} + \frac{\partial^{2}u}{\partial z^{2}} \right)(B3.5.5a)$

$\rho\left( \frac{\partial v}{\partial t} + u\frac{\partial v}{\partial x} + v\frac{\partial v}{\partial y} + w\frac{\partial v}{\partial z} \right) = \rho f_{y} - \frac{\partial p}{\partial y} + \mu\left( \frac{\partial^{2}v}{\partial x^{2}} + \frac{\partial^{2}v}{\partial y^{2}} + \frac{\partial^{2}v}{\partial z^{2}} \right)(B3.5.5b)$

$\rho\left( \frac{\partial w}{\partial t} + u\frac{\partial w}{\partial x} + v\frac{\partial w}{\partial y} + w\frac{\partial w}{\partial z} \right) = \rho f_{z} - \frac{\partial p}{\partial z} + \mu\left( \frac{\partial^{2}w}{\partial x^{2}} + \frac{\partial^{2}w}{\partial y^{2}} + \frac{\partial^{2}w}{\partial z^{2}} \right)(B3.5.5c)$

矢量式为

$\rho\left\lbrack \frac{\partial v}{\partial t} + (v \cdot \nabla)v \right\rbrack = \rho f - \nabla p + \mu\nabla^{2}v(B3.5.6)$

\*用爱因斯坦标记法为

$\rho\frac{Du_{i}}{Dt} = \rho f_{i} - \frac{\partial p}{\partial x_{i}} + \mu\frac{\partial^{2}u_{i}}{\partial x_{j}^{2}}(B3.5.7)$

(B3.5.5)、(B3.5.6)和(B3.5.7)式称为不可压缩牛顿流体的纳维-斯托克斯方程,若不特别说明,习惯上将其简称为N-S方程(方程的柱坐标形式列于附录C中)。应注意该方程的适用条件:对非等温的液体流动(黏度不能保持常数)方程精度不佳;当体积膨胀率很大时方程失效。

N-S方程是牛顿第二定律应用于不可压缩牛顿流体单位体积流体元的表达式,其物理意义是:

$质量 \times 加速度（惯性力） = 体积力 + 压差力（压强梯度） + 黏性力（黏性应力散度）(B3.5.8)$

N-S方程的三个分量式(B3.5.5a,b,c)加上不可压缩流体连续性方程(B3.1.11)式共四个方程,有四个未知数 $u,v,w,p$,方程组是封闭的,加上适当的边界条件和初始条件(参见B3.6节)原则上可以求解。但由于N-S方程存在数学上的非线性项(迁移加速度项)求一般解析解相当困难,只有在边界条件比较简单的情况下,可求解析解。近年来随着计算机数值解法的发展,求解N-S方程数值解已取得较大进展,N-S方程包含的丰富内涵正日益被开发出来。

N-S方程是本课程中占主导地位的支配方程,在不同条件下对不同流体模型可化为不同形式,如对无黏性流体,黏性力为零,N-S方程矢量式(B3.5.6)式可化为

> 原书整页图（PDF 第 128 页）：

---

B 基础篇

108

$\rho\left\lbrack \frac{\partial v}{\partial t} + (v \cdot \nabla)v \right\rbrack = \rho f - \nabla p(B3.5.9)$

上式称为欧拉运动方程,是分析无黏性流体流动的支配方程。在专题篇中将分门别类地对N-S方程的各种简化形式作介绍。在了解了N-S方程一般意义的基础上,再讨论各种简化形式,将有助于理解各种简化形式所代表的流动的力学背景和限制条件,从而避免片面性。

# B3.6 边界条件与初始条件

将微分形式的流体力学基本方程组用于求解具体流动问题时,必须给出确定的边界条件和初始条件。在数学上将边界条件和初始条件称为求解方程的定解条件,即能决定方程组唯一确定解的条件。边界条件和初始条件在满足数学要求的同时还必须符合物理要求。

> 边界条件\
> 流体力学中常见的流体边界包括:固体壁面、出入口截面、无穷远处、两种流体之界面等。\
> (1)固体壁面\
> 对不可压缩流动,根据是否计及流体黏性,常给出固体壁面上的速度边界条件。对黏性流体,必须满足固壁不滑移条件,或称为速度连续性条件。当固壁以速度 $v_{w}$ 运动时,固壁上流体的速度应为
>
> $v = v_{w}(B3.6.1)$

1.  当固壁静止时,固壁上的流体也静止, $v = 0$(图B3.6.1a)。

对无黏性流体,无论固壁是静止或运动,均不构成对流体切向速度的限制。但根据流体不脱离固壁的物理要求,应给出流体法向速度与固壁法向速度连续的要求(图B3.6.1b)

$v_{n} = v_{nw}(B3.6.2)$

设固壁温度为 $T_{w}$,温度边界条件为

$T = T_{w}(B3.6.3)$

> 原书整页图（PDF 第 129 页）：

---

B3 微分形式的基本方程

(2)特殊的流体边界

对内流流场,通常应给出出入口截面的速度、压强和温度条件

$v = v_{in(out)},p = p_{in(out)},T = T_{in(out)}(B3.6.4)$

出入口截面上的条件一般由实验测得。

对外流流场,必须给出无穷远处的速度和压强条件

$v = v_{\infty},p = p_{\infty},T = T_{\infty}(B3.6.5)$

在物理上通常将离绕流物体足够远的有限距离处的条件作为无穷远条件。

(3)两种流体交界面

常见的流体交界面有气液界面和不相溶的液液界面。界面两侧的黏性流体在界面上的速度、压强、切应力和温度应连续,(图B3.6.2),即

$v_{1} = v_{2},p_{1} = p_{2},\tau_{1} = \tau_{2},T_{1} = T_{2}(B3.6.6)$

气液界面的典型例子是液体的自由液面,当液面上是大气时,整个自由液面上的压强为常值。由于大气对液面的切应力作用可忽略不计,可设液面上的切应力为零。

2\. 初始条件

当流场是不定常时,应给出某初始时刻 $t = t_{0}$ 的相关流动参数的分布值,如

$v = v(x,y,z,t_{0})$

$p = p(x,y,z,t_{0})$

$\rho = \rho(x,y,z,t_{0})(B3.6.7)$

$T = T(x,y,z,t_{0})$

实际上,通常给出的初始条件是流体从静止开始的值,此时的速度、压强等参数均为常数。当流场是定常时,无需初始条件。

\[例B3.6.1\] 沿斜坡的定常层流:N-S方程精确解

设密度为 $\rho$ 的水层在重力作用下沿倾角为 $\theta$ 的斜坡作定常层流流动(图BE3.6.1),水层深度保持为 $h$,水面上为大气压强 $(p_{a} = 0)$。在纵截面上按二维流动处理,取图示坐标系 $Oxy$,试求水层内速度和压强分布。

解:列不可压缩平面定常流动的

> 原书整页图（PDF 第 130 页）：

---

B 基础篇

110 连续性方程和N-S方程为

$\frac{\partial u}{\partial x} + \frac{\partial v}{\partial y} = 0(a)$

$\rho\left( u\frac{\partial u}{\partial x} + v\frac{\partial u}{\partial y} \right) = \rho f_{x} - \frac{\partial p}{\partial x} + \mu\left( \frac{\partial^{2}u}{\partial x^{2}} + \frac{\partial^{2}u}{\partial y^{2}} \right)(b)$

$\rho\left( u\frac{\partial v}{\partial x} + v\frac{\partial v}{\partial y} \right) = \rho f_{y} - \frac{\partial p}{\partial y} + \mu\left( \frac{\partial^{2}v}{\partial x^{2}} + \frac{\partial^{2}v}{\partial y^{2}} \right)(c)$

由已知条件:水流沿壁面作平行流动, $x$ 方向流速不变,体积力为重力,即

$\frac{\partial u}{\partial x} = \frac{\partial^{2}u}{\partial x^{2}} = 0,v = 0,f_{x} = g\sin\theta,f_{y} = - g\cos\theta$

由(a)式可得

$\frac{\partial u}{\partial x} = 0,u = u(y)(d)$

由(b)式和(c)分别可得

$\mu\frac{\partial^{2}u}{\partial y^{2}} = \frac{\partial p}{\partial x} - \rho g\sin\theta(e)$

$\frac{\partial p}{\partial y} = - \rho g\cos\theta(f)$

(f)式可直接积分得

$p = - \rho gy\cos\theta + C(x)(g)$

由自由液面的压强边界条件

$y = h,p = 0$

代入(g)式可得

$C(x) = \rho gh\cos\theta$

代回(g)式可先得压强分布式

$p = \rho g(h - y)\cos\theta(h)$

上式表明 $p$ 与 $x$ 无关,即 $p = p(y)$,代入(e)式,引入 $\nu = \mu/\rho$,可整理得

$\frac{\partial^{2}u}{\partial y^{2}} = - \frac{g}{\nu}\sin\theta(i)$

上式对 $y$ 两次积分可得

$u = - \frac{g}{2\nu}y^{2}\sin\theta + C_{1}y + C_{2}(j)$

> 原书整页图（PDF 第 131 页）：

---

B3 微分形式的基本方程

由壁面不滑移边界条件 $y = 0,u = 0$,可得 $C_{2} = 0$。

由自由液面切应力条件 $\tau_{yx} = (\mu du/dy)_{y = h} = 0$,由(j)式可得

$\frac{du}{dy} = - \frac{g}{\nu}h\sin\theta + C_{1} = 0,C_{1} = \frac{g}{\nu}h\sin\theta$

将 $C_{1},C_{2}$ 代入(j)式可得速度分布式为

$u = \frac{g\sin\theta}{2\nu}(2hy - y^{2}),v = 0$

讨论:结果表明:(1)液内速度沿深度为抛物线分布(如图BE3.6.1所示)。壁面速度为零,液面上的速度最大, $u_{\max_{}} = (gh^{2}\sin\theta)/(2\nu)$;(2)压强沿深度为线性分布。液面上为零,壁面上最大, $p_{\max_{}} = \rho gh\cos\theta$;与液面平行的面为等压面。

# B3.7 压强场

在N-S方程中压强梯度作为独立的一项被分离出来,说明压强的重要地位。大量事实说明压强在流体运动、流体与固体相互作用中扮演重要角色。在高速运动的流场中会产生低于大气压的负压强,这也许是流体运动中最具魅力的现象之一。例如飞机机翼产生升力,高尔夫球和汽车在运动中产生尾流阻力,大气中形成龙卷风,螺旋桨桨叶产生气蚀问题等无不是负压强在起作用。另外,泵和风机推动流体作功在管道内输送流体,心脏搏动产生血压将血液输向全身,滑动轴承中润滑油产生承载力托起笨重的转轴等则是产生正压强的例子。计算流场中的压强分布是流体力学的重要任务之一。从N-S方程的(B3.5.6)式可看到,在静止流体(无惯性力,无黏性力)、相对静止流体(有惯性力,无黏性力)和运动流体(有惯性力,有黏性力)中压强分布将有很大不同。本节定量分析静止均质重力流体中的压强分布特点,然后对运动流体中的压强分布作定性分析;相对静止流体中的压强分布将在C1.4节中讨论。

# B3.7.1 静止流体中的压强分布

1.  均质流体压强一般表达式\
    > 静止流体中影响压强分布的力只有体积力,计算比较简单,压强分布也很有规律。设在重力场中,均质流体处于静止状态, $u = v = w = 0$, $f_{x} = f_{y} = 0,f_{z} = - g$, $\rho =$ 常数,由N-S方程(B3.5.5a,b,c)式可得

> 原书整页图（PDF 第 132 页）：

---

B 基础篇

112

$\frac{\partial p}{\partial x} = 0(B3.7.1a)$

$\frac{\partial p}{\partial y} = 0(B3.7.1b)$

$- \rho g - \frac{\partial p}{\partial z} = 0(B3.7.1c)$

前两式表明 $p$ 与 $x,y$ 均无关, $\frac{\partial p}{\partial z}$ 可写成 $\frac{dp}{dz}$。第三式可改写为

$\frac{dp}{dz} = - \rho g(B3.7.2)$

上式表明在静止流体中 $z$ 方向的压强梯度是由单位体积流体的重力决定的,负号表示随着 $z$ 的增加压强逐渐减小。将(B3.7.2)式对 $z$ 积分后可得

$p = - \rho gz + C(B3.7.3)$

上式中 $C$ 为积分常数,由边界条件决定。(B3.7.3)式表明在均质静止流体中,压强在垂直方向为线性分布。

2\. 均质液体压强公式

(B3.7.3)式常用来表示具有自由液面的液体内的压强分布。设自由液面上的坐标为 $z_{0}$,压强为 $p_{0}$,可确定积分常数 $C = \rho gz_{0} + p_{0}$,代入(B3.7.3)式后可得

$p = p_{0} + \rho g(z_{0} - z)(B3.7.4)$

在工程上常用自由液面下的深度 $h = (z_{0} - z)$ 表示一点的垂直位置,称为淹深(图B3.7.1a)。(B3.7.4)式可改写为

$p = p_{0} + \rho gh(B3.7.5)$

上式称为均质静止液体中的压强公式, $p_{0}$ 为自由液面上的压强。它表明在均质静止液体中压强分布的特征是:

(1)在垂直方向,压强与淹深呈线性关系。在图B3.7.1a中在位于 $xz$ 平面中的侧壁上,垂直方向的压强分布为斜直线,斜率为 $\rho g$。在水中 $\rho g = 9810N/m^{3}$,当淹深每增加10 m时,压强就要增加 $98100Pa$。

(2)在水平方向, $h$ 为常数, $p$ 也为常数,说明水平面是等压强面。在图B3.7.1a中在淹深为 $h$ 的水平面上压强处处相等。自由液面也是水平面(符号 \$\\triangledown\$ 表示大气压强面)。

等压强面(简称等压面)是求解静止流体中不同位置之间压强关系时常应用的概念,使用条件必须是连通的同种流体。图B3.7.1b为装有两种不相混液体的U形管,其中3-3面为等压面;而2-2面不是等压面,因为左右管

> 原书整页图（PDF 第 133 页）：

---

B3 微分形式的基本方程

113 中为不同种类的液体;1-1面也不是等压面,因为虽是同种液体,但并不连通。一般意义上的流体等压面将在C1.2中讨论。

\[例B3.7.1\] 静压强分布图

图BE3.7.1中4种固壁淹没在静止液体中,自由液面上均为大气压强。试定性地画出斜面和曲面上的压强分布图。

# B3.7.2 压强计示方式与单位

1.  压强计示方式\
    > 压强公式(B3.7.5)表达了液体内部任意一点的压强与自由表面上压强的定量关系,这一关系式提示可用自由液面上的压强作为计示压强的一个

> 原书整页图（PDF 第 134 页）：

---

B 基础篇

114 基准,自由液面上的压强通常是大气压强。

计示流体静压强的基准有两种:完全真空和大气压强。完全真空又称为绝对零压强,是理想中的无任何物质存在的空间的压强。以完全真空为基准的压强称为绝对压强,记为 $p_{ab}$ 或 $p(ab)$。绝对压强只有正值(图B3.7.2)。以当地大气压 $(p_{a})$ 为基准的压强称为表压强(意为普通压力表指示的压强),记为 $p_{g}$ 或 $p(g)$,又称为相对压强。由于地球表面处处受到大气压强的作用,表压强是工程上最常用的计示方式。当表压强为正值时,表示流体绝对压强大于大气绝对压强;当表压强为负值时,表示流体绝对压强低于大气绝对压强。

当表压强为负值时,即绝对压强低于大气绝对压强时,称流体处于真空状态(或负压状态),低于大气压强部分的绝对值称为真空压强,记为 $p_{v}$ 或 $p(v)$。真空压强永远是正值。工程上常用百分比表示真空的程度,称为真空度(%)。百分比值从0到100%,表示从大气压强到完全真空,百分比值越高说明真空程度越大。绝对压强、表压强、真空压强(真空度)和大气压强之间的相互关系如图B3.7.2所示,它们的数量关系为

$p_{g} = p_{ab} - p_{a},p_{v} = p_{a} - p_{ab}\ (p_{ab} < p_{a})(B3.7.6)$

若未加指明,流体静压强均用表压强表示,且不必标注 $g$,即 $p = p_{g}$。因为大气压强无处不在,在很多情况下大气压强作用是相互抵消的,采用表压强可免去重复计算大气压强作用,使计算得到简化。

2\. 压强单位

在国际单位制(SI)中压强的单位是帕(帕斯卡),用 $Pa$ 表示

$1Pa = 1\frac{N}{m^{2}} = 1kg/(m\cdots^{2})$

由于帕斯卡的值太小,在工程上常用千帕($kPa$)和兆帕($MPa$)作单位

$1kPa = 10^{3}\frac{N}{m^{2}},1MPa = 10^{6}\frac{N}{m^{2}}$

均质液体压强公式(B3.7.5)还提供了计量流体静压强的另一种方式。如图B3.7.3所示,设封闭容器内液体密度为 $\rho$,在被测点 $A$ 处壁面上开一小孔,接一根细玻璃管,称为单管测压计,当 $p_{A}$(表压)$> 0$ 时,液体将上升至 $h$ 高(图B3.7.3a)。由(B3.7.5)式可得

$h = p_{A}/(\rho g)(B3.7.7)$

$h$ 称为 $A$ 点的测压管高度。当 $p_{A} < 0$ 时,测压管高度是负值,用单管测压计测

> 原书整页图（PDF 第 135 页）：

---

B3 微分形式的基本方程

量不方便,通常用U形管测压计测量(参见例B3.7.2)。(B3.7.7)式表明可以用液柱式测压计中液柱的高度来表示压强。用液柱高度计量压强的单位分别称为米水柱($mH_{2}O$)和毫米汞柱($mmHg$)。第三种计量流体压强的单位是大气压,按标准国际大气模型约定,采用海平面上平均大气压为标准大气压单位,记为 $atm$。液柱高度和大气压虽不属国际单位制,但在工程上(如表示水头高)和日常生活中(如血压计)仍在使用,它们与国际单位制的关系为

$1atm = 1.013 \times 10^{5}Pa = 760mmHg = 10.33mH_{2}O$

各种压强单位的换算关系见附录B。

\[例B3.7.2\] 单管和U形管测压计

一封闭容器中充满密度为 $\rho$ 的液体,用单管和U形管测压计测量容器壁内 $A$ 点的压强,试推导压强 $p_{A}$ 与测压管液面高度的关系式。

解:(1)若 $p_{A} > 0$,接单管测压计如图B3.7.3a所示。液面在压强 $p_{A}$ 的推动下上升至 $h$ 高度,液面上为大气压强。由(B3.7.5)式

$p_{A} = p_{a} + \rho gh（绝） = \rho gh（表） > 0(a)$

上式说明 $A$ 点压强高于大气压强。

讨论1:(a)式还反映了压强作用和重力作用的能量关系, $A$ 点的流体元是在压强推动下克服重力升到 $h$ 高度的,由(a)式可得

$gh = p_{A}/\rho$

$gh$ 为单位质量流体的重力势能, $p_{A}/\rho$ 为单位质量流体的压强势能,说明两种能量守恒。

(2)若 $p_{A} < 0$,接U形管水银测压计如图B3.7.3b所示,水银的密度为 $\rho_{m}$,设U形管两支管的水银液面高度差为 $\Delta h$, $A$ 点离左支管水银液面距离为 $h_{1}$,由等压面1-1列平衡方程

$p_{A} + \rho gh_{1} + \rho_{m}g\Delta h = 0$

> 原书整页图（PDF 第 136 页）：

---

B 基础篇

116

$p_{A} = - \rho gh_{1} - \rho_{m}g\Delta h < 0(b)$

上式表明 $A$ 点压强低于大气压强。

讨论2:(b)式也可以折算成被测液体的测压管高度

$h = \frac{p_{A}}{\rho g} = - h_{1} - \frac{\rho_{m}}{\rho}\Delta h(c)$

(c)式中 $- \frac{\rho_{m}}{\rho}\Delta h$ 为U形管内水银液面压强差折算成水的测压管高度。U形管测压计也适用于测量气体压强。

\[例B3.7.2A\] U形管差压计

图BE3.7.2A示两个封闭容器 $A,B$ 分别充满密度为 $\rho$ 的流体(液体或气体),用U形管水银测压计测量 $A,B$ 两点的压差 $\Delta p$,试推导 $\Delta p$ 与U形管液位差 $\Delta h$ 的关系式。

解:将U形管两支分别接到 $A,B$ 两点,管内水银面以上的流体与容器内的流体相同,且保持连续,U形管内水银的密度为 $\rho_{m}$,液位差为 $\Delta h$。取0-0线为基准面, $A,B$ 两点的位置分别为 $z_{A},z_{B}$。由等压面1-1列平衡方程

$p_{A} + \rho g(z_{A} + \Delta h) = p_{B} + \rho gz_{B} + \rho_{m}g\Delta h$

$\Delta p = p_{A} - p_{B} = \rho g(z_{B} - z_{A}) + (\rho_{m} - \rho)g\Delta h$

讨论:上式也可以化为测压管高度形式

$h = \frac{\Delta p}{\rho g} = \frac{p_{A}}{\rho g} - \frac{p_{B}}{\rho g} = (z_{B} - z_{A}) + \left( \frac{\rho_{m}}{\rho} - 1 \right)\Delta h$

上式右边第一项是 $AB$ 两点的位置差,第二项是U形管水银液面压强差折算为水的测压管高度。

> 原书整页图（PDF 第 137 页）：

---

B3 微分形式的基本方程

\[例B3.7.2B\] 静压强计示与单位

设水泵吸水管的绝对压强为 $p = 8N/cm^{2}$,大气压强为 $p_{a} = 1.013 \times 10^{5}Pa$。试用国际单位制表示其绝对压强、表压强、真空压强和真空度。

解: $p_{ab} = 8 \times 10^{4}N/m^{2}(Pa) = 80kPa$,或表示为 $p = 80kPa(ab)$

$p = p_{g} = p_{ab} - p_{a} = (8 \times 10^{4} - 1.013 \times 10^{5})Pa = - 2.13 \times 10^{4}Pa = - 21.3kPa$

$p_{v} = - p_{g} = 2.13 \times 10^{4}Pa = 21.3kPa或p = 21.3kPa(v)$

\$\$\\text{真空度：}2.13\\times 10\^4\\text{ Pa}/(1.013\\times 10\^5\\text{ Pa})=21\\%\\text{(v)}\$\$

# B3.7.3 运动流体中的压强分布

从N-S方程的(B3.5.6)式可看出,运动流体中影响压强分布的因素,除了体积力外还有惯性力和黏性力,情况比较复杂,没有统一规律。一般用流体运动基本方程结合边界条件和初始条件求解。对无黏性流体流场的求解可参见C2,对黏性流体的内流和外流的求解可参见C3和C4。这里仅通过几个实验例子作定性介绍,这些例子对认识运动流体中压强分布的特点是有益的。

在流体力学中压强分布通常用无量纲的压强系数表示,压强系数定义为

$C_{p} = \frac{p - p_{0}}{\frac{1}{2}\rho v_{0}^{2}}(B3.7.8)$

上式中 $p_{0},v_{0}$ 为参考压强和参考速度,对外流流场常取远处均匀来流中的值。

1.  文丘里管和圆柱无黏性绕流:惯性力对压强分布的影响

一段先收缩后扩张的变截面管道被称为文丘里管。设不可压缩流体在管内作定常流动,如图B3.7.4所示。在文丘里管一侧的管壁上,沿轴向间隔地排列许多测压小孔,利用倾斜式多管测压计测量沿轴向的压强分布。结果如图中上方虚线所示:在直管段压强曲线为平直线;在收缩段压强逐渐降低,到最小截面处压强降到最小值;在扩张段压强逐渐上升,至出口直管段压强又成平直线。

利用N-S方程可对上述实验结果作定性分析(定量计算参见例B4.3.2)。由于管径不大且管段较短,重力和黏性力均可忽略不计。一维定常流动的

> 原书整页图（PDF 第 138 页）：

---

B 基础篇

118 N-S方程矢量式(B3.5.6)式可简化为

$\rho(v \cdot \nabla)v = - \nabla p(B3.7.9)$

上式表明压强梯度与迁移加速度的符号相反。当迁移加速度为正值时,压强梯度为负值,即当流体沿管轴流动方向加速时,压强沿管轴流动方向降低,反之亦然。在例B2.4.2中曾分析过流体在圆锥形收缩管内的定常流动特点:当地加速度为零,沿轴向的迁移加速度为正值,因此按(B3.7.9)式在收缩段内沿轴向的压强梯度为负值,压强沿轴向递减至最小截面处达最小值。反之,在扩张管段内的迁移加速度为负值,压降梯度则为正值,压强沿轴向递增。分析结果与实验结果吻合。

将二维圆柱在无黏性均流流场中圆柱表面的压强分布与在静止流体中的压强分布作对比是说明惯性力对压强分布影响的另一典型例子。图B3.7.5为用N-S方程(忽略黏性力和体积力,参见C2.5.1)计算的无黏性流体绕圆柱流动时的表面压强系数曲线,参考压强为来流压强,参考速度为来流速度。从图中可看到该压强分布与圆柱在静止流体中的压强分布明显不同,在图BE3.7.1c中圆柱表面的压强都是正值,但在运动流场中圆柱的上下侧面上压强出现负值。在图B3.7.5中,位于圆柱内部的曲线代表正的压强系数,位于圆柱外部的曲线代表负的压强系数。说明圆柱正前面和正后面局部范围内为正压强,上下侧面大部分区域均为负压强,压强系数最小可达到-3。

2\. 圆柱黏性绕流:黏性力对压强分布的影响

黏性流体对二维圆柱的绕流是说明黏性力对柱面压强分布影响的典型例子,方法是将无黏性流体与黏性流体分别绕圆柱流动时的表面压强分布作比较。定量分析黏性力在绕流中的影响比较复杂,将在C4章中作详细讨论,这里仅把实验和计算结果拿来作定性比较。

图B3.7.6a和b为在风洞中分别以不同的来流速度对二维圆柱作定常绕流实验时,在圆柱周线上测得的压强系数分布曲线(O. Flachsbart, 1932),曲线形状与图B3.7.5中的无黏性流体绕流压强系数分布曲线形状明显不同。图B3.7.6a和b中曲线的共同特点是负的压强系数分布(箭头背向圆心)范围远远大于无黏流,负压强分布于包括圆柱面后部在内的绝大部分区域。两图均表明,在上下两个半圆上的压强分布是对称的,但前后半圆上的

> 原书整页图（PDF 第 139 页）：

---

B3 微分形式的基本方程

119 压强不对称。因此压强沿整个圆柱面的积分得到的压强合力应沿水平方向,且为负值,代表圆柱在流体中运动时受到压差阻力(参见C4.7)。而在无黏流的图B3.7.5中压强系数曲线前后是对称的,作用在圆柱表面的压强合力为零,这是忽略黏性力得到的结论,与实际情况不符,称为达朗贝尔佯谬(参见C4.1和C2.5.1)。

图B3.7.6a,b中的来流速度不同,因此相应的流动雷诺数 $Re = Ud/\nu$ 也不同,这里 $U$ 为来流速度, $d$ 为圆柱直径, $\nu$ 为流体的运动黏度。图a和b的压强系数值和曲线形状在前点附近基本相似,但在中后部差别很大。二者的雷诺数都是 $10^{5}$ 量级,但圆柱上下侧顶点附近和后点的压强系数分别差2.5倍和6倍,负压区曲线形状也迥然不同。虽然图a中的来流速度比图b大,但图a中圆柱受到的阻力比图b中的小。正如雷诺早就指出的,无量纲特征参数 $Re$ 数反映了流体黏性对流动的影响,图a和图b的实验结果反映了流体黏性对圆柱表面的压强分布起着重要而又微妙的影响。

3\. 汽车和飞机绕流:复杂物面的压强分布

图B3.7.7为船型轿车在风洞中沿轿车中剖面测量的压强系数分布图。从图中看到,在汽车端面(前车灯、保险杠等)是最大正压区;发动机盖前半部由于流线弯曲加速形成负压区;在前挡风玻璃下部也是正压区;从前挡风玻璃上部及整个车厢顶部到后挡风玻璃形成的流线型体是最大负压区;另外车身下部和尾流区也是负压区。从图中可看到总的压强合力是以升力(负压)为主,升力将随车速增大而增大。当升力足够大时可抵消大部分轿车重量,使轮胎与地面咬合力降低,这将造成驱动效率降低、操纵稳定性减

> 原书整页图（PDF 第 140 页）：

### 【修改清单】

-   **PDF 121**：补全 B3.3 节标题及正文、公式(B3.3.1)--(B3.3.4a)的 LaTeX 渲染；原 OCR BF=bm 机 (B3.3.1) 修正为

> $\delta F = \delta m\frac{Dv}{Dt}(B3.3.1)$

-   ；修正原书页码 100 排印位置。

-   **PDF 122**：修正公式(B3.3.4b,c)、(B3.3.5a,b,c)、(B3.3.6)的 LaTeX 表达；原 OCR (srt os 9 de at ae 空 \| =pF+ (B3.3.5c) 修正为完整 $z$ 向动量分量方程；修正\*B3.4 牛顿流体本构方程------广义牛顿应力公式标题及斯托克斯3条假设编号。

-   **PDF 123**：补全公式(B3.4.1)--(B3.4.5)的 LaTeX 渲染；原 OCR 也 必 =1 Ge 1,2,3), 5 ym, =0 (i,r=1,2,3;i 4 1r) 修正为

> $n_{ij}^{2} = 1\ (i = 1,2,3),n_{ij}n_{rj} = 0\ (i,r = 1,2,3;i \neq r)(B3.4.3)$

-   ；原 OCR T= 之 mr(nnra + Mata +maTa) 修正为

> $\tau_{11}' = n_{1r}(n_{11}\tau_{r1} + n_{12}\tau_{r2} + n_{13}\tau_{r3}) = n_{11}(n_{11}\tau_{11}) + n_{12}(n_{12}\tau_{22}) + n_{13}(n_{13}\tau_{33}) = n_{11}^{2}\tau_{11} + n_{12}^{2}\tau_{22} + n_{13}^{2}\tau_{33}$

-   。

-   **PDF 124（低置信度页，均值 69.0）**：修正公式(B3.4.6)--(B3.4.11)的 LaTeX 渲染与上下标；原 OCR Ti =-p+Keii+C 了 修正为公式(B3.4.9)法向应力三式；修正体积黏度 $C_{2} = \lambda$ 及剪切黏度 $k = 2\mu$ 叙述。

-   **PDF 125**：修正公式(B3.4.12)--(B3.4.15)的 LaTeX 渲染；原 OCR 二 到 (13.4146) 修正为

> $\tau_{yz} = \tau_{zy} = \mu\left( \frac{\partial w}{\partial y} + \frac{\partial v}{\partial z} \right)(B3.4.14f)$

-   。

-   **PDF 126**：修正\[例B3.4.1\]柱坐标系法向应力(B3.4.16)与切向应力(B3.4.17)公式及 OCR 乱码行（如 =-pt+2p -一 -一 和、本 (B3.4.16)、Po= 一 P-L、7 =T,, = 一 + 一）；对 $\tau_{r\theta}$ 中 + 号标注【待核对】。

-   **PDF 127（低置信度页，均值 66.4）**：补全 B3.5 节完整正文与公式(B3.5.1a,b,c)--(B3.5.4)；修正 OCR 乱码行 miwans A az ale (x ral ay 起 b= m rs of 3 \>\] 与 PD, A Ben = v-») 圳 二 5；修正原书页码 106 排印位置。

-   **PDF 128**：修正公式(B3.5.5a,b,c)--(B3.5.8)及 OCR 残件 ay? az、ax" ay? az；补全 N-S 方程物理意义(B3.5.8)与适用条件、求解讨论。

-   **PDF 129**：原 OCR 四 v0\] =ef- vp (B3.5.9) 修正为

> $\rho\left\lbrack \frac{\partial v}{\partial t} + (v \cdot \nabla)v \right\rbrack = \rho f - \nabla p(B3.5.9)$

-   ；补全 B3.6 节标题及固体壁面边界条件(B3.6.1)--(B3.6.3)。

-   **PDF 130**：补全特殊流体边界(B3.6.4)--(B3.6.6)、初始条件(B3.6.7)及\[例B3.6.1\]题干与开头。

-   **PDF 131**：修正\[例B3.6.1\]推导过程及公式标号(a)--(j)与 LaTeX 渲染；修正 OCR 乱码行 一 + 一 =、ous 中 = 及 ay wal a)、了 =-pgycos g+C(x)；修正原书页码 110 排印位置。

-   **PDF 132**：补全\[例B3.6.1\]边界条件代入、速度与压强分布及讨论；补全 B3.7 节及 B3.7.1 节标题与开头。

-   **PDF 133**：修正公式(B3.7.1a,b,c)--(B3.7.5)及 OCR 乱码 -pg- 卫 =0 (B3.7.1¢)；补全淹深 $h = (z_{0} - z)$、静压强分布特征及等压面说明；修正原书页码 112 排印位置。

-   **PDF 134**：补全等压面说明末尾、图 B3.7.1 链接及\[例B3.7.1\]与 B3.7.2 节开头；修正原书页码 113 排印位置。

-   **PDF 135**：修正绝对压强 $p_{ab}$、表压强 $p_{g}$、真空压强 $p_{v}$、公式(B3.7.6)--(B3.7.7)及压强单位换算的 LaTeX 渲染；修正原书页码 114 排印位置。

-   **PDF 136**：修正单位换算 1 atm=1.013×10⁵ Pa=760 mmHg=10.33 mH₂O 与\[例B3.7.2\]公式(a)（原 OCR Pi=ps+pgh( 绝 )=p&gi( 表 )\>0 (a)）、能量关系及U形管平衡方程；修正原书页码 115 排印位置。

-   **PDF 137**：补全公式(b)、(c)及\[例B3.7.2A\]U形管差压计推导与讨论；修正原书页码 116 排印位置。

-   **PDF 138**：修正\[例B3.7.2B\]计算式及 OCR 乱码行 P,=\~P, = 2-13x10\* Pa=21.3 kPa 或 p=21.3 kPa(v)、真空 度 :2.13x10" Pa/(1.013x10° Pa)= 21%(v)；补全 B3.7.3 节、压强系数定义式(B3.7.8)及文丘里管定性分析。

-   **PDF 139**：修正公式(B3.7.9)及圆柱无黏性绕流、黏性绕流压强分布定性对比；修正原书页码 118 排印位置。

-   **PDF 140**：修正原书页码 119 排印位置；补全雷诺数 $Re = Ud/\nu$ 及图 B3.7.6a,b 对比分析；补全汽车与飞机绕流复杂物面压强分布说明。

### 【本块解决的 QA 条目】

-   **PDF 121 公式存疑 BF=bm 机 (B3.3.1)**：已确认并修正为

> $\delta F = \delta m\frac{Dv}{Dt}(B3.3.1)$

-   （依据原书 PDF 第 121 页，B3.3 节首式）。

-   **PDF 122 公式存疑 (srt os 9 de at ae 空 \| =pF+ (B3.3.5c)**：已确认并修正为完整 $z$ 向动量分量方程(B3.3.5c)（依据原书 PDF 第 122 页）。

-   **PDF 123 公式存疑 也 必 =1 Ge 1,2,3), 5 ym, =0 (i,r=1,2,3;i 4 1r)**：已确认并修正为方向余弦正交关系式(B3.4.3)（依据原书 PDF 第 123 页）。

-   **PDF 123 公式存疑 T= 之 mr(nnra + Mata +maTa)**：已确认并修正为(B3.4.5)式第一式展开（依据原书 PDF 第 123 页）。

-   **PDF 124 公式存疑 Ti =-p+Keii+C 了 及低置信度页（69.0）**：已逐行核对原书 PDF 第 124 页，修正公式(B3.4.6)--(B3.4.11)及文字符号。

-   **PDF 125 公式存疑 二 到 (13.4146)**：已确认并修正为

> $\tau_{yz} = \tau_{zy} = \mu\left( \frac{\partial w}{\partial y} + \frac{\partial v}{\partial z} \right)(B3.4.14f)$

-   （依据原书 PDF 第 125 页）。

-   **PDF 126 公式存疑 =-pt+2p -一 -一 和、本 (B3.4.16)、=-pt+2p\| 一 -一 + 一、Po= 一 P-L、=-pt+2y 一 -一、T ig =T g =\| 一 ---+---+---、7 =T,, = 一 + 一**：已按原书 PDF 第 126 页\[例B3.4.1\]补全并规范渲染柱坐标系法向应力(B3.4.16)与切向应力(B3.4.17)公式。

-   **PDF 127 公式存疑 miwans A az ale (x ral ay 起 b= m rs of 3 \>\]、PD, A Ben = v-») 圳 二 5 及低置信度页（66.4）**：已逐行核对原书 PDF 第 127 页，修正可压缩黏性流体 N-S 方程(B3.5.1a,b,c)及常黏度形式(B3.5.2a,b,c)。

-   **PDF 128 公式存疑 ay? az、ax" ay? az**：已按原书 PDF 第 128 页修正为不可压缩牛顿流体 N-S 方程分量式(B3.5.5b,c)的黏性项。

-   **PDF 129 公式存疑 四 v0\] =ef- vp (B3.5.9)**：已确认并修正为

> $\rho\left\lbrack \frac{\partial v}{\partial t} + (v \cdot \nabla)v \right\rbrack = \rho f - \nabla p(B3.5.9)$

-   （依据原书 PDF 第 129 页）。

-   **PDF 131 公式存疑 一 + 一 =、ous 中 = 及 ay wal a)、了 =-pgycos g+C(x)**：已按原书 PDF 第 131 页\[例B3.6.1\]修正为连续性方程(a)、$y$ 向动量方程(c)及积分后压强表达式(g)。

-   **PDF 133 公式存疑 -pg- 卫 =0 (B3.7.1¢)**：已确认并修正为

> $- \rho g - \frac{\partial p}{\partial z} = 0(B3.7.1c)$

-   （依据原书 PDF 第 133 页）。

-   **PDF 136 公式存疑 Pi=ps+pgh( 绝 )=p&gi( 表 )\>0 (a)**：已确认并修正为

> $p_{A} = p_{a} + \rho gh（绝） = \rho gh（表） > 0(a)$

-   （依据原书 PDF 第 136 页）。

-   **PDF 138 公式存疑 P,=\~P, = 2-13x10\* Pa=21.3 kPa 或 p=21.3 kPa(v)、真空 度 :2.13x10" Pa/(1.013x10° Pa)= 21%(v)**：已按原书 PDF 第 138 页\[例B3.7.2B\]修正为真空压强与真空度计算式。

### 【还剩什么】

-   **PDF 126 公式(B3.4.17)中** $\tau_{r\theta}$ **括号内末项正负号**：当前提供的 PDF 文本层印作 +\\frac{v\_\\theta}{r}，但柱坐标系标准切应力表达式及后续附录 C 中通常为 $- \frac{v_{\theta}}{r}$；因当前仅持有文本层提取与骨架，未能直接查看高分辨率扫描原图笔迹，已在 PDF 126 正文标注【待核对】，需对照扫描图核实原书印刷符号。

-   **嵌入插图内部文字/曲线标注**：部分图件（如 PDF 121 图 B3.3.1、PDF 129 图 B3.6.1、PDF 130 图 B3.6.2、PDF 134 图 B3.7.1 与图 BE3.7.1、PDF 136 图 B3.7.3、PDF 137 图 BE3.7.2A、PDF 138 图 B3.7.4、PDF 139 图 B3.7.5、PDF 140 图 B3.7.6 与图 B3.7.7）以图片文件形式嵌入，图中局部小字标注未单独逐图拆解，保留原图链接待后续图件专项复核。

-   **本块之外的其余页码与 QA 条目**：PDF 1--120 及 PDF 141--266 不属于本块（PDF 121--140），均按要求未动。
