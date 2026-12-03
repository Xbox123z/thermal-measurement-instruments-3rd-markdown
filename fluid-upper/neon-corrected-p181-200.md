<!-- ===== PDF PAGE 181 ===== -->

且与管子的倾斜角 $\theta$ 无关。文丘里管中收缩和扩张段内的流动不符合缓变流条件，伯努利方程的计算截面不能选择在这两段内。在本例中，选择的 $A_1$，$A_2$ 截面之间存在急变流并不影响应用伯努利方程。

### B4.3.3 伯努利方程的水力学意义
将伯努利方程 (B4.3.3) 式和 (B4.3.11) 式变换为另一种形式
$$\frac{v^2}{2g}+z+\frac{p}{\rho g}=\text{常数}\quad(\text{沿流线})\tag{B4.3.13a}$$
$$\frac{\alpha V^2}{2g}+z+\frac{p}{\rho g}=H=\text{常数}\quad(\text{沿总流})\tag{B4.3.13b}$$
(B4.3.13a) 式表示单位重量流体的机械能沿流线守恒。(B4.3.13b) 式表示在有效截面上按单位重量计算的机械能沿总流守恒，这种形式在水力学中有特殊意义。方程的各项均具有长度量纲，通常将 $v^2/(2g)$ 或 $V^2/(2g)$ 称为速度水头，$z$ 称为位置水头，$p/(\rho g)$ 称为压强水头，后两者之和称为测压管水头，而 $H$ 则称为总水头。因此 (B4.3.13) 式可称为水头形式的伯努利方程，它表明不可压缩无黏性流体作定常流动时总水头沿流程不变。在水力学中将流道各截面上相应的水头高度连成水头线（图 B4.3.3）。例如将
$$\frac{\alpha_1 V_1^2}{2g}+z_1+\frac{p_1}{\rho g}=\frac{\alpha_2 V_2^2}{2g}+z_2+\frac{p_2}{\rho g}\quad(\text{沿总流})\tag{B4.3.14}$$
图 B4.3.3
> 原书整页图（PDF 第 181 页）：

![整页图](pages/p181.png)

---

<!-- ===== PDF PAGE 182 ===== -->

## B4 积分形式的基本方程
[例 B4.3.3] 重力式变截面管流动：水头线
图 BE4.3.3 所示一贮水箱下部连有逐渐收缩的倾斜圆管。当出水口关闭时，整个水系处于静止状态，管中各点的测压管水头保持常数：$z+p/(\rho g)=H$，总水头线就是测压管水头线，即贮水箱的水位线。当出水口开放后管内发生流动，一部分能量转化为动能。设贮水箱水位 $H$ 保持不变，管内流动保持定常状态 $\alpha=1$。在第一个直管段内平均速度为 $V_1$，测压管水头下降了 $V_1^2/(2g)$。因管径不变速度不变，测压管水头也维持不变。在收缩段，速度增大，压强降低，测压管水头迅速下降。在第二个直管段内时压强已降低至负值（表压强），此处的速度水头达最大值为 $V_2^2/(2g)$。后段管径不变，测压管水头再次维持不变。至出水口处压强为零，测压管水头即位置水头。整个管道中总水头保持不变，这是忽略黏性的结果。
图 BE4.3.3
### B4.3.4 不定常流伯努利方程
当不可压缩无黏性流体沿流线作不定常流动时，除动能、位能和压强势能外，还应包括由不定常流动产生的惯性力所作的功，因此在伯努利方程中加上不定常项，可得到伯努利方程在不定常流动中的推广形式。
将不定常流欧拉运动方程 (B4.3.2) 式沿流线从位置 (1) 到位置 (2) 积分，加上不可压缩条件后可得
$$\int_{1}^{2}\frac{\partial v}{\partial t}\,ds+\left.\left(\frac{v^2}{2}+gz+\frac{p}{\rho}\right)\right|_{1}^{2}=0$$
$$\frac{v_1^2}{2}+gz_1+\frac{p_1}{\rho}=\frac{v_2^2}{2}+gz_2+\frac{p_2}{\rho}+\int_{1}^{2}\frac{\partial v}{\partial t}\,ds\quad(\text{沿流线})\tag{B4.3.15}$$
上式中 $\int_{1}^{2}\frac{\partial v}{\partial t}\,ds$ 表示单位质量流体的不定常惯性力沿流线从位置 (1) 到位置
> 原书整页图（PDF 第 182 页）：

![整页图](pages/p182.png)

---

<!-- ===== PDF PAGE 183 ===== -->

B 基础篇
(2) 所作的功。(B4.3.15) 式还可写成一维平均流动的水头形式
$$\frac{\alpha_1 V_1^2}{2g}+z_1+\frac{p_1}{\rho g}=\frac{\alpha_2 V_2^2}{2g}+z_2+\frac{p_2}{\rho g}+\frac{1}{g}\int_{1}^{2}\frac{\partial V}{\partial t}\,dl\quad(\text{沿流束})\tag{B4.3.16}$$
上式中 $V_1$，$V_2$ 为截面 (1) 和截面 (2) 上的平均速度，$\frac{1}{g}\int_{1}^{2}\frac{\partial V}{\partial t}\,dl$ 表示单位重量流体的当地加速度引起的水头变化，积分沿流束（流管）进行。
[例 B4.3.4] U 形管内振荡流：不定常流伯努利方程
图 BE4.3.4
图 BE4.3.4 示一开口式 U 形管，管内液柱长 $l$。设初始时两支管内的液面静止，液位差为 $2h$。(1) 然后在重力作用下作振荡运动，忽略黏性力影响，按一维平均流动处理，求振荡方程。
解：取振荡的平衡位置为坐标原点 $O$，$z$ 轴垂直向上，左右液面分别记为 (1) 和 (2)。因管截面处处相等，由连续性方程速度也处处相等 $V_1(t)=V_2(t)=V(t)\tag{a}$
不定常惯性力所作的功为
$$\int_{1}^{2}\frac{\partial V}{\partial t}\,dl=\int_{1}^{2}\frac{dV}{dt}\,dl=\frac{dV}{dt}\int_{1}^{2}dl=\frac{dV}{dt}l\tag{b}$$
因 $z_1=-z_2$，$p_1=p_2=0$，在 (B4.3.16) 式中设 $\alpha_1=\alpha_2=1$，由 (B4.3.16) 式及 (a), (b) 式可得
$$\frac{dV_2}{dt}+\frac{2g}{l}z_2=0\tag{c}$$
上式表示不定常惯性力所作的功与流体位能的相互转换关系。考虑到 $V_2=dz_2/dt$，(c) 式可化为简谐振动方程
$$\frac{d^2z_2}{dt^2}+\frac{2g}{l}z_2=0\tag{d}$$
初始条件为 $t=0$ 时，$z_2=h$ 及初速度 $V_2(0)=dz_2/dt=0$。(d) 的解为
$$z_2=h\cos\left(\sqrt{\frac{2g}{l}}\,t\right)\tag{e}$$
> 原书整页图（PDF 第 183 页）：

![整页图](pages/p183.png)

---

<!-- ===== PDF PAGE 184 ===== -->

## B4 积分形式的基本方程
讨论：(e) 式表明 U 形管内的液柱在重力作用下作简谐振荡运动，振幅为 $h$；振荡频率为 $\omega=\sqrt{2g/l}$，与 $l$ 成反比；振荡周期为 $T=2\pi\sqrt{l/(2g)}$【待核对：根号】。液柱的运动与单摆相似，若设单摆的摆长为 $l$，振荡频率为 $\omega=\sqrt{g/l}$，也与 $l$ 成反比。
## B4.4 积分形式的动量方程及其应用
设流体动量的空间分布量，即单位体积流体的动量为 $\boldsymbol{\eta}=\rho\boldsymbol{v}$，由 (B4.1.2) 式流体系统的动量为 $\boldsymbol{p}_{\text{sys}}=\int_{\text{sys}}\rho\boldsymbol{v}\,d\tau$
根据牛顿第二定律，流体系统的动量方程为
$$\frac{d\boldsymbol{p}_{\text{sys}}}{dt}=\frac{d}{dt}\int_{\text{sys}}\rho\boldsymbol{v}\,d\tau=\sum\mathbf{F}\tag{B4.4.1}$$
上式中 $\sum\mathbf{F}$ 为作用在流体系统上的所有外力之合力，包括体积力和表面力。
### B4.4.1 固定的控制体
在流场中取固定不变形的控制体为 CV，控制面为 CS（图 B4.4.1）。设在 $t$ 时刻，流体系统 (sys) 运动到控制体位置上正好与控制体重合，利用输运公式 (B4.1.4) 式可得系统动量在控制体上的随体导数
$$\frac{d\boldsymbol{p}_{\text{sys}}}{dt}=\frac{D}{Dt}\int_{\text{sys}}\rho\boldsymbol{v}\,d\tau=\frac{\partial}{\partial t}\int_{CV}\rho\boldsymbol{v}\,d\tau+\int_{CS}\rho\boldsymbol{v}(\boldsymbol{v}\cdot\mathbf{n})\,dA\tag{B4.4.2}$$
此时刻作用于流体上的合外力与作用在控制体上的合外力也重合，由 (B4.4.1) 和 (B4.4.2) 式可得
$$\frac{\partial}{\partial t}\int_{CV}\rho\boldsymbol{v}\,d\tau+\int_{CS}\rho\boldsymbol{v}(\boldsymbol{v}\cdot\mathbf{n})\,dA=\sum\mathbf{F}\tag{B4.4.3}$$
(B4.4.3) 式称为对固定不变形的控制体的流体动量方程，式中的 $\boldsymbol{v}$ 均取绝对速度，$\sum\mathbf{F}$ 中体积力为重力。
当流动为定常时，(B4.4.3) 式左边第一项为零，方程简化为
$$\int_{CS}\rho\boldsymbol{v}(\boldsymbol{v}\cdot\mathbf{n})\,dA=\sum\mathbf{F}\tag{B4.4.4}$$
> 原书整页图（PDF 第 184 页）：

![整页图](pages/p184.png)

---

<!-- ===== PDF PAGE 185 ===== -->

B 基础篇
图 B4.4.1
图 B4.4.2
(B4.4.4) 式为对固定不变形的控制体的定常流动动量方程。该式表明在定常流动中作用在控制体上的合外力等于从控制面上净流出的动量流量，换句话说，根据控制面出入口的流动状况，可确定作用在控制体上的合外
### 1. 沿流管的定常流动
图 B4.4.3 示沿一维流管的定常流动，取出入口截面 $A_2$，$A_1$ 及流管侧面构成控制面。设出入口截面上的平均速度为 $V_2$，$V_1$，侧壁上没有流体进出，净流出控制面 CS 的动量流量为
$$\int_{CS}\rho\boldsymbol{v}(\boldsymbol{v}\cdot\mathbf{n})\,dA=\int_{A_2}\rho\boldsymbol{v}(\boldsymbol{v}\cdot\mathbf{n})\,dA+\int_{A_1}\rho\boldsymbol{v}(\boldsymbol{v}\cdot\mathbf{n})\,dA=\int_{A_2}\boldsymbol{v}\,d\dot m-\int_{A_1}\boldsymbol{v}\,d\dot m$$
图 B4.4.3
上式中 $d\dot m$ 为流体元质量流量的大小。在例 B2.2.2 中曾指出对速度分布不均匀的截面，将动量积分式化为平均速度的动量表达式时应加上动量修正因子 $\beta$，因此沿流管的定常流动动量积分式一般应表示为
$$\int_{CS}\rho\boldsymbol{v}(\boldsymbol{v}\cdot\mathbf{n})\,dA=\beta_2 V_2\dot m_2-\beta_1 V_1\dot m_1\tag{B4.4.5}$$
> 原书整页图（PDF 第 185 页）：

![整页图](pages/p185.png)

---

<!-- ===== PDF PAGE 186 ===== -->

## B4 积分形式的基本方程
由于对湍流分布 $\beta_1=\beta_2=1$，以后若不指明通常取 $\beta=1$。
考虑到可压缩流体一维流动的连续性方程，并用脚标 out, in 表示流出、流进 $\dot m_{\text{out}}=\dot m_{\text{in}}=\dot m\tag{B4.2.10}$
$\dot m$ 为质量流量大小，由动量方程 (B4.4.4) 式可得
$$\dot m(V_{\text{out}}-V_{\text{in}})=\sum\mathbf{F}\tag{B4.4.6}$$
上式称为沿流管的定常流动动量方程，或一维定常流动动量方程。方程表明流出流管的动量流量减去流入流管的动量流量等于作用在流管上的合外力。
### 2. 具有多个一维出入口的控制体上的定常流动
当控制面上有多个一维出入口时（即出入口截面上的物理量均取平均值，图 B4.4.4），由定常流动动量方程 (B4.4.4) 式可得
图 B4.4.4
$$\sum(\dot m_i V_i)_{\text{out}}-\sum(\dot m_i V_i)_{\text{in}}=\sum\mathbf{F}\tag{B4.4.7}$$
上式中 out 代表各出口截面，in 代表各入口截面，$\dot m_i$ 应满足连续性方程 (B4.2.12) 式。
[例 B4.4.1] 收缩喷管受力分析：关于大气压强合力
图 BE4.4.1a 所示圆锥形收缩喷管。底部直径为 $d_0=9\,\text{cm}$，顶部直径为 $d_3=3\,\text{cm}$，长为 $36\,\text{cm}$，流量为 $Q=0.02\,\text{m}^3/\text{s}$。出口端水喷入大气，忽略重力作用，试求固定喷管所需的力 $\mathbf{F}$。
解：在求解前先对应用动量方程时如何选择控制体及如何处理大气压强作讨论。正如在 B4.1.1 中指出的，控制体（面）的选择不是唯一的，本例可选择两种控制体：(1) 包含喷管和水流；(2) 仅包含喷管。
控制体 (1) 包含喷管和水流，如图 BE4.4.1b 所示，外力包括固定喷管的力 $\mathbf{F}$ 和控制面上的压强合力。除截面 $A_0$ 上绝对压强 $p=p_0(\text{表压})+p_{\text{atm}}$ 外，其余部分均为大气压强，将 $p_0$ 分离出来后，所有大气压强的作用正好相互抵
> 原书整页图（PDF 第 186 页）：

![整页图](pages/p186.png)

---

<!-- ===== PDF PAGE 187 ===== -->

B 基础篇
消为零
动画 :B4.4.1 喷管控制体
图 BE4.4.1
$$\mathbf{F}_{\text{atm}}=\int_{CS}p_{\text{atm}}\cdot d\mathbf{A}=p_{\text{atm}}\int_{CS}(-\mathbf{n})\,dA=0$$
因此合外力中只要计算表压强 $p_0$ 的合力就可以了。
控制体 (2) 仅包含喷管，如图 BE4.4.1c 所示。外力包括固定喷管的力 $\mathbf{F}$、外部大气压强合力和水流对喷管内侧壁的作用力 $\mathbf{F}_1$。将作用在侧壁上的大气压强合力 $\mathbf{F}_{\text{atm}}$ 从作用力 $\mathbf{F}_1$ 中分离出来：$\mathbf{F}_1=\mathbf{F}_{\text{atm}}+\mathbf{F}_1'$。实际上 $\mathbf{F}_{\text{atm}}$ 与外部大气压强合力相互抵消，因此对固定的喷管有 $\mathbf{F}+\mathbf{F}_1'=0$。但是要确定 $\mathbf{F}_1'$ 须再取管内水流部分为控制体 (3)，并运用动量方程求解（图 BE4.4.1d）。作用在控制体 (3) 上的外力包括喷管内壁对水流的反作用力 $-\mathbf{F}_1$ 和两端压强合力。显然在 $-\mathbf{F}_1$ 中也可将作用在侧壁上的大气压强合力 $-\mathbf{F}_{\text{atm}}$ 分离出来：$-\mathbf{F}_1=-(\mathbf{F}_{\text{atm}}+\mathbf{F}_1')$，$-\mathbf{F}_{\text{atm}}$ 与端面上的大气压强合力也相互抵消，因此只要考虑 $-\mathbf{F}_1'$ 和表压强 $p_0$ 合力。
$-\mathbf{F}_1'$ 与控制体 (2) 上的 $\mathbf{F}_1'$ 大小相等，方向相反。可见，以上两种情况中，均不必考虑大气压强的作用，控制面上的压强只要用表压强即可，此结论可推广到任意形状的封闭控制面上。
将控制体 (1) 与 (2) 相比，在控制体 (1) 中 $\mathbf{F}_1'$ 是作为内力出现的，在水流与喷管内壁之间形成大小相等、方向相反的一对力，在合外力中并不出现，因此用控制体 (1) 形式更为简洁。
现按控制体 (1) 的形式求解本例。沿喷管轴向按一维平均流动处理，忽略重力，在出入口截面 $A_0$ 和 $A_3$ 上运用连续性方程 (B4.2.7) 式 $Q=V_0A_0=V_3A_3$，
> 原书整页图（PDF 第 187 页）：

![整页图](pages/p187.png)

---

<!-- ===== PDF PAGE 188 ===== -->

## B4 积分形式的基本方程
可得 $V_0=3.144\,\text{m/s}$，$V_3=28.294\,\text{m/s}$，再运用伯努利方程 (B4.3.12) 式，取 $\alpha_1=\alpha_2=1$，有
$$\frac{V_0^2}{2}+\frac{p_0}{\rho}=\frac{V_3^2}{2}+\frac{p_3}{\rho}$$
因 $p_3=0$
$$p_0=\frac12\rho(V_3^2-V_0^2)=\frac12(10^3\,\text{kg/m}^3)[(28.294\,\text{m/s})^2-(3.144\,\text{m/s})^2]=395332.85\,\text{Pa}$$
由动量方程 (B4.4.6) 式及 $\dot m=\rho Q$，可得
$$\rho Q(V_3-V_0)=-F+p_0A_0-p_3A_3$$
$$F=p_0A_0-\rho Q(V_3-V_0)=(395332.85\,\text{N/m}^2)(0.00636\,\text{m}^2)-(10^3\,\text{kg/m}^3)(0.02\,\text{m}^3/\text{s})(28.294\,\text{m/s}-3.144\,\text{m/s})=2514.3\,\text{N}-503\,\text{N}=2011.3\,\text{N}$$
$\mathbf{F}$ 的方向如图示。
[例 B4.4.1A] 主动脉弓流动：有多个一维出入口的动量方程
图 BE4.4.1A
图 BE4.4.1A 为人主动脉弓示意图，其几何尺寸、流动数据及所取控制体 CV 均与例 B4.2.1 相同，设血液的密度为 $\rho=1055\,\text{kg/m}^3$，试求从控制体净流出的动量流量 $\Delta(\dot m\mathbf{V})$。
解：这是一个在控制体（面）上有多个一维出入口的定常流动问题，建立坐标系 $Oxy$ 如图所示，从控制体净流出的动量流量可按 (B4.4.7) 式左边计算
$$\Delta(\dot m V_i)_{\text{out}}=\sum(\dot m_i V_i)_{\text{out}}-\sum(\dot m_i V_i)_{\text{in}}=(\dot m_2V_2+\dot m_3V_3+\dot m_4V_4+\dot m_5V_5)-\dot m_1V_1$$
因 $\dot m_i=\rho Q_i$，且已知 $\rho Q_1=(1055\,\text{kg/m}^3)(6\times10^{-3}\,\text{m}^3)/(60\,\text{s})=0.1055\,\text{kg/s}$
$$\Delta(\dot m\mathbf{V})=\rho(Q_2\mathbf{V}_2+Q_3\mathbf{V}_3+Q_4\mathbf{V}_4+Q_5\mathbf{V}_5)-\rho Q_1\mathbf{V}_1=\rho Q_1(0.11\mathbf{V}_2+0.07\mathbf{V}_3+0.04\mathbf{V}_4+0.78\mathbf{V}_5-\mathbf{V}_1)$$
净流出控制体的动量流量的 $x$，$y$ 坐标分量为
$$\Delta(\dot m\mathbf{V})_x=\rho Q_1(-0.11V_2\sin16^\circ+0.07V_3\sin6^\circ+0.04V_4\sin23^\circ)$$
> 原书整页图（PDF 第 188 页）：

![整页图](pages/p188.png)

---

<!-- ===== PDF PAGE 189 ===== -->

B 基础篇
$$\Delta(\dot m\mathbf{V})_x=(0.1055\,\text{kg/s})[-0.11(0.116\,\text{m/s})(0.2756)+0.07(0.182\,\text{m/s})(0.1045)+0.04(0.08\,\text{m/s})(0.3907)]=-1\times10^{-4}\,\text{N}$$
$$\Delta(\dot m\mathbf{V})_y=\rho Q_1(0.11V_2\cos16^\circ+0.07V_3\cos6^\circ+0.04V_4\cos23^\circ-0.78V_5-V_1)=(0.1055\,\text{kg/s})[0.11(0.116\,\text{m/s})(0.9613)+0.07(0.182\,\text{m/s})(0.9945)+0.04(0.08\,\text{m/s})(0.9205)-0.78(0.248\,\text{m/s})-(0.204\,\text{m/s})]=-0.039\,\text{N}$$
讨论：计算结果表明，从控制体净流出的动量流量很小，这说明血流对主动脉弓壁的冲击力很小。事实上由于心脏的搏动，血液从主动脉弓净流出的动量流量是脉动的，本例算的是平均值。
[例 B4.4.1B] 弯曲喷管受力分析：压强合力的影响
图 BE4.4.1B
设例 B4.4.1 中固定的收缩管的前半部向下弯曲，偏转角为 $\theta$（图 BE4.4.1B），其他条件均保持不变，即 $A_0=0.00636\,\text{m}^2$，$Q=0.02\,\text{m}^3/\text{s}$，$p_0=395333\,\text{Pa}$，$V_0=3.14\,\text{m/s}$，$V_3=28.29\,\text{m/s}$。试：(1) 求水流对喷管的作用力 $\mathbf{F}$ 的表达式；(2) 若 $\theta=30^\circ$，求水流对喷管的作用力。
解：(1) 建立图示坐标系 $Oxy$ 和包围喷管内流体的控制体 CV 如图示。若设所求的 $\mathbf{F}$ 如图示，则控制体所受合外力为 $-\mathbf{F}$。由一维定常流动动量方程 (B4.4.6) 式
$$\dot m(\mathbf{V}_3-\mathbf{V}_0)=p_0A_0\mathbf{i}-\mathbf{F}$$
式中 $\dot m=\rho Q$，$\mathbf{i}$ 为 $x$ 方向单位矢量，$\mathbf{F}$ 的表达式为
$$\mathbf{F}=p_0A_0\mathbf{i}-\rho Q(\mathbf{V}_3-\mathbf{V}_0)$$
(2) 设 $\theta=30^\circ$，$\mathbf{F}$ 在 $x$，$y$ 方向的分量式为
$$F_x=p_0A_0-\rho Q(V_3\cos\theta-V_0)=(395333\,\text{N/m}^2)(0.00636\,\text{m}^2)-(10^3\,\text{kg/m}^3)(0.02\,\text{m}^3/\text{s})[(28.29\,\text{m/s})\cos30^\circ-(3.14\,\text{m/s})]$$
> 原书整页图（PDF 第 189 页）：

![整页图](pages/p189.png)

---

<!-- ===== PDF PAGE 190 ===== -->

## B4 积分形式的基本方程
$$=(2514.3\,\text{N})-(427.22\,\text{N})=2087.1\,\text{N}$$
$$F_y=-\rho Q(-V_3\sin\theta)=\rho QV_3\sin\theta=(10^3\,\text{kg/m}^3)(0.02\,\text{m}^3/\text{s})(28.29\,\text{m/s})\sin30^\circ=282.9\,\text{N}$$
讨论：(1) 本例说明除了在例 B4.4.1 中两种取控制体的方式外，还可以取仅包含流体的控制体，这样可以暴露流体作用在喷管上的力 $\mathbf{F}$。实际上，欲求固定喷管的力，即为与 $\mathbf{F}$ 大小相等，方向相反。(2) 从计算结果来看，喷管受力中压强合力占主要成分，流体加速造成的动量变化引起的力只占次要成分。当 $\theta$ 角改变时，压强合力保持不变，仅动量变化引起力的改变，且占的比例始终很小。如在 $F_x$ 中动量变化占的比例在 $\theta=83.62^\circ$ 时为零，在 $\theta=180^\circ$ 时为最大值，占 25%。
[例 B4.4.1C] 自由射流冲击固定导流片：偏转角的影响
图 BE4.4.1C
一股由喷管流出的自由射流，沿水平方向冲入固定导流片水平入口，如图 BE4.4.1C 所示。水流截面面积 $A=40\,\text{cm}^2$，速度 $V_1=45\,\text{m/s}$。设水流沿导流片偏转一角度 $\theta$ 后流出，忽略质量力和摩擦力，试求射流对固定导流片的作用力 $\mathbf{F}$ 与 $\theta$ 角的关系。
解：建立坐标系 $Oxy$，取控制体 CV 为沿导流片内壁面上的区域，如图所示。射流按一维流动处理，设出口速度为 $V_2$，由伯努利方程可得
$$\frac{V_1^2}{2}+\frac{p_1}{\rho}=\frac{V_2^2}{2}+\frac{p_2}{\rho}$$
因 $p_1=p_2=0$，故 $V_1=V_2=V$。由不可压缩条件可得 $A_1=A_2=A$。质量流量为 $\dot m=\dot m_1=\dot m_2=\rho Q=\rho VA=(10^3\,\text{kg/m}^3)(45\,\text{m/s})(40\times10^{-4}\,\text{m}^2)=180\,\text{kg/s}$
设 $\mathbf{F}$ 如图所示，控制体所受的合外力为 $-\mathbf{F}$，由动量方程 (B4.4.6) 式可得
$$\dot m(\mathbf{V}_2-\mathbf{V}_1)=-\mathbf{F}$$
> 原书整页图（PDF 第 190 页）：

![整页图](pages/p190.png)

---

<!-- ===== PDF PAGE 191 ===== -->

B 基础篇
$$\mathbf{F}=\rho VA(\mathbf{V}_1-\mathbf{V}_2)$$
$$F_x=\rho VA(V-V\cos\theta)=\rho V^2A(1-\cos\theta)=(180\,\text{kg/s})(45\,\text{m/s})(1-\cos\theta)=8100(1-\cos\theta)\,\text{N}$$
$$F_y=\rho VAV\sin\theta=\rho V^2A\sin\theta=8100\sin\theta\,\text{N}$$
$$F=\sqrt{F_x^2+F_y^2}=8100\sqrt{2(1-\cos\theta)}\,\text{N}\tag{a}$$
$$\alpha=\arctan(F_y/F_x)=\arctan[\sin\theta/(1-\cos\theta)]\tag{b}$$
讨论：本例中水流对导流片的作用力完全由出入口的动量变化决定。作用力大小和方向由 (a), (b) 式决定。随着 $\theta$ 角的增大，力 $\mathbf{F}$ 逐渐增大，方向从 $y$ 轴负向 ($\theta=0$) 逐渐转到 $x$ 轴正向 ($\theta=180^\circ$)。
[例 B4.4.1D] 圆管入口段受力分析：速度分布的影响
图 BE4.4.1D
一股速度为 $U$ 的黏性流体均流，在压强 $p_0$ 的作用下流入半径为 $R$ 的圆管内，由于壁面不滑移条件，随着流动的深入，圆管截面上速度分布不断变化（参见 C3.2）。在 $rx$ 坐标系中设轴向为 $x$，在圆管入口 $x=0$ 处，$u=U$，$p=p_0$；在 $x=L$ 处速度分布发展为不再变化的抛物线形（图 BE4.4.1D）
$$u=2U\left(1-\frac{r^2}{R^2}\right)$$
截面平均压强为 $p_L$。设管壁上的黏性切应力为 $\tau(x)$，试求圆管入口段 $(0,L)$ 上的压强损失系数 $C_p$ 表达式，$C_p$ 定义为
$$C_p=\frac{p_0-p_L}{\frac12\rho U^2}$$
解：取图示控制面 CS，运用定常流动动量方程 (B4.4.6) 式
$$\int_{CS}\rho\boldsymbol{v}(\boldsymbol{v}\cdot\mathbf{n})\,dA=\sum\mathbf{F}\tag{a}$$
管壁上速度为零，由于入口和出口端面上速度分布不同引起动量变化，外力包括两端的压差力和壁面上的黏性切应力合力，因此动量方程可表示为
> 原书整页图（PDF 第 191 页）：

![整页图](pages/p191.png)

---

<!-- ===== PDF PAGE 192 ===== -->

## B4 积分形式的基本方程
$$\int_{A_0+A_L}\rho\boldsymbol{v}(\boldsymbol{v}\cdot\mathbf{n})\,dA=[(p_0-p_L)\pi R^2-\int_{0}^{L}\tau\,2\pi R\,dx]\,\mathbf{i}\tag{b}$$
$$\int_{0}^{R}\rho(u^2-U^2)2\pi r\,dr=(p_0-p_L)\pi R^2-\tau_L2\pi RL-\int_{0}^{L}(\tau-\tau_L)2\pi R\,dx$$
上式中 $\tau_L$ 为 $x=L$ 处的切应力。将 (b) 式两边同除 $\frac12\rho U^2\pi R^2$，并整理为压强损失系数的表达式
$$C_p=\frac{p_0-p_L}{\frac12\rho U^2}=\frac{\tau_L}{\frac12\rho U^2}\frac{2L}{R}+\frac{4}{R^2}\int_{0}^{R}\left[\left(\frac{u}{U}\right)^2-1\right]r\,dr+\frac{4}{R}\int_{0}^{L}\frac{\tau-\tau_L}{\rho U^2}\,dx\tag{c}$$
在 $x=L$ 处速度为抛物线分布
$$\tau_L=-\mu\left.\frac{du}{dr}\right|_{r=R}=\frac{4\mu U}{R}\tag{d}$$
(c) 式右边第一项为
$$\frac{\tau_L}{\frac12\rho U^2}\frac{2L}{R}=\frac{8\mu}{\rho UR}\frac{2L}{R}=\frac{64\mu}{\rho Ud}\frac{L}{d}=\frac{64}{Re_d}\frac{L}{d}\tag{e}$$
(c) 式右边第二项为
$$\frac{4}{R^2}\int_{0}^{R}\left[\left(\frac{u}{U}\right)^2-1\right]r\,dr=\frac{4}{R^2}\int_{0}^{R}\left\{\left[2\left(1-\frac{r^2}{R^2}\right)\right]^2-1\right\}r\,dr=\frac23\tag{f}$$
(c) 式右边第三项可用数值积分法算得为 0.643。将以上结果代入 (c) 式整理得
$$C_p=\frac{64}{Re_d}\frac{L}{d}+1.31,\quad Re_d=\frac{\rho Ud}{\mu}\tag{g}$$
讨论：设 $x=L$ 处为任意速度分布 $u(r)$，(c) 式总可表为
$$C_p=\frac{p_0-p_L}{\frac12\rho U^2}=\lambda\frac{L}{d}+K\tag{h}$$
上式中 $\lambda L/d$ 为 $x\ge L$ 段中的压强损失，其中 $\lambda$ 称为沿程损失系数，对抛物线速度分布 $\lambda=64/Re_d$。$K$ 为入口段中附加的压强损失。
> 原书整页图（PDF 第 192 页）：

![整页图](pages/p192.png)

---

<!-- ===== PDF PAGE 193 ===== -->

B 基础篇
### B4.4.2 运动的控制体
当控制体作匀速运动时，固结于控制体上的坐标系仍是惯性系。令 $\boldsymbol{\eta}=\rho\boldsymbol{v}_r$，$\boldsymbol{v}_r$ 为运动坐标系中的相对速度。由动量定律和输运公式可得
$$\frac{\partial}{\partial t}\int_{CV}\rho\boldsymbol{v}_r\,d\tau+\int_{CS}\rho\boldsymbol{v}_r(\boldsymbol{v}_r\cdot\mathbf{n})\,dA=\sum\mathbf{F}\tag{B4.4.8}$$
上式为匀速运动控制体的流体动量方程，式中 $\boldsymbol{v}_r$ 为相对速度，$\sum\mathbf{F}$ 为作用在控制体上的合外力。
当流动为定常时，
$$\int_{CS}\rho\boldsymbol{v}_r(\boldsymbol{v}_r\cdot\mathbf{n})\,dA=\sum\mathbf{F}\tag{B4.4.9}$$
对具有多个一维出入口的控制体中的定常流动（图 B4.4.5），
图 B4.4.5
$$\sum(\dot m_r\boldsymbol{v}_r)_{\text{out}}-\sum(\dot m_r\boldsymbol{v}_r)_{\text{in}}=\sum\mathbf{F}\tag{B4.4.10}$$
式中 $\dot m_r$ 为运动坐标系中的质量流量。
[例 B4.4.2] 自由射流冲击运动导流片：相对运动的影响
动画 :B4.4.2 运动导流片
已知：一车厢以 $U=15\,\text{m/s}$ 的速度作直线匀速运动，一股由固定喷管流出的自由射流沿车厢前进方向冲入固结于车厢上的导流片，如图 BE4.4.2 所示。水流截面面积 $A=40\,\text{cm}^2$，速度 $V=45\,\text{m/s}$，水流沿导流片偏转一角度 $\theta$ 后流出，忽略质量力和黏性影响。
> 原书整页图（PDF 第 193 页）：

![整页图](pages/p193.png)

---

<!-- ===== PDF PAGE 194 ===== -->

## B4 积分形式的基本方程
求：射流对运动导流片的冲击力 $\mathbf{F}$ 与 $\theta$ 的关系。
解：取固结于车厢的运动控制体和运动坐标系如图示，冲击力 $\mathbf{F}$ 如图所示。
按一维流动处理，在坐标系中入口和出口的速度分别为 $\mathbf{V}_{r1}$，$\mathbf{V}_{r2}$。由伯努利方程：
$$\frac{V_{r1}^2}{2}+\frac{p_1}{\rho}=\frac{V_{r2}^2}{2}+\frac{p_2}{\rho}$$
因 $p_1=p_2=0$，故 $V_{r1}=V_{r2}=V_r=V-U=(45-15)\,\text{m/s}=30\,\text{m/s}$，由连续性条件 $A_1=A_2=A$，质量流量为 $\dot m_r=\dot m_{r1}=\dot m_{r2}=\rho Q_r=\rho V_rA=(1000\,\text{kg/m}^3)(30\,\text{m/s})(40\times10^{-4}\,\text{m}^2)=120\,\text{kg/s}$
作用在控制体上的外力为 $-\mathbf{F}$，由动量方程 (B4.4.9) 式
$$\dot m_r(\mathbf{V}_{r2}-\mathbf{V}_{r1})=-\mathbf{F}\quad\text{或}\quad\mathbf{F}=\rho V_rA(\mathbf{V}_{r1}-\mathbf{V}_{r2})$$
$$F_x=\rho V_rA(V_r-V_r\cos\theta)=\rho V_r^2A(1-\cos\theta)=(120\,\text{kg/s})(30\,\text{m/s})(1-\cos\theta)=3600(1-\cos\theta)\,\text{N}$$
$$F_y=\rho V_rAV_r\sin\theta=\rho V_r^2A\sin\theta=3600\sin\theta\,\text{N}$$
$$\alpha=\arctan(F_y/F_x)=\arctan[\sin\theta/(1-\cos\theta)]$$
讨论：计算结果表明与例 B4.4.1C 相比，除了冲击力减小外，其余结果相似，相当于用绝对速度 $V=30\,\text{m/s}$ 的水流冲击固定导流片情况一样。
## B4.5 积分形式的动量矩方程
根据牛顿第二定律推导的积分形式动量方程适用于流体的直线或一般曲线运动，当流体绕定轴旋转时采用动量矩形式更为方便。将流体系统的动量和作用力对转轴取矩可得到关于系统的动量矩方程，再用输运公式将其转化为关于
设流体动量矩的空间分布量，即单位体积流体元对坐标原点的动量矩为 $\boldsymbol{\eta}=\rho(\mathbf{r}\times\boldsymbol{v})$，$\mathbf{r}$ 为从原点到流体元的径矢，$\boldsymbol{v}$ 为流体元的速度。由 (B4.1.2) 式流体系统的动量矩 $\mathbf{L}_{\text{sys}}$ 为
$$\mathbf{L}_{\text{sys}}=\int_{\text{sys}}\rho(\mathbf{r}\times\boldsymbol{v})\,d\tau$$
> 原书整页图（PDF 第 194 页）：

![整页图](pages/p194.png)

---

<!-- ===== PDF PAGE 195 ===== -->

B 基础篇
根据动量矩定律，流体系统的动量矩方程为
$$\frac{d\mathbf{L}_{\text{sys}}}{dt}=\frac{d}{dt}\int_{\text{sys}}\rho(\mathbf{r}\times\boldsymbol{v})\,d\tau=\sum\mathbf{M}\tag{B4.5.1}$$
上式中 $\sum\mathbf{M}$ 为作用在流体系统上的合力矩。
### B4.5.1 固定的控制体
设在某时刻，流体系统与固定不变形的控制体 CV 重合（图 B4.5.1），利用输运公式 (B4.1.4) 可得系统动量矩对控制体的随体导数
$$\frac{d\mathbf{L}_{\text{sys}}}{dt}=\frac{D}{Dt}\int_{\text{sys}}\rho(\mathbf{r}\times\boldsymbol{v})\,d\tau=\frac{\partial}{\partial t}\int_{CV}\rho(\mathbf{r}\times\boldsymbol{v})\,d\tau+\int_{CS}\rho(\mathbf{r}\times\boldsymbol{v})(\boldsymbol{v}\cdot\mathbf{n})\,dA\tag{B4.5.2}$$
图 B4.5.1
图 B4.5.2
设此时刻作用在系统上的合外力矩与作用在控制体上的合外力矩也重合，由 (B4.5.1) 和 (B4.5.2) 式可得
$$\frac{\partial}{\partial t}\int_{CV}\rho(\mathbf{r}\times\boldsymbol{v})\,d\tau+\int_{CS}\rho(\mathbf{r}\times\boldsymbol{v})(\boldsymbol{v}\cdot\mathbf{n})\,dA=\sum\mathbf{M}\tag{B4.5.3a}$$
上式为对固定不变形的控制体的流体动量矩方程。式中所有速度矢量均取绝对速度，合外力矩 $\sum\mathbf{M}$ 包括重力和表面力对坐标原点的力矩 $\sum(\mathbf{r}\times\mathbf{F})$。
### 1. 定常流动动量矩方程
定常流动时，动量矩随体导数中的当地项为零，只有迁移项。动量矩方程为
$$\int_{CS}\rho(\mathbf{r}\times\boldsymbol{v})(\boldsymbol{v}\cdot\mathbf{n})\,dA=\sum\mathbf{M}\tag{B4.5.3b}$$
### 2. 定轴旋转流场的动量矩方程
当流体绕一固定轴旋转时常将由转轴产生的力矩 $T_s$ 单独列出，称为轴矩，即 $\sum\mathbf{M}=\sum(\mathbf{r}\times\mathbf{F})+T_s$ 将动量矩方程 (B4.5.3) 式应用于定轴旋转的流体机械时，在一般情况下，流体的重力和表面力（黏性切应力）对转轴的
> 原书整页图（PDF 第 195 页）：

![整页图](pages/p195.png)

---

<!-- ===== PDF PAGE 196 ===== -->

## B4 积分形式的基本方程
力矩与轴矩相比可以忽略不计，而且在正常运行时流动可视为定常的，因此 (B4.5.3)
$$\int_{CS}\rho(\mathbf{r}\times\boldsymbol{v})(\boldsymbol{v}\cdot\mathbf{n})\,dA=T_s\tag{B4.5.4}$$
上式称为定轴匀速旋转流场的动量矩方程，常用于涡轮机械。
### 3. 欧拉涡轮机方程
图 B4.5.2 为涡轮机转子示意图。转子绕 $z$ 轴（指向纸面内）以角速度 $\omega$（顺时针）旋转。转子的内半径为 $r_1$，牵连速度为 $U_1=r_1\omega$。流体以均匀分布的绝对速度 $V_1$ 沿转子内圆周线流入，面积元上的质流量为 $\rho(\boldsymbol{v}_1\cdot\mathbf{n})\,dA=d\dot m$，单位质量流体对轴心的动量矩为 $\mathbf{r}_1\times\mathbf{V}_1=r_1V_{\theta1}\mathbf{k}$，$V_{\theta1}$ 代表内圆切向速度分量，$\mathbf{k}$ 为 $z$ 轴的坐标矢量。转子的外半径为 $r_2$，牵连速度为 $U_2=r_2\omega$，流体以均匀分布的绝对速度 $V_2$ 沿转子外圆周线流出，面积元上的质流量为 $\rho(\boldsymbol{v}_2\cdot\mathbf{n})\,dA=d\dot m$，单位质量流体对轴心的动量矩为 $\mathbf{r}_2\times\mathbf{V}_2=r_2V_{\theta2}\mathbf{k}$，$V_{\theta2}$ 代表外圆切向速度分量。
设轴矩为 $T_s\mathbf{k}$，由 (B4.5.4) 式，在 $\mathbf{k}$ 方向的投影式为
$$T_s=(r_2V_{\theta2}-r_1V_{\theta1})\dot m\tag{B4.5.5}$$
上式称为欧拉涡轮机方程，适用于各类流体机械。式中 $V_\theta$ 为流体绝对速度的切向分量，当与转子线速度 $U$ 方向相同时取正，否则取负。对于吸收功的机械（泵类）$T_s>0$，对于输出功的机械（涡轮机类）$T_s<0$。定义轴功率为 $\dot W_s=T_s\omega$，由 (B4.5.5) 式可得轴功率表达式为
$$\dot W_s=\omega(r_2V_{\theta2}-r_1V_{\theta1})\dot m\tag{B4.5.6}$$
考虑到 $U=r\omega$，上式又可表为
$$\dot W_s=(U_2V_{\theta2}-U_1V_{\theta1})\dot m\tag{B4.5.7}$$
上式中 $U$ 为流体的牵连速度。
[例 B4.5.1] 混流式离心泵：固定控制体动量矩方程
一小型混流离心泵（轴向进水，径向出水）如图 BE4.5.1 所示。入口直径 $d_1=30\,\text{mm}$，出口直径 $d_2=100\,\text{mm}$，叶轮宽 $b=10\,\text{mm}$。叶轮转速为 $n=4000\,\text{r/min}$，出流径向速度为 $V_{n2}=3\,\text{m/s}$。试求：(1) 输入叶轮的轴矩 $T_s$；(2) 输入轴功率 $\dot W_s$。
解：取包围整个叶轮的固定控制体如图中虚线所示，忽略体积力和表面力。设流动是定常的，由连续性方程可得
> 原书整页图（PDF 第 196 页）：

![整页图](pages/p196.png)

---

<!-- ===== PDF PAGE 197 ===== -->

B 基础篇
图 BE4.5.1
$$\dot m_1=\dot m_2=\rho\pi d_2bV_{n2}=(10^3\,\text{kg/m}^3)\pi(0.1\,\text{m})(0.01\,\text{m})(3\,\text{m/s})=9.425\,\text{kg/s}$$
叶轮旋转角速度为 $\omega=2\pi n/60=2\pi(4000\,\text{r/min})/(60\,\text{s/min})=418.88\,\text{rad/s}$
流体的出口切向速度为 $V_{\theta2}=\omega R_2=\omega d_2/2=(418.88\times0.1/2)\,\text{m/s}=20.94\,\text{m/s}$
因入口为轴向流动，$V_{\theta1}=0$，由欧拉涡轮机方程 (B4.5.5) 式，轴矩为
$$T_s=(r_2V_{\theta2}-r_1V_{\theta1})\dot m=\frac{d_2}{2}V_{\theta2}\dot m=(0.1/2\,\text{m})(20.94\,\text{m/s})(9.425\,\text{kg/s})=9.86\,\text{N}\cdot\text{m}$$
由方程 (B4.5.6) 式，输入功率为
$$\dot W_s=\omega(r_2V_{\theta2}-r_1V_{\theta1})\dot m=\omega T_s=(418.88\,\text{rad/s})(9.86\,\text{N}\cdot\text{m})=4.13\,\text{kW}$$
对具有有限个一维出入口的定轴旋转机械定常流动，(B4.5.4) 式可简化为
$$\sum(\pm rV_\theta)_{\text{out}}\dot m_{\text{out}}-\sum(\pm rV_\theta)_{\text{in}}\dot m_{\text{in}}=T_s\tag{B4.5.8}$$
上式中下标 out 代表出口，in 代表入口；$V_\theta$ 为出入口绝对速度的切向分量大小；$\pm$ 号由 $(\mathbf{r}\times\boldsymbol{v})$ 在圆周切向投影方向决定，可由绝对速度与叶片速度 $U$ 的方向决定，当两者同方向时取 $+$，异向时取 $-$。轴功率
$$\dot W_s=\sum(\pm\omega rV_\theta)_{\text{out}}\dot m_{\text{out}}-\sum(\pm\omega rV_\theta)_{\text{in}}\dot m_{\text{in}}=\sum(UV_\theta)_{\text{out}}\dot m_{\text{out}}-\sum(UV_\theta)_{\text{in}}\dot m_{\text{in}}\tag{B4.5.9}$$
[例 B4.5.1A] 洒水器：有多个一维出入口的动量矩方程
图 BE4.5.1Aa 示带斜出口的洒水器示意图（与例 B4.2.2 相同）。两臂长均为 $R=0.15\,\text{m}$，喷水管截面面积 $A=40\,\text{mm}^2$，喷口倾斜角（喷口轴线与圆周切线夹角）$\theta=30^\circ$。水从中心轴底部流入，总流量 $Q=1200\,\text{mL/s}$，不计管内
> 原书整页图（PDF 第 197 页）：

![整页图](pages/p197.png)

---

<!-- ===== PDF PAGE 198 ===== -->

## B4 积分形式的基本方程
流动阻力，流量均分至每个喷管，试求：
图 BE4.5.1A
(1) 若没有机械摩擦轴矩 ($T_s=0$) 时，洒水器的旋转角速度 $\omega$；(2) 当实际转速达 $400\,\text{r/min}$ 时的轴矩 $T_s$ 和轴功率 $\dot W_s$。
解：取包含整个洒水器的扁圆柱形固定控制体 CV 如图中虚线所示，厚度大于喷管直径。喷管在控制体内转动时，虽然喷口的位置和流动方向是不定常的，周期性变化的，但每转一周的平均值不变，因此从整个控制体平均的 $(\mathbf{r}\times\boldsymbol{v})\rho\,d\tau=-dL\,\mathbf{k}$ 式中 $\mathbf{k}$ 为洒水器旋转角速度矢量方向的单位矢量。当洒水器匀速旋转时喷口圆周 ($r=R$) 的动量矩元 $dL$ 为常数，因此对轴心的动量矩当地变化率为零，即
$$\frac{\partial}{\partial t}\int_{CV}\rho(\mathbf{r}\times\boldsymbol{v})\,d\tau=0$$
虽然喷口的绝对位置随时间变化，但当匀速旋转时，不同位置上的动量矩流量在方程 (B4.5.3) 式中迁移项中的作用是相同的，因此仍然可把本例作为具有两个一维出口的定常流动处理。
设喷口流体的绝对速度为 $\mathbf{V}$，牵连速度为 $\mathbf{U}$ 及相对速度为 $\mathbf{V}_r$，三者关系如图 BE4.5.1Aa 示。流体绝对速度切向分量为
$$V_\theta=U-V_r\cos\theta\tag{a}$$
牵连速度为 $U=\omega R$；相对速度由连续性方程决定（见例 B4.2.2）
$$V_r=V_{r1}=V_{r2}=\frac{Q}{2A}=15\,\text{m/s}$$
> 原书整页图（PDF 第 198 页）：

![整页图](pages/p198.png)

---

<!-- ===== PDF PAGE 199 ===== -->

B 基础篇
每根管内的质量流量为 $\dot m_1=\dot m_2=\frac12\rho Q=0.5(10^3\,\text{kg/m}^3)(1200\times10^{-6}\,\text{m}^3/\text{s})=0.6\,\text{kg/s}$
(1) 设 $T_s=0$，因入口处 $V_{\theta1}=0$，由多个出入口动量矩方程 (B4.5.8) 式及 (a) 式得
$$\sum(rV_\theta)_{\text{out}}\dot m_{\text{out}}=2R(U-V_r\cos\theta)\dot m_1=0$$
或 $U-V_r\cos\theta=\omega R-V_r\cos\theta=0$
$$\omega=\frac{V_r}{R}\cos\theta=\frac{15\,\text{m/s}}{0.15\,\text{m}}\cos30^\circ=86.6\,\text{rad/s}$$
讨论：计算结果表明，即使无摩擦轴矩时，洒水器的转速仍是有限值，且与喷管内相对速度成正比，与臂长成反比。角速度与喷口偏转角的关系如图 BE4.5.1Ab 所示。当 $\theta=90^\circ$ 时，$\omega=0$（无力矩）；当 $\theta=0$（直弯喷口）时，$\omega$ 最大，本例中 $\omega_{\max}=V_r/R=\frac{15\,\text{m/s}}{0.15\,\text{m}}=100\,\text{rad/s}$
(2) 当 $n=400\,\text{r/min}$ 时 $\omega=(400\,\text{min}^{-1})(2\pi\,\text{rad})/(60\,\text{s/min})=41.89\,\text{rad/s}$ 由 (B4.5.8) 式
$$T_s=\sum(rV_\theta)_{\text{out}}\dot m_{\text{out}}=R(\omega R-V_r\cos\theta)\rho Q=(0.15\,\text{m})[(41.89\,\text{s}^{-1})(0.15\,\text{m})-(15\,\text{m/s})\cos30^\circ](1.2\,\text{kg/s})=-1.21\,\text{N}\cdot\text{m}$$
上式中负号表示 $T_s$ 方向与 $\omega$ 方向相反。按轴功率的定义 $\dot W_s=T_s\omega=-(1.21\,\text{N}\cdot\text{m})(41.89\,\text{rad/s})=-50.7\,\text{W}$
### B4.5.2 旋转的控制体
对以非匀角速度旋转或出入口流动不能简化为一维定常流动的旋转流场，在固定的坐标系内（惯性坐标系）对边界条件的描述及流动的分析均相当复杂，而采用与转子一起旋转的控制体则较为简便，但必须考虑旋转坐标系的惯性
$$\frac{\partial}{\partial t}\int_{CV}\rho(\mathbf{r}\times\boldsymbol{v}_r)\,d\tau+\int_{CS}\rho(\mathbf{r}\times\boldsymbol{v}_r)(\boldsymbol{v}_r\cdot\mathbf{n})\,dA=\sum(\mathbf{r}\times\mathbf{F})+T_s-\int_{CV}\rho\,\mathbf{r}\times[\boldsymbol{\omega}\times(\boldsymbol{\omega}\times\mathbf{r})+2(\boldsymbol{\omega}\times\boldsymbol{v}_r)+\dot{\boldsymbol{\omega}}\times\mathbf{r}]\,d\tau\tag{B4.5.10}$$
> 原书整页图（PDF 第 199 页）：

![整页图](pages/p199.png)

---

<!-- ===== PDF PAGE 200 ===== -->

## B4 积分形式的基本方程
上式同样适用于以匀角速度旋转的定常流动，若忽略重力和表面力力矩，上式可简化为
$$\int_{CS}\rho(\mathbf{r}\times\boldsymbol{v}_r)(\boldsymbol{v}_r\cdot\mathbf{n})\,dA=T_s-\int_{CV}\rho\,\mathbf{r}\times[\boldsymbol{\omega}\times(\boldsymbol{\omega}\times\mathbf{r})+2(\boldsymbol{\omega}\times\boldsymbol{v}_r)]\,d\tau\tag{B4.5.11}$$
(B4.5.10) 和 (B4.5.11) 式中速度矢量均取非惯性系统中的相对速度，$\boldsymbol{\omega}\times(\boldsymbol{\omega}\times\mathbf{r})$ 为坐标系以角速度 $\boldsymbol{\omega}$ 旋转时产生的向心加速度 $\mathbf{a}_c$；$2\boldsymbol{\omega}\times\boldsymbol{v}_r$ 为在旋转坐标系中质点以相对速度 $\boldsymbol{v}_r$ 运动时产生的科氏加速度 $\mathbf{a}_k$；$\dot{\boldsymbol{\omega}}\times\mathbf{r}$ 为坐标系的角加速度 $\dot{\boldsymbol{\omega}}$ 引起的切向加速度 $\mathbf{a}_\theta$，当角速度为常数时此项为零。
[例 B4.5.2] 洒水器：旋转控制体动量矩方程
试用与洒水器喷管一起旋转的控制体重新求解例 B4.5.1A。
解：取与喷管一起旋转的控制体如图 BE4.5.2 所示。流动相对于控制体是定常的，$V_r=15\,\text{m/s}$。由于控制体以角速度 $\omega$ 旋转，在喷管内径矢为 $\mathbf{r}$ 处（以转动轴心为原点）的流体质元的向心加速度为
图 BE4.5.2
$$\mathbf{a}_c=\boldsymbol{\omega}\times(\boldsymbol{\omega}\times\mathbf{r})=\boldsymbol{\omega}\times\mathbf{U}(r)$$
上式中 $\mathbf{U}(r)$ 为 $\mathbf{r}$ 处的牵连速度。
$\mathbf{a}_c$ 的方向指向转轴，因此不产生力矩。流体质元的科氏加速度为
$$\mathbf{a}_k=2\boldsymbol{\omega}\times\mathbf{V}_r$$
$\mathbf{a}_k$ 的方向与径矢垂直。因 $\boldsymbol{\omega}$ 与 $\mathbf{V}_r$ 均为常数，$\mathbf{a}_k$ 的大小沿喷管不变。(B4.5.11) 式中非惯性项沿喷管的积分为
$$\int_{CV}\rho\,\mathbf{r}\times(2\boldsymbol{\omega}\times\mathbf{V}_r)\,d\tau=\int_{0}^{R}2\rho\omega V_r r\,\mathbf{k}A\,dr=\rho\omega V_rR^2A\,\mathbf{k}$$
$\mathbf{k}$ 为角速度矢量方向单位矢量。(B4.5.11) 式中动量矩流量项为
$$\int_{CS}\rho(\mathbf{r}\times\mathbf{V}_r)(\mathbf{V}_r\cdot\mathbf{n})\,dA=-\rho RV_r\sin(90^\circ-\theta)V_rA\,\mathbf{k}=-\rho RV_r^2(\cos\theta)A\,\mathbf{k}$$
> 原书整页图（PDF 第 200 页）：

![整页图](pages/p200.png)
（PDF 200 末未完，例 B4.5.2 续接 PDF 201；本页末无 ---，与骨架原文一致）

### 【附注】

- 内容：B4.3.3–B4.5、例 B4.5.2（PDF 181–200，书页 160–179）。
- QA：本块所附 QA-uncertain.md 为下册版（1,446 条，C4/C5 章），与上册 B4 完全不对应，故无上册 QA 条目可删。下册 PDF 181–200 页条目共 103 条（181 页 6 条、182 页 4 条、183 页 5 条、184 页 4 条、185 页 4 条、186 页 9 条、187 页 3 条、188 页 12 条、189 页 2 条、190 页 8 条、191 页 7 条、192 页 3 条、193 页 0 条、194 页 8 条、195 页 15 条、196 页 4 条、197 页 1 条、198 页 0 条、199 页 0 条、200 页 8 条），留作下册复核参考，不填入上册【待核对】。
- 定稿依据：Gemini 在对话末尾已确认以第一轮干净正文为准，第二轮带空格误读版作废（浏览器任务 3a51a89c）。对话：https://gemini.google.com/app/961ac9875c2aeed6
- 第一轮“3. 汇总说明”下的 ①②③ 在页面上只有标题无正文；对话中唯一的完整修改清单为最终定稿后的 ① 修改清单，见下。

### 【修改清单】

- **PDF 181**：正文引用式号 (B4.8.13) 修正为 (B4.3.13)；(B4.3.13a)、(B4.3.13b)、(B4.3.14) 改写为规范 LaTeX 块级公式。
- **PDF 182**：例 B4.3.3 速度水头符号由误植 V/(2g)、V1²/(2α) 修正为 V1²/(2g)、V2²/(2g)；(B4.3.15) 改写为规范 LaTeX 块级公式。
- **PDF 183**：(B4.3.16) 及例 B4.3.4 中 (a)–(e) 式与初值条件 V2(0)=dz2/dt=0 改写为规范 LaTeX 公式。
- **PDF 184**：例 B4.3.4 讨论段振荡周期修正为 T=2π√(l/(2g))【待核对：根号】；(B4.4.1)–(B4.4.4) 改写为规范 LaTeX 块级公式。
- **PDF 185**：流管净流出动量流量积分式及 (B4.4.5) 改写为规范 LaTeX 块级公式。
- **PDF 186**：例 B4.4.1 底部直径符号补全为 d0；(B4.2.10)、(B4.4.6)、(B4.4.7) 改写为规范 LaTeX 块级公式。
- **PDF 187**：大气压强合力积分式及 −F1=−(F_atm+F1′) 等式改写为规范 LaTeX 公式。
- **PDF 188**：例 B4.4.1 中 p0 与 F 计算式及例 B4.4.1A 中 Δ(ṁVi)_out、Δ(ṁV)、Δ(ṁV)_x 式改写为规范 LaTeX 块级公式。
- **PDF 189**：例 B4.4.1A 中 Δ(ṁV)_x、Δ(ṁV)_y 算式及例 B4.4.1B 中 (1)、(2) 问动量方程与 Fx 式改写为规范 LaTeX 块级公式。
- **PDF 190**：例 B4.4.1B 中 Fx 数值、Fy 算式及例 B4.4.1C 中伯努利方程、ṁ 与动量方程改写为规范 LaTeX 块级公式。
- **PDF 191**：例 B4.4.1C 中 F、Fx、Fy、式 (a)、式 (b) 及例 B4.4.1D 题干与式 (a) 改写为规范 LaTeX 块级公式。
- **PDF 192**：例 B4.4.1D 式 (f) 积分前系数由 4/R 修正为 4/R²；式 (b)–(h) 改写为规范 LaTeX 块级公式。
- **PDF 193**：B4.4.2 运动控制体动量方程 (B4.4.8)–(B4.4.10) 及例 B4.4.2 题干参数改写为规范 LaTeX 公式。
- **PDF 194**：例 B4.4.2 相对速度伯努利方程、ṁr、Fx、Fy、α 及 B4.5 动量矩定义式 L_sys 改写为规范 LaTeX 块级公式。
- **PDF 195**：式 (B4.5.1)、(B4.5.2)、(B4.5.3a)、(B4.5.3b) 及定轴旋转轴矩关系 ΣM=Σ(r×F)+Ts 改写为规范 LaTeX 块级公式。
- **PDF 196**：欧拉涡轮机方程正文质流量与动量矩投影式、例 B4.5.1 转速 n=4000 r/min 及式 (B4.5.4)–(B4.5.7) 改写为规范 LaTeX 公式。
- **PDF 197**：例 B4.5.1 中 Ts 表达式 (d2/2)Vθ2·ṁ 及 Ws=4.13 kW 修正；式 (B4.5.8)、(B4.5.9) 及例 B4.5.1A 题干改写为规范 LaTeX 公式。
- **PDF 198**：图注引用修正为图 BE4.5.1Aa；动量矩元、当地项为零积分式、式 (a) 及 Vr 计算式改写为规范 LaTeX 块级公式。
- **PDF 199**：例 B4.5.1A 第 (2) 问中 Ts 表达式补全为 Σ(rVθ)_out·ṁ_out；ṁ1、ṁ2、ω、ωmax、Ts、Ws 及旋转控制体动量矩方程 (B4.5.10) 改写为规范 LaTeX 块级公式。
- **PDF 200**：式 (B4.5.11) 及例 B4.5.2 中 ac、ak、非惯性项积分与动量矩流量项积分改写为规范 LaTeX 块级公式。
