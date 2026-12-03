<!-- ===== PDF PAGE 141 ===== -->

B 基础篇

弱等严重后果,为了确保安全必须限制车速。

图 B3.7.7 为用流体力学数值方法计算的飞机整机表面压强系数分布图,飞机表面的曲线代表压强系数等值线。计算表明在机翼上表面为负的压强系数,而下表面是正的压强系数;两者的合成形成升力(参见 C2.6.

图 B3.7.7

图 B3.7.8

### B3.7.4 空化与空蚀

在不同的场合下,流动负压强产生的效应有时是正面的,有时则是负面的。例如机翼绕流产生升力,把数百吨重的飞机“吸”在空中,这完全归功于机翼上表面的流动负压强;但对穿行于实际黏性流体(水和空气)中的运输工具

#### 1. 空化

在一个大气压环境中,水在 100 ℃ 时沸腾,水分子从液态转化为气态,整个水体内部不断涌现大量气泡逸出水面。在常温(20 ℃)下,如果使压强降低到水的饱和蒸汽压强 2.3 kPa(绝)(0.023 个

空化现象早已受到科学家们的关注。18 世纪中叶,欧拉(1754)曾预言:

> 原书整页图（PDF 第 141 页）：
> ![整页图](pages/p141.png)

---

<!-- ===== PDF PAGE 142 ===== -->

## B3 微分形式的基本方程

“如果在管道中某处的压强降低为负值时,水不得不离开壁面,在那里将形成真空,这种现象应予避免。”最早发现“空化”对船舶螺旋桨造成破坏作用的是英国著名造船工程师、模型实验的倡导者弗劳德;最早试图解释“空化

在流体力学中描述空化现象的特征参数是无量纲的空化数(或空泡数) $\sigma$,定义为

$$\sigma = \frac{p - p_v}{\frac{1}{2}\rho U^2} \tag{B3.7.10}$$

上式中 $p$ 为当地压强,$p_v$ 为液体的当地饱和蒸汽压强,$\rho$ 为液体密度,$U$ 为特征速度(来流速度)。按此定义,空化数越大越不容易空化,空化数越小越容易空化。开始出现空化的空化数称为“初生空化数”。实际上初生空化数的大小并非仅由压强决定,还与其他因素有关,情况非常复杂。

实验表明空化的初生与液体中存在气核有关。所谓气核是含有气体的小水泡,直径只有 $10^{-5}\mathrm{cm} \sim 10^{-3}\mathrm{cm}$,肉眼很难观察到。当气核遇到低于初生空化数的条件时将膨胀长大,形成空穴。一般认为气核主要存在于固体颗粒或边界表面的缝隙中。有人证明 $1\mathrm{cm}^3$ 普通水中含有的杂质颗粒(固体或气体)多达数十万个,由此可以想象存在气核的数目。气核的多少及分布情况(核谱)与液体的种类、含杂质情况、含气量及壁面材质和壁面粗糙度有关,此外空化的初生还与流动情况如边界层

当物质条件确定以后,空化的产生完全由流动条件决定。空化总是在流动压强最低的地方首先发生。例如在管道的收缩段和弯曲段、水坝的泄水面、翼型的最大厚度部位、螺旋桨的叶梢部位等。当空化发生后,流场的动力学特性

#### 2. 空蚀

当流场低压区产生的空泡运动到高压区时,或者局部流场由低压周期性地转变为高压时,空泡将发生溃灭。用高速摄影方法证实空泡溃灭的时间仅是毫秒量级,空泡在溃灭时形成一股微射流,当空泡离壁面较近时,这种微射流像

> 原书整页图（PDF 第 142 页）：
> ![整页图](pages/p142.png)

---

<!-- ===== PDF PAGE 143 ===== -->

B 基础篇

冲击波同时冲击壁面,无数空泡溃灭造成的连续冲击将引起壁面材料的疲劳破坏。这两种作用对壁面造成的破坏称为“空蚀”。有人估算微射流的直径仅 $3\,\mu\mathrm{m}$,微射流对壁面的冲击压强可达到 800 MPa(相当于 8 000 个大气压),冲击频率达到近千赫兹。长期的空蚀作用使壁面材料受到持续性侵害,初期壁面变得粗糙,中期发展成麻点坑,后期成为海绵状蜂窝结构,最后在流体冲刷下脱落。

水力机械中的桨叶是受空蚀破坏严重的部件。水轮机通常使用 1 ∼ 2 年就要停机检修,水泵使用 1 000 小时后出现严重空蚀,快速船用螺旋桨的使用寿命由于空蚀破坏也不到 2 年。为减小空蚀破坏,延长水力机械的使用寿命,通常采取如下措施:设计抗蚀性能好的叶型;改变运行条件(包括增高水头、降低转速、减小流量等);用抗空蚀性能强的金属材料制造桨叶,并提高加工精度;向空蚀区适量补

水工建筑中水坝是受空蚀破坏严重的建筑物。当水流超过 15 m/s 时将发生泄水面的空蚀破坏,破坏强度大约与水流速度的 5 次方 ∼ 7 次方成比例,当坝高从 50 m 增加至 100 m 时,空蚀强度可增大 6 倍 ∼ 8 倍。目前我国的大型水电站的水坝坝高均超过 100 m,最大泄流速度可达 40 m/s 以上,防止和减小空蚀破坏面临严重挑战。水坝面的空蚀破坏主要表现在下游段形成大片空蚀坑,面积达数十至上千平方米,深度可达 1 m ∼ 10 m,严重影响水坝的正常运行(图 B3.7.9)。可采取的防范措施包括:设计水流空化数较大的坝体,控制合理的运行条件,用抗空蚀性能好的建筑材料铺设坝面,提高坝面的平整度及向水流内部充气等。

图 B3.7.9

除了桨叶和大坝外,在大流量水管的狭窄部和弯曲部、阀门壳体、水利工程中的消能池、高速涵洞和闸门槽、水下高速兵器、液体火箭和核电站等工程中也存在空化空蚀问题。由此可见,空化空蚀现象非常普遍,对工程设备和建

> 原书整页图（PDF 第 143 页）：
> ![整页图](pages/p143.png)

---

<!-- ===== PDF PAGE 144 ===== -->

## B3 微分形式的基本方程

### *B3.8 涡动力学方程

在 B2.6.3 中曾指出涡旋流动是自然界的普遍现象。研究涡旋流动,特别是研究湍流、大气物理、海洋工程、物体绕流和流动噪声等领域中涡的运动规律,具有重要的理论和实际意义,现已建立起专门的涡旋流体力学学

#### B3.8.1 涡量输运方程

N-S 方程是关于速度场的动量方程,对 N-S 方程取旋度就能得到涡量输运方程,这里采用矢量式推导比较简洁明了。将黏度为常数、可压缩牛顿流体的纳维-斯托克斯方程矢量式(B3.5.3)两边同除 $\rho$,可得

$$\frac{\partial \boldsymbol{v}}{\partial t} + (\boldsymbol{v}\cdot\nabla)\boldsymbol{v} = \boldsymbol{f} - \frac{1}{\rho}\nabla p + \frac{1}{3}\nu\nabla(\nabla\cdot\boldsymbol{v}) + \nu\nabla^2\boldsymbol{v} \tag{B3.8.1}$$

利用场论公式,迁移加速度项可化为

$$(\boldsymbol{v}\cdot\nabla)\boldsymbol{v} = \nabla\left(\frac{v^2}{2}\right) + (\nabla\times\boldsymbol{v})\times\boldsymbol{v} = \nabla\left(\frac{v^2}{2}\right) + \boldsymbol{\Omega}\times\boldsymbol{v} \tag{B3.8.2}$$

代入(B3.8.1)式可得

$$\frac{\partial \boldsymbol{v}}{\partial t} + \nabla\left(\frac{v^2}{2}\right) + \boldsymbol{\Omega}\times\boldsymbol{v} = \boldsymbol{f} - \frac{1}{\rho}\nabla p + \frac{1}{3}\nu\nabla(\nabla\cdot\boldsymbol{v}) + \nu\nabla^2\boldsymbol{v} \tag{B3.8.3}$$

上式称为兰姆-葛罗米柯方程,与纳维-斯托克斯方程仅形式上不同,其特点是将表示流体元旋转运动的一项($\boldsymbol{\Omega}\times\boldsymbol{v}$)独立出来。对(B3.8.3)式两边取旋度,可得

$$\frac{\partial \boldsymbol{\Omega}}{\partial t} + \nabla\times(\boldsymbol{\Omega}\times\boldsymbol{v}) = \nabla\times\boldsymbol{f} - \nabla\times\left(\frac{1}{\rho}\nabla p\right) + \frac{1}{3}\nabla\times[\nu\nabla(\nabla\cdot\boldsymbol{v})] + \nabla\times(\nu\nabla^2\boldsymbol{v}) \tag{B3.8.4}$$

利用场论公式,并考虑到 $\nabla\cdot\boldsymbol{\Omega} = 0$,上式左边第二项可化为

$$\nabla\times(\boldsymbol{\Omega}\times\boldsymbol{v}) = (\boldsymbol{v}\cdot\nabla)\boldsymbol{\Omega} - (\boldsymbol{\Omega}\cdot\nabla)\boldsymbol{v} + \boldsymbol{\Omega}(\nabla\cdot\boldsymbol{v}) - \boldsymbol{v}(\nabla\cdot\boldsymbol{\Omega}) = (\boldsymbol{v}\cdot\nabla)\boldsymbol{\Omega} - (\boldsymbol{\Omega}\cdot\nabla)\boldsymbol{v} + \boldsymbol{\Omega}(\nabla\cdot\boldsymbol{v}) \tag{B3.8.5}$$

将上式代入(B3.8.4)式,考虑到 $\frac{\partial\boldsymbol{\Omega}}{\partial t} + (\boldsymbol{v}\cdot\nabla)\boldsymbol{\Omega} = \frac{D\boldsymbol{\Omega}}{Dt}$,可得

> 原书整页图（PDF 第 144 页）：
> ![整页图](pages/p144.png)

---

<!-- ===== PDF PAGE 145 ===== -->

B 基础篇

$$\frac{D\boldsymbol{\Omega}}{Dt} - (\boldsymbol{\Omega}\cdot\nabla)\boldsymbol{v} + \boldsymbol{\Omega}(\nabla\cdot\boldsymbol{v}) = \nabla\times\boldsymbol{f} - \nabla\times\left(\frac{1}{\rho}\nabla p\right) + \frac{1}{3}\nabla\times[\nu\nabla(\nabla\cdot\boldsymbol{v})] + \nabla\times(\nu\nabla^2\boldsymbol{v}) \tag{B3.8.6}$$

左边第二项 $(\boldsymbol{\Omega}\cdot\nabla)\boldsymbol{v}$ 反映速度沿涡线变化将引起涡线的伸缩和弯曲。

上式为黏度是常数、可压缩牛顿流体的涡量输运方程。现简要分析一下各项的物理意义:

左边第三项 $\boldsymbol{\Omega}(\nabla\cdot\boldsymbol{v})$ 反映流体元体积变化将引起涡量大小变化;当体积缩小时涡量将增大,反之将减小。上述两项反映运动学因素对涡量随时间变化的影响。

方程右边各项反映动力学因素(体积力、压差力、黏性力)对涡量随时间变化的影响:

右边第一项是体积力的贡献。当体积力有势时该项为零。

右边第二项是压力梯度的贡献。当流体正压时该项为零,斜压时将引起涡量变化。

右边第三、第四项反映黏性的作用,特别是第四项反映涡量的黏性扩散效应。黏性可以让涡量产生、扩散,也能让涡量耗散。

从涡量输运方程可看到,涡的形成取决于三大因素:体积力无势(非保守力)、流体斜压(非正压)和黏性(存在速度梯度)。

以下是两个常用的方程。对体积力有势时的不可压缩牛顿流体,(B3.8.6)式可化为

$$\frac{D\boldsymbol{\Omega}}{Dt} - (\boldsymbol{\Omega}\cdot\nabla)\boldsymbol{v} = \nu\nabla^2\boldsymbol{\Omega} \tag{B3.8.7}$$

上式为体积力有势时不可压缩牛顿流体的涡量输运方程。其中 $\nu\nabla^2\boldsymbol{\Omega}$ 项表示涡量的黏性扩散效应。在大雷诺数流动中,与其他项相比黏性扩散效应可忽略不计。

对体积力有势时的无黏性、正压流体,(B3.8.6)式可化为

$$\frac{D\boldsymbol{\Omega}}{Dt} - (\boldsymbol{\Omega}\cdot\nabla)\boldsymbol{v} + \boldsymbol{\Omega}(\nabla\cdot\boldsymbol{v}) = 0 \tag{B3.8.8}$$

上式为体积力有势时无黏性、正压流体的涡量输运方程,又称为亥姆霍兹方程。

[例 B3.8.1] 平板突然起动:涡量扩散

在静止的黏性不可压缩流体(运动黏度为 $\nu$)中有一无限大水平平板,如图 BE3.8.1 所示。在图示的坐标系中,在某瞬时($t = 0$)平板沿 $x$ 轴突然起动

> 原书整页图（PDF 第 145 页）：
> ![整页图](pages/p145.png)

---

<!-- ===== PDF PAGE 146 ===== -->

## B3 微分形式的基本方程

至速度 $U$,并保持匀速运动,试求板面附近涡量扩散规律。

解:平板突然起动在附近薄层中造成的速度梯度将形成涡旋层,其中的涡量将向外扩散。

因 $\partial u / \partial x = 0$,涡量输运方程(B3.8.7)式可化为

$$\frac{\partial \Omega}{\partial t} = \nu\frac{\partial^2 \Omega}{\partial y^2} \tag{a}$$

在 $t \to 0$ 瞬时,板面上速度梯度达到无限大,导致涡量也为无限大,即由(B2.6.3)式

$$\frac{\partial u}{\partial y} \to \infty,\quad \Omega = -\frac{\partial u}{\partial y} \to \infty \quad (t \to 0)$$

图 BE3.8.1

方程(a)不便求解;考虑到速度为有限值,用速度场求解更方便。本例 N-S 方程化为

$$\frac{\partial u}{\partial t} = \nu\frac{\partial^2 u}{\partial y^2} \tag{b}$$

初值和边界条件为

$$t = 0,\ u = 0;\quad t > 0,\ y = 0,\ u = U;\quad y \to \infty,\ u = 0 \tag{c}$$

方程(b)与方程(a)属同类型,均为抛物型偏微分方程(热传导方程),方程(b)可用相似变换法求解。引入变换

$$\frac{u}{U} = f(\eta),\quad \eta = \frac{y}{2\sqrt{\nu t}} \tag{d}$$

速度偏导数项分别为

$$\frac{\partial u}{\partial t} = Uf'(\eta)\frac{\partial\eta}{\partial t} = -Uf'\frac{\eta}{2t},\quad \frac{\partial u}{\partial y} = Uf'(\eta)\frac{\partial\eta}{\partial y} = Uf'\frac{1}{2\sqrt{\nu t}},\quad \frac{\partial^2 u}{\partial y^2} = Uf''\frac{1}{4\nu t}$$

代入方程(b)可化为常微分方程及其边界条件为

$$f'' + 2\eta f' = 0 \tag{e}$$

$$\eta = 0,\ f = 1;\quad \eta \to \infty,\ f \to 0$$

求解方程(e)

$$\frac{f''}{f'} = \frac{d}{d\eta}(\ln f') = -2\eta,\quad \ln f' = -\eta^2,\quad f' = C_1 e^{-\eta^2},\quad f = C_1\int_0^\eta e^{-\eta^2}d\eta + C_2 \tag{f}$$

> 原书整页图（PDF 第 146 页）：
> ![整页图](pages/p146.png)

---

<!-- ===== PDF PAGE 147 ===== -->

B 基础篇

由边界条件确定常数

$$\eta = 0,\ f = 1 \Rightarrow C_2 = 1$$

$$\eta \to \infty,\ f \to 0 \Rightarrow C_1 = -\frac{1}{\int_0^\infty e^{-\eta^2}d\eta} = -\frac{2}{\sqrt{\pi}}$$

引入误差函数

$$\operatorname{erf}(\eta) = \frac{2}{\sqrt{\pi}}\int_0^\eta e^{-\eta^2}d\eta,\quad \operatorname{erf}(\eta) \to 1\ (\eta \to \infty)$$

代入(f)和(d)式可得

$$\frac{u}{U} = f(\eta) = 1 - \frac{2}{\sqrt{\pi}}\int_0^\eta e^{-\eta^2}d\eta = 1 - \operatorname{erf}(\eta) \tag{g}$$

$1 - \operatorname{erf}(\eta)$ 称为余误差函数。代入(B2.6.3)式,可得涡量扩散解为

$$\Omega = -\frac{\partial u}{\partial y} = \frac{U}{\sqrt{\pi\nu t}}e^{-\frac{y^2}{4\nu t}} \tag{h}$$

或

$$\frac{\Omega}{U} = \frac{1}{\sqrt{\pi\nu t}}e^{-\eta^2},\quad \eta = \frac{y}{2\sqrt{\nu t}} \tag{i}$$

图 B3.8.1(a)和(b)分别为(g)和(i)式的曲线图。

图 B3.8.1

> 原书整页图（PDF 第 147 页）：
> ![整页图](pages/p147.png)

---

<!-- ===== PDF PAGE 148 ===== -->

## B3 微分形式的基本方程

讨论:(1)图 B3.8.1b 为在 $\nu t = 1/8,\ 1/4,\ 1/2,\ 1$ 等时刻流场中的涡量分布曲线。可见,$t > 0$ 后涡量向外扩散。扩散的距离按 $\sqrt{\nu t}$ 随时间增长而增加;同时,涡量强度按 $e^{-\eta^2}$ 的规律迅速衰减。当 $t \to \infty$ 时,整个流场的涡量趋于零(流体随板一起作匀速运动)。

(2)图 B3.8.1a 为无量纲速度分布曲线。图中虚线表明对应于 $u/U = 0.01$ 的无量纲距离为 $\eta = 1.82$。涡旋主要集中在 $\eta < 1.82$ 的薄层中,外部流体几乎未受平板运动的影响。通常将此板面附近的薄层称为边界层(参阅 C4.2.1)。

(3)设想平板固定,流体以速度 $U$ 平行流过板上方。根据运动相对性原理,在板附近产生涡量的情况与(1)相似。不同之处是外流将把平板上产生的涡旋一并带到下游。设平板有限长为 $l$,附近流体质点流过板经历的时间为 $t = l/U$,涡扩散距离为 $\delta \propto \sqrt{\nu t}$,二者的比值为

$$\frac{\delta}{l} \propto \frac{\sqrt{\nu t}}{l} = \frac{\sqrt{\nu l/U}}{l} = \frac{1}{\sqrt{Ul/\nu}} = \frac{1}{\sqrt{Re_l}}$$

当 $Re_l \gg 1$ 时,$\delta \ll l$。这说明,在平板大雷诺数绕流中涡量主要集中在板面附近的薄层中,这是边界层的特点。

#### B3.8.2 开尔文定理

开尔文定理又称为环量守恒定理,它描述无黏、正压流体在体积力有势的条件下,速度环量沿封闭流体线守恒的性质。B2.6.3 中引入了速度环量为

$$\Gamma = \oint_L \boldsymbol{v}\cdot d\boldsymbol{r} \tag{B2.6.7}$$

当 $L$ 为一条封闭的流体线时,对速度环量求质点导数可得加速度环量(证明略)

$$\frac{D\Gamma}{Dt} = \oint_L \frac{D\boldsymbol{v}}{Dt}\cdot d\boldsymbol{r} \tag{B3.8.9}$$

由欧拉运动方程(B3.5.9)式,可得

$$\frac{D\boldsymbol{v}}{Dt} = \frac{\partial\boldsymbol{v}}{\partial t} + (\boldsymbol{v}\cdot\nabla)\boldsymbol{v} = \boldsymbol{f} - \frac{1}{\rho}\nabla p \tag{B3.8.10}$$

在正压流体(压强函数为 $P(\rho)$)和体积力有势(力势函数为 $\pi$)条件下,由(B1.5.6)和(B3.2.10)式,上式可表为

$$\frac{D\boldsymbol{v}}{Dt} = -\nabla\pi - \nabla P \tag{B3.8.11}$$

将(B3.8.11)式代入(B3.8.9)式,可得

$$\frac{D\Gamma}{Dt} = \oint_L (-\nabla\pi - \nabla P)\cdot d\boldsymbol{r} = 0 \tag{B3.8.12}$$

> 原书整页图（PDF 第 148 页）：
> ![整页图](pages/p148.png)

---

<!-- ===== PDF PAGE 149 ===== -->

B 基础篇

上式为开尔文定理,也称汤姆逊定理。它表明,在体积力有势、无黏和正压流体的条件下,速度环量沿封闭的流体线保持不变。

根据开尔文定理和斯托克斯定理,在满足体积力有势、流体正压(包括不可压缩)和无黏性条件下,流场中的涡通量或速度环量均不自行改变。原来存在的涡通量或速度环量永远存在且保持下去;原来涡通量或速度环量为零的将

#### B3.8.3 亥姆霍兹定理

在 B2.6.3 节中曾介绍了描述涡管运动学性质的亥姆霍兹第一定理:在同一瞬时,涡管强度沿涡管保持不变。现在再引入与涡管动力学性质有关的另外两个定理。

##### 1. 亥姆霍兹第二定理:涡线、涡管保持定理

在无黏、正压流体和体积力有势的条件下,某瞬时在一涡面上任取一封闭曲线 $L$,所围涡面面积为 $A$,如图 B3.8.2 示。因是涡面,通过 $A$ 的涡通量为零,绕曲线 $L$ 的速度环量也为零。到下一时刻曲线 $L$ 运动到另一位置,变为 $L'$,这是一条流体线,所围面积为 $A'$。根据开尔文定理,速度环量沿封闭的流体线保持不变,仍为零。根据斯托克斯定理,通过 $A'$ 的涡通量也为零,即 $A'$ 仍保持为涡面。这说明涡面在运动过程中始终由同一些流体质点组成。涡管也是涡面,涡线可看成是两个涡面的交线。二者都具有上述性质。

图 B3.8.2

亥姆霍兹第二定理:在无黏、正压流体和体积力有势的条件下,涡线和涡管在运动中始终由同一些流体质点组成,即具有保持性。

##### 2. 亥姆霍兹第三定理:涡管强度保持定理

在无黏、正压流体和体积力有势的条件下,设某时刻涡管任一横截面 $A$ 的周线为 $L$,它是一条封闭的流体线,根据斯托克斯定理,沿 $L$ 的速度环量等于涡管强度

> 原书整页图（PDF 第 149 页）：
> ![整页图](pages/p149.png)

---

<!-- ===== PDF PAGE 150 ===== -->

## B3 微分形式的基本方程

$$\Gamma = \oint_L \boldsymbol{v}\cdot d\boldsymbol{r} = \int_A (\boldsymbol{\Omega}\cdot\boldsymbol{n})dA \tag{B3.8.13}$$

根据开尔文定理,在无黏、正压流体和体积力有势的条件下,沿任意一条封闭的流体线的速度环量不随时间变化。由(B3.8.13)式,涡管强度也不随时间变化。由此可得:

亥姆霍兹第三定理:在无黏、正压流体和体积力有势的条件下,涡管在运动中涡管强度保持不变。

### *B3.9 微分形式的能量方程

在 B2.7.1 中已指出从能量角度流体的运动应遵循热力学第一定律。对一流体系统

$$dE = dQ - dW \tag{B3.9.1}$$

上式中 $dE$ 为由于传热和作功引起系统增加的储存能,$dQ$ 为外界传入系统的热量,$dW$ 为系统对外界所作的功。对单位体积流体,(B3.9.1)式可改写为

$$de_s = dq - dw \tag{B3.9.2}$$

上式中 $de_s$ 为单位体积流体增加的储存能,$dq$ 为外界传入单位体积流体的热量,$dw$ 为单位体积流体对外界所作的功。单位体积流体的储存能包括内能、动能和势能

$$e_s = \rho\left(e + \frac{V^2}{2} - \boldsymbol{f}\cdot\boldsymbol{r}\right) \tag{B3.9.3}$$

上式括号内 $e$ 为单位质量流体的内能(比内能),$V^2/2$ 为单位质量流体的动能(比动能),$-\boldsymbol{f}\cdot\boldsymbol{r}$ 为单位质量流体的势能(比势能,$\boldsymbol{f}$ 为体积力,$\boldsymbol{r}$ 为径矢)。

与连续性方程和动量方程一样,微分形式的能量方程应写成质点导数形式

$$\frac{De_s}{Dt} = \rho\frac{D}{Dt}\left(e + \frac{V^2}{2} - \boldsymbol{f}\cdot\boldsymbol{r}\right) = \rho\frac{D}{Dt}\left(e + \frac{V^2}{2}\right) - \rho\boldsymbol{f}\cdot\boldsymbol{v} = \frac{Dq}{Dt} - \frac{Dw}{Dt} \tag{B3.9.4}$$

由傅里叶热传导定律,流体元与外部在单位面积上交换的热流量矢量为

$$\boldsymbol{q}_T = -\kappa\nabla T \tag{B3.9.5}$$

上式中 $T$ 为绝对温度,$\kappa$ 为导热系数(单位为 J/(m·K·s)),负号表示热流量沿温度降低的方向传导。如图 B3.9.1 所示,热流量沿 $x$ 方向流入和流出流体元(体积为 $dxdydz$)的示意图。由热量守恒原则,$x$ 方向净流出流体元的

> 原书整页图（PDF 第 150 页）：
> ![整页图](pages/p150.png)

---

<!-- ===== PDF PAGE 151 ===== -->

B 基础篇

传入单位体积流体的热量的质点导数等于三个方向净流出的热流量之和的负值

$$\frac{Dq}{Dt} = -\left(\frac{\partial q_{Tx}}{\partial x} + \frac{\partial q_{Ty}}{\partial y} + \frac{\partial q_{Tz}}{\partial z}\right) = -\nabla\cdot\boldsymbol{q}_T = \nabla\cdot(\kappa\nabla T) \tag{B3.9.6}$$

流体对外作功包括表面应力和体积力作功。仿照热流量矢量 $\boldsymbol{q}_T$ 的形式,用 $\boldsymbol{w}$ 表示单位面积上表面应力对外作功的功流量矢量(图 B3.9.1),它等于表面应力与速度矢量之点积的负值

$$\boldsymbol{w} = -\boldsymbol{p}_n\cdot\boldsymbol{v} \tag{B3.9.7}$$

图 B3.9.1

与(B3.9.6)式相似,单位体积流体的表面应力对外作功的质点导数等于三个方向净流出的表面应力功流量之和的负值,即为 $-\nabla\cdot\boldsymbol{w}$。单位体积流体的体积力所作的功率为 $\rho\boldsymbol{f}\cdot\boldsymbol{v}$。二者之和为单位体积流体对外所作功的质点导数,并利用(B3.9.7)式可得

$$\frac{Dw}{Dt} = -\nabla\cdot\boldsymbol{w} + \rho\boldsymbol{f}\cdot\boldsymbol{v} = \nabla\cdot(\boldsymbol{p}_n\cdot\boldsymbol{v}) + \rho\boldsymbol{f}\cdot\boldsymbol{v} \tag{B3.9.8}$$

利用场论公式,上式中表面应力作功项可分为两部分

$$\nabla\cdot(\boldsymbol{p}_n\cdot\boldsymbol{v}) = \boldsymbol{v}\cdot(\nabla\cdot\boldsymbol{P}) + (\boldsymbol{P}\cdot\nabla)\cdot\boldsymbol{v} \tag{B3.9.9}$$

上式右边第一项是表面应力作功中的可逆部分。由流体动量微分方程(B3.3.6)式,应力张量的散度与惯性力、体积力关系为

$$\nabla\cdot\boldsymbol{P} = \rho\frac{D\boldsymbol{v}}{Dt} - \rho\boldsymbol{f} \tag{B3.9.10}$$

取速度散度可得

$$\boldsymbol{v}\cdot(\nabla\cdot\boldsymbol{P}) = \boldsymbol{v}\cdot\rho\frac{D\boldsymbol{v}}{Dt} - \boldsymbol{v}\cdot\rho\boldsymbol{f} = \rho\frac{D}{Dt}\left(\frac{V^2}{2}\right) - \rho\boldsymbol{f}\cdot\boldsymbol{v} \tag{B3.9.11}$$

将上式代入(B3.9.9)后再代入(B3.9.8)式,整理可得

$$\frac{Dw}{Dt} = \rho\frac{D}{Dt}\left(\frac{V^2}{2}\right) + (\boldsymbol{P}\cdot\nabla)\cdot\boldsymbol{v} \tag{B3.9.12}$$

将(B3.9.6)和(B3.9.12)式代入(B3.9.4)式后整理可得

$$\rho\frac{De}{Dt} = \nabla\cdot(\kappa\nabla T) - (\boldsymbol{P}\cdot\nabla)\cdot\boldsymbol{v} \tag{B3.9.13}$$

> 原书整页图（PDF 第 151 页）：
> ![整页图](pages/p151.png)

---

<!-- ===== PDF PAGE 152 ===== -->

## B3 微分形式的基本方程

上式为用内能表示的流体能量微分方程一般形式。能量方程还有其他形式,这里不再赘述。对不同性质的流体,(B3.9.13)式右边第二项具有不同的表达形式。

对牛顿流体,(B3.9.13)式右边第二项可化为

$$(\boldsymbol{P}\cdot\nabla)\cdot\boldsymbol{v} = -p\nabla\cdot\boldsymbol{v} + \Phi \tag{B3.9.14}$$

上式右边第一项是压强作压缩功,它也是可逆的;第二项是黏性力作功,它是不可逆的。$\Phi$ 称为黏性耗散函数,在直角坐标系中为

$$\Phi = \mu\left\{2\left[\left(\frac{\partial u}{\partial x}\right)^2 + \left(\frac{\partial v}{\partial y}\right)^2 + \left(\frac{\partial w}{\partial z}\right)^2\right] + \left(\frac{\partial v}{\partial x} + \frac{\partial u}{\partial y}\right)^2 + \left(\frac{\partial w}{\partial y} + \frac{\partial v}{\partial z}\right)^2 + \left(\frac{\partial u}{\partial z} + \frac{\partial w}{\partial x}\right)^2\right\} \tag{B3.9.15}$$

将(B3.9.14)式代入(B3.9.13)式可得

$$\rho\frac{De}{Dt} = \nabla\cdot(\kappa\nabla T) - p\nabla\cdot\boldsymbol{v} + \Phi \tag{B3.9.16}$$

上式为用内能表示的牛顿流体能量微分方程。它表明引起流体元内能的变化有三个原因:输入热量、压强作压缩功、黏性力作耗散功。

对不可压缩完全气体(参阅 C5.1.1),(B3.9.16)式可化为

$$\rho c_v\frac{DT}{Dt} = \kappa\nabla^2 T + \Phi \tag{B3.9.17}$$

上式为用温度表示的不可压缩完全气体的能量微分方程,式中 $c_v$ 为气体的定容比热容。

至此,微分形式的连续方程(B3.1.8)式、动量方程(B3.3.6)式和能量方程(B3.9.13)式组成了一组微分形式的流体力学基本方程组。

[例 B3.9.1] 简单库埃特流动中的温度分布

有两无限大水平平行平板,间距为 $b$。下板固定,上板在自身平面中以速度 $U$ 向右运动,带动黏度为 $\mu$ 的不可缩完全气体作纯剪切流动。沿下板面建立坐标系 $Oxy$,$y$ 轴垂直向上,如图 BE3.9.1 所示。设上下板的温度分别为 $T_1,T_2$ ($T_2 > T_1$),气体热导系数为 $\kappa$,试求:(1)温度分布式;(2)作示意图讨论结果的意义。

解:由于黏性流动的能量方程与动量方程是偶合的,即能量方程包含了速度分布信息,需要将能量方程与动量方程联立求解。在所设坐标系中,N-S 方程可简化为(读者自行推导)

$$\frac{d^2 u}{dy^2} = 0 \tag{a}$$

> 原书整页图（PDF 第 152 页）：
> ![整页图](pages/p152.png)

---

<!-- ===== PDF PAGE 153 ===== -->

能量方程采用(B3.9.17)式,可简化为(读者自行推导)

$$\kappa\frac{d^2 T}{dy^2} + \mu\left(\frac{du}{dy}\right)^2 = 0 \tag{b}$$

边界条件为

$$y = 0,\ u = 0,\ T = T_2;\quad y = b,\ u = U,\ T = T_1 \tag{c}$$

由(a)式积分可得

$$u = C_1 y + C \tag{d}$$

由边界条件(c)式可确定常数 $C_1 = U/b,\ C = 0$。代入(d)式可得速度分布式和梯度式为

$$u = U\frac{y}{b},\quad \frac{du}{dy} = \frac{U}{b} \tag{e}$$

将(e)式第 2 式代入(b)式,对 $y$ 两次积分可得

$$\frac{dT}{dy} = -\frac{\mu}{\kappa}\left(\frac{U}{b}\right)^2 y + C_2,\quad T = -\frac{\mu}{2\kappa}\left(\frac{U}{b}\right)^2 y^2 + C_2 y + C_3 \tag{f}$$

由边界条件(c)式可确定常数

$$y = 0,\ T = T_2 \Rightarrow C_3 = T_2$$

$$y = b,\ T = T_1 \Rightarrow \frac{-\mu}{2\kappa}\left(\frac{U}{b}\right)^2 b^2 + C_2 b + T_2 = T_1 \Rightarrow C_2 = \frac{T_1 - T_2}{b} + \frac{\mu U^2}{2\kappa b}$$

将积分常数代入(f)式可整理得

$$T = T_2 + \frac{T_1 - T_2}{b}y + \frac{\mu U^2}{2\kappa}\frac{y}{b}\left(1 - \frac{y}{b}\right) \tag{g}$$

讨论:计算结果表明,在简单库埃特流动中速度为线性分布(纯剪切流),由下板速度为零线性增加到上板的 $U$。(1)温度为二次抛物线分布,由下板的 $T_2$ 按抛物线规律逐渐减小到上板的 $T_1$;(2)温度分布曲线如图 BE3.9.1 中所示。

图 BE3.9.1

> 原书整页图（PDF 第 153 页）：
> ![整页图](pages/p153.png)

---

<!-- ===== PDF PAGE 154 ===== -->

## B3 微分形式的基本方程

习题

BP3.1.1 试判断下列各二维流场中的速度分布是否满足不可压缩流体连续性条件:

(1) $u = x^2 + 2x - 4y,\ v = -2xy - 2y$

(2) $u = x^2 + xy - y^2,\ v = x^2 + y^2$

(3) $u = xt + 2y,\ v = xt^2 - yt$

(4) $u = xt^2,\ v = xyt + y^2$

BP3.1.2 试判断下列各三维流场的速度分布是否满足不可压缩流体连续性条件:

(1) $u = 2x^2y,\ v = 2y^2 + z,\ w = -4(x + y)z + xy$

(2) $u = -\dfrac{2xyz}{(x^2 + y^2)^2},\ v = \dfrac{(x^2 - y^2)z}{(x^2 + y^2)^2},\ w = \dfrac{y}{x^2 + y^2}$

(3) $u = 2xz + y^2,\ v = -2yz + x^2yz,\ w = 2xy + z^2x$

(4) $u = xyt,\ v = -2yzt,\ w = zt - zyt$

BP3.1.3 在不可压缩流体三维流场中,已知 $u = x^2 + y^2 + x + y + 2,\ v = y^2 + 2yz$,试推导另一速度分量 $w$ 的一般表达式。

BP3.1.4 在不可压缩流体平面流场中,已知 $u = ax^2 + by$ ($a,b$ 为常数),试推导 $y$ 方向速度分量的表达式,设 $x = 0$ 时,$v = 0$。

BP3.1.5 不可压缩黏性流体对零攻角平板作定常绕流时,层流边界层中速度廓线可近似用下式表示:

$$\frac{u}{U} = \frac{3}{2}\cdot\frac{y}{\delta} - \frac{1}{2}\left(\frac{y}{\delta}\right)^3$$

式中 $U$ 为来流速度,$\delta$ 为边界层厚度,$\delta$ 与沿平板距前缘的坐标 $x$ 的关系为 $\delta = c\sqrt{x}$,$c$ 为常数。试验证 $y$ 方向速度分量 $v$ 满足下式:

$$\frac{v}{U} = \frac{\delta}{x}\left[\frac{3}{8}\left(\frac{y}{\delta}\right)^2 - \frac{3}{16}\left(\frac{y}{\delta}\right)^4\right]$$

BP3.2.1 试分析角域流 $u = kx,\ v = -ky$ ($k$ 为常数)中的应力状态。

BP3.2.2 试分析纯剪切流 $u = ky,\ v = kx$ ($k$ 为常数)中的应力状态。

BP3.4.1 将牛顿流体本构方程从一维推广到三维,斯托克斯做了哪些假设?法向应力涉及其中几个假设?

> 原书整页图（PDF 第 154 页）：
> ![整页图](pages/p154.png)

---

<!-- ===== PDF PAGE 155 ===== -->

BP3.4.2 在广义牛顿应力公式中,法向应力表达式中的三个分项分别代表什么物理意义?何为附加法向应力?为什么在第三项中会出现系数($2/3$)?

BP3.5.1 用可压缩、变黏度的黏性流体 N-S 方程(B3.5.1)式处理经历大温差的气体运动时,如何考虑体积力和黏性力?

BP3.6.1 设水在间距为 $b$、倾斜角为 $\theta$ 的二维平板间作定常层流流动。下板固定,上板沿自身平面以速度 $U$ 向斜上方运动,如图 BP3.6.1 所示。试在图示坐标系中:(1)求压强梯度分布规律;(2)求液内速度分布式;(3)画速度剖面图并作讨论。

图 BP3.6.1

BP3.6.2 运动黏度为 $\nu$ 的不可压缩流体以速度 $U$ 沿无穷大水平平板作定常层流流动。在平板上有均匀分布的向下的抽吸流动,速度为 $v_w$。取图 BP3.6.2 所示坐标系,试求该流场的速度分布表达式。

BP3.6.3 在静止的、运动黏度为 $\nu$ 的不可压缩流体中,一无穷大水平平板在自身平面内作简谐振动:$u = U\cos\omega t$,$U,\omega$ 均为常数,如图 BP3.6.3 所示。设板面上无压强梯度,忽略体积力,试:(1)求该流场的速度分布表达式;(2)讨论流场特点。

图 BP3.6.2 图 BP3.6.3

> 原书整页图（PDF 第 155 页）：
> ![整页图](pages/p155.png)

---

<!-- ===== PDF PAGE 156 ===== -->

## B3 微分形式的基本方程

BP3.7.1 盛水容器的固壁如图 BP3.7.1 所示,自由液面上均为大气压强。试定性地画出斜壁或曲壁 $AB$ 和 $A'B'$ 上的压强分布图。

图 BP3.7.1

BP3.7.2 试求水的自由液面下 5 m 深处的绝对压强和表压强,液面上为大气压强。

BP3.7.3 图 BP3.7.3 所示密封容器内盛有水,水面高 $h_0 = 1.5\mathrm{m}$,液面上压强为 $p_0$。在侧壁 $B$ 点的测压管中水位高为 $h_1 = 1\mathrm{m}$,$A,B$ 两点的位置高度为 $h_A = 1.2\mathrm{m}$,$h_B = 0.8\mathrm{m}$。试求 $p_0(\mathrm{ab})$,$p_A(\mathrm{v})$,$p_B(\mathrm{g})$。

图 BP3.7.3

BP3.7.4 一气压表在海平面时的读数为 760 mmHg,在山顶时的读数为 730 mmHg,设空气的密度为 $1.3\mathrm{kg/m}^3$,试计算山顶的高度。

BP3.7.5 图 BP3.7.5 所示 U 形管内有两种互不相混的液体,第一种液体是水,$\rho_1 = 10^3\mathrm{kg/m}^3$,第二种液体的密度为 $\rho_2 = 827\mathrm{kg/m}^3$。设第二种液体的柱长为 $h = 103\mathrm{mm}$,试求左右自由液面的高度差 $\Delta h$,并判断若在左支管中加水,$\Delta h$ 将如何变化?

图 BP3.7.5

> 原书整页图（PDF 第 156 页）：
> ![整页图](pages/p156.png)

---

<!-- ===== PDF PAGE 157 ===== -->

BP3.7.6 一密封容器中装某种液体,侧壁 $A$ 点接一 U 形水银测压计,如图 BP3.7.3b 所示。设 $h_1 = 10\mathrm{cm}$,$\Delta h = 5\mathrm{cm}$,$p_A = 8\mathrm{kPa}$。试求容器中液体的密度 $\rho$。

BP3.7.7 图 BP3.7.7 所示用复式水银测压计测量容器中水面上的压强 $p_0$,已知 $h = 2.5\mathrm{m}$,$h_1 = 0.9\mathrm{m}$,$h_2 = 2.0\mathrm{m}$,$h_3 = 0.7\mathrm{m}$,$h_4 = 1.8\mathrm{m}$,其中 $h_2$ 与 $h_3$ 之间也是水。

BP3.7.8 图 BP3.7.8 为化工厂里的密封储液罐,侧壁上下 $A,B$ 点装有两个 U 形水银测压计。已知液体的密度为 $\rho = 1200\mathrm{kg/m}^3$,液体上部的气压为 $p_0 = 26\mathrm{kPa}$;两 U 形水银测压计读数分别是 $h_1 = 0.4\mathrm{m}$,$h_2 = 0.3\mathrm{m}$;若下方测压计左支管水银面距 $B$ 点的距离为 $h_3 = 0.2\mathrm{m}$,试求:(1)以 $B$ 为参考点的管内液面高度 $h_B$;(2)两 U 形管左支管水银面高度差 $H$。

图 BP3.7.7 图 BP3.7.8

BP3.7.9 图 BP3.7.9 为带 $A$、$B$ 杯的差压计,$\rho_1$ 为水,$\rho_2$ 为水银。若 $A$、$B$ 杯中的液面处同一水平面时,U 形管两支的液位差为 $h = 0.01\mathrm{m}$,试求此时应施加的压强差 $\Delta p = p_1 - p_2$。

BP3.7.10 设图 BP3.7.9 中 $A$、$B$ 杯的直径为 $d_1 = 5\mathrm{cm}$,U 形管的直径为 $d_2 = 5\mathrm{mm}$。当压强差增大至 $\Delta p = p_1 - p_2 = 1300\mathrm{Pa}$ 后,$A$ 杯液面下降 $\Delta h$,$B$ 杯液面上升 $\Delta h$,如图 BP3.7.10 所示。试求 U 形管内液位差 $h_c$。

BP3.8.1 试说明涡量输运方程中 $(\boldsymbol{\Omega}\cdot\nabla)\boldsymbol{v}$、$\boldsymbol{\Omega}(\nabla\cdot\boldsymbol{v})$、$\nu\nabla^2\boldsymbol{\Omega}$ 各项的物理意义。

> 原书整页图（PDF 第 157 页）：
> ![整页图](pages/p157.png)

---

<!-- ===== PDF PAGE 158 ===== -->

## B3 微分形式的基本方程

图 BP3.7.9 图 BP3.7.10

BP3.8.2 设无黏流体沿某流体线的速度环量为 $\Gamma$,若体积力有势,试证明环量的质点导数(环量加速度)满足

$$\frac{D\Gamma}{Dt} = \oint_P d\left(\frac{1}{\rho}\right)\quad\text{【待核对：原书 PDF 印作 }P\text{，见第 5 步】}$$

BP3.8.3 从涡量输运方程(B3.8.6)式出发,试推导涡通量的随体导数 $\frac{D}{Dt}\int_A \boldsymbol{\Omega}\cdot\boldsymbol{n}\,dA$ 表达式;并证明涡不生不灭。

BP3.8.4 设 N-S 方程(B3.5.6)式中迁移加速度为零,试证明涡量满足方程 $\frac{\partial\boldsymbol{\Omega}}{\partial t} = \nu\nabla^2\boldsymbol{\Omega}$ (热传导方程)。

BP3.9.1 两无限大平行平板间有定常黏性流动,设两平板的温度不同。当(1)无压强驱动,一板固定,另一板以恒速移动,形成纯剪切流;(2)两板固定,在压强驱动下的运动称为泊肃叶流;当两种状态同时存在时

BP3.9.2 有两无限大水平平行平板,两板固定,间距为 $2b$。沿两板中间平面建立坐标系 $Oxy$,$y$ 轴垂直向上,如图 BP3.9.2 所示。黏度为 $\mu$ 的不可缩完全气体在恒定压强梯度 $dp/dx$ 推动下作定常流动。设两板温度均为 $T_w$,气体热导系数为 $\kappa$,试:(1)求温度分布式;(2)求最大温度值和位置;(3)作示意图讨论结果的意义。

图 BP3.9.2

> 原书整页图（PDF 第 158 页）：
> ![整页图](pages/p158.png)

---

<!-- ===== PDF PAGE 159 ===== -->

BP3.9.3 有两无限大水平平行平板,间距为 $2b$。下板固定,上板在自身平面中以速度 $U$ 向右运动,沿两板中间平面建立坐标系 $Oxy$,$y$ 轴垂直向上,如图 BP3.9.3 所示。板间黏度为 $\mu$ 的不可缩完全气体在上板移动和恒定压强梯度 $dp/dx$ 双重推动下作定常流动(一般库埃特流动)。设上下板的温度分别为 $T_1,T_2$ ($T_2 > T_1$),气体热导系数为 $\kappa$,试:(1)求温度分布式;分析各项的物理意义;(2)画示意图。

图 BP3.9.3

> 原书整页图（PDF 第 159 页）：
> ![整页图](pages/p159.png)

---

<!-- ===== PDF PAGE 160 ===== -->

# B4 积分形式的基本方程

如前所述,微分形式的基本方程适用于逐点分析流场中的流动细节,但是在研究较大范围内的流体运动,特别是求解流体对有限区域固体边界的总体作用时,微分分析法不如积分分析法实用。例如,在保证边界条件得到满足后,

推导流体力学积分方程式仍然是从基本的物理定律出发,基本定律通常是描述流体系统的运动的。在 B2.7.2 中曾比较了系统与控制体的区别,在流体力学中积分形式的基本方程普遍采用控制体形式而不采用系统形式,

### B4.1 流体系统的随体导数

在 B2.4 节中我们曾讨论过流体质点的随体导数(又称质点导数),用空间坐标点上的物理量(欧拉坐标)对时间的导数来表示流体质点的物理量对时间的导数。在本节中将要推导系统物理量与控制体物理量(称为广延量)之间的关系,即用控制体上的广延量(欧拉坐标)对时间的导数来表示系统内的广延量对时间的导数,称为流体系统的随体导数或物质导数,当强调系统运动时又称为系统导数。

> 原书整页图（PDF 第 160 页）：
> ![整页图](pages/p160.png)

---

## 修改清单（按页编号，依据原书上册 PDF）

PDF 141：补充图 B3.7.7 说明文字、图 B3.7.8 图片链接及图题（原书上册 PDF 第 141 页）。
PDF 142：将公式 (B3.7.10) 规范为标准 LaTeX 分式；将正文散落的 OCR 错字/符号修正为连贯正文（原书上册 PDF 第 142 页）。
PDF 143：补充物理量与单位（15 m/s、5 ∼ 7 次方、50 m → 100 m、6 ∼ 8 倍、100 m、40 m/s、1 m ∼ 10 m）及图 B3.7.9 图题（原书上册 PDF 第 143 页）。
PDF 144：修正引用编号 (B3.6.3) 为 (B3.5.3)（原书上册 PDF 第 144 页，上册无 B3.6.3，为 B3.5.3）；将公式 (B3.8.1)∼(B3.8.5) 转为规范 LaTeX 并修正 OCR 错乱（原书上册 PDF 第 144 页）。
PDF 145：将公式 (B3.8.6)∼(B3.8.8) 转为规范 LaTeX；修正说明文字中误识符号 $(\boldsymbol{\Omega}\cdot\nabla)\boldsymbol{v}$ 与 $\nu\nabla^2\boldsymbol{\Omega}$（原书上册 PDF 第 145 页）。
PDF 146：补全图 BE3.8.1 图片链接；修正公式 (a)、极限与涡量表达式、方程 (b)、初边值 (c)、相似变换 (d)、偏导数项、常微分方程 (e) 与通解 (f) 的 LaTeX 表达（原书上册 PDF 第 146 页）。
PDF 147：修正边界条件推导、误差函数定义、公式 (g)、涡量扩散解 (h) 与 (i) 的 LaTeX（含负指数 $-y^2/(4\nu t)$ 与 $-\eta^2$），并补全图 B3.8.1 图片链接及图题（原书上册 PDF 第 147 页）。
PDF 148：补全“图 B3.8.1a”漏字；将 (B2.6.7)、(B3.8.9)∼(B3.8.12) 转为规范 LaTeX，修正 (B3.8.12) 积分号内负号 $-\nabla\pi - \nabla P$（原书上册 PDF 第 148 页）。
PDF 149：补全图 B3.8.2 图片链接及图题，修正正文符号与段落排版（原书上册 PDF 第 149 页）。
PDF 150：修正公式 (B3.8.13) 线积分项 $\oint_L \boldsymbol{v}\cdot d\boldsymbol{r} = \int_A (\boldsymbol{\Omega}\cdot\boldsymbol{n})dA$；规范 (B3.9.1)∼(B3.9.5) 及物理量符号 $e_s,\kappa,dQ,dW$ 的 LaTeX（原书上册 PDF 第 150 页）。
PDF 151：规范 (B3.9.6)∼(B3.9.13) 的 LaTeX，统一应力张量 $\boldsymbol{P}$ 与表面应力 $\boldsymbol{p}_n$ 符号，补全图 B3.9.1 图片链接及图题（原书上册 PDF 第 151 页）。
PDF 152：规范 (B3.9.14)∼(B3.9.17) 及例 B3.9.1 中 (a) 式与边界条件、坐标符号、题图编号（原书图印 BP3.9.2，正文为 [例 B3.9.1]）（原书上册 PDF 第 152 页）。
PDF 153：规范 (b)∼(h) 各式 LaTeX，修正 (g) 式系数 $\frac{\mu U^2}{2\kappa}\frac{y}{b}\left(1 - \frac{y}{b}\right)$（原书上册 PDF 第 153 页）。
PDF 154：修正“不列”为“下列”；规范 BP3.1.1∼BP3.4.1 各题公式、上下标与边界条件 LaTeX（原书上册 PDF 第 154 页）。
PDF 155：规范 BP3.4.2∼BP3.6.3 符号、公式与图题，补全图链接（原书上册 PDF 第 155 页）。
PDF 156：规范 BP3.7.1∼BP3.7.5 参数、公式与图题，补全图链接（原书上册 PDF 第 156 页）。
PDF 157：规范 BP3.7.6∼BP3.8.1 参数、公式与图题，补全图链接（原书上册 PDF 第 157 页）。
PDF 158：补全图 BP3.7.9、图 BP3.7.10、图 BP3.9.2 图片链接；规范 BP3.8.2∼BP3.9.2 公式与符号，并对 BP3.8.2 积分下标作原书印制存疑标注（原书上册 PDF 第 158 页）。
PDF 159：补全 B 基础篇页眉与图 BP3.9.3 图片链接，规范 BP3.9.3 参数与公式 LaTeX（原书上册 PDF 第 159 页）。
PDF 160：清理末尾多余的“原书整页图（PDF 第 159 页）”残留行，保留“原书整页图（PDF 第 160 页）”（原书上册 PDF 第 160 页）。

## QA 结论

本块共核对并解决了 QA 清单中 PDF 141–160 对应的全部 17 条公式存疑条目（同时复核了低置信度页 PDF 147）：PDF 144（1 条，(B3.8.4)）、PDF 145（1 条，(B3.8.6)）、PDF 146（3 条，例 B3.8.1 极限、相似变换 (d)、方程 (e) 求解）、PDF 147（4 条，含尾部 (h)，边界条件常数、误差函数、涡量扩散解 (h)(i)）、PDF 148（2 条，(B3.8.11)(B3.8.12)）、PDF 149（1 条，图 B3.8.2 附近 OCR 乱码，非公式，已清理并补全图题）、PDF 150（1 条，(B3.8.13)）、PDF 151（2 条，(B3.9.7) 及图 B3.9.1、(B3.9.11)）、PDF 152（2 条，(B3.9.14)(B3.9.16)）、PDF 153（2 条，例 B3.9.1 积分与边界条件、温度分布 (g)）、PDF 154（2 条，习题 BP3.1.1(4)、习题 BP3.2.1）。其中 (B3.9.14) 定稿为 $(\boldsymbol{P}\cdot\nabla)\cdot\boldsymbol{v} = -p\nabla\cdot\boldsymbol{v} + \Phi$，(B3.9.16) 定稿为 $\rho\frac{De}{Dt} = \nabla\cdot(\kappa\nabla T) - p\nabla\cdot\boldsymbol{v} + \Phi$；黏性耗散函数 (B3.9.15) 按对话交付照录，不含 $-(2/3)(\nabla\cdot\boldsymbol{v})^2$ 项。

仅剩 1 项未解决：PDF 158 习题 BP3.8.2。原书 PDF 印制积分下标为大写 P（$\oint_P d\left(\frac{1}{\rho}\right)$，非 L 亦非小写 p），正文按实印写并保留【待核对：原书 PDF 印作 P，见第 5 步】，不作猜测改写。本块（PDF 141–160）内无其他遗留未解 QA 清单条目；本块之外的其余页码及全书其余存疑条目不在本块范围内，未改动也未越界处理。

## 提取说明（合入骨架前注意）

1. 对话来源：Gemini 对话 https://gemini.google.com/app/c446e242ac5e9e4c ，账号 z8463384@gmail.com 已登录；对话内附件为骨架《流体力学第三版上册-丁祖荣.md》（12,839 行、266 个 PDF PAGE 标记）、《QA-uncertain.md》及原书上册 PDF。全文分两段交付（141–150、151–160），另有修改清单、QA 结论及最后一条核对回复（4 点核对与修正），均已按上述定稿合并。
2. 每页末尾整页图链接：对话中每页尾注为“> 原书整页图（PDF 第 N 页）:”后附整页图；本报告按骨架链接格式写作 ![整页图](pages/pNNN.png)，其中 p160.png 为最后一条核对回复代码块中明示的链接，其余各页为同一骨架格式。
3. 浏览器页面提取对少数长句显示为跨页截断，本报告按对话所显示的文字照录，未自行补写，合入前请以原书 PDF 核对这些句尾：PDF 141“(参见 C2.6.”、“但对穿行于……运输工具”、“在常温(20 ℃)下……(0.023 个”、“最早试图解释‘空化’”；PDF 142“当空化发生后,流场的动力学特性”、“这种微射流像”、“向空蚀区适量补”；PDF 143“对工程设备和建”；PDF 144“现已建立起专门的涡旋流体力学学”；PDF 148“原来涡通量或速度环量为零的将”；PDF 149“沿 L 的速度环量等于涡管强度”；PDF 150“x 方向净流出流体元的”；PDF 158 习题 BP3.9.1“当两种状态同时存在时”。其中 PDF 145 例 B3.8.1“平板沿 x 轴突然起动”在 PDF 146 开头续为“至速度 U，并保持匀速运动”，属正常跨页；PDF 160 开篇两段以逗号结尾，原文在 PDF 161 页续写，属正常跨页，本块止于 B4.1 末句。
4. PDF 152 说明：修改清单原文为“题图编号（原书图印 BP3.9.2，正文为 [例 B3.9.1]）”，对话交付的正文引用与图题均为“图 BE3.9.1”；本报告按对话交付照录，未擅自把 BE3.9.1 改为 BP3.9.2，合入时请按原书实印确认该题图编号。

## 附注（本块总述）

- 来源：Gemini 对话 https://gemini.google.com/app/c446e242ac5e9e4c（账号 z8463384@gmail.com），浏览器任务 73d16553 约 23:08 回传，分两段交付（PDF 141–150、151–160），已按对话最后一条核对回复定稿的三处修正合并。
- 内容：B3.7.4 空化与空蚀、*B3.8 涡动力学方程、*B3.9 微分形式的能量方程、习题 BP3.1.1–BP3.9.3，至 B4.1 开篇（B4.1 末句止于“当强调系统运动时又称为系统导数。”）。
- QA：本块对应 17 条全部解决（PDF 144、145、146×3、147×4 低置信度页、148×2、149、150、151×2、152×2、153×2、154×2），仅剩 PDF 158 一项未解决。
- 修改清单要点：PDF 144 引用 (B3.6.3)→(B3.5.3)；PDF 146/147 例 B3.8.1 相似变换、误差函数与涡量扩散解 (g)(h)(i) 的 LaTeX 规范；PDF 148 (B3.8.12) 积分号内负号修正；PDF 150 (B3.8.13)、PDF 151 (B3.9.7)(B3.9.11)、PDF 152 (B3.9.14)(B3.9.16)、PDF 153 (g) 式系数修正；PDF 154 “不列”→“下列”。
- PDF 152 例 B3.9.1 题图：原书图印 BP3.9.2，正文引用与图题按对话交付照录为 BE3.9.1，未擅自改图号，合入时按原书实印确认该题图编号。
- PDF 158 习题 BP3.8.2：环量导数公式右端积分下标按原书实印写为大写 P（∮_P），保留【待核对】标记，见正文。
- 定稿修正（三处已采用）：① PDF 150 与 PDF 151 之间保留骨架原有的 --- 分隔线；② PDF 151 开头已删孤立书页码“130”，正文以“传入单位体积流体的热量的质点导数……”开始；③ PDF 160 用修正版（B4.1 末句补全，止于“当强调系统运动时又称为系统导数。”，末尾只保留“原书整页图（PDF 第 160 页）”）。
