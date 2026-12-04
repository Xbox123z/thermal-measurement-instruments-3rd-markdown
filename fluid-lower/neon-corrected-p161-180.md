<!-- ===== PDF PAGE 161 ===== -->

CP3.8.1 截面为 $b\times h=23\times23\ \mathrm{cm}^2$ 的方形管，长 $l=30\ \mathrm{m}$，输送标准状态空气（$\nu=1.6\times10^{-5}\ \mathrm{m}^2/\mathrm{s}$，$\rho=1.23\ \mathrm{kg}/\mathrm{m}^3$），流量为 $Q=0.675\ \mathrm{m}^3/\mathrm{s}$，设 $\varepsilon=0.09\ \mathrm{mm}$，试求压强降 $\Delta p$。

CP3.9.1 用水泵将下贮水池 $A$ 的水打到高处贮水池 $B$ 中去，如图 CP3.9.1 所示。两池的液面高度差为 $h=30\ \mathrm{m}$，管长 $l=120\ \mathrm{m}$，管径 $d=5\ \mathrm{cm}$，管壁粗糙度 $\varepsilon=0.05\ \mathrm{mm}$，水的运动黏度 $\nu=1.14\times10^{-6}\ \mathrm{m}^2/\mathrm{s}$。水泵上游水管中设有球形阀（$K_1=7.0$），下游水管中设有闸阀（$K_2=3.5$）。为保持管中流量 $Q=5.4\times10^{-3}\ \mathrm{m}^3/\mathrm{s}$，试求水泵的最小扬程 $H$。

CP3.9.2 高水位水箱通过长 $l=300\ \mathrm{m}$ 的无缝钢管（$\varepsilon=0.046\ \mathrm{mm}$）向低水位水箱供水，如图 CP3.9.2 所示。水位差 $h=5\ \mathrm{m}$。管中设有一阀门，全开时 $K=0.2$。设水的运动黏度 $\nu=10^{-6}\ \mathrm{m}^2/\mathrm{s}$，若要求流量 $Q=2\ \mathrm{m}^3/\mathrm{s}$，试利用穆迪图设计管的直径。

图 CP3.9.1

图 CP3.9.2

CP3.9.3 管路系统和流体介质与 CP3.9.2 相同，若已知 $d=0.81\ \mathrm{m}$，利用穆迪图确定流量 $Q$。

CP3.9.4 高水位水库 $A$ 通过三根串联的铸铁水管向低水位水池 $B$ 输水，如图 CP3.9.4 所示。三根水管的内径分别为 $d_1=0.3\ \mathrm{m}$，$d_2=0.4\ \mathrm{m}$，$d_3=0.45\ \mathrm{m}$；长度分别为 $L_1=600\ \mathrm{m}$，$L_2=900\ \mathrm{m}$，$L_3=1\,500\ \mathrm{m}$。设水温为 $15^\circ\mathrm{C}$，为保证流量 $Q=0.11\ \mathrm{m}^3/\mathrm{s}$，试问两水位的高度差 $h$ 应为多少米。

图 CP3.9.4

> 原书整页图（PDF 第 161 页）：

![整页图](pages/p161.png)


---


<!-- ===== PDF PAGE 162 ===== -->

CP3.9.5 图 CP3.9.5 示并联水管，$d_1=0.1\ \mathrm{m}$，$l_1=500\ \mathrm{m}$，$\varepsilon_1=0.2\ \mathrm{mm}$；$d_2=0.15\ \mathrm{m}$，$l_2=900\ \mathrm{m}$，$\varepsilon_2=0.5\ \mathrm{mm}$。若流量 $Q=25\times10^{-3}\ \mathrm{m}^3/\mathrm{s}$，设 $\lambda_1=\lambda_2$，水的运动黏度 $\nu=1.14\times10^{-6}\ \mathrm{m}^2/\mathrm{s}$。试求：(1) 两分支管内的流量 $Q_1$ 和 $Q_2$；(2) 两分支管的沿程损失 $h_{\mathrm{f}1}$ 和 $h_{\mathrm{f}2}$。

图 CP3.9.5

> 原书整页图（PDF 第 162 页）：

![整页图](pages/p162.png)


---


<!-- ===== PDF PAGE 163 ===== -->

# C4 不可压缩黏性流体外流

## C4.1 引言

物体在无界的静止黏性流体中运动，或无界的黏性流体绕物体流动时形成的流场称为外流。为了简化分析又不失代表性，本章讨论的对象是无界的不可压缩黏性流体以均流 $U$ 对固定物体的绕流流场。由壁面不滑移条件，在物体周围形成从物面速度为零到外流的速度梯度区域，称为黏性影响区。显然，黏性影响区范围的大小与以物体特征长度 $l$ 计算的雷诺数 $Re=Ul/\nu$ 有关，这里 $\nu$ 为流体的运动黏度。当 $Re\ll1$ 时，整个流场处于黏性影响区范围内；随着 $Re$ 的增大，黏性影响区范围逐渐缩小；当 $Re\gg1$ 时，黏性影响区缩小到壁面附近被称为边界层的狭窄区域内。在边界层外惯性力起主导作用，黏性力可以忽略不计，称为外部势流区。在边界层内即使流体的黏性系数很小（如空气和水），由于速度梯度很大，黏性力可达到足够大。

普朗特在 1904 年提出的边界层理论打破了经典流体力学（无黏流体）的局限，开创了现代流体力学的新纪元。显著的标志是促进了航空事业蓬勃发展，并广泛应用到叶轮机械、化学工程、气象、环境、航天和航海等领域。本章介绍边界层理论的基本概念、普朗特边界层方程、无压强梯度平板层流边界层的精确解和近似解、湍流边界层的动量积分法，及边界层分离概念等。

人们对钝体绕流阻力的认识经历过一段曲折过程。18 世纪的理论流体力学用平面势流理论分析二维圆柱的绕流，结论是作用在圆柱面上的压强合力为零。达朗贝尔（1752）将其推广到一般情况：任何在无黏性流体中作匀速运动的物体所受阻力为零。虽然他的推导过程没有任何错误，但他的结论得不到任何实验的支持，称为达朗贝尔佯谬。对圆柱的实验表明，无论流体的黏度多么小，阻力总是存在，而且当改变流体黏度时该阻力并不与黏度直接有关，因此不是摩擦阻力。对圆柱表面的压强测量表明，实际的压强分布与按平面势流计算的结果严重不符，说明黏性通过某种方式影响了物

> 原书整页图（PDF 第 163 页）：

![整页图](pages/p163.png)


---


<!-- ===== PDF PAGE 164 ===== -->

面的压强分布，而这种方式也与边界层有关。

黏性流体外流问题是在自然界和工程技术中大量存在并受到普遍关注的问题。空气中的交通工具如飞机、汽车、火车等速度的每一次提高都是克服绕流阻力的结果，水中的潜艇、鱼雷的运动也属同类；炮弹、高尔夫球飞行的距离主要同绕流阻力有关；黏性流体外流问题还包括流体绕流大型建筑物的动力学效应，这种效应有可能成为摧毁建筑物的元凶；大气对地面的边界层效应是影响气候和污染物扩散的重要因素，已提高到影响人类生态环境的高度来认识它；动力工程设备中流体对叶片、管子或管束的绕流也是按外流问题来处理的。在绪论篇 A1.1 中提出的三个问题中有两个涉及外流绕流阻力，本章将对这两个问题作出回答。严格地说，外流问题除绕流阻力外还有升力问题，由于在 C2.5 和 C2.6 中讨论过圆柱和机翼的升力，本章不再赘述。

## C4.2 边界层概念

人们熟悉的大多数外流均属 $Re\gg1$ 的流动。一般物体的特征长度在 $l=0.01\ \mathrm{m}\sim10\ \mathrm{m}$ 范围，当物体在空气或水中以速度 $U=0.1\ \mathrm{m}/\mathrm{s}\sim100\ \mathrm{m}/\mathrm{s}$ 运动时，相应的雷诺数约在 $100\sim10^9$ 之间。普通汽车和船舶以正常速度行驶时，空气和水的雷诺数均在 $10^6$ 以上，飞机绕流的雷诺数则更高，因此大 $Re$ 流动是普遍存在的现象。

普朗特（1904）认为实际流体在流过固壁时黏附于固壁上，在固壁附近形成一个从固壁速度为零到外流速度的速度梯度区。在大 $Re$ 流动中，该区是一薄层，普朗特将其称为边界层。

### C4.2.1 边界层特点

图 C4.2.1 为零攻角无分离的平板边界层流动示意图。$x$ 轴位于板面内，指向流动方向，$y$ 轴垂直向上，原点在板前缘。来流（又称自由流）为均流 $U$，边界层厚度为 $\delta(x)$，在板末端的厚度为 $\delta$。

图 C4.2.1

> 原书整页图（PDF 第 164 页）：

![整页图](pages/p164.png)


---


<!-- ===== PDF PAGE 165 ===== -->

1. 边界层厚度估算

按普朗特的观点，在边界层内黏性力与惯性力量级相当。设平板长 $l$，单位体积流体的惯性力为 $\rho\mathrm{D}u/\mathrm{D}t$，对定常流动按迁移惯性力计算（参见 N-S 方程 B3.4.3a），相应的量级大小为

$$\rho u\frac{\partial u}{\partial x}\sim\rho U^2/l$$

单位体积流体的黏性力为 $\mu\partial^2u/\partial y^2$，相应的量级大小为

$$\mu\frac{\partial^2u}{\partial y^2}=\mu\frac{\partial}{\partial y}\left(\frac{\partial u}{\partial y}\right)\sim\mu U/\delta^2$$

在层流边界层中由惯性力和黏性力量级相等可得

$$\delta\sim\sqrt{\frac{\mu l}{\rho U}}=\frac{l}{\sqrt{Re}},\quad Re=\frac{\rho Ul}{\mu}\tag{C4.2.1}$$

上式表明，边界层厚度与 $\sqrt{Re}$ 成反比。建立在 N-S 方程基础上的平板边界层精确解（参见 C4.3）表明，对半无限长平板，（C4.2.1）式中左右两项的比例系数为 5。若 $Re\geqslant10^7$，边界层厚度 $\delta\leqslant0.001\ 6l$，如若 $l>6\ \mathrm{m}$，边界层厚度是毫米量级的。当 $Re\to\infty$，边界层厚度趋于零。因此边界层的首要特点是厚度很小。

2. 边界层厚度的增长

设在离平板前缘距离为 $x$ 处的截面上，定义当地雷诺数为

$$Re_x=\frac{\rho Ux}{\mu}\tag{C4.2.2}$$

按上述同样的方法可估算在层流边界层中当地边界层厚度为

$$\delta(x)\sim\sqrt{\frac{\mu x}{\rho U}}=\sqrt{\frac{\nu x}{U}}\tag{C4.2.3}$$

上式表明，层流边界层的厚度与 $\sqrt{x}$ 成正比，随着沿平板流动的深入，边界层厚度不断增长。

3. 边界层内的流态

实验观察表明，在平板前部边界层内是层流，深入到一定距离后层流向湍流转换，变成湍流边界层，厚度将明显增加（图 C4.2.2）。测量表明，实现转换的下临界当地雷诺数约为

$$Re_{x\mathrm{cr}}=3.2\times10^5$$

如果以边界层厚度为特征尺寸，相应的临界雷诺数约为 $Re_{\delta\mathrm{cr}}=2\ 800$。实际的临界雷诺数还与来流的扰动程度（湍流度）及壁面的粗糙度等因素有关。

> 原书整页图（PDF 第 165 页）：

![整页图](pages/p165.png)


---


<!-- ===== PDF PAGE 166 ===== -->

图 C4.2.2

### C4.2.2 边界层厚度

设在平板边界层内坐标为 $x$ 的任一截面上速度分布为 $u(y)$，由于从边界层内到边界层外（外流速度 $U$）速度沿 $y$ 方向是渐变的，边界层的界限不是绝对的，根据不同需要可以定义不同的边界层厚度。

1. 名义厚度

通常将边界层厚度定义为速度达到外流速度（$U$）的某个百分比时离壁面的垂直距离，称为名义厚度 $\delta(x)$，习惯上该百分比取为 99%。例如按此定义计算的平板层流边界层名义厚度为

$$\delta=5.0\sqrt{\frac{\mu x}{\rho U}}\tag{C4.2.4}$$

2. 位移厚度

设想边界层内的流体为无黏性时，以均流速度 $U$ 流过平板的速度分布如图 C4.2.3a 所示。实际流体具有黏性，以相同速度流过平板时，由于壁面不滑移条件，速度从 $U$ 跌落至零（图 C4.2.3b）。如此形成的边界层对流动的影响之一是使设想中的无黏性流体流过该区域的质量流量亏损了（图 C4.2.3b 中阴影区，平板宽度设为 1）。将亏损量折算成无黏性流体的流量，厚度为 $\delta^*$（图 C4.2.3a 中阴影区）

图 C4.2.3

$$\rho\delta^*U=\int_0^\infty\rho(U-u)\,\mathrm{d}y\tag{C4.2.5}$$

上式积分上限取 $y=\delta$，带来的误差可忽略不计，设 $\rho=$ 常数，可得 $\delta^*$ 的计算式为

$$\delta^*=\int_0^\infty\left(1-\frac{u}{U}\right)\mathrm{d}y=\int_0^\delta\left(1-\frac{u}{U}\right)\mathrm{d}y\tag{C4.2.6}$$

> 原书整页图（PDF 第 166 页）：

![整页图](pages/p166.png)


---


<!-- ===== PDF PAGE 167 ===== -->

$\delta^*$ 称为质量流量亏损厚度。（C4.2.6）式表明，边界层对黏性流体质量流量的影响相当于将固体边界向内位移 $\delta^*$ 距离对无黏性流体的影响（图 C4.2.3），因此 $\delta^*$ 又称为位移厚度。

（C4.2.6）式对层流和湍流边界层（速度用时均值）均适用。当边界层内速度分布确定后，按（C4.2.6）式计算的 $\delta^*$ 是一确定值。

3. 动量厚度

边界层对流动的影响之二是使设想中的无黏性流体流过该区域的动量流量亏损了，按平板单位宽度计算动量流量亏损量，并将其折算成厚度为 $\theta$ 的无黏性流体的动量流量

$$\rho\theta U\cdot U=\int_0^\infty\rho u(U-u)\,\mathrm{d}y\tag{C4.2.7}$$

上式积分上限取 $y=\delta$，带来的误差可忽略不计，设 $\rho=$ 常数，可得 $\theta$ 的计算式为

$$\theta=\int_0^\infty\frac{u}{U}\left(1-\frac{u}{U}\right)\mathrm{d}y=\int_0^\delta\frac{u}{U}\left(1-\frac{u}{U}\right)\mathrm{d}y\tag{C4.2.8}$$

$\theta$ 称为动量亏损厚度，简称动量厚度。

（C4.2.8）式对层流和湍流边界层（速度用时均值）均适用。当边界层内速度分布确定后，按（C4.2.8）式计算的 $\theta$ 也是一确定值。

图 C4.2.4 为位移厚度和动量厚度对应面积之比较，可见 $\theta<\delta^*$，即动量厚度总是小于位移厚度。

图 C4.2.4

[例 C4.2.2] 边界层位移厚度与动量厚度

已知：设边界层内速度为正弦分布

> 原书整页图（PDF 第 167 页）：

![整页图](pages/p167.png)


---


<!-- ===== PDF PAGE 168 ===== -->

$$u(y)=\begin{cases}U\sin\dfrac{\pi y}{2\delta} & y\leqslant\delta\\ U & y>\delta\end{cases}$$

上式中 $y$ 为垂直坐标，$\delta$ 为边界层名义厚度。

求：(1) 位移厚度 $\delta^*$；(2) 动量厚度 $\theta$（均用 $\delta$ 表示）。

解：按速度分布式，$u(0)=0$，$u(\delta)=U$，符合边界层流动特点。

(1) 按位移厚度的定义（C4.2.6）式

$$\delta^*=\int_0^\delta\left(1-\frac{u}{U}\right)\mathrm{d}y=\int_0^\delta\left(1-\sin\frac{\pi y}{2\delta}\right)\mathrm{d}y=\left.\left(y+\frac{2\delta}{\pi}\cos\frac{\pi y}{2\delta}\right)\right|_0^\delta=\delta-\frac{2\delta}{\pi}=0.363\delta$$

(2) 按动量厚度的定义（C4.2.8）式

$$\theta=\int_0^\delta\frac{u}{U}\left(1-\frac{u}{U}\right)\mathrm{d}y=\int_0^\delta\sin\frac{\pi y}{2\delta}\left(1-\sin\frac{\pi y}{2\delta}\right)\mathrm{d}y=\frac{2\delta}{\pi}\int_0^\delta\left(\sin\frac{\pi y}{2\delta}-\sin^2\frac{\pi y}{2\delta}\right)\mathrm{d}\left(\frac{\pi y}{2\delta}\right)$$

$$=\frac{2\delta}{\pi}\left.\left(-\cos\frac{\pi y}{2\delta}\right)\right|_0^\delta-\frac{2\delta}{\pi}\left.\left(\frac{1}{2}\frac{\pi y}{2\delta}-\frac{1}{4}\sin\frac{\pi y}{\delta}\right)\right|_0^\delta=\frac{2\delta}{\pi}-\frac{2\delta}{\pi}\frac{\pi}{4}$$

$$=\left(\frac{2}{\pi}-\frac{1}{2}\right)\delta=0.136\ 6\delta$$

## C4.3 平板层流边界层精确解

### C4.3.1 普朗特边界层方程

设不可压缩黏性流体以速度 $U$ 沿半无限长尖缘平板作定常层流流动。坐标原点 $O$ 在尖缘上，$x$ 轴沿板面流动方向，$y$ 轴垂直向上。忽略质量力，连续性方程和 N-S 方程为

$$\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}=0\tag{C4.3.1a}$$

$$\rho\left(u\frac{\partial u}{\partial x}+v\frac{\partial u}{\partial y}\right)=-\frac{\partial p}{\partial x}+\mu\left(\frac{\partial^2u}{\partial x^2}+\frac{\partial^2u}{\partial y^2}\right)\tag{C4.3.1b}$$

$$\rho\left(u\frac{\partial v}{\partial x}+v\frac{\partial v}{\partial y}\right)=-\frac{\partial p}{\partial y}+\mu\left(\frac{\partial^2v}{\partial x^2}+\frac{\partial^2v}{\partial y^2}\right)\tag{C4.3.1c}$$

利用边界层很薄的特点，可对上述方程作简化，首先将方程无量纲化。在 B5.4 节中已获得了无量纲形式的 N-S 方程（B5.4.3）式，类似地，（C4.3.1）式方程组的无量纲形式为

> 原书整页图（PDF 第 168 页）：

![整页图](pages/p168.png)


---


<!-- ===== PDF PAGE 169 ===== -->

$$\frac{\partial u^*}{\partial x^*}+\frac{\partial v^*}{\partial y^*}=0\tag{C4.3.2a}$$

量级：$1,\ 1$

$$u^*\frac{\partial u^*}{\partial x^*}+v^*\frac{\partial u^*}{\partial y^*}=-\frac{\partial p^*}{\partial x^*}+\frac{1}{Re}\left(\frac{\partial^2u^*}{\partial x^{*2}}+\frac{\partial^2u^*}{\partial y^{*2}}\right)\tag{C4.3.2b}$$

量级：$1,\ 1,\ \delta^*,\ 1/\delta^*,\ 1,\ \delta^{*2},\ 1,\ 1/\delta^{*2}$

$$u^*\frac{\partial v^*}{\partial x^*}+v^*\frac{\partial v^*}{\partial y^*}=-\frac{\partial p^*}{\partial y^*}+\frac{1}{Re}\left(\frac{\partial^2v^*}{\partial x^{*2}}+\frac{\partial^2v^*}{\partial y^{*2}}\right)\tag{C4.3.2c}$$

量级：$1,\ \delta^*,\ \delta^*,\ 1,\ 1/\delta^*,\ \delta^{*2},\ \delta^*,\ 1/\delta^*$

上式中 $p^*=\dfrac{p}{\rho U^2}$，$Re=\dfrac{UL}{\nu}$；$x$ 和 $y$ 方向的特征长度分别为 $L$，$\delta$，$\delta$ 为边界层厚度。令无量纲边界层厚度为 $\delta^*=\delta/L$，由于 $\delta\ll L$，因此 $\delta^*$ 是一个小量。相对于量级为 1 的 $x^*$，$u^*$，$p^*$ 等量，$y^*$，$v^*$ 也是小量；按（C4.2.1）式 $Re\sim\dfrac{1}{\delta^{*2}}$。

（C4.3.2）式中每个方程的每一项的量级分别标于方程之下。

经过量级比较，（C4.3.2b）式中右边第二项为小量；（C4.3.2c）式中除了压强项外其余均为小量。忽略小量项后，将（C4.3.2）式还原成有量纲形式为

$$\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}=0\tag{C4.3.3a}$$

$$\rho\left(u\frac{\partial u}{\partial x}+v\frac{\partial u}{\partial y}\right)=-\frac{\partial p}{\partial x}+\mu\frac{\partial^2u}{\partial y^2}\tag{C4.3.3b}$$

$$\frac{\partial p}{\partial y}=0\tag{C4.3.3c}$$

上式称为普朗特边界层方程组。（C4.3.3）式最早由普朗特（1904）根据边界层厚度很小的假设用逐项量级比较法推导出来，适用于在曲率很小的曲壁上的二维定常层流边界层流动。与（C4.3.1）方程组相比，边界层方程组的优点主要是：

(1) （C4.3.3c）式表明，在边界层内压强沿 $y$ 方向保持不变，即边界层外的压强可以穿透边界层作用到壁面上。压强沿 $x$ 方向的变化，完全由外部势流决定，因此对边界层内流动，压强可看作已知量。

(2) （C4.3.3b）式中虽然仍保留有非线性对流项，但由于对 $x$ 的二阶偏导数项消失，方程简化为抛物型，易于沿 $x$ 方向逐步积分。

> 原书整页图（PDF 第 169 页）：

![整页图](pages/p169.png)


---


<!-- ===== PDF PAGE 170 ===== -->

对无压强梯度分布的平板边界层流动，（C4.3.3）方程组更可简化为

$$\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}=0\tag{C4.3.4a}$$

$$u\frac{\partial u}{\partial x}+v\frac{\partial u}{\partial y}=\nu\frac{\partial^2u}{\partial y^2}\tag{C4.3.4b}$$

边界条件是

$$y=0,\quad u=v=0$$

$$y\to\infty,\quad u=U,\quad v=0,\quad\frac{\partial u}{\partial y}=0\tag{C4.3.4c}$$

### C4.3.2 布拉休斯平板边界层精确解

布拉休斯（H. Blasius，1908）利用相似性解法求解层流平板边界层方程（C4.3.4）式。利用（C4.2.3）式引入无量纲坐标 $\eta=y\sqrt{\dfrac{U}{\nu x}}$，用无量纲流函数 $f(\eta)=\dfrac{\Psi}{\sqrt{\nu xU}}$ 表示速度，即 $f'=u/U$。二阶偏微分方程（C4.3.4b）式可化为三阶常微分方程

$$2f'''+ff''=0\tag{C4.3.5}$$

上式称为布拉休斯方程（推导参阅文献[16]）。边界条件为

$$\text{在}\ \eta=0,\quad f=f'=0$$

$$\text{当}\ \eta\to\infty,\quad f'\to1\tag{C4.3.6}$$

布拉休斯结合（C4.3.6）条件对（C4.3.5）式求数值解，将结果绘制成无量纲速度廓线，理论结果与尼古拉兹实验结果一致。图 C4.3.1 中的实线是后来霍华斯（L. Howarth，1938）计算的更精确值（参见附录 F 表 FF1），图中的圆点为尼古拉兹实验结果，可见理论值与实验值吻合得非常好。

当取 $f'=u/U=0.99$ 时，$y=\delta$，从表中可查得 $\eta=5.0$，名义厚度为

$$\delta=5.0\sqrt{\frac{\mu x}{\rho U}}\tag{C4.3.7}$$

定义无量纲名义厚度为

$$\frac{\delta}{x}=\frac{5.0}{\sqrt{Re_x}}\tag{C4.3.8}$$

上式中，$Re_x=\dfrac{Ux}{\nu}$。利用（C4.2.6）式，可求得无量纲位移厚度为

> 原书整页图（PDF 第 170 页）：

![整页图](pages/p170.png)


---


<!-- ===== PDF PAGE 171 ===== -->

图 C4.3.1

$$\frac{\delta^*}{x}=\frac{1.721}{\sqrt{Re_x}}\tag{C4.3.9}$$

再利用（C4.2.8）式，可求得无量纲动量厚度为

$$\frac{\theta}{x}=\frac{0.664}{\sqrt{Re_x}}\tag{C4.3.10}$$

利用牛顿黏性定律，可求得壁面切应力为

$$\tau_{\mathrm{w}}=\mu\left.\frac{\partial u}{\partial y}\right|_{y=0}=\mu U\sqrt{U/(\nu x)}\left.f''\right|_{\eta=0}=0.332U\sqrt{\rho\mu U/x}=\frac{0.332\rho U^2}{\sqrt{Re_x}}\tag{C4.3.11}$$

及壁面局部摩擦系数为

$$C_{\mathrm{f}}=\frac{\tau_{\mathrm{w}}}{\frac{1}{2}\rho U^2}=\frac{0.664}{\sqrt{Re_x}}\tag{C4.3.12}$$

长度为 $l$ 的平板单面的单位宽度上的摩擦阻力系数为

$$C_{\mathrm{Df}}=\frac{1}{l}\int_0^lC_{\mathrm{f}}\,\mathrm{d}x=\frac{1.328}{\sqrt{Re_l}}\tag{C4.3.13}$$

$$Re_l=\frac{Ul}{\nu}$$

上述公式已得到实验证实，间接验证了边界层理论。1925 年用热线风速仪测到边界层内速度分布，更是对边界层理论的直接验证。

上述结果表明，层流边界层名义厚度 $\delta$ 与 $\sqrt{x}$ 成正比，即边界层厚度以离

> 原书整页图（PDF 第 171 页）：

![整页图](pages/p171.png)


---


<!-- ===== PDF PAGE 172 ===== -->

前缘距离的二分之一次方律增长（图 C4.3.2a）；壁面切应力 $\tau_{\mathrm{w}}$ 与 $1/\sqrt{x}$ 成正比，即壁面切应力以 $x$ 的负二分之一次律减小（图 C4.3.2b）。

图 C4.3.2

## C4.4 边界层动量积分方程

上节表明，求层流边界层解析解有较大困难，需用数值方法方可求解。问题是在 20 世纪初还未诞生电子计算机，用机械式计算机求解既麻烦又费时。为此，冯·卡门（1921）提出了一种近似解法，即动量积分法。该法对层流边界层和湍流边界层均适用，特别是在涉及湍流边界层的工程设计和计算中发挥了巨大作用。本节以沿平板（或曲率很小的曲壁）上的二维定常流动为例，介绍边界层动量积分方程（也称为卡门动量积分方程）的导出。

有两种方法推导平板边界层动量积分方程：对普朗特边界层微分方程直接积分，或对边界层取控制体用动量方程导出，这里仅介绍前者（后者留给读者做练习）。设流体沿平板（或曲率很小的曲壁）作二维定常边界层流动。在壁面上沿流动方向取为 $x$ 轴，$y$ 轴垂直向上；平板边界层的厚度为 $\delta(x)$，外部势流速度为 $U(x)$。忽略质量力，连续性方程和 $x$ 方向的运动方程为

$$\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}=0\tag{C4.3.3a}$$

$$\rho\left(u\frac{\partial u}{\partial x}+v\frac{\partial u}{\partial y}\right)=-\frac{\partial p}{\partial x}+\mu\frac{\partial^2u}{\partial y^2}\tag{C4.3.3b}$$

穿透边界层的压强分布在外边界上满足欧拉方程

> 原书整页图（PDF 第 172 页）：

![整页图](pages/p172.png)


---


<!-- ===== PDF PAGE 173 ===== -->

$$-\frac{\mathrm{d}p}{\mathrm{d}x}=\rho U\frac{\mathrm{d}U}{\mathrm{d}x}$$

将上式代入（C4.3.3b）式，并利用 $\tau=\mu\partial u/\partial y$，整理可得

$$u\frac{\partial u}{\partial x}+v\frac{\partial u}{\partial y}=U\frac{\mathrm{d}U}{\mathrm{d}x}+\frac{1}{\rho}\frac{\partial\tau}{\partial y}\tag{C4.4.1}$$

将（C4.3.3a）式乘 $u$ 后与（C4.4.1）式合并，整理可得

$$\frac{\partial(u^2)}{\partial x}+\frac{\partial(uv)}{\partial y}=U\frac{\mathrm{d}U}{\mathrm{d}x}+\frac{1}{\rho}\frac{\partial\tau}{\partial y}\tag{C4.4.2}$$

利用连续性方程（C4.3.3a）式构造一个等式

$$\frac{\partial(uU)}{\partial x}+\frac{\partial(vU)}{\partial y}=U\left(\frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}\right)+u\frac{\partial U}{\partial x}+v\frac{\partial U}{\partial y}=u\frac{\mathrm{d}U}{\mathrm{d}x}\tag{C4.4.3}$$

将（C4.4.3）式减去（C4.4.2）式，整理可得

$$-\frac{1}{\rho}\frac{\partial\tau}{\partial y}=\frac{\partial}{\partial x}(uU-u^2)+\frac{\mathrm{d}U}{\mathrm{d}x}(U-u)+\frac{\partial(vU-uv)}{\partial y}\tag{C4.4.4}$$

将（C4.4.4）式对 $y$ 求定积分，积分域为 $(0,\delta)$，即

$$-\frac{1}{\rho}\int_0^\delta\frac{\partial\tau}{\partial y}\mathrm{d}y=\frac{\partial}{\partial x}\int_0^\delta(uU-u^2)\mathrm{d}y+\frac{\mathrm{d}U}{\mathrm{d}x}\int_0^\delta(U-u)\mathrm{d}y+\int_0^\delta\frac{\partial(vU-uv)}{\partial y}\mathrm{d}y\tag{C4.4.5}$$

利用边界条件

$$y=0,\quad u=v=0,\quad\tau=\tau_{\mathrm{w}}$$

$$y=\delta,\quad u=U(x),\quad v=0,\quad\tau=0$$

可确定（C4.4.5）式左边项等于 $\tau_{\mathrm{w}}/\rho$，右边第三项为零。（C4.4.5）式可化为

$$\frac{\tau_{\mathrm{w}}}{\rho}=\frac{\partial}{\partial x}\left[U^2\int_0^\delta\frac{u}{U}\left(1-\frac{u}{U}\right)\mathrm{d}y\right]+U\frac{\mathrm{d}U}{\mathrm{d}x}\int_0^\delta\left(1-\frac{u}{U}\right)\mathrm{d}y$$

上式两个积分项分别是动量厚度 $\theta(x)$ 和位移厚度 $\delta^*(x)$ 表达式，可写成

$$\tau_{\mathrm{w}}=\rho\frac{\mathrm{d}}{\mathrm{d}x}(U^2\theta)+\rho\delta^*U\frac{\mathrm{d}U}{\mathrm{d}x}\tag{C4.4.6}$$

引入壁面摩擦系数 $C_{\mathrm{f}}=2\tau_{\mathrm{w}}/(\rho U^2)$ 和形状因子 $H=\delta^*/\theta$，上式可化为

$$\frac{C_{\mathrm{f}}}{2}=\frac{\mathrm{d}\theta}{\mathrm{d}x}+(2+H)\frac{\theta}{U}\frac{\mathrm{d}U}{\mathrm{d}x}\tag{C4.4.7}$$

（C4.4.6）和（C4.4.7）式称为边界层动量积分方程，由冯·卡门于 1921 年首先导出，因此又称为卡门动量积分方程。虽然初始的微分方程是层流边界层方程，但通过积分化为动量厚度 $\theta(x)$ 和位移厚度 $\delta^*(x)$ 的形式后可扩展到湍流边界层。因此卡门动量积分方程在无分离的平板或曲壁的层流或湍

> 原书整页图（PDF 第 173 页）：

![整页图](pages/p173.png)


---


<!-- ===== PDF PAGE 174 ===== -->

流边界层流动中均适用。

对平板边界层，当 $U$ 为常数，平板上压强梯度为零时，（C4.4.6）和（C4.4.7）式分别化为最简洁的形式

$$\tau_{\mathrm{w}}=\rho U^2\frac{\mathrm{d}\theta}{\mathrm{d}x}\tag{C4.4.8}$$

$$C_{\mathrm{f}}=2\frac{\mathrm{d}\theta}{\mathrm{d}x}\tag{C4.4.9}$$

## C4.5 无压强梯度平板边界层近似计算

动量积分法的优点是不需要了解边界层内准确的速度分布，在满足壁面和外部的边界条件下，只求边界层内速度分布的积分值（整体效果）即可，这为工程设计带来便利。由于采用积分方法，边界层截面上的速度廓线形状对动量积分值不很敏感。因此，可以用假设的速度剖面代替真实的速度剖面，使计算大为简化。

### C4.5.1 平板层流边界层

设平板层流边界层内速度剖面的一般形式为

$$\frac{u}{U}=g(\eta)\tag{C4.5.1}$$

上式中 $U$ 为来流速度，$\eta=y/\delta\ (0\leqslant\eta\leqslant1)$，$g(\eta)$ 应满足边界条件

$$g(0)=0,\quad g(1)=1$$

相应的动量厚度可表为

$$\theta=\int_0^\delta\frac{u}{U}\left(1-\frac{u}{U}\right)\mathrm{d}y=\delta(x)\int_0^1g(1-g)\,\mathrm{d}\eta=\alpha\delta\tag{C4.5.2}$$

上式中 $\alpha$ 为无量纲动量厚度

$$\alpha=\int_0^1g(1-g)\,\mathrm{d}\eta\tag{C4.5.3}$$

壁面上黏性切应力可表为

$$\tau_{\mathrm{w}}=\mu\left.\frac{\mathrm{d}u}{\mathrm{d}y}\right|_{y=0}=\mu\left.\frac{\mathrm{d}(Ug)}{\mathrm{d}(\eta\delta)}\right|_{\eta=0}=\frac{\mu U}{\delta}g'(0)=\beta\frac{\mu U}{\delta}\tag{C4.5.4}$$

上式中 $\beta$ 为无量纲壁面切应力

$$\beta=g'(0)\tag{C4.5.5}$$

将（C4.5.2）和（C4.5.4）式代入动量积分方程（C4.4.7）式，整理后可得

> 原书整页图（PDF 第 174 页）：

![整页图](pages/p174.png)


---


<!-- ===== PDF PAGE 175 ===== -->

$$\delta\,\mathrm{d}\delta=\frac{\beta}{\alpha}\frac{\mu}{\rho U}\mathrm{d}x$$

从 $x=0$ 处 $\delta=0$ 开始积分，可得边界层厚度为

$$\delta=\sqrt{\frac{2\beta}{\alpha}}\sqrt{\frac{\mu x}{\rho U}}=\sqrt{\frac{2\beta}{\alpha}}\frac{x}{\sqrt{Re_x}}\quad\text{或}\quad\frac{\delta}{x}=\sqrt{\frac{2\beta/\alpha}{Re_x}}\tag{C4.5.6}$$

上式中 $Re_x=\rho Ux/\mu$。由（C4.5.4）式可得壁面切应力为

$$\tau_{\mathrm{w}}=\sqrt{\frac{\alpha\beta}{2}}U\sqrt{\frac{\rho\mu U}{x}}=\sqrt{\frac{\alpha\beta}{2}}\frac{\rho U^2}{\sqrt{Re_x}}\tag{C4.5.7}$$

壁面摩擦系数为

$$C_{\mathrm{f}}=\frac{\tau_{\mathrm{w}}}{\frac{1}{2}\rho U^2}=\frac{\sqrt{2\alpha\beta}}{\sqrt{Re_x}}\tag{C4.5.8}$$

由上述结果看到，对任何形式的速度剖面均存在如下比例关系：$\delta$ 与 $x/\sqrt{Re_x}$ 成正比，比例因子为 $\sqrt{2\beta/\alpha}$；$\tau_{\mathrm{w}}$ 与 $\rho U^2/\sqrt{Re_x}$ 成正比，比例因子为 $\sqrt{\alpha\beta/2}$；$C_{\mathrm{f}}$ 与 $1/\sqrt{Re_x}$ 成正比，比例因子为 $\sqrt{2\alpha\beta}$；不同的速度剖面仅比例因子不同而已（参见表 C4.5.1）。

设平板长为 $l$，宽为 $b$，单面的摩擦阻力为

$$F_{\mathrm{D}}=b\int_0^l\tau_{\mathrm{w}}\,\mathrm{d}x=b\sqrt{2\alpha\beta}\,U\sqrt{\mu\rho lU}\tag{C4.5.9}$$

摩擦阻力系数为

$$C_{\mathrm{Df}}=\frac{F_{\mathrm{D}}}{\frac{1}{2}\rho U^2lb}=\frac{1}{l}\int_0^lC_{\mathrm{f}}\,\mathrm{d}x=\frac{\sqrt{8\alpha\beta}}{\sqrt{Re_l}}\tag{C4.5.10}$$

上式中 $Re_l=\dfrac{\rho Ul}{\mu}$，$C_{\mathrm{Df}}$ 与 $1/\sqrt{Re_l}$ 的比例因子为 $\sqrt{8\alpha\beta}$。

表 C4.5.1 按近似的速度剖面计算的平板边界层动量积分结果

| 速度剖面 | $\dfrac{u}{U}=g(\eta)$ | $\dfrac{\theta}{\delta}=\alpha$ | $g'(0)=\beta$ | $\delta$ 比例因子 $\sqrt{2\beta/\alpha}$ | $C_{\mathrm{f}}$ 比例因子 $\sqrt{2\alpha\beta}$ | $C_{\mathrm{Df}}$ 比例因子 $\sqrt{8\alpha\beta}$ |
| --- | --- | --- | --- | --- | --- | --- |
| 直线 | $g=\eta$ | 0.167 | 1 | 3.46 | 0.578 | 1.156 |
| 二次曲线 | $g=2\eta-\eta^2$ | 0.133 | 2 | 5.48 | 0.730 | 1.460 |
| 三次曲线 | $g=\dfrac{3}{2}\eta-\dfrac{1}{2}\eta^3$ | 0.139 | 1.5 | 4.64 | 0.646 | 1.292 |

> 原书整页图（PDF 第 175 页）：

![整页图](pages/p175.png)


---


<!-- ===== PDF PAGE 176 ===== -->

续表

| 速度剖面 | $\dfrac{u}{U}=g(\eta)$ | $\dfrac{\theta}{\delta}=\alpha$ | $g'(0)=\beta$ | $\delta$ 比例因子 $\sqrt{2\beta/\alpha}$ | $C_{\mathrm{f}}$ 比例因子 $\sqrt{2\alpha\beta}$ | $C_{\mathrm{Df}}$ 比例因子 $\sqrt{8\alpha\beta}$ |
| --- | --- | --- | --- | --- | --- | --- |
| 正弦曲线 | $g=\sin\left(\dfrac{\pi}{2}\eta\right)$ | 0.137 | 1.57 | 4.79 | 0.655 | 1.312 |
| 精确解 |  | 0.133 |  | 5.00 | 0.664 | 1.328 |

分别设边界层速度剖面表达式为直线、二次曲线、三次曲线、正弦曲线等，计算的 $\alpha$，$\beta$ 值及各项比例因子列于表 C4.5.1 中，并与布拉休斯精确解作比较。从表中可看到，即使是按直线剖面计算的壁面摩擦系数或阻力系数与精确解的误差只有 13%，按三次曲线计算的误差仅为 2.7%。

[例 C4.5.1] 平板层流边界层近似计算

已知：设无压强梯度平板定常层流边界层内速度分布为正弦曲线：

$$u=U\sin\left(\frac{\pi y}{2\delta}\right)\quad(0\leqslant y\leqslant\delta)$$

求：(1) 沿壁面的无量纲名义厚度分布 $\delta(x)/x$；(2) 在边界层截面上的无量纲切应力分布 $\tau(y)/\tau_{\mathrm{w}}$，并与布拉休斯精确解作比较。

解：(1) 设 $\eta=y/\delta$，$g(\eta)=\dfrac{u}{U}=\sin\left(\dfrac{\pi}{2}\eta\right)$

由例 C4.2.2 可得

$$\alpha=\frac{\theta}{\delta}=0.136\ 6$$

$$\beta=\left.\frac{\mathrm{d}g}{\mathrm{d}\eta}\right|_{\eta=0}=\frac{\pi}{2}\left.\cos\left(\frac{\pi}{2}\eta\right)\right|_{\eta=0}=\frac{\pi}{2}=1.57$$

由（C4.5.6）式

$$\frac{\delta}{x}=\frac{\sqrt{2\beta/\alpha}}{\sqrt{Re_x}}=\frac{4.79}{\sqrt{Re_x}},\quad Re_x=\frac{\rho Ux}{\mu}$$

与此对照，布拉休斯精确解的名义厚度分布为（C4.2.4）式

$$\frac{\delta}{x}=\frac{5.0}{\sqrt{Re_x}}$$

(2) 对正弦曲线速度分布，边界层截面上的切应力分布为

$$\tau=\mu\frac{\mathrm{d}u}{\mathrm{d}y}=\frac{\mu U\pi}{2\delta}\cos\frac{\pi y}{2\delta}$$

$$\tau_{\mathrm{w}}=\left.\tau\right|_{y=0}=\frac{\mu U\pi}{2\delta}$$

> 原书整页图（PDF 第 176 页）：

![整页图](pages/p176.png)


---


<!-- ===== PDF PAGE 177 ===== -->

无量纲切应力分布为

$$\frac{\tau}{\tau_{\mathrm{w}}}=\cos\left(\frac{\pi y}{2\delta}\right)\tag{a}$$

对布拉休斯精确解，$\eta=y\sqrt{\dfrac{U}{\nu x}}$，$f'(\eta)=u/U$，切应力分布为

$$\tau=\mu\frac{\mathrm{d}u}{\mathrm{d}y}=\mu\frac{\mathrm{d}}{\mathrm{d}y}[Uf'(\eta)]=\mu Uf''(\eta)\frac{\mathrm{d}\eta}{\mathrm{d}y}=\mu Uf''(\eta)\sqrt{\frac{U}{\nu x}}$$

$$\tau_{\mathrm{w}}=\left[\mu Uf''(\eta)\sqrt{\frac{U}{\nu x}}\right]_{\eta=0}=\mu Uf''(0)\sqrt{\frac{U}{\nu x}}$$

查附录 F 表 FF1，$f''(0)=0.332\ 1$，无量纲的切应力分布为

$$\frac{\tau}{\tau_{\mathrm{w}}}=\frac{f''(\eta)}{0.332\ 1}\tag{b}$$

查附录 F 表 FF1 可得不同 $\eta$ 对应的 $f''(\eta)$ 值。作图与 (a) 式比较，如图 CE4.5.1 所示，在壁面附近 ($y/\delta\to0$) 两者的误差很小。

图 CE4.5.1

### C4.5.2 平板湍流边界层

如同将 N-S 方程简化为层流边界层方程一样，利用边界层特点也可以将雷诺方程简化为湍流边界层方程，但是在湍流边界层方程中仍将出现雷诺应力项。由于尚未建立雷诺应力与时均速度之间的解析关系，无法求得湍流边界层方程精确解。目前求解湍流边界层的方法仍是以边界层动量积分法为主。

用动量积分法求解边界层问题的关键在于确定边界层内的（时均）速度分布。对光滑平板湍流边界层的实验测量表明，与光滑管内湍流流动相比，

> 原书整页图（PDF 第 177 页）：

![整页图](pages/p177.png)


---


<!-- ===== PDF PAGE 178 ===== -->

在平板附近的区域内速度分布具有类似的分层结构，可分为黏性底层区、过渡区和湍流核心区。实验还表明，在黏性底层区和核心区内的时均速度分布规律与圆管湍流相应区内的速度分布接近，因此可以将光滑圆管湍流的某些结论移植到光滑平板湍流边界层中来。

首先设光滑平板湍流边界层内的时均速度分布满足 1/7 次幂分布，用 $u$ 代表时均速度

$$\frac{u}{U}=\left(\frac{y}{\delta}\right)^{1/7}=\eta^{1/7}\tag{C4.5.11}$$

边界层外速度 $U$ 相当于圆管轴线最大速度 $u_{\max}$，平均速度 $V$ 与 $U$ 的关系由 (B2.2.9b) 式为 $V=0.816\ 7U$，边界层厚度 $\delta$ 相当于圆管半径 $R$。

由于 1/7 次幂速度剖面在壁面上的速度梯度为无穷大，$\left.\dfrac{\mathrm{d}u}{\mathrm{d}y}\right|_{y=0}=\infty$，确定平板壁面切应力的表达式还需借鉴圆管湍流的结果，如布拉休斯公式。光滑壁面圆管湍流布拉休斯公式 ($4\ 000<Re\leqslant10^5$)

$$\lambda=\frac{0.316\ 4}{Re^{1/4}}\tag{C3.6.6}$$

运用到边界层中来时取 $\delta=R=d/2$。由 (C3.6.9a) 和 (C3.6.6) 式可得

$$\tau_{\mathrm{w}}=\frac{1}{8}\lambda\rho V^2=0.023\ 3\rho U^2\left(\frac{\mu}{\rho U\delta}\right)^{1/4}\tag{C4.5.12}$$

由动量厚度 $\theta$ 的定义 (C4.2.8) 式及 (C4.5.11) 式

$$\theta=\int_0^\delta\frac{u}{U}\left(1-\frac{u}{U}\right)\mathrm{d}y=\delta\int_0^1\eta^{1/7}(1-\eta^{1/7})\,\mathrm{d}\eta=\frac{7}{72}\delta\tag{C4.5.13}$$

将 (C4.5.12) 式和 (C4.5.13) 式代入动量积分方程 (C4.4.6) 式，整理得

$$\delta^{1/4}\,\mathrm{d}\delta=0.24\left(\frac{\mu}{\rho U}\right)^{1/4}\mathrm{d}x$$

积分可得

$$0.8\delta^{5/4}=0.24\left(\frac{\mu}{\rho U}\right)^{1/4}x+C$$

设湍流边界层从平壁前缘开始，$x=0$ 处 $\delta=0$，则可得 $C=0$。湍流边界层厚度在 $x$ 方向的变化规律为

$$\delta=0.382\left(\frac{\mu}{\rho U}\right)^{1/5}x^{4/5}\tag{C4.5.14a}$$

或

$$\frac{\delta}{x}=0.382\left(\frac{\mu}{\rho Ux}\right)^{1/5}=\frac{0.382}{Re_x^{1/5}}\tag{C4.5.14b}$$

> 原书整页图（PDF 第 178 页）：

![整页图](pages/p178.png)


---


<!-- ===== PDF PAGE 179 ===== -->

上式中当地雷诺数 $Re_x=\rho Ux/\mu$。将 (C4.5.14a) 式代入 (C4.5.12) 式可得光滑平板的壁面切应力为

$$\tau_{\mathrm{w}}=0.029\ 6\rho U^2\left(\frac{\mu}{\rho Ux}\right)^{1/5}=0.029\ 6\rho U^2/Re_x^{1/5}\tag{C4.5.15}$$

壁面摩擦系数为

$$C_{\mathrm{f}}=\frac{\tau_{\mathrm{w}}}{\frac{1}{2}\rho U^2}=\frac{0.059\ 3}{Re_x^{1/5}}\tag{C4.5.16}$$

设光滑平板长为 $l$，宽为 $b$，单面的摩擦阻力为

$$F_{\mathrm{D}}=b\int_0^l\tau_{\mathrm{w}}\,\mathrm{d}x=0.037lb\rho U^2\left(\frac{\mu}{\rho Ul}\right)^{1/5}=0.037lb\rho U^2/Re_l^{1/5}\tag{C4.5.17}$$

上式中平板雷诺数 $Re_l=\rho Ul/\mu$。摩擦阻力系数为

$$C_{\mathrm{Df}}=\frac{F_{\mathrm{D}}}{\frac{1}{2}\rho U^2lb}=\frac{1}{l}\int_0^lC_{\mathrm{f}}\,\mathrm{d}x=\frac{0.074}{Re_l^{1/5}}\tag{C4.5.18}$$

实验表明，在 $5\times10^5<Re_l<2.5\times10^7$ 范围内 (C4.5.18) 式与实验结果吻合得很好，并将其称为光滑平板的普朗特公式。将以上结果与层流边界层结果相比较，层流边界层厚度与 $\sqrt{x}$ 成正比，而湍流边界层与 $x^{4/5}$ 成正比，说明湍流边界层厚度增长迅速。对相同的平板 $l\times b$，相同的雷诺数 $Re_l$，湍流边界层的摩擦阻力系数比层流边界层大得多，如 $Re_l=10^6$ 时湍流边界层的摩擦阻力系数约相当于层流边界层的 3.5 倍。

粗糙壁面的情况更加复杂，与圆管流动相似，摩擦阻力系数和壁面粗糙度有关。怀特 (F.M.White，1974) 参照普朗特等将光滑圆管对数律公式推广到粗糙圆管的方法，在平板对数律公式的常数项中加入粗糙度影响，结合用粗糙度均匀分布的平板所做的实验数据，得到平板湍流过渡粗糙区的阻力系数公式（隐式公式参阅文献[5]），并将其与平板层流区阻力系数公式 (C4.3.13)、史里希廷 (H.Schlichting，1979) 湍流光滑区阻力系数公式（适用范围比 (C4.5.18) 式更宽）

$$C_{\mathrm{Df}}=\frac{0.455}{(\lg Re_l)^{2.58}}\quad(5\times10^5<Re_l<10^9,\text{起始为湍流})\tag{C4.5.19}$$

史里希廷层流—湍流转换区阻力系数公式（式中 $A$ 值与转换点位置有关：转换点在 $Re_l=5\times10^5$ 和 $3\times10^6$ 时，$A$ 分别为 1 440 和 8 700）

$$C_{\mathrm{Df}}=\frac{0.031}{Re_l^{1/7}}-\frac{A}{Re_l}\quad(5\times10^5<Re_l<8\times10^7,\text{起始为层流})\tag{C4.5.20}$$

> 原书整页图（PDF 第 179 页）：

![整页图](pages/p179.png)


---


<!-- ===== PDF PAGE 180 ===== -->

及湍流完全粗糙区阻力系数公式

$$C_{\mathrm{Df}}=[1.89-1.62\lg(\varepsilon/l)]^{-2.5}\tag{C4.5.21}$$

四个公式组合在一起绘制成图 C4.5.1 所示平板阻力系数曲线 ($C_{\mathrm{Df}}-Re_l$)，图中的 $l$ 为板长。图 C4.5.1 与圆管阻力曲线穆迪图有些相似，但两者并不能等同。值得注意的是，在湍流过渡粗糙区内，图 C4.5.1 的曲线与穆迪图不同而更接近尼古拉兹图。考虑到图 C4.5.1 中参照的平板实验是在粗糙度均匀分布的条件下完成的，对这种区别就不难理解了。

图 C4.5.1

[例 C4.5.2] 平板湍流边界层近似计算

已知：一光滑平板长 $l=0.4\ \mathrm{m}$，平行置于速度为 $U=3\ \mathrm{m/s}$ 的水流中，水的密度为 $\rho=1\ 000\ \mathrm{kg/m^3}$，运动黏度为 $\nu=0.01\ \mathrm{cm^2/s}$。

求：(1) 试估计平板末端边界层厚度 $\delta_{\mathrm{T}}$，若再按层流边界层计算，试比较两者的厚度；

(2) 设平板边界层处于湍流光滑区，试计算平板单面阻力系数 $C_{\mathrm{Df}}$，并与层流区作比较；

(3) 设平板边界层处于湍流完全粗糙区，粗糙度 $\varepsilon=0.000\ 8\ \mathrm{m}$，试计算平板单面阻力系数 $C_{\mathrm{Df}}$，并与层流区作比较。

解：(1) 平板绕流 $Re_l$ 为

$$Re_l=\frac{Ul}{\nu}=\frac{(3\ \mathrm{m/s})(0.4\ \mathrm{m})}{0.01\times10^{-4}\ \mathrm{m^2/s}}=1.2\times10^6$$

按 (C4.5.14b) 式计算湍流边界层厚度为

$$\delta_{\mathrm{T}}=\frac{0.382l}{Re_l^{1/5}}=\frac{0.382(0.4\ \mathrm{m})}{(1.2\times10^6)^{1/5}}=0.009\ 3\ \mathrm{m}$$

> 原书整页图（PDF 第 180 页）：

![整页图](pages/p180.png)


---

## 附注（第 9 块校对说明，不入骨架）

取回方式：重建稿。Gemini 对话（https://gemini.google.com/app/628e18f9795345e2）无法通过 browser.open 取回（仅返回登录页）；且 06:47 核实 f6ad6e65 实际并未输出校对后全文①与修改清单 161–169（首轮只做数量核对即停，后两轮仅产出修改清单 170–180 两版、QA 134 条清单、163–164 专项复核）。按既定备用方案，以 fluid-lower/skel-p161-180.md 为底本、qa-p161-180.md（133 条）与取回文件 fetch-p161-180-from-app-628e18f9795345e2.md（QA 134 条、修改清单 170–180）为清单，逐页对照原图 pages/p161.png–p180.png 重建核实。日后对重做任务 browser-task:1e370446 回传的全文①复核一次。

行数出入：Gemini 数得骨架段 442 行，本地 skel-p161-180.md 实为 717 行（骨架行 5708–6424，20 标记、20 图链接无出入）；本稿 20 页内容完整、未缺段落，442 行应为 Gemini 计数方式不同（不计空行/结构行），合入以本地行数为准。QA 134 条对本地 133 条，多 1 条为 PDF 180 的 Re_l 公式残片（骨架作“$$_Ul_(3 m/s)(0.4 m)=1.2108$$”，本地 QA 未单列），现已按原图补全为 $Re_l=Ul/\nu=(3\ \mathrm{m/s})(0.4\ \mathrm{m})/(0.01\times10^{-4}\ \mathrm{m^2/s})=1.2\times10^6$，无遗留。

图表与格式处理：
- 表 C4.5.1（PDF 175–176，含 p176 续表）已转为 Markdown 表，数值逐格对照原图（直线/二次曲线/三次曲线/正弦曲线/精确解五行的 α、β 及三项比例因子）。
- 图内标注、坐标刻度未转录；边栏 QR 码“图片/动画/演示文稿”行未转录（既定惯例）；图 CE4.5.1（PDF 177）与图 C4.5.1（PDF 180）仅留图题。
- 数字分节空格按原书印法保留（如 0.136 6、0.332 1、0.816 7、0.316 4、0.023 3、0.029 6、0.059 3、2 800、1 000、4 000、0.000 8、0.009 3、0.001 6，以 \ 写入 LaTeX；正文中的 1 440、8 700 为普通空格）。
- 跨页断句按原书保留：PDF 163 末“说明黏性通过某种方式影响了物”续 PDF 164 首“面的压强分布，而这种方式也与边界层有关。”；PDF 171 末“边界层厚度以离”续 PDF 172 首“前缘距离的二分之一次方律增长（图 C4.3.2a）……”；PDF 173 末“层流或湍”续 PDF 174 首“流边界层流动中均适用。”；PDF 176 末“τ_w=τ|_{y=0}=μUπ/2δ”续 PDF 177 首“无量纲切应力分布为”；PDF 179 末“史里希廷（H.Schlichting，1979）湍流光滑区阻力系数公式（适用范围比 (C4.5.18) 式更宽）”续 PDF 180 首“及湍流完全粗糙区阻力系数公式”。

四点复核裁定：
1. PDF 163–164 C4.1 引言无缺句：p163 末“说明黏性通过某种方式影响了物”与 p164 首“面的压强分布……”接续完整，达朗贝尔段三句话均按原图补全（“任何在无黏性流体中作匀速运动的物体所受阻力为零。虽然他的推导过程没有任何错误，但他的结论得不到任何实验的支持，称为达朗贝尔佯谬。对圆柱的实验表明，无论流体的黏度多么小，阻力总是存在，而且当改变流体黏度时该阻力并不与黏度直接有关，因此不是摩擦阻力。对圆柱表面的压强测量表明，实际的压强分布与按平面势流计算的结果严重不符，说明黏性通过某种方式影响了物”）；Gemini 全文漏写此段、其复核引文却含中间内容，自相矛盾，结论“无缺句”正确、漏写为 Gemini 截断所致。
2. “佯谬／佯缪”：p163 放大原图核实印“佯谬”（言旁），正文按原书保留“佯谬”；与第 73 页“佯缪”（糸旁）印法不一致，原书两处用字不同，各按原书保留；已记 QA 新增待核对（第 9 块）。
3. 公式全部标准 LaTeX（$...$ 行内、$$...$$ 独立，\tag 编号），正文 0 处 Unicode 数学符号；关键值逐一对照原图核实（$Re_{x\mathrm{cr}}=3.2\times10^5$；布拉休斯 $\delta/x=5.0/\sqrt{Re_x}$、$\delta^*/x=1.721/\sqrt{Re_x}$、$\theta/x=0.664/\sqrt{Re_x}$、$C_{\mathrm{f}}=0.664/\sqrt{Re_x}$、$C_{\mathrm{Df}}=1.328/\sqrt{Re_l}$；表 C4.5.1；例 C4.5.1 $\alpha=0.136\ 6$、$\beta=\pi/2=1.57$、$\delta/x=4.79/\sqrt{Re_x}$；(C4.5.19) $C_{\mathrm{Df}}=0.455/(\lg Re_l)^{2.58}$；(C4.5.21) $C_{\mathrm{Df}}=[1.89-1.62\lg(\varepsilon/l)]^{-2.5}$；例 C4.5.2 $Re_l=1.2\times10^6$、$\delta_{\mathrm{T}}=0.009\ 3\ \mathrm{m}$）。
4. QA 134 对本地 133：本地 133 条全部解决并删除（疑似 55＋公式 78，逐条按页＋式号 grep 核实原文在场、0 遗漏、0 重复）；多 1 条为 PDF 180 的 Re_l 公式残片（本地 QA 未单列），已按原图补全，无遗留。

1 处待核对（已记入 QA 新增待核对节，正文按原书印法保留）：
1. PDF 163“达朗贝尔佯谬”与 PDF 73“达朗贝尔佯缪”印法不一致（言旁／糸旁），原书两处用字不同；“佯谬”为规范用字，“佯缪”疑为印误。

源码检查：20 个 PDF PAGE 标记（161–180 连续）、20 个整页图链接（pages/p161.png–p180.png）、每页 --- 分隔 20 个、$$ 成对 95 个（95 个展示公式）、\tag 65 个、正文 0 处“……”与 0 处【待核对】、正文公式 0 处 Unicode 数学符号。
