# 几何张量谱与量子网络非定域性

**Moxb（MoxBronstein）**（由 AI 大语言模型协作生成，见文首“声明”）  
个人维护 · 公开研究记录（v2.3，非正式发表，未经同行评议）· 2026-12-27  
仓库：https://github.com/MoxBronstein/euclidean-tensor-spectrum-quantum-networks

## 声明

**AI 使用披露：** 本研究记录的研究构思、数学推导、数值实验脚本与初稿撰写均由 AI 大语言模型协作生成并经交叉核验；数值实验由 [run_experiments.py](run_experiments.py) 独立复算并固化于 [numerical_results.json](numerical_results.json)，关键数学断言经人工审阅与独立核验（见 [核查报告](reviews/核查报告_Exp1与Exp4核心数学断言核验.md)）。Moxb（MoxBronstein）负责选题组织、结果核验、文字编辑与公开发布，为本技术记录的维护负责人。

**诚实性与用途声明：** 本记录并非正式发表的学术论文，未经同行评议，亦不代表维护者的个人原创研究。它是一份公开的技术报告与可复现研究记录，旨在方便研究者获取并复用其中的数学结论、对比数据与实验代码。本仓库由个人维护，并非 OpenAI 或任何模型团队的官方产出，亦不构成任何官方背书。

## 摘要

在无公共源量子网络中，独立隐变量源的乘积约束使得可实现态集合与关联分布集合构成非凸半代数集，从而导致基于传统二分划割的纠缠判据与线性 Bell 不等式大量失效。本记录将 OpenAI（2026 年 11 月）关于实希尔伯特空间张量对数谱价的欧氏几何框架（包括三角形半周长律、高维高斯均值宽度律与平移交叉分解）[1] 引入量子网络态制备与无输入关联分析，并与量子膨胀（Quantum Inflation）方法 [12, 13] 进行系统比较。主要结果包括：（1）基于未经同行评议的预印本 [3] 及其衍生研究笔记 [4]（与上界工作 [5, 6]）所确立的矩形矩阵乘法指数公式，条件性地给出三体网络谱线透镜的凸包刻画 $`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$，并条件性导出三角网络与 $`\mathrm{GHZ}_2`$ 态互化的催化不可逆效率上限 $`\eta_{\max} = 8/9`$ 与双相变结构；（2）在统一的半周长几何框架下证明任意 $`N`$ 节点环网的渐近催化 SLOCC 提纯速率均饱和于 $`R = 2`$，并给出四节点交叉路由的勾股量子干涉帕累托边界与非对称死区；（3）揭示 Renou/RGB4 分布族 [11] 的 Token 扇区在 $`u^2 = 1/2`$ 处发生的不连续手性跃迁（渐近对角提取率由 $`\log_2 3`$ 跃升至 $`\log_2 3 + 1/3`$ bits）；（4）通过 $`m=4`$ 带符号实基恒等重构（数值舍入误差 $`\sim 10^{-16}`$）与非负经典模型的数值对比，剖析代数渐近谱因允许任意可逆线性变换而不保留概率非负性（$`\mathbb{R}_{\ge 0}`$）与算符半正定性（$`\mathrm{PSD}`$）约束的内在机制，并构建二维联合相图 $`(c_{\mathrm{edge}}, V)`$。文中全部数值实验均可独立复现（见第 5.2 节）。

---

## 1. 引言与理论映射：从算术复杂性几何到量子网络因果图

传统多体纠缠与 Bell 非定域性将所有观察者置于单一全局公共源的因果支配之下；而在量子网络与因果推断框架 [15] 中，分布在不同空间节点 $`V = \{v_1, \dots, v_N\}`$ 上的观察者仅通过若干相互独立的局域量子或经典源 $`e \in E`$ 相连，构成有向无环图（DAG）或量子超图网络 $`G = (V, E)`$。由于独立源乘积约束使可实现态集合与关联分布集合成为非凸半代数集，基于传统二分划割的线性纠缠判据大多不再适用。

另一方面，OpenAI（2026 年 11 月）在《Euclidean geometry in the asymptotic spectrum of tensors》[1]（下称 OpenAI 主论文）中为多指标张量 $`T \in \bigotimes_{v \in V} \mathbb{F}^{d_v}`$ 建立了一套对数谱价理论（logarithmic spectral prices）。在任意实希尔伯特空间 $`K`$ 中为张量指标（legs）指派空间坐标 $`x = (x_1, \dots, x_r)`$。按 OpenAI 主论文 [1]（Theorem 1.1(2)），对任一包含 $`x`$ 全部坐标点且直径为正的有限支撑子集 $`S \subset K`$（将其上的对角张量按 $`F_S(\Delta_S(2)) = 2`$ 归一化，并仅考虑定义在 $`x`$ 所落坐标点上的张量），存在与一切此类有限超集 $`S`$ 相容的谱点族 $`F_S`$；该相容性条件保证了乘积 $`W(S)\,\log_2 F_S(T)`$ 与具体超集 $`S`$ 的选取无关，从而唯一诱导出局域线性单调不变量（对数谱价）

```math
H(T; x) = W(S)\,\log_2 F_S(T), \tag{1}
```

满足三条核心公理与两条几何定律：

1. **直和与张量积规则**：$`F_S(X \otimes Y) = F_S(X)F_S(Y)`$ 且 $`F_S(X \oplus Y) = F_S(X) + F_S(Y)`$，从而 $`H(X \otimes Y; x) = H(X; x) + H(Y; x)`$。在随机局域操作与经典通信（stochastic local operations and classical communication, SLOCC）对应的局域线性限制 $`X \le Y`$ 下，谱价单调不增：$`H(X; x) \le H(Y; x)`$。
2. **欧氏两点距离律与多点均值宽度律（[1] Theorem 1.1, Theorem 5.3）**：两点之间的二元最大纠缠边线（binary wire）$`E_{uv}(2) = |00\rangle_{uv} + |11\rangle_{uv}`$ 的谱价等于其欧氏距离 $`\|x_u - x_v\|_2`$。由节点子集 $`S \subseteq V`$ 共享一个 $`q`$ 维公共标签的 $`\mathrm{GHZ}`$ 型对角张量 $`\Delta_S(q) = \sum_{j=1}^q \bigotimes_{v \in S} |j\rangle_v`$ 的谱价，等于节点凸包 $`\mathrm{conv}(x_S)`$ 的归一化高斯均值宽度（Gaussian mean width）：

```math
H(\Delta_S(q); x) = W(\{x_v : v \in S\}) \log_2 q, \qquad W(S) = \sqrt{2\pi}\,\mathbb{E}_{g \sim \mathcal{N}(0, I_D)}\!\left[\max_{s \in S} \langle g, s - s_0 \rangle\right]. \tag{2}
```

   对于平面上的凸多边形（含三角形，已由 `TriangleSemiperimeter.lean` 形式化验证），均值宽度退化为半周长（semiperimeter）：$`W(\{x_1, \dots, x_k\}) = \frac{1}{2}\mathrm{per}(\mathrm{conv}(x))`$；对于高维单纯形上的构型，则需计算完整的高维高斯极大值积分。
3. **非正曲率 CAT(0) 与平移交叉分解（[1] Section 3–4）**：可等距嵌入谱空间的测地路径满足联合凸性（Corollary 3.4）；四端双线交叉张量 $`E_{X_+X_-}(d_X) \otimes E_{Y_+Y_-}(d_Y)`$ 的平移分解（Theorem 4.1）迫使二维谱平面满足平行四边形法则，从而任意完备测地谱空间均满足 Alexandrov CAT(0) 四点非正曲率条件（Theorem 4.3, Lemma 4.4）。

### 1.1 量子网络元素到欧氏张量谱的对应字典

![示意图 1：量子网络物理概念与 OpenAI 欧氏张量渐近谱价的结构对应字典](fig0_theory_dictionary.png)

示意图 1：量子网络物理概念与 OpenAI 欧氏张量渐近谱价之间的结构对应字典。

这一字典给出了如下结构对应：欧氏空间中的节点嵌入 $`x : V \to \mathbb{R}^D`$ 充当了连续超平面割与非局域谱泛函的统一几何参数化。当物理节点处于欧氏空间的不同几何构型（线段、三角形、四面体、$`(N-1)`$-维正单形）时，每组坐标均诱导出一条关于量子网络资源分布的合法不等式。

---

## 2. 态制备几何禁区、催化不可逆性与高维网络边界

### 2.1 催化与边界闭包下的普适性

考虑任意图网络 $`G = (V, E)`$，每条边 $`e = (u, v)`$ 分发 Schmidt 秩为 $`r_e`$ 的纯两体纠缠态 $`|\psi_e\rangle_{uv}`$（边容量为 $`C_e = \log_2 r_e`$ 纠缠比特（ebit）），各节点执行任意局域线性操作（涵盖所有确定性或概率性 SLOCC、任意量子催化态 $`|C\rangle`$ 的借用与归还，以及 Zariski 闭包意义下的近似制备）。

**定理 1（基本几何障碍定理）.** *若目标态 $`|\Psi\rangle`$ 可由网络态 $`\bigotimes_{e \in E} |\psi_e\rangle`$ 经任意渐近催化或边界（border）SLOCC 制备，则对任意维度 $`D \ge 1`$ 与任意实欧氏嵌入 $`x : V \to \mathbb{R}^D`$，必有*

```math
H(|\Psi\rangle; x) \le \sum_{e=(u,v) \in E} \|x_u - x_v\|_2 \,\log_2 r_e. \tag{3}
```

*证明.* 对任意非零量子催化剂 $`|C\rangle`$（支撑在节点子集 $`J`$ 上），在 Strassen 限制序 [7] 下有 $`\Delta_J(1) \le C \le \Delta_J(R(C))`$（OpenAI 主论文 [1] Section 2.1 在半环意义下简记为 $`1 \le C \le R(C)`$），由谱点单调性给出实数不等式 $`1 = F_S(\Delta_J(1)) \le F_S(C) \le F_S(\Delta_J(R(C))) = R(C)`$，故 $`H(C; x) \ge 0`$ 有限。由乘性 $`F_S(\Psi^{\otimes m} \otimes C) = F_S(\Psi)^m F_S(C)`$ 两边取对数并除以 $`m \to \infty`$，催化剂 $`|C\rangle`$ 的对数贡献满足 $`\frac{1}{m}H(C; x) \to 0`$。OpenAI 主论文 [1] Lemma 2.1（固定嵌入下的 Zariski 闭包稳定性）进一步保证在边界退化下同一谱价上界依然成立。$`\blacksquare`$

---

### 2.2 三角形网络谱线透镜 $`\mathcal{D}_3`$ 与催化不可逆性

对于三节点三角形网络 $`J = \{A, B, C\}`$，两体纠缠资源态 $`|\triangle(a, b, c)\rangle = |\Phi^+_{2^a}\rangle_{AB} \otimes |\Phi^+_{2^b}\rangle_{BC} \otimes |\Phi^+_{2^c}\rangle_{CA}`$ 在计算基下与 Strassen 矩形矩阵乘法张量 $`\langle 2^c, 2^a, 2^b \rangle`$ 同构（下标对应关系：$`A`$ 持有 $`(k,i)`$，$`B`$ 持有 $`(i,j)`$，$`C`$ 持有 $`(j,k)`$）。

将满足 $`\varphi(\mathrm{GHZ}_2) = \varphi(\Delta_J(2)) = 2`$ 的归一化谱点 $`\varphi`$ 映射为线价三元组 $`D = (D_{AB}, D_{BC}, D_{CA}) \in [0, 1]^3`$，其中 $`D_{uv} = \log_2 \varphi(E_{uv}(2))`$。本节结合以下两方面结果刻画三体网络线价体 $`\mathcal{D}_3`$：其一为 OpenAI 主论文 [1]（Section 5.1 及 `TriangleSemiperimeter.lean`）无条件确立的平直下底；其二为任意域上矩形矩阵乘法指数 $`\omega(F; x,y,z)`$ 的刻画——上界由 Uznański [5] 与 Amanov–van den Berg–Zuiddam [6] 确立，OpenAI 伴随预印本 [3]（`MatrixExponent.lean`，索引于 `OAI-lean-docs-107.md`）声明了任意域上的闭式公式，Vassilevska Williams（MIT CSAIL）[4] 的研究笔记在 [3] 下界证明框架的基础上进一步推导了矩形指数的匹配下界、对偶指数 $`\alpha_F = 1/2`$ 以及 $`(1,k,1)`$ 形状指数 $`1+k+\frac{1}{4k}`$。鉴于 [3] 与 [4] 均属 2026 年底发布、尚未经过正式同行评议的预印本/研究笔记，本节中所有依赖该矩形下界的结论均明确标示为**条件性结论**。

**定理 2（三体谱线透镜 $`\mathcal{D}_3`$ 的凸包与条件性双界刻画）.** *记紧致凸体为*

```math
\mathcal{L} := \Big\{ (D_{AB}, D_{BC}, D_{CA}) \in [0, 1]^3 \;:\; D_{AB} + D_{BC} + D_{CA} \ge 2 \;\;\text{且}\;\; \arcsin\sqrt{D_{AB}} + \arcsin\sqrt{D_{BC}} + \arcsin\sqrt{D_{CA}} \le \pi \Big\}. \tag{4}
```

1. *平直欧氏下底（无条件成立）：由 [1] Section 5.1 与 `TriangleSemiperimeter.lean`，所有归一化谱点均满足 $`\sum_e D_e \ge 2`$，且平底面 $`\{D \in [0,1]^3 : \sum_e D_e = 2\}`$ 上每一点均由平面三角形构型实现（[1] Theorem 1.1, Theorem 5.3）。*
2. *矩形指数对偶上穹顶与凸包刻画（条件于未经同行评议的预印本 [3, 4] 的下界证明，上界见 [5, 6]）：三体线价体 $`\mathcal{D}_3 \subset [0, 1]^3`$ 满足*

```math
\mathcal{D}_3 \subseteq \mathcal{L}, \qquad \mathrm{conv}(\mathcal{D}_3) = \mathcal{L}. \tag{5}
```

*其中平直下底面与对偶上穹顶（$`\sum_e \arcsin\sqrt{D_e} = \pi`$）上的暴露点均由合法归一化谱点实现。集合 $`\mathcal{L}`$ 是紧致凸集但非严格凸（除平底面外，上穹顶与立方体边面的交界还包含三条直线段 $`(1,t,1-t)`$、$`(t,1,1-t)`$、$`(t,1-t,1)`$，$`t\in[0,1]`$）。*

*注（文献归因、条件性声明与曲率说明）.* OpenAI 主论文 [1] 本身未陈述或证明矩形矩阵乘法指数 $`\omega(x,y,z)`$，仅在文中引用伴随预印本 [2, 3]（其中 [3] 给出了 $`\omega_F = 9/4`$ 及对偶指数区间 $`1/2 \le \alpha_F \le 2/3`$，见 [4] Corollary 2）。由于本仓库未收录 [3] 全文 PDF，仅能从 `OAI-lean-docs-107.md` 确认其闭式声明范围；而 Vassilevska Williams [4] 的 MIT 笔记虽基于 [3] 的证明框架给出了矩形指数匹配下界与 $`(1,k,1)`$ 指数 $`1+k+\frac{1}{4k}`$ 的独立核对推导（并与 [5, 6] 的上界吻合），但 [3] 与 [4] 在目前（2026 年 12 月）均尚未经过同行评议，文献界亦关注相关下界证明细节的进一步核查，故定理 2 上穹顶与推论 2.1 在此均作为**条件于 [3, 4] 的结论**呈现。此外，主论文 [1] Theorem 4.3 的 Alexandrov CAT(0) 条件本质上是四点与双测地线中点曲率约束，并不对单个三角形三边距离给出上界；上穹顶 $`\sum \arcsin\sqrt{D_e} = \pi`$ 的代数来源是矩形矩阵乘法指数的 Legendre–Fenchel 对偶，而非 CAT(0) 曲率。

**开放猜想 1（三体谱线透镜内部实现）.** 是否精确成立 $`\mathcal{D}_3 = \mathcal{L}`$，抑或 $`\mathcal{L}`$ 的严格内部存在无法由单个归一化谱点实现的点？如 [1] Section 1.1（pp. 2–3）指出的，两个谱点的几何平均一般不满足直和可加性，因此目前仅能由支撑函数与 Krein–Milman 定理推出 $`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$；任意内部点能否由单个谱点实现尚属开放问题。

*证明（定理 2）.*

1. **平直下底**：从三重 $`2r`$ 维边线 $`\langle 2r, 2r, 2r\rangle`$ 出发，利用不含三项等差数列（3-AP-free）的 Behrend / Salem–Spencer 集合 [10] 可提取出 $`\Delta_J(r^2)`$（对数率 $`2 \log r`$），迫使归一化谱点满足 $`D_{AB} + D_{BC} + D_{CA} \ge 2`$。反之，平面上任意三角形 $`(x_A, x_B, x_C) \subset \mathbb{R}^2`$ 在周长 $`P = 2`$ 的归一化下给出 $`D_{uv} = \|x_u - x_v\|_2`$，恰好覆盖平面三角形 $`\{D_{AB} + D_{BC} + D_{CA} = 2,\; 0 \le D_e \le 1\}`$，其中心点为 $`(2/3, 2/3, 2/3)`$。

2. **矩形指数对偶上穹顶**：由任意域 $`F`$ 上的矩形矩阵乘法指数闭式（排序 $`x \ge y \ge z > 0`$，见 [3–6]）：

```math
\sup_{D \in \mathcal{D}_3} (x D_1 + y D_2 + z D_3) = \omega(F; x, y, z) = x + y + \frac{\big[\max\big(0, (x+y)z - xy\big)\big]^2}{4xyz}, \tag{6}
```

其对偶指数为 $`\alpha(F) = 1/2`$。式 (6) 虽按 $`x \ge y \ge z > 0`$ 排序写出，但弯曲分支条件 $`(x+y)z > xy`$ 等价于全对称倒数三角不等式 $`\frac{1}{z} < \frac{1}{x} + \frac{1}{y}`$，从而定义了一个**对称弯曲锥** $`\mathcal{C}_{\mathrm{curv}} := \{(x,y,z) \in \mathbb{R}_{>0}^3 : \frac{1}{x} < \frac{1}{y}+\frac{1}{z},\; \frac{1}{y} < \frac{1}{z}+\frac{1}{x},\; \frac{1}{z} < \frac{1}{x}+\frac{1}{y}\}`$，在该锥内式 (6) 呈完全对称形式：

```math
\omega(F; x, y, z) = \frac{x+y+z}{2} + \frac{1}{4}\left(\frac{xy}{z} + \frac{yz}{x} + \frac{zx}{y}\right).
```

在代换 $`x = qr,\; y = rp,\; z = pq`$ 下，对称弯曲锥 $`\mathcal{C}_{\mathrm{curv}}`$ 与开正严格三角锥 $`\mathcal{T} := \{(p,q,r) \in \mathbb{R}_{>0}^3 : p+q>r,\; q+r>p,\; r+p>q\}`$ 一一对应。对于 $`(x,y,z) \in \mathcal{C}_{\mathrm{curv}}`$，不等式 $`xD_1+yD_2+zD_3 \le \omega(F; x,y,z)`$ 成立当且仅当二次型在 $`\mathcal{T}`$ 上非负：

```math
4\big(\omega(x,y,z) - xD_1 - yD_2 - zD_3\big) = (p, q, r)\, M(D)\, (p, q, r)^T \ge 0,
```

其中

```math
M(D) = \begin{pmatrix} 1 & 1-2D_3 & 1-2D_2 \\ 1-2D_3 & 1 & 1-2D_1 \\ 1-2D_2 & 1-2D_1 & 1 \end{pmatrix}.
```

而对于弯曲锥之外的线性区（在排序 $`x \ge y \ge z > 0`$ 下即 $`z \le z_* := \frac{xy}{x+y}`$，此时 $`\omega(F; x,y,z) = x+y`$），注意 $`(x, y, z_*)`$ 位于 $`\mathcal{C}_{\mathrm{curv}}`$ 的边界；由 $`D_3 \ge 0`$ 与边界连续性可得 $`xD_1 + yD_2 + zD_3 \le xD_1 + yD_2 + z_* D_3 \le \omega(x,y,z_*) = x + y`$，即弯曲锥上的支撑不等式自动覆盖外部线性区。

令 $`\theta_k = \arcsin\sqrt{D_k} \in [0, \pi/2]`$（故 $`1 - 2D_k = \cos(2\theta_k)`$）。**充分性**：先设 $`\sum_{k=1}^3 \theta_k = \pi`$，此时 $`M(D)`$ 恰为平面上三个夹角为 $`2\theta_k`$ 的单位向量的 Gram 矩阵，故在整个 $`\mathbb{R}^3`$ 上半正定（$`M(D) \succeq 0`$），特别在 $`\mathcal{T}`$ 上非负；若 $`\sum_{k=1}^3 \theta_k < \pi`$，总可在 $`[\theta_k, \pi/2]`$ 内单调增大各角至 $`\tilde{\theta}_k \ge \theta_k`$（对应 $`D_k \le \tilde{D}_k \le 1`$）使 $`\sum_{k=1}^3 \tilde{\theta}_k = \pi`$，由 $`M(\tilde{D}) \succeq 0`$ 立即有 $`xD_1 + yD_2 + zD_3 \le x\tilde{D}_1 + y\tilde{D}_2 + z\tilde{D}_3 \le \omega(F; x,y,z)`$。此外，包络定理给出 $`\mathcal{C}_{\mathrm{curv}}`$ 内穹顶支撑点的显式参数化：

```math
\begin{aligned}
1 - D_1 &= -\frac{(xy - xz - yz)(xy - xz + yz)}{4x^2 y z}, \\
1 - D_2 &= -\frac{(xy - xz - yz)(xy + xz - yz)}{4x y^2 z}, \\
1 - D_3 &= \frac{(xy - xz + yz)(xy + xz - yz)}{4x y z^2}.
\end{aligned}
```

直接代数验证（50 个随机采样点最大误差 $`4.44 \times 10^{-16}`$）表明该曲面满足 $`3\times 3`$ 相关矩阵边界秩-2 条件：

```math
(1 - D_{AB}) + (1 - D_{BC}) + (1 - D_{CA}) + 2\sqrt{(1 - D_{AB})(1 - D_{BC})(1 - D_{CA})} = 1 \;\Longleftrightarrow\; \sum_{e} \arcsin\sqrt{D_e} = \pi. \tag{7}
```

**必要性与暴露点实现**：若某点 $`D \in [0,1]^3`$ 满足 $`\sum_{k=1}^3 \theta_k > \pi`$，由于每个 $`\theta_k \le \pi/2`$，必有 $`\theta_k > 0`$，故可严格缩小各角至 $`\tilde{\theta}_k \in (0, \theta_k)`$ 使 $`\sum_{k=1}^3 \tilde{\theta}_k = \pi`$（对应 $`\tilde{D}_k < D_k`$）。记 $`\alpha_k = 2\tilde{\theta}_k \in (0, \pi)`$（满足 $`\alpha_1+\alpha_2+\alpha_3 = 2\pi`$），取测试向量 $`(p,q,r) = (\sin\alpha_1, \sin\alpha_2, \sin\alpha_3) \in \mathbb{R}_{>0}^3`$。由三角恒等式 $`\sin\alpha_1 + \sin\alpha_2 - \sin\alpha_3 = 2\sin(\frac{\alpha_3}{2})\big[\cos(\frac{\alpha_1-\alpha_2}{2}) - \cos(\frac{\alpha_3}{2})\big]`$ 及 $`0 \le \frac{|\alpha_1-\alpha_2|}{2} < \frac{\alpha_3}{2} < \frac{\pi}{2}`$（及其轮换）可知 $`(p,q,r)`$ 严格落入三角锥 $`\mathcal{T}`$ 内（对应 $`(x,y,z) \in \mathcal{C}_{\mathrm{curv}}`$）；且直接展开可见 $`M(\tilde{D})(p,q,r)^T = 0`$（如第一分量为 $`\sin\alpha_1 + \cos\alpha_3\sin\alpha_2 + \cos\alpha_2\sin\alpha_3 = \sin\alpha_1 + \sin(\alpha_2+\alpha_3) = 0`$），于是 $`xD_1 + yD_2 + zD_3 > x\tilde{D}_1 + y\tilde{D}_2 + z\tilde{D}_3 = \omega(x,y,z)`$。因此不等式 $`\sum_e \arcsin\sqrt{D_e} \le \pi`$ 构成上界闭凸体的充要对偶刻画。由 Strassen 渐近谱 $`\Delta(S_3)`$ 的紧致性 [7] 与 $`\omega(F; x,y,z)`$ 在 $`\mathcal{C}_{\mathrm{curv}}`$ 内的可微性（等价于 [4] Lemma 3 的谱三脚架构造），上穹顶的每个暴露支撑点均由合法归一化谱点达到，从而由 Krein–Milman 定理得 $`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$。该穹顶在等边点 $`(3/4, 3/4, 3/4)`$ 处达到最大总价 $`\sum D_e = \omega(1,1,1) = 9/4`$，并在三个二分划割顶点 $`(1,1,0), (1,0,1), (0,1,1)`$ 处与欧氏平底交汇。$`\blacksquare`$

**推论 2.1（三角网络与 $`\mathrm{GHZ}_2`$ 互化的催化不可逆性与双相变——条件于 [3, 4]）.** *由于任意线性目标函数在紧致集 $`\mathcal{D}_3`$ 与其闭凸包 $`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$ 上具有相同的极大值与极小值，以下催化速率不依赖开放猜想 1 是否成立（但依赖定理 2 上穹顶对 $`\omega(F; 1,1,z)`$ 的条件性刻画）。考虑非对称两体纠缠三角形 $`\triangle(1, 1, z)`$（两条边各有 1 ebit，第三边有 $`z \ge 0`$ ebits）。由 Strassen 渐近谱极值定理（[1] Lemma 2.2），前向提纯速率为 $`R(\triangle(1,1,z) \to \mathrm{GHZ}_2) = \min(2, 1+z)`$，反向制备代价为 $`R(\mathrm{GHZ}_2 \to \triangle(1,1,z)) = \omega(F; 1, 1, z)`$，由此得到往返催化转换效率 $`\eta(1, 1, z)`$ 的分段公式：*

```math
\eta(1, 1, z) = \begin{cases} \dfrac{1+z}{2}, & 0 \le z \le \dfrac{1}{2} \quad\text{（线性区：}z \le \alpha=1/2\text{）}, \\[8pt] \dfrac{4z(1+z)}{(2z+1)^2}, & \dfrac{1}{2} \le z \le 1 \quad\text{（弯穹区：}\omega\text{ 非线性开启）}, \\[8pt] \dfrac{8z}{(2z+1)^2}, & z \ge 1 \quad\text{（过剩区：提纯锁定于 }2\text{ ebits）}. \end{cases} \tag{8}
```

该效率曲线在 $`z = \alpha = 1/2`$（$`\eta = 3/4`$）与 $`z = 1`$（等边峰值）处出现两个相变拐点，且条件性全局最大催化效率上限为 $`\eta_{\max} = \frac{8}{9} \approx 0.8889`$。即使允许无穷多拷贝和任意非零量子催化剂，两体环状因果源与三体公共源之间仍存在至少 $`1/9`$ 的不可逆纠缠损耗。

![图 1：三体谱线透镜与非对称三角网络催化不可逆性相变](fig1_spectral_lens_irreversibility.png)

图 1：左图展示三体归一化谱线透镜体 $`\mathcal{L} \subset [0,1]^3`$ 的三维几何结构，包含橙色欧氏平面半周长底面、蓝色 $`\sum \arcsin\sqrt{D_e} = \pi`$ 矩形指数对偶上穹顶，以及连接 $`(2/3,2/3,2/3)`$ 与 $`(3/4,3/4,3/4)`$ 的 $`\Delta\Sigma = 1/4`$ 拱高辅助虚线；右图展示非对称网络 $`\triangle(1,1,z)`$ 的前向提纯率、反向形成代价及往返催化效率 $`\eta(1,1,z)`$，呈现 $`z=1/2`$ 与 $`z=1`$ 处的双相变与 $`8/9`$ 上限（50 个随机采样点最大误差 $`4.44 \times 10^{-16}`$，离散格点峰值 $`\eta_{\max} = 0.888594`$ 位于 $`z=0.9980`$）。

---

### 2.3 多节点环状网络 $`C_N`$ 与 $`C_4`$ 勾股量子干涉路由边界

从三角形（$`N=3`$）推广至一般多节点单圈环网 $`C_N`$，若采用确定性局域操作与经典通信（local operations and classical communication, LOCC）下的生成树打包策略（每次取 $`N-1`$ 条边分发 1 ebit 的 $`N`$ 体 $`\mathrm{GHZ}_2^{(N)}`$），均摊提纯速率仅为 $`N/(N-1)`$。当允许渐近催化 SLOCC 时，欧氏半周长几何与数论集合编码给出统一极限：

**定理 3（多节点环网 $`C_N`$ 的欧氏半周长界与 Behrend 渐近 SLOCC 饱和）.**

1. *欧氏几何上界：对于由两体等权源组成的环状网络 $`C_N`$，由 Crofton 超平面截割积分恒等式，$`W(\{x_1, \dots, x_N\}) \le \frac{1}{2}\sum_{j=1}^N \|x_j - x_{j+1}\|_2`$ 在任意维欧氏空间 $`\mathbb{R}^D`$ 中恒成立（当且仅当 $`\{x_j\}`$ 为平面凸 $`N`$ 边形顶点时取等号；[1] Section 5.2, p. 27），从而 $`R_{\mathrm{SLOCC}}(C_N \to \mathrm{GHZ}_2^{(N)}) \le 2`$。*
2. *渐近 SLOCC 饱和：利用大小为 $`|B| = n^{1-o(1)}`$ 的 Behrend 欧氏球面整数集 [10]，对所有 $`N \ge 3`$（无论奇环还是偶环）均有*

```math
R_{\mathrm{SLOCC}}\big(C_N \to \mathrm{GHZ}_2^{(N)}\big) \equiv 2. \tag{9}
```

*注.* 就单纯导出环网容量上界 $`R \le 2`$ 而言，对任一顶点（度为 $`2`$）取二分划割的纠缠熵上界即可直接得到；欧氏多边形半周长律与 Crofton 积分的作用在于将所有 $`C_N`$ 乃至一般带环或交叉图网络的容量障碍统一纳入连续凸包均值宽度框架。

*证明.* 对任意固定 $`N \ge 3`$，由欧氏球面的严格凸性（Cauchy–Schwarz 不等式取等条件），若 $`v_1,\dots,v_{N-1}, u`$ 均位于同一球面 $`S^{d-1}(R)`$ 上，则 $`v_1 + \dots + v_{N-1} = (N-1)u`$ 当且仅当 $`v_1=\dots=v_{N-1}=u`$。选取 Behrend 欧氏球面整数集 $`B \subset \{0,\dots,D_{\max}\}^d`$ 并采用**无进位进制** $`M \ge (N-1)D_{\max}+1`$ 编码，可防止 $`(N-1)`$ 项整数加法进位破坏逐位向量对应（引入依赖 $`N`$ 的亚多项式修正因子 $`n^{1-o_N(1)}`$）。在 $`C_N`$ 的 $`N`$ 条 $`n`$ 维边线索引 $`(i_1, \dots, i_N) \in [n]^N`$ 上，各节点实施局域投影（SLOCC），保留条件 $`i_{j+1} - i_j \in B`$（对前 $`N-1`$ 个节点）及 $`i_1 - i_N \in \{-(N-1)u : u \in B\}`$（对第 $`N`$ 个节点）。于是前 $`N-1`$ 个差值之和等于 $`(N-1)u`$，由球面严格凸性迫使所有相邻差值相等，从而唯一确定全局 $`n^{2-o_N(1)}`$ 个互斥对角项，令 $`n \to \infty`$ 即得速率 $`2`$。$`\blacksquare`$

随着节点数 $`N`$ 增大，确定性边不交生成树 LOCC 打包速率（成功概率严格为 $`1`$）随 $`N/(N-1) \to 1`$ 不断衰减，而 Behrend 球面哈希后选择渐近催化 SLOCC 的代数指数恒为 $`R \equiv 2`$；需要指出，两者对应不同的物理操作集合（Behrend 渐近提取属于后选择概率协议，物理成功概率随拷贝数 $`m \to \infty`$ 指数衰减，并非确定性通信增益），二者对应的“后选择渐近 SLOCC 代数指数与确定性 LOCC 打包速率之比”满足 $`\frac{2(N-1)}{N} \to 2\times`$（见图 5 右）。这一现象与 Renou et al. [11] 中“奇数环与偶数环存在结构差异”的经典局域性论证形成对照——在催化渐近 SLOCC 态制备层面，奇环与偶环享有同一速率极限。

更进一步，在四节点网络（$`C_4`$ 的四顶点 $`\{X_+, X_-, Y_+, Y_-\}`$）中，所有二分截割秩界与 Kraft 熵判据均失效，唯独真欧氏谱点能够捕捉以下干涉现象。考虑两组正交交叉通信流 $`|\Phi^+\rangle_{X_+ X_-}^{\otimes nt} \otimes |\Phi^+\rangle_{Y_+ Y_-}^{\otimes nu}`$ 的相干叠加或中继分解：

```math
|T_{\mathrm{cross}}\rangle = |T_+\rangle + |T_-\rangle, \tag{10}
```

其中 $`|T_+\rangle`$ 只跨越水平中继割 $`X_+Y_+ \mid X_-Y_-`$（对数秩至多 $`n\rho_+`$），$`|T_-\rangle`$ 只跨越垂直中继割 $`X_+Y_- \mid X_-Y_+`$（对数秩至多 $`n\rho_-`$）。任何单一二分划割指标都会因另一项可在该割上拥有满秩而退化为平凡约束 $`\rho_+, \rho_- \ge 0`$。

**定理 4（$`C_4`$ 交叉路由的勾股量子干涉相变与非对称死区）.** *在 [1] 的二维欧氏谱平面中，将 $`(X_+, X_-, Y_+, Y_-)`$ 以夹角 $`\theta \in (0, \pi)`$ 放置于 $`(\hat{v}_X, -\hat{v}_X, \hat{v}_Y, -\hat{v}_Y)`$（$`\langle \hat{v}_X, \hat{v}_Y \rangle = \cos\theta`$），并将两个中继分解中心放置于 $`\pm \varepsilon_\pm z_\pm`$（沿 $`z_\pm = \frac{t\hat{v}_X \pm u\hat{v}_Y}{\|t\hat{v}_X \pm u\hat{v}_Y\|_2}`$）。利用谱和上界（[1] Eq. 2.3）对 $`\cos\theta \in [-1, 1]`$ 求极值，并结合 [1] Theorem 4.1 的费米子平移交叉构造，可得 $`(\rho_+, \rho_-)`$ 的分段帕累托边界：*

```math
\rho_-(\rho_+) \ge \begin{cases} t + u, & 0 \le \rho_+ < |t - u| \quad\text{（非对称死区：干涉零增益）}, \\[6pt] \sqrt{2(t^2 + u^2) - \rho_+^2}, & |t - u| \le \rho_+ \le t + u \quad\text{（勾股量子干涉圆弧）}, \\[6pt] 0, & \rho_+ > t + u. \end{cases} \tag{11}
```

*证明.* 固定相对夹角 $`\theta \in [0, \pi]`$，定义两交叉流对角长度
```math
A(\theta) := \|t\hat{v}_X + u\hat{v}_Y\|_2 = \sqrt{t^2 + u^2 + 2tu\cos\theta}, \qquad B(\theta) := \|t\hat{v}_X - u\hat{v}_Y\|_2 = \sqrt{t^2 + u^2 - 2tu\cos\theta}.
```
二者恒满足平行四边形恒等式 $`A(\theta)^2 + B(\theta)^2 = 2(t^2 + u^2)`$，且随 $`\cos\theta \in [-1, 1]`$ 恰好遍历区间 $`|t - u| \le A(\theta), B(\theta) \le t + u`$。由谱和上界（[1] Eq. 2.3）对 $`\cos\theta \in [-1, 1]`$ 取包络即得：
（i）当 $`|t - u| \le \rho_+ \le t + u`$ 时，令 $`A(\theta) = \rho_+`$ 给出下界 $`\rho_- \ge B(\theta) = \sqrt{2(t^2 + u^2) - \rho_+^2}`$（勾股圆弧段）；
（ii）当 $`0 \le \rho_+ < |t - u|`$ 时，极值饱和于端点 $`A(\theta) = |t - u|`$（$`\theta \to 0`$ 或 $`\pi`$），对应 $`B(\theta) = t + u`$，从而形成非对称死区 $`\rho_- \ge t + u`$；
（iii）当 $`\rho_+ > t + u`$ 时，约束退化为平凡条件 $`\rho_- \ge 0`$。$`\blacksquare`$

经典非相干时分复用（time-sharing）仅能沿直线 $`\rho_+ + \rho_- = t + u`$ 权衡；而量子叠加态在 $`|t-u| \le \rho_+ \le t+u`$ 区间利用算符交叉项将带宽代价压缩为 $`L^2`$ 勾股圆弧 $`\rho_+^2 + \rho_-^2 = 2(t^2 + u^2)`$（对称时 $`(\sqrt{2}, \sqrt{2})`$ 在两路割上均小于 $`t+u`$）。当一方负载超过另一方过多（$`\rho_+ < |t-u|`$）时，欧氏角度优化迫使 $`\theta \to 0`$ 或 $`\pi`$，相干干涉消失并进入平坦死区。

![图 2：C4 交叉路由勾股量子干涉帕累托边界与费米子平移交叉态计数检验](fig2_pythagorean_routing_c4.png)

图 2：左图展示对称 $`(t=1,u=1)`$ 与非对称 $`(t=1.5,u=0.5)`$ 下的勾股量子干涉帕累托曲线与经典凸包；右图展示用整数动态规划（至费米模式截断 $`H=1200`$）验证 [1] Theorem 4.1 中间态维度 $`D(H)`$ 的数值结果，$`\log_2 D(H)/\sqrt{H}`$ 在 $`H=1200`$ 时达到 $`2.49260`$，随 $`O(\ln H/\sqrt{H})`$ 修正单调收敛至解析常数 $`c = \pi / (\sqrt{3}\ln 2) \approx 2.61676`$。

---

### 2.4 基准多体纠缠态比较与共享随机性权衡不等式

将高维均值宽度律应用于多体基准态 $`W_N, RC_6, \mathrm{GHZ}_4, \mathrm{AME}(6,2)`$，可以得到纯两体源在催化渐近 SLOCC 下制备多体目标态的谱价包络：

1. **$`N`$ 量子比特 $`|W_N\rangle`$ 态的几何包络与 $`k=5`$ 核心饱和**：对任意子集 $`S \subseteq V`$（$`|S| \ge 2`$），将 $`V \setminus S`$ 的量子比特局域投影至 $`|0\rangle`$ 得到 $`|W_{|S|}\rangle`$，结合 Vrana–Christandl 对角提取 [9] 与边界退化 $`\Delta_V(2) \ge_{\mathrm{border}} |W_N\rangle`$，有

```math
\max_{\substack{S \subseteq V \\ |S| \ge 2}} \left[ h_2\!\left(\frac{1}{|S|}\right)\, W\big(\{x_v : v \in S\}\big) \right] \;\le\; H(|W_N\rangle; x) \;\le\; W\big(\{x_v : v \in V\}\big). \tag{12}
```

在单位边长正 $`(N-1)`$-单形 $`\Delta^{N-1}`$ 上，由一维数值积分 $`W(\Delta^{N-1}) = \sqrt{\pi}\int_{-\infty}^\infty x\,N\,\phi(x)\,\Phi(x)^{N-1}\,dx`$ 可知 $`W(\Delta^{N-1}) \sim \sqrt{2\pi\ln N}`$ 随 $`N`$ 增长（见 `numerical_results.json`：`W(2)=1.000000`, `W(3)=1.500000`, `W(4)=1.824520`, `W(5)=2.061301`）。然而下界因子 $`h_2(1/k)W(\Delta^{k-1})`$ 在 $`k = 5`$ 时达到全局极大值 $`1.488111`$ bits（$`k=2,3,4,5`$ 分别为 $`1.0000, 1.3774, 1.4802, 1.4881`$），对一切 $`N \ge 5`$ 下界恒为 $`1.488111`$（图 5 左），表明大 $`N`$ 下 $`|W_N\rangle`$ 仅通过局域投影可认证的纠缠核集中在 5-体子空间。

2. **6 量子比特（视为 3 个四能级（ququart）子系统）三种强纠缠基准态的比较：$`RC_6`$ vs. $`\mathrm{GHZ}_4`$ vs. $`\mathrm{AME}(6,2)`$**：在三角形网络中考察三个具有相同两体边缘熵 $`(2, 2, 2)`$ ebits（局域维数 $`d=4`$）的 6 量子比特纯态：六比特环簇态 $`|RC_6\rangle`$（3 个贝尔态加节点 $`CZ`$ 门）、四维 $`|\mathrm{GHZ}_4\rangle`$ 态，以及基于 6 顶点轮图 $`W_6`$ 构造的绝对最大纠缠态 $`|\mathrm{AME}(6,2)\rangle`$（数值验证其全部 $`\binom{6}{3}=20`$ 个三量子比特约化密度矩阵的冯·诺依曼熵均等于 $`3.000000`$ bits）。
   - **单拷贝与 LOSR 层级（[13, 14]）**：借助极分解交替优化（see-saw）迭代与 6 量子比特（$`64\times 64`$）环形膨胀半正定规划（Ring-Inflation SDP），我们复现并校验了：$`|RC_6\rangle`$ 的双态凸包重叠 $`\mu^2 = 1.000000`$（位于无共享随机性独立网 $`\Delta_I`$ 内），而 $`|\mathrm{GHZ}_4\rangle`$ 与 $`|\mathrm{AME}(6,2)\rangle`$ 的 $`\mu^2`$ 均不超过 $`0.500000`$。对于 3 量子比特 $`|\mathrm{GHZ}_2\rangle`$ 与 $`|W_3\rangle`$，see-saw $`\mu^2`$ 分别为 $`0.500000`$ 和 $`0.666667`$，而 $`64\times 64`$ 环形膨胀 SDP 给出的无条件 LOSR 保真度上界分别为 $`0.683018`$（解析值 $`\frac{1+\sqrt{3}}{4} = 0.683013`$）与 $`0.760217`$。（注：核验发现 Navascués et al. [13] 原文第 4 页将 $`\frac{1+\sqrt{3}}{4}`$ 误印为 `0.6803`，实际数值为 `0.683013`。）
   - **催化渐近欧氏谱层（[1, 3, 4]）**：在三角形半周长律下，三者享有相同的欧氏谱价 $`H(|\Psi\rangle; x_{\triangle}) = P`$（最小对称边容量 $`c_{\min}^{\mathrm{Eucl}} = 1.0`$ ebit）。然而在反向催化转化上存在方向不对称性：$`|RC_6\rangle \to 1\,\mathrm{GHZ}_4`$ 以速率 $`1`$ 可达，而 $`|\mathrm{GHZ}_4\rangle \to |RC_6\rangle`$ 则必须付出额外的矩形指数对偶代价 $`\omega(1,1,1)/2 = 9/8 = 1.125`$。

**定理 5（Liouville 空间共享随机性–纠缠均值宽度权衡不等式）.** *在 Liouville 算符空间（向量化映射 $`\rho \mapsto |\rho\rangle\!\rangle`$）中，考虑带全局共享随机性 $`\Lambda`$（信息量 $`B_\Lambda = \log_2 |\Lambda|`$ bits）的关联网络 [14]。若每条边分发算符 Schmidt 秩为 $`R_{\mathrm{op}}(\sigma_{uv})`$ 的混合两体态，共有 $`|\Lambda|`$ 个经典广播标签，则在任意欧氏嵌入 $`x: V \to \mathbb{R}^D`$ 下必有*

```math
H\big(|\rho\rangle\!\rangle; x\big) \;\le\; \sum_{(u,v) \in E} \|x_u - x_v\|_2 \,\log_2 R_{\mathrm{op}}(\sigma_{uv}) \;+\; W\big(\{x_v\}_{v \in V}\big) \cdot B_\Lambda. \tag{13}
```

*推论说明.* 将 Kraft et al. [14] 的三体经典关联态 $`\rho_k^C = \frac{1}{k}\sum_{j=0}^{k-1} |jjj\rangle\langle jjj|`$ 置于周长为 $`P`$ 的等边三角形构型（每边长 $`P/3`$）中，其 Liouville 向量为 $`\Delta_J(k)`$，欧氏谱价为 $`H(|\rho_k^C\rangle\!\rangle; x_{\triangle}) = \frac{P}{2}\log_2 k`$；代入 $`B_\Lambda=0`$ 的上界 (13) 得 $`\frac{P}{2}\log_2 k \le \frac{P}{3}\sum_{e} C_e \implies \frac{1}{3}\sum_{e} C_e \ge \frac{1}{2}\log_2 k`$。因此，即使允许任意局域 CPTP/线性操作与渐近多拷贝催化，在无共享随机性（$`B_\Lambda=0`$）时每条两体边平均至少仍需付出 $`\frac{1}{2}\log_2 k`$ 算符比特（对应算符 Schmidt 秩几何平均 $`\ge \sqrt{k}`$，三边总容量 $`\ge \frac{3}{2}\log_2 k`$）才能制备 $`k`$ 态经典关联，而全局共享随机性在欧氏几何中的单比特代价即高斯均值宽度 $`W(x)`$。$`\blacksquare`$

| 目标量子态 | 局域维数 | $`\mu^2`$ (See-Saw) | Navascués Eq. (9) 解析上界 | Ring-Inflation SDP 上界 | 欧氏纯态催化最小单边容量 $`c_{\min}^{\mathrm{Eucl}}`$ | 物理判定（单拷贝 LOSR vs. 渐近催化 SLOCC） |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| $`\lvert\mathrm{GHZ}_2\rangle`$ | $`2 \subset 4`$ | `0.500000` | `0.9372` ($`\frac{4}{33}(6+\sqrt{3})`$) | `0.683018` ($`\frac{1+\sqrt{3}}{4}`$) | `0.500000` ebit | 单拷贝禁区；纯态渐近需每边 $`0.5`$ ebit (总和 $`1.5`$) |
| $`\lvert W_3\rangle`$ | $`2 \subset 4`$ | `0.666667` | — | `0.760217` (SCS SDP) | `[0.459148, 0.500000]` ebit | 单拷贝禁区；border-SLOCC 可由 $`\mathrm{GHZ}_2`$ 退化 |
| $`\lvert\mathrm{GHZ}_4\rangle`$ | $`4`$ | `0.500000` | `0.855226` | — | `1.000000` ebit | 单拷贝禁区；可由 $`RC_6`$ 渐近提纯 (1:1) |
| $`\lvert RC_6\rangle`$ | $`4`$ | `1.000000` | — | `1.000000` (可制备) | `1.000000` ebit | 位于 $`\Delta_I`$；从 $`\mathrm{GHZ}_4`$ 逆制备需 $`1.125`$ 倍代价 |
| $`\lvert\mathrm{AME}(6,2)\rangle`$ | $`4`$ | `0.500000` | — | — (6 比特高维待解) | `1.000000` ebit | 20 个三体边熵均为 $`3.000000`$ bits；单拷贝 $`\Delta_C`$ 之外 |

![图 3：基准三体态保真度对比与二维联合相图](fig3_state_prep_inflation_vs_euclidean.png)

图 3：左图并列对比五个基准态的单拷贝 see-saw 保真度、环形膨胀 LOSR 上界与欧氏渐近最小单边容量；右图展示白噪声混合态 $`\rho_V = V|\psi\rangle\langle\psi| + (1-V)\mathbb{I}/8`$ 在二维参数平面 $`(c_{\mathrm{edge}}, V)`$ 中的四个物理相区，其中水平边界 $`V^*_{\mathrm{GHZ}} = \frac{1+2\sqrt{3}}{7} \approx 0.6377`$（$`V^*_W \approx 0.7260`$）由无维度限制的单拷贝环形膨胀 LOSR 正定性决定，竖直边界 $`c_{\mathrm{edge}} = 0.50`$（及 $`W_3`$ 阈值带 $`[0.4591, 0.50]`$）标定纯态（$`V=1`$）在渐近催化 SLOCC 下的欧氏半周长容量下界（不外推为混合态在 $`V<1`$ 下的单拷贝阈值）。

---

## 3. 从态到关联：Renou / RGB4 概率张量嵌入与手性谱跃迁

本节将框架从量子态转向无输入量子网络观测到的联合概率分布张量 $`T_P = \sum_{a,b,c} P(a,b,c)\,|a,b,c\rangle`$，代表性例子为 Renou et al. (2019) [11] 与 Tavakoli et al. (2022) [15] 中的 RGB4（Renou–Gisin–Beigi 四输出）分布族。

### 3.1 有限信道容量的几何网络不等式

对于任意图网络 $`G = (V, E)`$ 上的无输入联合概率分布 $`P(a_1, \dots, a_N)`$：

- 若其由字母表大小为 $`m_e`$ 的独立经典隐变量 $`\{ \lambda_e \}`$ 产生，则条件概率矩阵可写成非负秩至多为 $`m_e`$ 的张量收缩，代数张量秩满足 $`T_P \le \bigotimes_{e \in E} E_e(m_e)`$。
- 若其由局域维数为 $`d_e`$（或算符 Schmidt 秩为 $`R_{\mathrm{op}}(\rho_e) \le d_e^2`$）的独立两体量子源产生，则 $`\mathrm{Tr}[(\bigotimes_e \rho_e)(\bigotimes_v E^{(v)}_{a_v})]`$ 将 $`T_P`$ 表示为边维数为 $`R_{\mathrm{op}}(\rho_e)`$ 的实线性张量网络。

由此得到**欧氏几何网络容量不等式**：在任意欧氏节点嵌入 $`x: V \to \mathbb{R}^D`$ 下，任何能由上述有限容量网络生成的概率张量必满足

```math
H(T_P; x) \le \sum_{e=(u,v) \in E} C_e\,\|x_u - x_v\|_2, \tag{14}
```

其中经典模型 $`C_e = \log_2 m_e`$（bits），量子模型 $`C_e = \log_2 R_{\mathrm{op}}(\rho_e) \le 2\log_2 d_e`$。若观测分布违反 (14)，则在允许跨多拷贝进行任意局域线性重整（asymptotic tensor restriction）的代数松弛意义下排除了给定边容量以下的无公共源网络模型——且需要指出，不等式 (14) 对单份分布 $`T_P`$ 本身即已无条件成立（若要由公共多体源 $`\Delta_V(M)`$ 在该代数松弛下解释，至少需付出 $`W(x)\log_2 M`$ 的均值宽度代价）。

### 3.2 Renou / RGB4 分布族的振幅–概率不对称性与手性谱跃迁

Renou et al. [11] 在三角形网络中让三条边各分发两量子比特贝尔态 $`|\Phi^+\rangle = \frac{1}{\sqrt{2}}(|00\rangle+|11\rangle)`$，各节点测量同一组依赖于参数 $`u \in (0, 1)`$（$`v = \sqrt{1-u^2}`$）的正交基（Token（令牌）基向量与双分量叠加态）：

```math
|\uparrow\rangle = |01\rangle, \quad |\downarrow\rangle = |10\rangle, \quad |\chi_0\rangle = u|00\rangle + v|11\rangle, \quad |\chi_1\rangle = v|00\rangle - u|11\rangle.
```

核验 [11] 第 2 页 Theorem 1 可见分子中的 $`6\sqrt{2}`$ 系印刷笔误；满足三次方程 $`4(u^2)^3 + 9(u^2) - 9 = 0`$ 的经典局域性阈值根为 $`u_{\max}^2 = \frac{-3 + (9+6\sqrt{3})^{2/3}}{2(9+6\sqrt{3})^{1/3}} \approx 0.78500326`$，当 $`u_{\max}^2 < u^2 < 1`$ 时 $`P_{\mathrm{Renou}}(u)`$ 不存在任何维数的经典三局域模型。

将量子振幅张量 $`T_{\mathcal{A}}(u)`$ 与实验可观测概率张量 $`T_{P_{\mathrm{Renou}}}(u) = |\mathcal{A}|^2`$ 同时嵌入 OpenAI 欧氏谱几何，可得如下跃迁结果：

**定理 6（Renou / RGB4 族的振幅不变性与 Token 手性跃迁）.**

1. *振幅张量的 $`O(4)`$ 不变刚性：由于测量基矩阵 $`U(u) \in O(4)`$ 局域正交可逆，$`T_{\mathcal{A}}(u) = U(u)^{\otimes 3}|\triangle_2\rangle`$ 对一切 $`u \in [0, 1]`$ 均与 $`\langle 2,2,2\rangle`$ 局域同构，故其三角形欧氏谱价恒为最大值 $`H(T_{\mathcal{A}}(u); x_{\triangle}) \equiv P`$。*
2. *Born 平方退化下的 Token 手性突变：概率张量 $`T_{P_{\mathrm{Renou}}}(u)`$ 在计算基中按权重 $`w(\uparrow) = w(\downarrow) = 0`$、$`w(\chi_0) = w(\chi_1) = 1`$ 进行环面退化（toric degeneration，即令 $`|\chi_\ell\rangle \mapsto \epsilon|\chi_\ell\rangle`$，在 [1] Lemma 2.1 闭包单调性下取 $`\epsilon^1`$ 主导阶），剥离出 12 项 Token 扇区 $`T_{\mathrm{token}}(u)`$：*

```math
8\,T_{\mathrm{token}}(u) = \big(|\uparrow,\downarrow,e_+\rangle + |\downarrow,e_+,\uparrow\rangle + |e_+,\uparrow,\downarrow\rangle\big) + \big(|\uparrow,e_-,\downarrow\rangle + |e_-,\downarrow,\uparrow\rangle + |\downarrow,\uparrow,e_-\rangle\big), \tag{15}
```

*其中 $`|e_+\rangle = u^2|\chi_0\rangle + v^2|\chi_1\rangle`$，$`|e_-\rangle = v^2|\chi_0\rangle + u^2|\chi_1\rangle`$。耦合矩阵 $`\begin{pmatrix} u^2 & v^2 \\ v^2 & u^2 \end{pmatrix}`$ 的行列式为 $`2u^2 - 1`$：*

- *在经典对称奇点 $`u^2 = \frac{1}{2}`$：行列式 $`2u^2 - 1 = 0`$，$`|e_+\rangle = |e_-\rangle =: |e\rangle`$，秩坍缩为 $`1`$，使 $`T_{\mathrm{token}}(1/\sqrt{2})`$ 退化为 6 项全置换张量 $`T_{S_3} = \sum_{\pi \in S_3} |\pi(\uparrow,\downarrow,e)\rangle`$，其渐近对角提取率等于 $`\log_2 3 \approx 1.5850`$ bits。*
- *对一切 $`u^2 \in [0, 1] \setminus \{\frac{1}{2}\}`$（包括全部 $`u^2 \in (\frac{1}{2}, 1)`$）：$`2u^2 - 1 \neq 0`$ 使 $`\{|e_+\rangle, |e_-\rangle\}`$ 线性无关，经局域 $`\mathrm{GL}_4^{\otimes 3}`$ 基变换后同构于 6 项 Strassen 紧致手性张量 $`T_{\mathrm{chir}}`$，其渐近对角提取率（对角下秩指数）满足*

```math
\log_2 \underline{Q}(T_{\mathrm{chir}}) = \log_2 3 + \frac{1}{3} \approx 1.9183 \text{ bits}, \tag{16}
```

*从而 $`H(T_{P_{\mathrm{Renou}}}(u); x_{\triangle}) \ge (\log_2 3 + \frac{1}{3})\frac{P}{2}`$。此外，联合 $`\{\chi_0, \chi_1\}^3`$ 全量子块进行 BFGS 优化时，Christandl–Vrana–Zuiddam（CVZ）量子泛函 [8] 在区间 $`u^2 \in [0.50, 0.99]`$ 上恒定饱和于 $`\log_2 F_{(1/3,1/3,1/3)}(T_{P_{\mathrm{Renou}}}(u)) = 2.00000`$。需要说明为何该饱和值为 $`2`$ 而非由 (14) 对一般 $`d_e = 2`$ 两量子比特混合态给出的边算符秩容量上限 $`4`$（即 $`C_e = \log_2 4 = 2 \implies H/(P/2) \le 4`$）：在 Renou 协议中，每个观察者仅输出 $`4`$ 个正交测量结果（$`T_{P_{\mathrm{Renou}}} \in \mathbb{R}^{4\times 4\times 4}`$），局域输出维数 $`d_{\mathrm{out}} = 4`$ 使得任一方约化边际熵严格受限于 $`\log_2 4 = 2`$ bits，从而 CVZ 泛函受到局域输出维数天花板的封顶（$`\min(4, 2) = 2`$）。*

*证明（定理 6(2) 非对称单射权重与 Strassen 上下界夹逼）.*

1. **构造单射 Strassen 紧致权重**：由于 $`T_{\mathrm{chir}}`$ 同时包含 $`(\uparrow,\downarrow,e_+)`$ 与 $`(\downarrow,\uparrow,e_-)`$，任意三方对称权重 $`w_A = w_B = w_C = w`$ 必迫使 $`w(e_+) = -(w(\uparrow)+w(\downarrow)) = w(e_-)`$，不可能单射。在有序基 $`(\uparrow, \downarrow, e_+, e_-)`$ 上打破对称性，取三方整数映射：

```math
\begin{aligned}
\alpha(\uparrow,\downarrow,e_+,e_-) &= (0,\; 1,\; 2,\; 3), \\
\beta(\uparrow,\downarrow,e_+,e_-) &= (0,\; 3,\; 5,\; 2), \\
\gamma(\uparrow,\downarrow,e_+,e_-) &= (-6,\; -2,\; -3,\; -1).
\end{aligned}
```

三者像集分别为 $`\{0,1,2,3\}`$、$`\{0,3,5,2\}`$、$`\{-6,-2,-3,-1\}`$，各自单射；且逐项核验 $`T_{\mathrm{chir}}`$ 的全部 6 个支集三元组 $`\Phi`$ 均满足 $`\alpha(a)+\beta(b)+\gamma(c) = 0`$：

```math
\begin{aligned}
(\uparrow,\downarrow,e_+):\; 0+3-3=0, \quad (\downarrow,e_+,\uparrow):\; 1+5-6=0, \quad (e_+,\uparrow,\downarrow):\; 2+0-2=0, \\
(\uparrow,e_-,\downarrow):\; 0+2-2=0, \quad (e_-,\downarrow,\uparrow):\; 3+3-6=0, \quad (\downarrow,\uparrow,e_-):\; 1+0-1=0.
\end{aligned}
```

因此 $`T_{\mathrm{chir}}`$ 满足 Strassen [7] Theorem 5.3 的紧致性条件。在 $`u^2=1/2`$ 的 $`T_{S_3}`$ 情形，取单射权重 $`\alpha(\uparrow,\downarrow,e)=(0,1,2)`$、$`\beta(\uparrow,\downarrow,e)=(0,1,2)`$、$`\gamma(\uparrow,\downarrow,e)=(-3,-2,-1)`$ 亦满足各排列和为零，由下文同样对称性即得提取率 $`\log_2 3`$。

2. **上下界双向夹逼**：记 $`\mathcal{P}(\Phi)`$ 为支集 $`\Phi`$ 上所有 6 维概率分布 $`P`$ 的集合，$`P_A, P_B, P_C`$ 为其三方边际分布，$`H(\cdot)`$ 为二进制香农熵（bits）。

   - **下界（[7] Theorem 5.3）**：由 $`T_{\mathrm{chir}}`$ 的紧致性，在对应型类（type class）的渐近多项式切片上执行无 3-AP 哈希提取，给出

```math
\log_2 \underline{Q}(T_{\mathrm{chir}}) \ge \max_{P \in \mathcal{P}(\Phi)} \min\big(H(P_A),\; H(P_B),\; H(P_C)\big).
```

   - **上界（[7] Theorem 4.1 上支集泛函）**：因对称上支集泛函 $`\zeta^{(1/3,1/3,1/3)}`$ 为张量渐近谱上的合法谱点，有

```math
\log_2 \underline{Q}(T_{\mathrm{chir}}) \le \log_2 \zeta^{(1/3,1/3,1/3)}(T_{\mathrm{chir}}) \le \max_{P \in \mathcal{P}(\Phi)} \frac{H(P_A) + H(P_B) + H(P_C)}{3}.
```

   - **唯一极值分布**：轮换 $`(A \to B \to C \to A)`$ 与换位对合 $`(B \leftrightarrow C,\; e_+ \leftrightarrow e_-)`$ 均保持支集 $`\Phi`$ 不变，二者生成的 $`S_3`$ 群在 6 项支集 $`\Phi`$ 上传递作用。由香农熵严格凹性与 $`S_3`$ 不变性，唯一极值分布必为均匀分布 $`P \equiv \frac{1}{6}`$，其三方边际均为 $`(\frac{1}{3},\frac{1}{3},\frac{1}{6},\frac{1}{6})`$，故上下界同时重合于

```math
H\!\left(\frac{1}{3},\frac{1}{3},\frac{1}{6},\frac{1}{6}\right) = \frac{2}{3}\log_2 3 + \frac{1}{3}(\log_2 3 + 1) = \log_2 3 + \frac{1}{3}.
```

结合 [1] Lemma 2.1（退化单调性）与 Theorem 5.3（半周长律），立即证得 $`H(T_{P_{\mathrm{Renou}}}(u); x_{\triangle}) \ge (\log_2 3 + \frac{1}{3})\frac{P}{2}`$。$`\blacksquare`$

同样机制借助环上 $`(2k+1)`$-元循环 Token 分布可推广至 Renou 原文 [11] 的任意奇数环网络 $`C_{2k+1}`$。

---

## 4. 深层理论对照：量子膨胀与张量渐近谱

图 4 右侧揭示了一个关键现象：为何 $`u^2 = 0.50`$（存在经典 2-bit 模型）和 $`u^2 = 0.90`$（Renou [11] 证明不存在任何维数的经典三局域模型）在 CVZ 量子泛函下拥有相同的谱价 $`2.0000`$？以下命题揭示代数机制，随后的结构评注对比两种多拷贝范式的差异。

**命题 7（$`P_{\mathrm{Renou}}(u)`$ 的 $`m=4`$ 带符号实张量网络重构）.** *将两量子比特贝尔态密度矩阵 $`\rho_{\Phi^+}`$ 展开到 **4 维实矩阵标准正交基** $`O_0 = |0\rangle\langle 0|,\; O_1 = |1\rangle\langle 1|,\; O_2 = \frac{|0\rangle\langle 1|+|1\rangle\langle 0|}{\sqrt{2}},\; O_3 = \frac{|0\rangle\langle 1|-|1\rangle\langle 0|}{\sqrt{2}}`$ 中，恒有 $`\rho_{\Phi^+} = \frac{1}{2}\sum_{\mu=0}^3 O_\mu \otimes O_\mu`$。需要特别注明：$`O_3`$ 是**实反对称（反厄米，$`O_3^\dagger = -O_3`$）算符**而非厄米算符；局部张量 $`W_{a, \mu_k, \mu_i} = \frac{1}{2}\mathrm{Tr}[E_a(O_{\mu_k} \otimes O_{\mu_i})]`$ 保持实数权重依赖 Renou 协议的**实对称 POVM**（对一般含 $`\sigma_y`$ 分量的复厄米 POVM 会出现纯虚数项；若改用带符号的厄米泡利基展开 $`\rho_{\Phi^+} = \frac{1}{4}(I\otimes I + \sigma_x\otimes\sigma_x - \sigma_y\otimes\sigma_y + \sigma_z\otimes\sigma_z)`$，则对任意复厄米 POVM 均保持实数符号权重）。由于 $`O_2, O_3`$ 含有负矩阵元，上述展开构造出对一切 $`u^2 \in [0, 1]`$ 均与 $`P_{\mathrm{Renou}}(u)`$ 相等（实测 $`\ell_1`$ 误差 $`1.38\times 10^{-16} \sim 3.76\times 10^{-16}`$）的 2-bit/边（$`m=4`$）带符号实伪经典网络模型（$`\sim 10^{-16}`$ 仅为双精度浮点舍入误差）。Strassen–OpenAI 谱体系允许实/复域上任意可逆线性基变换（$`\mathrm{GL}`$），因而不再保留经典隐变量理论的概率非负性约束（$`P_A(a|\beta,\gamma) \ge 0`$）与量子理论的半正定锥（$`\mathrm{PSD}`$）。*

在图 4 右侧的数值检验中，采用参数层级嵌入（$`m=2 \hookrightarrow 4 \hookrightarrow 6`$）与解析梯度双向同伦搜索后，非负经典三局域模型在 $`u^2 = 0.50`$ 处收敛（$`m=4`$ 误差 $`7.65\times 10^{-5}`$，$`m=6`$ 误差 $`2.90\times 10^{-5}`$），并在整个区间形成满足单调性（$`m=6 \le m=4 \le m=2`$）的平滑拱形残差带（$`m=4, 6`$ 在 $`u^2 = 0.68`$ 处峰值约 $`0.0245 / 0.0235`$，在 $`u^2 = 0.785`$ 处约 $`0.0221 / 0.0221`$，在 $`u^2 = 0.82`$ 处约 $`0.0205 / 0.0204`$，在 $`u^2 = 0.90`$ 处约 $`0.0170 / 0.0170`$，至 $`u^2 = 0.99`$ 处趋近于 $`0.0020`$）。需要做出如下两区区分：
- **在 $`u^2 \in (0.50, 0.785)`$ 非定域性未获证明区**：目前在理论上既未证明该区可经典实现，也尚未普遍证明其非定域。LHV-Net 神经网络搜寻 [16] 暗示该区间很大一部分大概率同样非定域，Renou–Beigi 的 token-counting 刚性框架 [17] 亦正朝此方向推进。因此，$`m=4, 6`$ 在此区间呈现的 $`\sim 0.01\text{–}0.024`$ 残差的物理解释尚不确定——它既可能源于有限字母表（$`m \le 6`$）容量不足，也可能反映了真非定域性；
- **在 $`u^2 > u^2_{\max} \approx 0.7850`$ 严格非定域区**：Renou et al. [11] 已从解析上严格证明对任意大经典隐变量维数 $`m \to \infty`$ 均不存在非负经典三局域模型。有限维优化（$`m \le 6`$）在该区域维持的 $`\sim 0.002\text{–}0.022`$ 非零残差（相对 $`m=4`$ 带符号实基恒等展开的 $`\sim 10^{-16}`$ 浮点舍入精度）则为上述已证的代数符号秩与非负概率锥分化提供了直观的**定量佐证**（有限维数值曲线本身不作为 $`m \to \infty`$ 不可实现性的证明）。

**结构评注（多拷贝范式与维数敏感性对比）.** 除命题 7 所揭示的正定锥抹除机制外，以下两点结构差异同样阻止张量渐近谱直接充当维度无关的经典/量子（C/Q）非定域性判据：

1. **并行多拷贝编码（$`G^{\otimes m}`$） vs. 非扇出量子膨胀（Non-Fan-Out Inflation）**：OpenAI 渐近谱的多拷贝极限 $`\lim_{m\to\infty} \frac{1}{m}H(T^{\otimes m})`$ 在固定因果图拓扑下并行堆叠 $`m`$ 份网络，允许各方对收到的全部 $`m`$ 份系统实施联合纠缠线性操作。而在 Wolfe et al. [12] 的量子膨胀（Quantum Inflation）中，假想实验禁止跨拷贝的联合测量，而是拆散原网络并将多份独立量子源交叉重连到同一观察者的多份副本仪器上：经典扇出膨胀允许复制隐变量到多个测量装置，量子力学可违背其不等式；量子非扇出膨胀遵守量子不可克隆定理，依赖纠缠单配性与算符对易性 $`[H^{i,j}, H^{k,l}]=0`$ 锁定无维度限制的量子可行边界。

2. **维度敏感容量 vs. 维度无关因果结构**：张量渐近谱度量对数维度与信道容量（一旦允许无限维源 $`d_e \to \infty`$，任意分布的欧氏上界退化为 $`+\infty`$）；而量子膨胀与希尔伯特空间维数（或隐变量字母表大小）无关，专精于固定因果拓扑与正定概率锥下的非定域性与真网络纠缠检验。

![示意图 2：多拷贝因果网络极限的两种分岔范式与正交融合逻辑](fig4a_paradigm_bifurcation.png)

示意图 2：多拷贝因果网络极限的两种分岔范式与 $`(c_{\mathrm{edge}}, V)`$ 二维相图正交融合逻辑。

![图 4：Renou 分布族 CVZ 饱和、Token 手性跃迁与经典非负锥 vs 代数符号秩对比](fig4_renou_rgb4_chiral_spectrum.png)

图 4：左图展示 Renou 分布族 $`P_{\mathrm{Renou}}(u)`$ 在 $`u^2 \in [0.50, 0.99]`$ 上振幅谱价 $`H/(P/2) \equiv 2`$、概率 CVZ 量子泛函数值饱和于 $`2.00000`$（受限于局域 4-输出维数 $`\log_2 4 = 2`$），以及 Token 扇区在 $`u^2=0.5`$ 处的 $`\log_2 3 \to \log_2 3 + 1/3`$ 手性跃迁（注：Token 红色曲线绘制的是由定理 6 锁定的解析闭式值，非数值拟合输出）；右图对比 2-bit ($`m=4`$) 带符号实张量网络（源于 4 维实矩阵标准正交基恒等式，$`\ell_1`$ 误差全程为 $`\sim 10^{-16}`$ 浮点舍入精度）与非负经典三局域模型（$`m=2,4,6`$，经层级嵌入双向同伦优化呈现 $`m=6 \le m=4 \le m=2`$ 单调性）：$`u^2 \in (0.50, 0.785)`$ 的 $`\sim 0.02`$ 拱形残差物理解释尚待确定，而 $`u^2 > 0.785`$ 的非零残差则在 Renou $`m \to \infty`$ 不可实现定理 [11] 下定量佐证了代数符号秩与非负概率锥的分化。

---

## 5. 高维几何延拓与总结展望

作为上述几何框架在高维多节点网络中的自然延拓，图 5 汇总了高维正 $`(N-1)`$-单形均值宽度律 $`W(\Delta^{N-1})`$、$`|W_N\rangle`$ 态欧氏谱价包络（见第 2.4 节式 (12)）与任意 $`N`$-节点环网 $`C_N`$ 的纠缠提纯速率对比。

![图 5：高维正单形均值宽度律、|W_N> 包络与环网速率对比](fig5_high_dim_cycle_simplex_geometry.png)

图 5：左图给出正 $`(N-1)`$-单形高斯均值宽度 $`W(\Delta^{N-1})`$（$`N=2\dots 16`$，在 $`N=2,3,4`$ 时分别为 $`1.0000, 1.5000, 1.8245`$）及其渐近线 $`\sqrt{2\pi\ln N}`$，并标出 $`|W_N\rangle`$ 欧氏下界在 $`k=5`$ 处的平台值 $`1.488111`$ bits（见第 2.4 节式 (12)）；右图展示 $`N=3\dots 12`$ 环网中 Behrend 球面哈希后选择渐近催化 SLOCC 代数指数（$`R \equiv 2`$，物理成功概率随拷贝数指数衰减）与确定性边不交生成树 LOCC 打包速率（$`N/(N-1)`$，成功概率为 1）之比 $`2(N-1)/N \to 2\times`$。

### 5.1 关键结论与开放方向

1. **几何不变量与因果膨胀的互补结构**：OpenAI（2026）[1] 的张量欧氏几何（并条件性结合未经同行评议预印本 [3, 4] 及 [5, 6] 的矩形矩阵乘法指数刻画）为量子网络提供了非凸、维度敏感、催化不变的容量下界体系（以 $`\mathcal{D}_3`$ 透镜与 $`C_4`$ 勾股边界为代表）；它与 Wolfe–Navascués 量子膨胀 [12, 13] 分别从“信道资源容量”和“概率正定单配性”两方面约束可行区域，构成正交的二维联合相图。
2. **两项开放数学问题**：
   - **开放猜想 1（三体透镜内部可实现性）**：$`\mathcal{D}_3`$ 是否严格等于 $`\mathcal{L}`$，抑或 $`\mathcal{L}`$ 内部存在无法由单个归一化谱点实现的区域？
   - **开放猜想 2（保正定锥的渐近谱构造）**：构造在映射限制中仅允许完全正定保迹（CPTP）映射的“正定渐近谱”，或探索将欧氏谱价容量不等式与 Navascués 量子膨胀 SDP 约束联合纳入统一的混合可行域分析，有望在“有限边容量 + 真非定域性”联合区域导出更紧致的分析判据。

### 5.2 数据与代码可用性

本技术记录全部数值校验（包括 $`\mathcal{L}`$ 穹顶恒等式采样、$`H=1200`$ 费米态计数、6 量子比特 $`W_6`$ $`\mathrm{AME}(6,2)`$ 构造、$`64\times 64`$ 环形膨胀 SCS SDP、Renou 同伦拟合及高维单形高斯积分）的完整源代码已固化于 [run_experiments.py](run_experiments.py)，数值结果快照固化于 [numerical_results.json](numerical_results.json)，与全部图表（`fig0`–`fig5`、`fig4a`）及独立核查记录 [核查报告_Exp1与Exp4核心数学断言核验.md](reviews/核查报告_Exp1与Exp4核心数学断言核验.md) 一并公开于仓库 https://github.com/MoxBronstein/euclidean-tensor-spectrum-quantum-networks ，实验结果均可按说明复现。

---

## 6. 参考文献

[1] OpenAI. Euclidean geometry in the asymptotic spectrum of tensors. OpenAI Math Release Preprint, Nov 24, 2026. https://github.com/openai/math/blob/main/preprints/Euclidean-geometry-in-the-asymptotic-spectrum-of-tensors-November-24-2026/paper.pdf

[2] OpenAI. An upper bound of 9/4 for the matrix multiplication exponent. OpenAI Math Release Preprint, Oct 2, 2026. https://github.com/openai/math

[3] OpenAI. The matrix multiplication exponent is nine fourths. OpenAI Math Release Preprint, Nov 24, 2026. https://github.com/openai/math

[4] V. Vassilevska Williams. The exponents for rectangular matrix multiplication are also tight. MIT CSAIL note, 2026. https://people.csail.mit.edu/virgi/rectangularmultopt.pdf

[5] P. Uznański. Rectangular matrix multiplication from polynomial products. arXiv:2610.10494v2, 2026. https://arxiv.org/abs/2610.10494

[6] A. Amanov, M. van den Berg, and J. Zuiddam. Multiplying matrices via polynomials: exposition and barriers. arXiv:2610.30054, 2026. https://arxiv.org/abs/2610.30054

[7] V. Strassen. Degeneration and complexity of bilinear maps: some asymptotic spectra. J. Reine Angew. Math., 413:127–180, 1991. https://doi.org/10.1515/crll.1991.413.127

[8] M. Christandl, P. Vrana, and J. Zuiddam. Universal points in the asymptotic spectrum of tensors. J. Amer. Math. Soc., 36(1):31–79, 2023. https://arxiv.org/abs/1709.07851

[9] P. Vrana and M. Christandl. Asymptotic entanglement transformation between W and GHZ states. J. Math. Phys., 56:022204, 2015. https://arxiv.org/abs/1310.3244

[10] F. A. Behrend. On sets of integers which contain no three terms in arithmetical progression. Proc. Natl. Acad. Sci. U.S.A., 32(12):331–332, 1946. https://doi.org/10.1073/pnas.32.12.331

[11] M.-O. Renou, E. Bäumer, S. Boreiri, N. Brunner, N. Gisin, and S. Beigi. Genuine quantum nonlocality in the triangle network. Phys. Rev. Lett., 123:140401, 2019. https://arxiv.org/abs/1905.04902

[12] E. Wolfe, A. Pozas-Kerstjens, M. Grinberg, D. Rosset, A. Acín, and M. Navascués. Quantum inflation: A general approach to quantum causal compatibility. Phys. Rev. X, 11:021043, 2021. https://arxiv.org/abs/1909.10519

[13] M. Navascués, E. Wolfe, D. Rosset, and A. Pozas-Kerstjens. Genuine network multipartite entanglement. Phys. Rev. Lett., 125:240505, 2020. https://arxiv.org/abs/2002.02773

[14] T. Kraft, S. Designolle, C. Ritz, N. Brunner, O. Gühne, and M. Huber. Quantum entanglement in the triangle network. Phys. Rev. A, 103:L060401, 2021. https://arxiv.org/abs/2002.03970

[15] A. Tavakoli, A. Pozas-Kerstjens, M.-X. Luo, and M.-O. Renou. Bell nonlocality in networks. Rep. Prog. Phys., 85:056001, 2022. https://arxiv.org/abs/2104.10700

[16] T. Kriváchy, Y. Cai, D. Cavalcanti, A. Tavakoli, N. Gisin, and N. Brunner. A neural network oracle for quantum nonlocality problems in networks. npj Quantum Inf., 6:70, 2020. https://arxiv.org/abs/1907.10552

[17] M.-O. Renou and S. Beigi. Network nonlocality via rigidity of token-counting and color-matching. Phys. Rev. A, 105:022408, 2022. https://arxiv.org/abs/2202.00905
