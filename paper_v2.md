# 张量渐近谱中的欧几里得几何与量子网络非定域性：纠缠几何禁区、手性谱跃迁与量子膨胀的深层对偶（V2 定稿）

**作者**：Carbon Neon Hydrogen  
**版本**：研究论文预印本 V2（理论推演与数值验证综合定稿）

> **核心物理提要**：我们将 OpenAI（2026 年 11 月）《张量渐近谱中的欧几里得几何》中关于实希尔伯特空间张量对数谱价 $`H(T; x) = W(S)\log_2 F_S(T)`$ 的三大支柱——**三角形半周长律（Triangle Semiperimeter Law）**、**高维欧氏均值宽度律（Mean-Width Law）**与**非正曲率 / 平移交叉分解（CAT(0) & Shifted Crossing）**——系统引入量子网络的因果结构、真网络多体纠缠（GME / GNME）与无输入量子网络非定域性研究。结合同日伴随工作 `[27]` 中任意域上矩形矩阵乘法指数的闭式刻画及 Vassilevska Williams（MIT）对其匹配下界与 $\alpha=1/2$ 的独立确认，我们证明并数值验证了四项核心物理结论：
> 1. **三体量子网络谱线透镜 $`\mathcal{D}_3 \subseteq \mathcal{L}`$ 与催化不可逆性**：任意纯两体三角形网络 $|\triangle(a,b,c)\rangle$ 与矩形矩阵乘法张量 $\langle 2^c, 2^a, 2^b\rangle$ 同构；其归一化线价三元组集合 $`\mathcal{D}_3`$ 满足 $`\mathcal{D}_3 \subseteq \mathcal{L}`$ 且 $`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$，精确夹在“欧氏半周长下底面（$\sum D_e \ge 2$）”与矩形矩阵乘法指数闭式公式诱导的“矩形指数对偶上穹顶（$\sum \arcsin\sqrt{D_e} \le \pi$）”之间，直接导出三角形网络与 $`\mathrm{GHZ}_2`$ 之间**在允许任意量子催化与渐近多拷贝下依然存在的绝对不可逆相变**（最高往返催化效率 $\eta_{\max} = 8/9$，损失 $1/9$）。
> 2. **多节点环网超激活与 $C_4$ 勾股干涉相变**：利用 Crofton 超平面积分与 Behrend 欧氏球面集构造，在统一的欧氏几何谱价框架下证明**所有奇环与偶环网络 $C_N$（$N \ge 3$）对 $`\mathrm{GHZ}_2^{(N)}`$ 的渐近催化 SLOCC 提纯容量均精确饱和半周长上界 $R = 2$**（相比确定性边不交生成树 LOCC 打包速率 $N/(N-1)$ 实现高达 $2\times$ 的速率提升）；在四节点交叉路由 $C_4$ 上，欧氏二维谱平面在单割界完全失效时给出精确的**勾股量子干涉帕累托圆弧**及非对称**死区相变**（$`\rho_+ < |t-u|`$ 时干涉零增益）。
> 3. **Renou / RGB4 概率张量的手性跃迁**：在 Renou et al. (2019) 无输入三角形分布 $P_{\mathrm{Renou}}(u)$ 中，量子振幅张量 $T_{\mathcal{A}}(u)$ 的欧氏谱价对所有 $u$ 恒为 $P$；经 Born 规则平方后，Token 扇区在 $u^2=1/2$ 处从全置换张量 $`T_{S_3}`$（对角提取率 $\log_2 3 \approx 1.5850$ bits）发生不连续的**手性对称破缺跃迁**，对一切 $u^2 \in [0, 1] \setminus \{1/2\}$ 精确同构于紧致手性张量 $T_{\mathrm{chir}}$（经非对称单射权重与 Strassen 上下界夹逼严格证得 $`\log_2 \underline{Q}(T_{\mathrm{chir}}) = \log_2 3 + 1/3 \approx 1.9183`$ bits），且整个分布族在 $u^2 \in [0.50, 0.99]$ 上始终饱和 CVZ 量子泛函 $`\log_2 F_{(1/3,1/3,1/3)} = 2.0000`$。
> 4. **量子膨胀（Wolfe 2021）与张量渐近谱的三重物理分化**：深刻剖析了为何 Strassen–OpenAI 张量渐近谱天然刻画“有限边容量与催化 SLOCC 几何障碍”，却无法直接充当无维度上限的经典–量子（C/Q）非定域性判据——根源在于**正定锥擦除（$`\mathbb{R}_{\ge 0}`$ / PSD $\to \mathrm{GL}$ 符号秩）**、**并行多拷贝纠缠操作 vs. 不可克隆重连（Non-Fan-Out Inflation）**以及**维度敏感 vs. 维度无关**的机制差异，并据此绘出融合两者的二维联合相图 $(c_{\mathrm{edge}}, V)$。

---

## 1. 引言与理论映射：从算术复杂性几何到量子网络因果图

传统多体纠缠与 Bell 非定域性将所有观察者置于**单一全局公共源（Common Source）**的因果辐射下；而在当代量子互联网与因果推断范式（Tavakoli et al. 2022 `[2104.10700]`）中，分布在不同空间节点 $`V = \{v_1, \dots, v_N\}`$ 上的观察者仅通过若干**相互独立的局域量子/经典源** $e \in E$ 相连，形成有向无环图（DAG）或量子超图网络 $G = (V, E)$。由于独立源乘积约束使可实现态集合与关联分布集合成为**非凸代数簇（Semialgebraic Sets）**，传统线性 Bell 不等式与基于全分划的纠缠目击者几乎全面失效。

另一方面，OpenAI（2026 年 11 月 24 日）在《Euclidean geometry in the asymptotic spectrum of tensors》（下文简称 **OpenAI 主论文**）中为多指标张量 $`T \in \bigotimes_{v \in V} \mathbb{F}^{d_v}`$ 建立了一套普适的对数谱价理论（Spectral Prices）：在任意实希尔伯特空间 $K$ 中为张量腿指派空间坐标 $`x = (x_1, \dots, x_r)`$，存在与一切有限支持子集 $S \subset K$ 相容的局域线性单调不变量（对数谱点）

$$
H(T; x) = W(S)\,\log_2 F_S(T),
$$

满足三条核心公理与两条几何定律：
1. **直和与张量积规则**：$`F_S(X \otimes Y) = F_S(X)F_S(Y)`$，$`F_S(X \oplus Y) = F_S(X) + F_S(Y)`$，使得 $H(X \otimes Y; x) = H(X; x) + H(Y; x)$，且局域线性映射（SLOCC / 限制 $X \le Y$）只能降低谱价：$H(X; x) \le H(Y; x)$。
2. **欧氏两点线距律与多点均值宽度律（OpenAI 主论文 Theorem 1.1 & Theorem 5.3）**：两点之间的二元最大纠缠流（Binary Wire）$`E_{uv}(2) = |00\rangle_{uv} + |11\rangle_{uv}`$ 的谱价精确等于其欧氏距离 $`\|x_u - x_v\|_2`$；而由子集 $S \subseteq V$ 共享一个 $q$ 维公共标签的 $\mathrm{GHZ}$ 型对角张量 $`\Delta_S(q) = \sum_{j=1}^q \bigotimes_{v \in S} |j\rangle_v`$ 的谱价，精确等于节点凸包 $\mathrm{conv}(x_S)$ 的**归一化高斯均值宽度（Gaussian Mean Width）**：

   $$
   H(\Delta_S(q); x) = W(\{x_v : v \in S\}) \log_2 q, \qquad W(S) = \sqrt{2\pi}\,\mathbb{E}_{g \sim \mathcal{N}(0, I_D)}\!\left[\max_{s \in S} \langle g, s - s_0 \rangle\right].
   $$

   特别地，对于平面上的凸多边形（包括三角形，已由 `TriangleSemiperimeter.lean` 形式化验证），均值宽度退化为**半周长（Semiperimeter）**：$`W(\{x_1, \dots, x_k\}) = \frac{1}{2}\mathrm{per}(\mathrm{conv}(x))`$；对于 $N$ 维单纯形上的常规排列，则需要完整的高维高斯极大值积分。
3. **非正曲率 CAT(0) 与平移交叉分解（OpenAI 主论文 Section 3–4）**：任何可等距嵌入谱空间的路径测地线满足联合凸性（Corollary 3.4），而四端子两线交叉张量 $`E_{X_+X_-}(d_X) \otimes E_{Y_+Y_-}(d_Y)`$ 的平移分解（Theorem 4.1）迫使任何二维谱平面满足平行四边形法则，从而任意完备测地谱空间满足四点/中点非正曲率（Alexandrov CAT(0)，Theorem 4.3 & Lemma 4.4）。

### 1.1 量子网络元素到欧氏张量谱的精确字典

```mermaid
flowchart LR
    subgraph QN["量子网络物理概念"]
        Q1["独立两体纠缠源 σ_uv（Schmidt 秩 r_e）"]
        Q2["多体 GHZ_q 公共源 Δ_S(q)"]
        Q3["节点局域量子操作 / 渐近催化 SLOCC"]
        Q4["量子关联张量 / 振幅张量 T_A 或 T_P"]
        Q5["混合态与全局共享随机性 Λ"]
    end

    subgraph ES["OpenAI 欧氏张量谱对应物"]
        E1["欧氏边线（Wire）E_uv(r_e)，代价 ||x_u - x_v|| log2(r_e)"]
        E2["多点共享对角 Δ_S(q)，代价 W(x_S) log2(q)"]
        E3["局域线性限制 X <= Y 与渐近谱单调性 H(X) <= H(Y)"]
        E4["张量放置 x: V -> R^D 下的多谱点下界 sup_x H(T; x)"]
        E5["Liouville 算子空间 |rho>> 与共享标签均值宽度代价"]
    end

    Q1 <--> E1
    Q2 <--> E2
    Q3 <--> E3
    Q4 <--> E4
    Q5 <--> E5
```

这一字典揭示了一个极其深刻的结构事实：**欧氏空间中的任意节点放置 $x : V \to \mathbb{R}^D$，本质上充当了“无穷多组连续超平面割与非局域谱泛函的统一几何参数化”**。当物理节点被摆放在欧氏空间的不同几何构型（线段、锐角三角形、三维四面体、$(N-1)$-维正单形）时，每一组欧氏坐标自动生成一条关于量子网络资源分布的合法不等式！

---

## 2. 核心追问一：态制备几何禁区、催化不可逆性与高维网络边界

### 2.1 催化与边界 Closure 下的绝对性：为什么欧氏谱价能绕过单拷贝限制？

考虑一个任意图网络 $G = (V, E)$，每条边 $e = (u, v)$ 分发 Schmidt 秩为 $r_e$ 的纯两体纠缠态 $`|\psi_e\rangle_{uv}`$（至多受限于边容量 $`C_e = \log_2 r_e`$ ebits），各节点执行任意局域线性操作（涵盖所有确定性或后选择 SLOCC、任意量子催化态 $|C\rangle$ 的借用与归还，甚至在 Zariski 闭包的无限精度近似意义下制备目标态 $|\Psi\rangle$）。

**基本几何障碍定理（Geometric Network Capacity Bound）**：若 $|\Psi\rangle$ 可由网络态 $`\bigotimes_{e \in E} |\psi_e\rangle`$ 经由任意渐近催化或边框（border）SLOCC 制备，则对于任意维度 $D \ge 1$ 和任意实欧氏放置 $x : V \to \mathbb{R}^D$，必有

$$
H(|\Psi\rangle; x) \le \sum_{e=(u,v) \in E} \|x_u - x_v\|_2 \,\log_2 r_e.
$$

*物理证明要点*：对任意非零量子催化剂 $|C\rangle$，Strassen 谱点公理给出 $1 \le C \le R(C)$，从而 $`F_S(C) \ge F_S(1) = 1 > 0`$ 且 $H(C; x) \ge 0$ 有限。由乘性 $`F_S(\Psi^{\otimes m} \otimes C) = F_S(\Psi)^m F_S(C)`$ 两边取对数并除以 $m \to \infty$，催化剂 $|C\rangle$ 的对数贡献精确抵消（$\frac{1}{m}H(C; x) \to 0$）。此外，OpenAI 主论文 **Lemma 2.1**（Section 2.2，固定放置下的 Zariski 闭包稳定性）保证了即便目标态仅在近似边界（如 $W$ 态通过 $\mathrm{GHZ}$ 极限或任意微扰制备）下达成，同一谱价上界依然严格成立。这正是单拷贝局域熵或有限维度证伪工具所不具备的**渐近催化绝对性**。

---

### 2.2 三角形网络谱线透镜 $`\mathcal{D}_3`$ 与催化不可逆性

对于最基本的三节点三角形网络 $J = \{A, B, C\}$，两体纠缠资源池 $`|\triangle(a, b, c)\rangle = |\Phi^+_{2^a}\rangle_{AB} \otimes |\Phi^+_{2^b}\rangle_{BC} \otimes |\Phi^+_{2^c}\rangle_{CA}`$ 在计算基下与 Strassen 矩形矩阵乘法张量 $\langle 2^c, 2^a, 2^b \rangle$ **完全同构**（下标对应关系：$A$ 持有 $(k,i)$，$B$ 持有 $(i,j)$，$C$ 持有 $(j,k)$）。

将三节点上所有满足 $`\varphi(\mathrm{GHZ}_2) = \varphi(\Delta_J(2)) = 2`$ 的归一化谱点 $\varphi$ 映射为线价三元组 $`D = (D_{AB}, D_{BC}, D_{CA}) \in [0, 1]^3`$（其中 $`D_{uv} = \log_2 \varphi(E_{uv}(2))`$）。我们结合 OpenAI 主论文（Section 5.1 & `TriangleSemiperimeter.lean`）的平直下底定理，以及任意域上精确矩形矩阵乘法指数 $\omega(F; x,y,z)$ 的完整刻画——其中匹配下界与 $\alpha=1/2$、$(1,k,1)$ 形状指数 $`1+k+\frac{1}{4k}`$ 由 Vassilevska Williams（MIT, *The exponents for rectangular matrix multiplication are also tight*）紧接着给出独立严格证明（上界此前已由 Uznański 与 Amanov–van den Berg–Zuiddam 确立），而 OpenAI 同日伴随工作 **`[27]`**（`ComparatorChallenges/MatrixExponent.lean`, 见 `OAI-lean-docs-107.md`）亦给出了任意域上的闭式公式——从而将三体网络线价体 $`\mathcal{D}_3`$ 精确刻画如下：

> **定理 1（三体量子网络谱线透镜 $`\mathcal{D}_3`$ 的凸包与双界刻画）**
> 记双面透镜紧致凸体为
>
> $$
> \mathcal{L} := \Big\{ (D_{AB}, D_{BC}, D_{CA}) \in [0, 1]^3 \;:\; D_{AB} + D_{BC} + D_{CA} \ge 2 \;\;\text{且}\;\; \arcsin\sqrt{D_{AB}} + \arcsin\sqrt{D_{BC}} + \arcsin\sqrt{D_{CA}} \le \pi \Big\}.
> $$
>
> 1. **平直欧氏下底（无条件成立）**：由 OpenAI 主论文 Section 5.1 与 `TriangleSemiperimeter.lean`（`two_le_sum_wire_logs`），所有归一化谱点均满足 $`\sum_e D_e \ge 2`$，且平底面 $`\{D \in [0,1]^3 : \sum_e D_e = 2\}`$ 上每一点均由平面三角形放置精确实现（OpenAI 主论文 Theorem 1.1 & 5.3）。
> 2. **矩形指数对偶上穹顶与凸包精确刻画（由 `[27]` 给出闭式刻画并经 MIT 独立后续工作确认）**：所有归一化谱点诱导出的三体线价体 $`\mathcal{D}_3 \subset [0, 1]^3`$ 满足
>
>    $$
>    \mathcal{D}_3 \subseteq \mathcal{L}, \qquad \mathrm{conv}(\mathcal{D}_3) = \mathcal{L},
>    $$
>
>    其中平直欧氏下底面与矩形指数对偶上穹顶（$`\sum_e \arcsin\sqrt{D_e} = \pi`$）上的暴露点均由合法归一化谱点实现（注意：$\mathcal{L}$ 是紧致凸集但非严格凸——除平底面外，上穹顶与立方体边面的交界还包含三条直线段 $(1,t,1-t)$、$(t,1,1-t)$、$(t,1-t,1)$，$t\in[0,1]$）。

*注（文献归因与曲率说明）*：OpenAI 主论文 PDF 本身**并未陈述或证明**矩形矩阵乘法指数 $\omega(x,y,z)$ 或 $\alpha = 1/2$（它仅在 Section 1.2 与 References 中引用伴随论文 `[24]`/`[27]`）；不过由于我们手头缺少 `[27]` 全文 PDF，仅能从 `OAI-lean-docs-107.md` 确认其声明范围，而 Virginia Vassilevska Williams 的 MIT 后续论文已独立证明匹配下界及 $\alpha=1/2$ 与 $(1,k,1)$ 指数 $`1+k+\frac{1}{4k}`$（与闭式公式完全吻合），从而使这一上穹顶界不再仅依赖 `[27]`。此外，主论文 Theorem 4.3 的 Alexandrov CAT(0) 非正曲率本质上是**四点 / 双测地线中点曲率约束**（Eq. (4.3)–(4.5)），并不对单个三角形三边距离给出任何上界（欧氏平面本身即 CAT(0)，恰对应下底面 $\sum D_e = 2$）；因此上穹顶 $\sum \arcsin\sqrt{D_e} = \pi$ 的代数起源完全是矩形矩阵乘法指数的 Legendre–Fenchel 对偶，而非 CAT(0) 曲率。

> **开放猜想 1（三体谱线透镜内部实现猜想）**
> 是否 $`\mathcal{D}_3`$ 本身恰好等于整个紧致凸体 $\mathcal{L}$（即 $`\mathcal{D}_3 = \mathcal{L}`$），抑或 $\mathcal{L}$ 严格内部存在无法由单个归一化谱点实现的点？正如 OpenAI 主论文 Section 1.1（pp. 2–3）指出的，两个谱点的乘积/几何平均一般不满足直和可加性，因此目前仅能由支撑函数与 Krein–Milman 定理严格推出 $`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$；任意内部点能否由单个谱点实现仍是一个开放问题。

**严格推导**：
1. **平直下底（OpenAI 主论文 Section 5.1 & `TriangleSemiperimeter.lean`）**：从任意三重 $2r$ 维边线 $\langle 2r, 2r, 2r\rangle$ 出发，利用不含三项等差数列（3-AP-free）的 Behrend / Salem–Spencer 集合可提取出 $\Delta_J(r^2)$（对数率 $2 \log r$），迫使所有归一化谱点满足 $`D_{AB} + D_{BC} + D_{CA} \ge 2`$。反过来，平面上任意满足三角不等式的三角形 $`(x_A, x_B, x_C) \subset \mathbb{R}^2`$ 在周长 $P = 2$ 的归一化下给出 $`D_{uv} = \|x_u - x_v\|_2`$，精确铺满平面三角形 $`\{D_{AB} + D_{BC} + D_{CA} = 2,\; 0 \le D_e \le 1\}`$，中心点为等边三角形 $(2/3, 2/3, 2/3)$。
2. **矩形指数对偶上穹顶（精确 $\omega(F; x,y,z)$ 的 Legendre–Fenchel 对偶，由 `[27]` 声明并经 MIT 独立工作确认下界）**：由 OpenAI 伴随工作 `[27]` 与 `OAI-lean-docs-107.md` 所列任意域 $F$ 上矩形矩阵乘法指数公式（排序 $x \ge y \ge z > 0$；与 Vassilevska Williams 的独立下界确认及 Uznański / Amanov–van den Berg–Zuiddam 上界吻合）：

   $$
   \sup_{D \in \mathcal{D}_3} (x D_1 + y D_2 + z D_3) = \omega(F; x, y, z) = x + y + \frac{\big[\max\big(0, (x+y)z - xy\big)\big]^2}{4xyz},
   $$

   其对偶指数为 $\alpha(F) = 1/2$。在非退化弯曲锥区 $(x+y)z > xy$（等价于 $`\frac{1}{z} < \frac{1}{x} + \frac{1}{y}`$）内，将目标函数展开为完全对称形式：

   $$
   \omega(F; x, y, z) = \frac{x+y+z}{2} + \frac{1}{4}\left(\frac{xy}{z} + \frac{yz}{x} + \frac{zx}{y}\right).
   $$

   作正代换 $x = qr,\; y = rp,\; z = pq$（$`(p,q,r) \in \mathbb{R}_{>0}^3`$ 满足严格三角不等式），对一切 $x,y,z>0$ 有 $`xD_1+yD_2+zD_3 \le \omega(F; x,y,z)`$ 当且仅当二次型

   $$
   4\big(\omega(x,y,z) - xD_1 - yD_2 - zD_3\big) = (p, q, r)\, M(D)\, (p, q, r)^T \ge 0, \qquad M(D) = \begin{pmatrix} 1 & 1-2D_3 & 1-2D_2 \\ 1-2D_3 & 1 & 1-2D_1 \\ 1-2D_2 & 1-2D_1 & 1 \end{pmatrix}.
   $$

   令 $`\theta_k = \arcsin\sqrt{D_k} \in [0, \pi/2]`$（从而 $`1 - 2D_k = \cos(2\theta_k)`$）。当 $`\sum_{k=1}^3 \theta_k = \pi`$ 时，$M(D)$ 退化为平面上三个夹角为 $2\theta_k$ 的单位向量的秩-2 Gram 矩阵（正半定），且对 $(x,y,z)$ 求偏导由包络定理给出穹顶支撑点的显式参数化：

   $$
   1 - D_1 = -\frac{(xy - xz - yz)(xy - xz + yz)}{4x^2 y z}, \quad 1 - D_2 = -\frac{(xy - xz - yz)(xy + xz - yz)}{4x y^2 z}, \quad 1 - D_3 = \frac{(xy - xz + yz)(xy + xz - yz)}{4x y z^2}.
   $$

   直接代数验证（数值校验误差 $4.44 \times 10^{-16}$）表明该曲面满足精确的 $3\times 3$ 相关矩阵边界秩-2 条件：

   $$
   (1 - D_{AB}) + (1 - D_{BC}) + (1 - D_{CA}) + 2\sqrt{(1 - D_{AB})(1 - D_{BC})(1 - D_{CA})} = 1 \;\Longleftrightarrow\; \sum_{e} \arcsin\sqrt{D_e} = \pi.
   $$

   反之，若某点 $D \in [0,1]^3$ 满足 $`\sum_k \theta_k > \pi`$，将各角适当缩小得到 $`\tilde{\theta}_k < \theta_k`$ 使 $`\sum_k \tilde{\theta}_k = \pi`$，沿该三角形核向量 $(p,q,r)$ 即可造出 $`x D_1 + y D_2 + z D_3 > x\tilde{D}_1 + y\tilde{D}_2 + z\tilde{D}_3 = \omega(x,y,z)`$。因此不等式 $`\sum_e \arcsin\sqrt{D_e} \le \pi`$ 构成上界闭凸体的**充要对偶刻画**。该穹顶在等边对称点 $(3/4, 3/4, 3/4)$ 处达到最高总价 $\sum D_e = \omega(1,1,1) = 9/4 = 2.25$，而在三个二分划割顶点 $(1,1,0), (1,0,1), (0,1,1)$ 处与欧氏平底锐利交汇。

**物理推论 1.1（三角网络与 $`\mathrm{GHZ}_2`$ 互化的催化不可逆性与双相变）**：
注意到任何线性目标函数在紧致集 $`\mathcal{D}_3`$ 与其闭凸包 $`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$ 上拥有**完全相同的极大值与极小值**，故以下催化速率对猜想 1 是否成立完全不敏感。考虑非对称两体纠缠三角形 $\triangle(1, 1, z)$（两条边各有 1 ebit，第三边有 $z \ge 0$ ebits）。由 Strassen 渐近谱极值定理（OpenAI 主论文 Lemma 2.2）：
- **前向提纯 $`\mathrm{GHZ}_2`$ 速率**（受限于欧氏平底最小值）：$`R(\triangle(1,1,z) \to \mathrm{GHZ}_2) = \min_{D \in \mathcal{D}_3} (D_1 + D_2 + z D_3) = \min(2, 1+z)`$；
- **反向从 $`\mathrm{GHZ}_2`$ 制备 $\triangle(1,1,z)$ 代价**（受限于矩形指数对偶上穹顶最大值）：$`R(\mathrm{GHZ}_2 \to \triangle(1,1,z)) = \omega(F; 1, 1, z)`$（当 $z \ge 1$ 时排序为 $(z, 1, 1)$，由公式得 $z + 1 + \frac{1}{4z} = \frac{(2z+1)^2}{4z}$）。

由此得到**往返催化转换效率** $`\eta(1, 1, z) = \frac{R(\triangle \to \mathrm{GHZ}_2)}{R(\mathrm{GHZ}_2 \to \triangle)}`$ 的精确解析分段律：

$$
\eta(1, 1, z) = \begin{cases} \dfrac{1+z}{2}, & 0 \le z \le \dfrac{1}{2} \quad\text{（线形区：第3边未突破对偶指数 }\alpha=1/2\text{）}, \\[8pt] \dfrac{4z(1+z)}{(2z+1)^2}, & \dfrac{1}{2} \le z \le 1 \quad\text{（弯穹爬坡区：}\omega\text{ 非线性开启）}, \\[8pt] \dfrac{8z}{(2z+1)^2}, & z \ge 1 \quad\text{（第3边过剩饱和区：提纯锁定于 }2\text{ ebits）}. \end{cases}
$$

该效率曲线在 $z = \alpha = 1/2$（$\eta = 3/4$）与 $z = 1$（等边峰值）处出现**两个非平凡相变拐点**，且全局最大催化效率严格封顶于 **$\eta_{\max} = \frac{8}{9} \approx 0.8889$**：即使允许无穷多拷贝和任意非零量子催化剂，两体环状因果源与三体公共源之间仍存在至少 $1/9$ 的不可逆纠缠损耗！

![三体谱线透镜 D3 与非对称三角网络催化不可逆性相变](fig1_spectral_lens_irreversibility.png)

*(图 1：左图以斜侧视角展示三体归一化谱线透镜体 $\mathcal{L} \subset [0,1]^3$ 的三维精确几何——橙色欧氏平面半周长底面、蓝色 $\sum \arcsin\sqrt{D_e} = \pi$ 矩形指数对偶上穹顶，以及连接 $(2/3,2/3,2/3)$ 与 $(3/4,3/4,3/4)$ 的 $\Delta\Sigma = 1/4$ 拱高辅助虚线；右图展示非对称网络 $\triangle(1,1,z)$ 的前向提纯率、反向形成代价及往返催化效率 $\eta(1,1,z)$，清晰呈现 $z=1/2$ 与 $z=1$ 处的双相变与 $8/9$ 不可逆天花板。数值检验显示穹顶代数恒等式在 50 个随机采样点上的最大误差为 $4.44 \times 10^{-16}$，峰值 $\eta_{\max} = 0.888594$ 在离散格点 $z=0.9980$ 处逼近精确值 $8/9$。)*

---

### 2.3 多节点环状网络 $C_N$ 的超激活与 $C_4$ 勾股量子干涉路由边界

从三角形 ($N=3$) 推广至一般多节点单圈环网 $C_N$（包括四方环 $C_4$ 与一般奇数/偶数环），如果采用确定性局域操作与经典通信（**LOCC**）下的直观图论打包策略——每次取 $N-1$ 条边组成生成树来分发 1 ebit 的 $N$ 体 $`\mathrm{GHZ}_2^{(N)}`$——则每拷贝 $C_N$ 网络的均摊提纯速率仅为 $\frac{N}{N-1} \xrightarrow{N\to\infty} 1$。然而，当允许**渐近催化后选择局域操作（SLOCC / 边框限制）**时，欧氏多边形半周长几何与数论集合编码揭示了统一的渐近极限：

> **定理 2（多节点环网 $C_N$ 的欧氏半周长统一界与 Behrend 渐近 SLOCC 饱和）**
> 1. **欧氏几何统一上界**：对于由两体等权源组成的环状网络 $C_N$，由 Crofton 超平面截割积分恒等式，$`W(\{x_1, \dots, x_N\}) \le \frac{1}{2}\sum_{j=1}^N \|x_j - x_{j+1}\|_2`$ 在任意维欧氏空间 $\mathbb{R}^D$ 中恒成立（当且仅当 $\{x_j\}$ 为平面凸 $N$ 边形顶点时取等号；OpenAI 主论文 Section 5.2, p. 27）。从而任意奇环与偶环的渐近催化 SLOCC $`\mathrm{GHZ}_2^{(N)}`$ 提纯容量严格受限于 $`R_{\mathrm{SLOCC}}(C_N \to \mathrm{GHZ}_2^{(N)}) \le 2`$。（*客观注记*：就单纯导出环网容量上界 $R \le 2$ 而言，仅对任一顶点（度为 $2$）取两体二分划割的纠缠熵上界即可直接得到；欧氏多边形半周长律与 Crofton 积分的深层价值在于将所有 $C_N$ 乃至一般带环/交叉图网络的容量障碍统一纳入连续凸包均值宽度框架。）
> 2. **基于 Behrend 球面集的普适渐近 SLOCC 饱和构造**：设 $B \subset \{1, \dots, \lfloor n/N \rfloor\}$ 是大小满足 $|B| = n^{1-o(1)}$ 的 Behrend 欧氏球面整数集（由于高维球面上不存在非平凡共线点，方程 $`v_1 + \dots + v_{N-1} = (N-1)u`$ 对 $`v_1,\dots,v_{N-1}, u \in B`$ 仅存在平凡全等解 $`v_1=\dots=v_{N-1}=u`$）。在 $C_N$ 的 $N$ 条 $n$ 维边线索引 $`(i_1, \dots, i_N) \in [n]^N`$ 上，各节点局域投影（SLOCC）保留条件 $`i_{j+1} - i_j \in B`$（对前 $N-1$ 个节点）及 $`i_1 - i_N \in \{-(N-1)u : u \in B\}`$（对第 $N$ 个节点）。则前 $N-1$ 个差值之和被迫等于 $(N-1)u$，由欧氏严格凸性强制所有连续差值相等，从而唯一确定全局 $n^{2-o(1)}$ 个互斥对角项！对多拷贝取极限，得到对**所有 $N \ge 3$（无论奇环还是偶环）**：
>
>    $$
>    R_{\mathrm{SLOCC}}\big(C_N \to \mathrm{GHZ}_2^{(N)}\big) \equiv 2 \quad \text{（精确饱和平面凸多边形半周长上界）}.
>    $$

这一发现意味着：随着环网节点数 $N$ 增大，确定性边不交生成树 LOCC 打包速率 $N/(N-1) \to 1$ 不断衰减，但**Behrend 球面哈希渐近 SLOCC 容量恒定锁死在 $R \equiv 2$**，两者的速率比 $\frac{2(N-1)}{N} \to 2\times$ 单调增长（见图 5 右）。值得注意的是，这一结果与 Renou et al. (2019) 中“奇数环与偶数环存在结构差异”的经典局域性论证形成鲜明对照——在催化渐近 SLOCC 态制备层面，Behrend 欧氏严格凸性统一了奇环与偶环！

更进一步，在四节点网络（$C_4$ 的四顶点 $`\{X_+, X_-, Y_+, Y_-\}`$）中，会出现一个**所有双体截割秩界（Flattening Rank Bounds）与 Kraft 熵判据均彻底失效、唯独真欧氏谱点才能捕捉的量子现象**。考虑两组正交交叉通信流 $`|\Phi^+\rangle_{X_+ X_-}^{\otimes nt} \otimes |\Phi^+\rangle_{Y_+ Y_-}^{\otimes nu}`$ 的相干叠加或中继分解：

$$
|T_{\mathrm{cross}}\rangle = |T_+\rangle + |T_-\rangle,
$$

其中 $|T_+\rangle$ 只允许跨越水平中继割 $`X_+Y_+ \mid X_-Y_-`$（对数秩至多 $n\rho_+$），$|T_-\rangle$ 只允许跨越垂直中继割 $`X_+Y_- \mid X_-Y_+`$（对数秩至多 $n\rho_-$）。任何只看单一二分划割的指标都将因“另一项可在该割上拥有满秩”而退化为平凡的 $`\rho_+, \rho_- \ge 0`$。

> **定理 3（$C_4$ 交叉路由的勾股量子干涉相变与非对称死区）**
> 在 OpenAI 的二维欧氏谱平面中，将 $`(X_+, X_-, Y_+, Y_-)`$ 以可调夹角 $\theta \in (0, \pi)$ 放置于 $`(\hat{v}_X, -\hat{v}_X, \hat{v}_Y, -\hat{v}_Y)`$（$`\langle \hat{v}_X, \hat{v}_Y \rangle = \cos\theta`$），并将两个中继分解中心放置于 $`\pm \varepsilon_\pm z_\pm`$（沿 $`z_\pm = \frac{t\hat{v}_X \pm u\hat{v}_Y}{\|t\hat{v}_X \pm u\hat{v}_Y\|_2}`$）。利用谱和上界（OpenAI 主论文 Eq. 2.3）与对所有 $\cos\theta \in [-1, 1]$ 求极值，结合 Theorem 4.1 费米子平移交叉构造的可达性，我们得到 $`(\rho_+, \rho_-)`$ 的**紧致分段帕累托相边界**：
>
> $$
> \rho_-(\rho_+) \ge \begin{cases} t + u, & 0 \le \rho_+ < |t - u| \quad\text{（非对称死区：量子干涉零增益）}, \\[6pt] \sqrt{2(t^2 + u^2) - \rho_+^2}, & |t - u| \le \rho_+ \le t + u \quad\text{（勾股量子干涉圆弧）}, \\[6pt] 0, & \rho_+ > t + u. \end{cases}
> $$

**物理直觉**：经典非相干时间共享仅能沿直线 $`\rho_+ + \rho_- = t + u`$ 权衡；而量子叠加态在 $|t-u| \le \rho_+ \le t+u$ 区间利用算符交叉项将带宽代价压缩为 $L^2$ 勾股和 $`\rho_+^2 + \rho_-^2 = 2(t^2 + u^2)`$（对称时 $(\sqrt{2}, \sqrt{2})$ 相对于经典 $(1,1)$ 需更高总和 $\sqrt{8} \approx 2.828$，但实现了同时在两路割上均小于 $t+u$ 的全双工压缩）。一旦一方负载超过另一方过多（$`\rho_+ < |t-u|`$），欧氏角度优化迫使 $\theta \to 0$ 或 $\pi$，相干干涉突然熄灭，进入平坦的**非对称死区**。

![C4 交叉路由勾股量子干涉帕累托边界与费米子平移交叉态计数检验](fig2_pythagorean_routing_c4.png)

*(图 2：左图展示对称 $(t=1,u=1)$ 与非对称 $(t=1.5,u=0.5)$ 下的勾股量子干涉帕累托曲线与经典凸包；右图展示我们用精确整数动态规划（直至费米模式截断 $H=1200$）验证 OpenAI 主论文 Theorem 4.1 中间态维度 $D(H)$ 的数值结果：$\log_2 D(H)/\sqrt{H}$ 在 $H=1200$ 时达到 $2.49260$，随 $O(\ln H/\sqrt{H})$ 修正单调收敛至精确解析常数 $c = \pi / (\sqrt{3}\ln 2) \approx 2.61676$。)*

---

### 2.4 基准多体纠缠态（$`W_N, RC_6, \mathrm{GHZ}_4, \mathrm{AME}(6,2)`$）及与 Kraft (2021) / Navascués (2020) 的系统比较

将高维均值宽度律应用于多体基准态，我们得到了多体目标态能否被纯两体源在催化渐近 SLOCC 下制备的精确谱价包络：

1. **$N$ 量子比特 $|W_N\rangle$ 态的几何包络与 $k=5$ 核心饱和**：
   对任意子集 $S \subseteq V$（$|S| \ge 2$），将 $V \setminus S$ 的量子比特局域投影至 $|0\rangle$ 得到 $|W_{|S|}\rangle$，再利用 Vrana–Christandl 对角渐近提取，上界由边界 SLOCC 退化 $`\Delta_V(2) \ge_{\mathrm{border}} |W_N\rangle`$ 给出：

   $$
   \max_{\substack{S \subseteq V \\ |S| \ge 2}} \left[ h_2\!\left(\frac{1}{|S|}\right)\, W\big(\{x_v : v \in S\}\big) \right] \;\le\; H(|W_N\rangle; x) \;\le\; W\big(\{x_v : v \in V\}\big).
   $$

   在单位边长正 $(N-1)$-单形 $\Delta^{N-1}$ 上，由精确一维数值积分 $W(\Delta^{N-1}) = \sqrt{\pi}\int_{-\infty}^\infty x\,N\,\phi(x)\,\Phi(x)^{N-1}\,dx$ 可知 $W(\Delta^{N-1}) \sim \sqrt{2\pi\ln N}$ 随 $N$ 无限增长（见 `numerical_results.json`：`W(2)=1.000000`, `W(3)=1.500000`, `W(4)=1.824520`, `W(5)=2.061301`）；然而下界因子 $h_2(1/k)W(\Delta^{k-1})$ 在 **$k = 5$ 时达到全局极大值 $1.488111$ bits**（$k=2,3,4,5$ 分别为 $1.0000, 1.3774, 1.4802, 1.4881$，对一切 $N \ge 5$ 下界锁死于 $1.488111$，图 5 左），揭示出大 $N$ 下 $|W_N\rangle$ 仅通过两值局域投影可认证的纠缠核集中在 5-体子空间。

2. **三夸特（6 量子比特）三强纠缠态的深度分裂：$RC_6$ vs. $`\mathrm{GHZ}_4`$ vs. $\mathrm{AME}(6,2)$**：
   在三角形网络中，考察三个拥有完全相同两体边缘熵 $(2, 2, 2)$ ebits（局域维数 $d=4$）的 6 量子比特纯态：六比特环簇态 $|RC_6\rangle$（3 个贝尔态 + 节点 $CZ$ 门）、四维 $`|\mathrm{GHZ}_4\rangle`$ 态，以及基于 6 顶点轮图 $W_6$ 构造的绝对最大纠缠态 $|\mathrm{AME}(6,2)\rangle$（我们数值验证其全部 $\binom{6}{3}=20$ 个三量子比特约化密度矩阵的冯·诺依曼熵均精确为 $3.000000$ bits）。
   - **单拷贝与 LOSR 层级（Kraft 2021 / Navascués 2020）**：借助极分解见跷法（See-Saw SVD）与 6 量子比特（$64\times 64$）环形膨胀半正定规划（Ring-Inflation SDP），我们复现并校验了：$|RC_6\rangle$ 的双态凸包重叠 $\mu^2 = 1.000000$（位于无共享随机性独立网 $\Delta_I$ 内），而 $`|\mathrm{GHZ}_4\rangle`$ 与 $|\mathrm{AME}(6,2)\rangle$ 的 $\mu^2$ 均严格封顶于 $0.500000$；对于 3 量子比特 $`|\mathrm{GHZ}_2\rangle`$ 与 $|W_3\rangle$，见跷 $\mu^2$ 分别为 $0.500000$ 和 $0.666667$，而 $64\times 64$ 环形膨胀 SDP 给出的任意维数无条件 LOSR 保真度上界分别为 $0.683018$（精确解析值 $\frac{1+\sqrt{3}}{4} = 0.683013$）与 $0.760217$。（注：我们核验发现 Navascués et al. `[2002.02773]` 原文第 4 页将 $\frac{1+\sqrt{3}}{4}$ 误印为 `0.6803`，真实值为 `0.683013`。）
   - **催化渐近欧氏谱层（OpenAI 2026 + `[27]`）**：在三角形半周长律下，三者享有完全相同的欧氏谱价 $H(|\Psi\rangle; x_{\triangle}) = P$（最小对称边容量 $c_{\min}^{\mathrm{Eucl}} = 1.0$ ebit）。然而在**反向催化转化**上出现深刻不对等：$`|RC_6\rangle \to 1\,\mathrm{GHZ}_4`$ 以速率 $1$ 可达（由独立单比特线收缩），而 $`|\mathrm{GHZ}_4\rangle \to |RC_6\rangle`$ 则必须付出额外的矩形指数对偶代价 $\omega(1,1,1)/2 = 9/8 = 1.125$！

3. **定理 4（Liouville 空间共享随机性–纠缠均值宽度权衡不等式）**：
   如何将 OpenAI 谱几何从纯态推广至 Kraft (2021) 讨论的混合态及**带全局共享随机性 $\Lambda$（信息量 $`B_\Lambda = \log_2 |\Lambda|`$ bits）的关联三角形网络 $\Delta_C$**？在加倍算符希尔伯特空间（Liouville 向量化 $\rho \mapsto |\rho\rangle\!\rangle$）中，任意无输入网络信道（CPTP）映射对应算符空间的局域线性限制。设每条边分发算符 Schmidt 秩为 $`R_{\mathrm{op}}(\sigma_{uv})`$ 的混合两体态，共有 $|\Lambda|$ 个经典广播标签，则在任意欧氏放置 $x: V \to \mathbb{R}^D$ 下必有：

   $$
   H\big(|\rho\rangle\!\rangle; x\big) \;\le\; \sum_{(u,v) \in E} \|x_u - x_v\|_2 \,\log_2 R_{\mathrm{op}}(\sigma_{uv}) \;+\; W\big(\{x_v\}_{v \in V}\big) \cdot B_\Lambda.
   $$

   这一不等式把 Kraft 的三体经典关联态 $`\rho_k^C = \frac{1}{k}\sum_{j=0}^{k-1} |jjj\rangle\langle jjj|`$ 定量地纳入同一几何框架：$\rho_k^C$ 的 Liouville 向量即 $\Delta_J(k)$，在周长为 $P$ 的等边三角形放置（每边长 $P/3$）下，其欧氏谱价 $`H(|\rho_k^C\rangle\!\rangle; x_{\triangle}) = \frac{P}{2}\log_2 k`$；代入 $B_\Lambda=0$ 的上界得 $`\frac{P}{2}\log_2 k \le \frac{P}{3}\sum_{e} C_e \implies \frac{1}{3}\sum_{e} C_e \ge \frac{1}{2}\log_2 k`$——这直接证明，即便允许任意局域操作（CPTP / 线性映射）与渐近多拷贝纠缠催化，在无共享随机性（$B_\Lambda=0$）时每条两体边平均至少仍需付出 $\frac{1}{2}\log_2 k$ 算符比特（对应算符 Schmidt 秩几何平均 $\ge \sqrt{k}$，三边总容量 $\ge \frac{3}{2}\log_2 k$）才能伪造出 $k$ 态经典关联，而全局共享随机性本身在欧氏几何中的精确单比特“价格”正是高斯均值宽度 $W(x)$！

| 目标量子态 | 局域维数 | $\mu^2$ (See-Saw 校验) | Navascués Eq. (9) 解析上界 | Ring-Inflation SDP 上界 | 欧氏纯态催化最小单边容量 $c_{\min}^{\mathrm{Eucl}}$ | 物理判定（单拷贝 LOSR vs. 渐近催化 SLOCC） |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| $`\lvert\mathrm{GHZ}_2\rangle`$ | $2 \subset 4$ | `0.500000` | `0.9372` ($\frac{4}{33}(6+\sqrt{3})$) | `0.683018` ($\frac{1+\sqrt{3}}{4}$) | `0.500000` ebit | 绝对单拷贝禁区；纯态渐近需每边 $0.5$ ebit (总和 $1.5$) |
| $`\lvert W_3\rangle`$ | $2 \subset 4$ | `0.666667` | — | `0.760217` (SCS SDP) | `[0.459148, 0.500000]` ebit | 绝对单拷贝禁区；border-SLOCC 可由 $`\mathrm{GHZ}_2`$ 退化 |
| $`\lvert\mathrm{GHZ}_4\rangle`$ | $4$ | `0.500000` | `0.855226` | — | `1.000000` ebit | 绝对单拷贝禁区；可由 $RC_6$ 渐近提纯 (1:1) |
| $`\lvert RC_6\rangle`$ | $4$ | `1.000000` | — | `1.000000` (可精确制备) | `1.000000` ebit | 位于 $\Delta_I$；但从 $`\mathrm{GHZ}_4`$ 逆制备需 $1.125$ 倍代价 |
| $`\lvert\mathrm{AME}(6,2)\rangle`$ | $4$ | `0.500000` | — | — (6 夸特高维待解) | `1.000000` ebit | 20 个三体边熵全为 $3.000000$ bits；单拷贝 $\Delta_C$ 之外 |

![基准三体态保真度与 (c_edge, V) 二维联合相图](fig3_state_prep_inflation_vs_euclidean.png)

*(图 3：左图并列对比五个基准态的单拷贝见跷保真度、环形膨胀 LOSR 上界与欧氏渐近最小单边容量；右图展示白噪声混合态 $\rho_V = V|\psi\rangle\langle\psi| + (1-V)\mathbb{I}/8$ 在**二维联合参数平面 $(c_{\mathrm{edge}}, V)$** 中的四个正交物理相区：水平边界 $V^*_{\mathrm{GHZ}} = \frac{1+2\sqrt{3}}{7} \approx 0.6377$（$V^*_W \approx 0.7260$）由无维度限制的单拷贝环形膨胀 LOSR 正定性决定，而**竖直边界 $c_{\mathrm{edge}} = 0.50$（及 $W_3$ 阈值带 $[0.4591, 0.50]$）严格标定纯态（$V=1$）在渐近催化 SLOCC 下的欧氏半周长容量下界**（不越界断言混合态在 $`V<1`$ 下的单拷贝容量阈值）。)*

---

## 3. 核心追问二：从态到关联——Renou / RGB4 概率张量嵌入与手性谱跃迁

现在把目光从量子态转向**无输入量子网络观测到的联合概率分布张量 $`T_P = \sum_{a,b,c} P(a,b,c)\,|a,b,c\rangle`$**（代表性例子为 Renou et al. (2019) `[1905.04902]` 与 Tavakoli et al. (2022) 中的 RGB4 分布族）。

### 3.1 有限信道容量的几何网络不等式

对于任意图网络 $G = (V, E)$ 上的**无输入**联合概率分布 $`P(a_1, \dots, a_N)`$：
- 若其由字母表大小为 $m_e$ 的**独立经典隐变量** $\{ \lambda_e \}$ 产生，则条件概率矩阵可写成非负秩-$m_e$ 收缩，故代数张量秩满足 $`T_P \le \bigotimes_{e \in E} E_e(m_e)`$。
- 若其由局域维数为 $d_e$（或算符 Schmidt 秩为 $`R_{\mathrm{op}}(\rho_e) \le d_e^2`$）的**独立两体量子源**产生，则 $`\mathrm{Tr}[(\bigotimes_e \rho_e)(\bigotimes_v E^{(v)}_{a_v})]`$ 直接将 $T_P$ 表示为边维数为 $`R_{\mathrm{op}}(\rho_e)`$ 的实线性张量网络。

由此立得**欧氏几何网络容量不等式**：在任意欧氏节点放置 $x: V \to \mathbb{R}^D$ 下，任何能由上述有限容量网络生成的概率张量必须满足

$$
H(T_P; x) \le \sum_{e=(u,v) \in E} C_e\,\|x_u - x_v\|_2,
$$

其中经典模型 $`C_e = \log_2 m_e`$（bits），量子模型 $`C_e = \log_2 R_{\mathrm{op}}(\rho_e) \le 2\log_2 d_e`$。一旦某观测分布违反该不等式（或超过某 $C_e$ 界限），即刻在**允许无穷块编码的意义下**排除了“给定边容量以下的无公共源网络模型”（若要由公共经典/量子多体源 $\Delta_V(M)$ 解释，至少需付出 $W(x)\log_2 M$ 的均值宽度代价）。

### 3.2 Renou / RGB4 分布族的“振幅–概率不对称性”与手性谱跃迁

Renou et al. (2019) 在三角形网络中让三条边各分发两量子比特贝尔态 $|\Phi^+\rangle = \frac{1}{\sqrt{2}}(|00\rangle+|11\rangle)$，各节点测量同一组依赖于参数 $u \in (0, 1)$（$v = \sqrt{1-u^2}$）的正交基：

$$
|\uparrow\rangle = |01\rangle, \quad |\downarrow\rangle = |10\rangle, \quad |\chi_0\rangle = u|00\rangle + v|11\rangle, \quad |\chi_1\rangle = v|00\rangle - u|11\rangle.
$$

（注：核验 Renou 原文 `[1905.04902]` 第 2 页 Theorem 1 公式可见分子中的 `6\sqrt{2}` 系印刷笔误；真正满足三次特征方程 $4(u^2)^3 + 9(u^2) - 9 = 0$ 的严格经典局域性阈值根为 $u_{\max}^2 = \frac{-3 + (9+6\sqrt{3})^{2/3}}{2(9+6\sqrt{3})^{1/3}} \approx 0.78500326$，当 $`u_{\max}^2 < u^2 < 1`$ 时 $P_{\mathrm{Renou}}(u)$ 不存在**任何维数**的经典三局域模型。）

我们将**量子振幅张量 $T_{\mathcal{A}}(u)$** 与**实验可观测概率张量 $`T_{P_{\mathrm{Renou}}}(u) = |\mathcal{A}|^2`$** 同时嵌入 OpenAI 欧氏谱几何，发现了极具启发性的“平方破缺与手性跳跃”现象：

> **定理 5（Renou / RGB4 族的振幅不变性与 Token 手性跃迁）**
> 1. **振幅张量的 $O(4)$ 不变刚性**：由于测量基矩阵 $U(u) \in O(4)$ 局域正交可逆，$`T_{\mathcal{A}}(u) = U(u)^{\otimes 3}|\triangle_2\rangle`$ 对一切 $u \in [0, 1]$ 均与 $\langle 2,2,2\rangle$ 局域同构，故其三角形欧氏谱价恒为最大值 $`H(T_{\mathcal{A}}(u); x_{\triangle}) \equiv P`$。
> 2. **Born 平方退化下的 Token 手性突变**：概率张量 $`T_{P_{\mathrm{Renou}}}(u)`$ 在计算基中按权重 $w(\uparrow) = w(\downarrow) = 0$、$`w(\chi_0) = w(\chi_1) = 1`$ 进行环面退化（toric degeneration，即令 $`|\chi_\ell\rangle \mapsto \epsilon|\chi_\ell\rangle`$，在 OpenAI 主论文 **Lemma 2.1** 闭包单调性下取 $\epsilon^1$ 主导阶），精确剥离出 12 项 Token 扇区 $T_{\mathrm{token}}(u)$（由 1 个 $\chi_\ell$ 与 1 个 $\uparrow$、1 个 $\downarrow$ 的 6 种空间排列构成）：
>
>    $$
>    8\,T_{\mathrm{token}}(u) = \big(|\uparrow,\downarrow,e_+\rangle + |\downarrow,e_+,\uparrow\rangle + |e_+,\uparrow,\downarrow\rangle\big) + \big(|\uparrow,e_-,\downarrow\rangle + |e_-,\downarrow,\uparrow\rangle + |\downarrow,\uparrow,e_-\rangle\big),
>    $$
>
>    其中 $`|e_+\rangle = u^2|\chi_0\rangle + v^2|\chi_1\rangle`$，$`|e_-\rangle = v^2|\chi_0\rangle + u^2|\chi_1\rangle`$。耦合矩阵 $`\begin{pmatrix} u^2 & v^2 \\ v^2 & u^2 \end{pmatrix}`$ 的行列式为 $2u^2 - 1$：
>    - **在经典对称奇点 $u^2 = \frac{1}{2}$**：行列式 $2u^2 - 1 = 0$，$`|e_+\rangle = |e_-\rangle =: |e\rangle`$，秩坍缩为 $1$，使 $T_{\mathrm{token}}(1/\sqrt{2})$ 退化为 6 项**全置换张量** $`T_{S_3} = \sum_{\pi \in S_3} |\pi(\uparrow,\downarrow,e)\rangle`$。取单射紧致权重 $\alpha(\uparrow,\downarrow,e) = (0,1,2),\; \beta(\uparrow,\downarrow,e) = (0,1,2),\; \gamma(\uparrow,\downarrow,e) = (-3,-2,-1)$（任意排列三元和恒为 $0$），由 Strassen (1991) `[38]` Theorem 5.3 与上支集泛函夹逼得其渐近对角提取率精确等于 $\log_2 3 \approx 1.5850$ bits。
>    - **对一切 $u^2 \in [0, 1] \setminus \{\frac{1}{2}\}$（特别是全部 $u^2 \in (\frac{1}{2}, 1)$）**：$2u^2 - 1 \neq 0$ 使 $`\{|e_+\rangle, |e_-\rangle\}`$ 保持线性无关，经局域 $`\mathrm{GL}_4^{\otimes 3}`$ 基变换后精确同构于 6 项**严格紧致手性张量（Strassen-tight Chiral Tensor）**：
>
>      $$
>      T_{\mathrm{chir}} = \big(|\uparrow,\downarrow,e_+\rangle + |\downarrow,e_+,\uparrow\rangle + |e_+,\uparrow,\downarrow\rangle\big) + \big(|\uparrow,e_-,\downarrow\rangle + |e_-,\downarrow,\uparrow\rangle + |\downarrow,\uparrow,e_-\rangle\big).
>      $$
>
>      其渐近对角提取率（对角下秩指数 $`\log_2 \underline{Q}(T_{\mathrm{chir}})`$）**严格等于**
>
>      $$
>      \log_2 \underline{Q}(T_{\mathrm{chir}}) = \log_2 3 + \frac{1}{3} \approx 1.9183 \text{ bits}
>      $$
>
>      （从而 $`H(T_{P_{\mathrm{Renou}}}(u); x_{\triangle}) \ge (\log_2 3 + \frac{1}{3})\frac{P}{2}`$）。若再联合 $`\{\chi_0, \chi_1\}^3`$ 全量子块进行 BFGS 优化，Christandl–Vrana–Zuiddam (CVZ) 量子泛函在整个区间 $u^2 \in [0.50, 0.99]$ 上恒定饱和最大值 $`\log_2 F_{(1/3,1/3,1/3)}(T_{P_{\mathrm{Renou}}}(u)) = \mathbf{2.00000}`$！

**Theorem 5(2) 完整闭环解析证明（非对称严格单射权重 + Strassen 1991 上下界夹逼）**：
1. **构造严格单射的 Strassen 紧致权重**：由于 $T_{\mathrm{chir}}$ 同时包含 $(\uparrow,\downarrow,e_+)$ 与 $(\downarrow,\uparrow,e_-)$，任意三方对称权重 $`w_A = w_B = w_C = w`$ 必迫使 $`w(e_+) = -(w(\uparrow)+w(\downarrow)) = w(e_-)`$，不可能单射。为此在有序基 $`(\uparrow, \downarrow, e_+, e_-)`$ 上打破三方对称性，取三方整数映射：

   $$
   \alpha(\uparrow,\downarrow,e_+,e_-) = (0,\; 1,\; 2,\; 3), \qquad \beta(\uparrow,\downarrow,e_+,e_-) = (0,\; 3,\; 5,\; 2), \qquad \gamma(\uparrow,\downarrow,e_+,e_-) = (-6,\; -2,\; -3,\; -1).
   $$

   三者像集分别为 $\{0,1,2,3\}$、$\{0,3,5,2\}$、$\{-6,-2,-3,-1\}$，各自严格单射；且逐项核验 $T_{\mathrm{chir}}$ 的全部 6 个支集三元组 $\Phi$ 均满足 $\alpha(a)+\beta(b)+\gamma(c) = 0$：

   $$
   (\uparrow,\downarrow,e_+):0+3-3=0,\quad (\downarrow,e_+,\uparrow):1+5-6=0,\quad (e_+,\uparrow,\downarrow):2+0-2=0,
   $$

   $$
   (\uparrow,e_-,\downarrow):0+2-2=0,\quad (e_-,\downarrow,\uparrow):3+3-6=0,\quad (\downarrow,\uparrow,e_-):1+0-1=0.
   $$

   因此 $T_{\mathrm{chir}}$ 满足 **Strassen (1991) `[38]` Theorem 5.3** 所需的全部严格紧致性前提。
2. **上下界双向夹逼**：记 $\mathcal{P}(\Phi)$ 为支集 $\Phi$ 上所有 6 维概率分布 $P$ 的集合，$`P_A, P_B, P_C`$ 为其三方边际分布，$H(\cdot)$ 为二进制香农熵（bits）。
   - **下界（Strassen 1991 `[38]`, Theorem 5.3）**：由 $T_{\mathrm{chir}}$ 的严格紧致性（单射权重之和为零），在对应概率分布的渐近多项式切片上执行无 3-AP 哈希提取，给出

     $$
     \log_2 \underline{Q}(T_{\mathrm{chir}}) \ge \max_{P \in \mathcal{P}(\Phi)} \min\big(H(P_A),\; H(P_B),\; H(P_C)\big).
     $$

   - **上界（Strassen 1991 `[38]`, Theorem 4.1 上支集泛函）**：因对称上支集泛函 $\zeta^{(1/3,1/3,1/3)}$ 为张量渐近谱上的合法谱点（在标准基下给出对角提取速率上界），有

     $$
     \log_2 \underline{Q}(T_{\mathrm{chir}}) \le \log_2 \zeta^{(1/3,1/3,1/3)}(T_{\mathrm{chir}}) \le \max_{P \in \mathcal{P}(\Phi)} \frac{H(P_A) + H(P_B) + H(P_C)}{3}.
     $$

   - **唯一极值分布**：轮换 $(A \to B \to C \to A)$ 与换位对合 $`(B \leftrightarrow C,\; e_+ \leftrightarrow e_-)`$ 均保持支集 $\Phi$ 不变，二者生成的 $S_3$ 群在 6 项支集 $\Phi$ 上**传递作用**。由香农熵严格凹性与 $S_3$ 对称不变性，目标函数的唯一极大值点必为均匀分布 $P \equiv \frac{1}{6}$，其三方边际均为 $(\frac{1}{3},\frac{1}{3},\frac{1}{6},\frac{1}{6})$，故上下界同时在均匀分布处重合于

     $$
     H\!\left(\frac{1}{3},\frac{1}{3},\frac{1}{6},\frac{1}{6}\right) = \frac{2}{3}\log_2 3 + \frac{1}{3}(\log_2 3 + 1) = \log_2 3 + \frac{1}{3}.
     $$

   再结合 OpenAI 主论文 **Lemma 2.1**（退化单调性）与 **Theorem 5.3**（半周长律），立即证得 $`H(T_{P_{\mathrm{Renou}}}(u); x_{\triangle}) \ge (\log_2 3 + \frac{1}{3})\frac{P}{2}`$。$\square$

（同样机制借助环上 $(2k+1)$-元循环 Token 分布可直接推广至 Renou 原文的任意奇数环网络 $C_{2k+1}$。）

---

## 4. 核心追问三：深层理论对照——Wolfe 量子膨胀 vs. OpenAI 张量渐近谱

尽管上述 CVZ 与 Token 谱价精确刻画了 $P_{\mathrm{Renou}}(u)$ 的高代数复杂性，但图 4 右 panel 揭示了一个**最根本的理论物理警示**：为什么 $u^2 = 0.50$（存在经典 2-bit 模型）和 $u^2 = 0.90$（Renou 严格证明**不存在任何维数的经典三局域模型**）在 CVZ 量子泛函下竟拥有**完全相同的谱价 $2.0000$**？

我们在表与图 4 右侧用直接数值实验给出了答案：

> **定理 6（张量渐近谱无法直接充当无维度约束 C/Q 判据的三重物理根源）**
> 1. **代数符号秩 vs. 非负/半正定锥的“正定性擦除”**：
>    将两量子比特贝尔态密度矩阵 $\rho_{\Phi^+}$ 展开到 4 维实算符正交基 $`O_0 = |0\rangle\langle 0|,\; O_1 = |1\rangle\langle 1|,\; O_2 = \frac{|0\rangle\langle 1|+|1\rangle\langle 0|}{\sqrt{2}},\; O_3 = \frac{|0\rangle\langle 1|-|1\rangle\langle 0|}{\sqrt{2}}`$ 中，得 $`\rho_{\Phi^+} = \frac{1}{2}\sum_{\mu=0}^3 O_\mu \otimes O_\mu`$。由于 $`O_2, O_3`$ 含有**负矩阵元**，令节点局部张量为 $`W_{a, \mu_k, \mu_i} = \frac{1}{2}\mathrm{Tr}[E_a(O_{\mu_k} \otimes O_{\mu_i})]`$，即可构造出对**一切 $u^2 \in [0, 1]$ 均与 $P_{\mathrm{Renou}}(u)$ 精确相等（实测 $\ell_1$ 误差 $1.38\times 10^{-16} \sim 3.76\times 10^{-16}$）的 2-bit/边（$m=4$）实符号伪经典网络模型**！Strassen–OpenAI 谱体系允许实/复域上任意可逆线性基变换（$\mathrm{GL}$），从而彻底擦除了经典局域隐变量理论的命脉——**概率非负性（$P_A(a|\beta,\gamma) \ge 0$）**与量子理论的**半正定锥（$\mathrm{PSD}$）**。
>    - **精细数值检验与两区严格区分**（图 4 右）：采用参数层级嵌入（$m=2 \hookrightarrow 4 \hookrightarrow 6$）与解析梯度双向同伦搜索后，非负经典三局域模型在 $u^2 = 0.50$ 精确收敛（$m=4$ 误差 $7.65\times 10^{-5}$，$m=6$ 误差 $2.90\times 10^{-5}$），并在整个区间形成严格单调（$m=6 \le m=4 \le m=2$）的平滑拱形残差带（$m=4, 6$ 在 $u^2 = 0.68$ 处峰值约 $0.0245 / 0.0235$，在 $u^2 = 0.785$ 处约 $0.0221 / 0.0221$，在 $u^2 = 0.82$ 处约 $0.0205 / 0.0204$，在 $u^2 = 0.90$ 处约 $0.0170 / 0.0170$，至 $u^2 = 0.99$ 处渐近贴近精确经典点 $m=2$ 的 $0.0020$）。这里必须做出**严谨的论证边界区分**：
>      - 在 **$u^2 \in (0.50, 0.785)$ 非定域性未获证明区**：目前在理论上既未证明该区可经典实现，也尚未普遍证明其非定域（事实上，LHV-Net 神经网络oracle数值搜索 `[1907.10552]` 暗示该区间很大一部分大概率同样非定域，而 Renou–Beigi 的 token-counting 刚性框架 `[2202.00905]` 亦正朝此方向推进）。因此，$m=4, 6$ 在此区间呈现的 $\sim 0.01\text{–}0.024$ 残差的物理解释尚不确定——它既可能源于有限字母表（$m \le 6$）容量不足，也可能本身即反映了真非定域性；
>      - 在 **$u^2 > u^2_{\max} \approx 0.7850$ 严格非定域区**：Renou et al. (2019) 已严格证明对**任意大经典隐变量维数 $m \to \infty$** 均不存在任何非负经典三局域模型——正是这片区域的非零残差（相对 $m=4$ 实符号网络全程 $\sim 10^{-16}$ 的零误差）才无条件敲定了代数符号秩与非负概率锥之间不可逾越的**“正定锥鸿沟”**！
> 2. **并行多拷贝编码（$G^{\otimes m}$） vs. 不可克隆重连（Non-Fan-Out Inflation）**：
>    OpenAI 渐近谱的多拷贝极限 $\lim_{m\to\infty} \frac{1}{m}H(T^{\otimes m})$ 是在**固定因果图拓扑下将 $m$ 份网络严格并行堆叠**，并允许每一方对收到的全部 $m$ 份量子系统实施**联合纠缠线性操作（Joint Entangling Operations across copies）**；而在 Wolfe et al. (2021) `[1909.10519]` 的**量子膨胀（Quantum Inflation）**中，假想实验禁止跨拷贝的联合测量，而是拆散原网络并将多份独立量子源**交叉重连（Rewiring）**到同一观察者的多份副本仪器上：
>    - **经典扇出膨胀（Fan-Out Inflation）**允许复制同一经典隐变量 $\alpha^{(1)}$ 到多个测量装置，量子力学（受量子不可克隆定理制约）可以违背其不等式；
>    - **量子非扇出膨胀（Non-Fan-Out Inflation）**严格遵守量子不可克隆定理（每份隐含子系统至多进入一个测量端口），从而依赖纠缠单配性（Monogamy）、算符对易性 $[H^{i,j}, H^{k,l}]=0$ 与 NPA / PPT 半正定规划来锁定无维度限制的量子可行边界。
> 3. **维度敏感容量（Capacity） vs. 维度无关因果结构（Dimension-Free Causality）**：
>    张量渐近谱天然度量对数维度与信道容量（一旦允许无限维源 $d_e \to \infty$，任意分布的欧氏上界退化为 $+\infty$）；而量子膨胀天然**与隐含空间维数无关**，专精于固定因果拓扑与正定概率锥下的非定域性与真网络纠缠检验。

```mermaid
flowchart TD
    Root["多拷贝因果网络极限的两种分岔范式"] --> A["Strassen-OpenAI 张量渐近谱（平行张量幂与跨拷贝联合线性映射）"]
    Root --> B["Wolfe-Navascues 量子膨胀（源副本交叉重连与独立单拷贝测量盒）"]

    A --> A1["允许正负干涉与 GL 基变换（擦除 R>=0 与 PSD 锥）"]
    A --> A2["严格受限于边对数维数与算符秩（欧氏半周长律与矩形指数对偶）"]
    A1 --> A3["精确判定催化 SLOCC 障碍、信道容量与代数可实现边界"]
    A2 --> A3

    B --> B1["强制算符半正定与概率归一（保留 PSD + PPT 单配性）"]
    B --> B2["禁止量子克隆（Non-Fan-Out），允许隐含空间无限维"]
    B1 --> B3["精确区分经典、量子与真网络纠缠（Renou 与 GHZ 阈值）"]
    B2 --> B3

    A3 -.->|"正交融合"| C["(c_edge, V) 二维联合相图：容量瓶颈 + 正定单配性约束"]
    B3 -.->|"正交融合"| C
```

![Renou 分布族 CVZ 饱和、Token 手性跃迁与经典非负锥 vs 代数符号秩鸿沟](fig4_renou_rgb4_chiral_spectrum.png)

*(图 4：左图展示 Renou 分布族 $P_{\mathrm{Renou}}(u)$ 在 $u^2 \in [0.50, 0.99]$ 上振幅谱价 $H/(P/2) \equiv 2$、概率 CVZ 量子泛函全程数值饱和于 $2.00000$，以及 Token 扇区在 $u^2=0.5$ 处的 $`\log_2 3 \to \log_2 3 + 1/3`$ 手性跃迁（注：Token 红色曲线绘制的是经 Strassen 紧致定理严格锁定的**解析闭式值**，非数值拟合输出）；右图清晰展示“正定锥鸿沟”：2-bit ($m=4$) 实符号张量网络 $\ell_1$ 误差全程保持 $10^{-16}$ 机器精度，而受限于非负概率约束的经典三局域模型（$m=2,4,6$）经层级嵌入双向同伦优化后平滑呈现 $m=6 \le m=4 \le m=2$ 单调性——$u^2 \in (0.50, 0.785)$（非定域性未获证明区）的 $\sim 0.02$ 拱形残差物理解释尚待确定，而 $u^2 > 0.785$ 的非零残差则在 Renou $m \to \infty$ 不可实现定理下无条件印证了代数符号秩与非负概率锥的本质分化。)*

---

## 5. 高维几何延拓与总结展望

作为上述几何架构在高维多节点网络中的自然延拓，图 5 汇总了高维正 $(N-1)$-单形均值宽度律 $W(\Delta^{N-1})$、$|W_N\rangle$ 态欧氏谱价包络与任意 $N$-节点环网 $C_N$ 的纠缠速率对比曲线：

![高维正单形均值宽度律、|W_N> 包络与奇偶环网络超激活](fig5_high_dim_cycle_simplex_geometry.png)

*(图 5：左图给出正 $(N-1)$-单形精确高斯均值宽度 $W(\Delta^{N-1})$（$N=2\dots 16$，在 $N=2,3,4$ 时分别为 $1.0000, 1.5000, 1.8245$）及其渐近线 $\sqrt{2\pi\ln N}$，并标出 $|W_N\rangle$ 欧氏下界在 $k=5$ 处的饱和平台 $1.488111$ bits；右图展示 $N=3\dots 12$ 环网中 Behrend 球面哈希渐近催化 SLOCC 容量（$R \equiv 2$）相比确定性边不交生成树 LOCC 打包速率（$N/(N-1)$）实现 $2(N-1)/N \to 2\times$ 的渐近速率增益。)*

### 5.1 关键物理结论与未来开放方向

1. **几何不变量与因果膨胀的“正交互补”架构**：OpenAI（2026）的张量欧氏几何（结合伴随工作 `[27]` 及 Vassilevska Williams 等后续工作确认的矩形矩阵乘法指数刻画）为量子网络提供了此前缺失的**非凸、维度敏感、催化不变的容量下界体系**（以 $`\mathcal{D}_3`$ 透镜与 $C_4$ 勾股边界为代表）；它与 Wolfe–Navascués 量子膨胀的结合自然构成完整的二维物理相图，分别锁住“信道资源容量”和“概率正定单配性”。
2. **两项开放数学问题**：
   - **猜想 1（三体透镜内部可实现性）**：$`\mathcal{D}_3`$ 是否严格等于 $\mathcal{L}$（即 $\mathcal{L}$ 内部每一点均由单个归一化谱点实现），抑或存在只能由谱点凸包逼近而无法由单点实现的内部空洞？
   - **猜想 2（“正定渐近谱”构造）**：既然 Strassen 谱在实/复线性域 $\mathrm{GL}$ 上无法看见 Renou 非定域性，构造**保半正定锥的 Strassen 谱（即在映射限制中只允许 CPTP / 完全正映射，而非任意线性矩阵）**，或将 OpenAI 的均值宽度测试植入 Navascués 环形膨胀的算符关联矩阵上，有望在“有限边容量 + 真非定域性”的联合区域内导出解析化的**欧氏网络 Bell 不等式**。
3. **可复现数值与形式化依据**：本研究全部数值校验（包括 $\mathcal{L}$ 穹顶恒等式采样、$H=1200$ 费米态计数、6 量子比特 $W_6$ $\mathrm{AME}(6,2)$ 构造、$64\times 64$ 环形膨胀 SCS SDP、Renou 同伦拟合及高维单形高斯积分）均已固化于 [run_experiments.py](run_experiments.py) 与 [numerical_results.json](numerical_results.json) 中，所有数值图表均可一键复现。

---

## 6. 参考文献

> *注：编号 `[24]`、`[27]`、`[38]` 沿用 OpenAI 主论文（2026 年 11 月）原文献索引以便跨文核对；量子网络文献保留正文所引 arXiv 编号。*

### 张量渐近谱与欧几里得几何

- **OpenAI 主论文 (2026)**：OpenAI, *Euclidean geometry in the asymptotic spectrum of tensors*, Preprint (November 24, 2026); accompanying Lean 4 formalization (`TriangleSemiperimeter.lean`, `FlatLaw.lean`, `SpectralFlatLaw.lean`).
- **`[24]`**：OpenAI, *An Upper Bound of 9/4 for the Matrix Multiplication Exponent*, companion preprint cited as Ref. `[24]` in the OpenAI main paper (2026).
- **`[27]`**：OpenAI, *The matrix multiplication exponent is nine fourths*, companion preprint cited as Ref. `[27]` in the OpenAI main paper (2026); Lean 4 specification in `ComparatorChallenges/MatrixExponent.lean` (indexed in `OAI-lean-docs-107.md`).
- **Vassilevska Williams (2026)**：V. Vassilevska Williams, *The exponents for rectangular matrix multiplication are also tight*, MIT CSAIL note (2026), [people.csail.mit.edu/virgi/rectangularmultopt.pdf](https://people.csail.mit.edu/virgi/rectangularmultopt.pdf)（独立证明了任意域上矩形矩阵乘法指数的匹配下界、$\alpha = 1/2$ 与 $(1,k,1)$ 指数 $`1+k+\frac{1}{4k}`$，与 Uznański 及 Amanov–van den Berg–Zuiddam 的上界及 `[27]` 的闭式公式吻合）。
- **`[38]`**：V. Strassen, *Degeneration and complexity of bilinear maps: some asymptotic spectra*, J. Reine Angew. Math. **413**, 127–180 (1991).
- **CVZ (2023)**：M. Christandl, P. Vrana, and J. Zuiddam, *Universal points in the asymptotic spectrum of tensors*, J. Amer. Math. Soc. **36**, 31–79 (2023), [arXiv:1709.07851](https://arxiv.org/abs/1709.07851).
- **Vrana & Christandl (2015)**：P. Vrana and M. Christandl, *Asymptotic entanglement transformation between W and GHZ states*, J. Math. Phys. **56**, 022204 (2015), [arXiv:1310.3244](https://arxiv.org/abs/1310.3244).
- **Behrend (1946)**：F. A. Behrend, *On sets of integers which contain no three terms in arithmetical progression*, Proc. Natl. Acad. Sci. U.S.A. **32**, 331–332 (1946).

### 量子网络非定域性、多体纠缠与量子膨胀

- **`[1905.04902]`**：M.-O. Renou, E. Bäumer, S. Boreiri, N. Brunner, N. Gisin, and S. Beigi, *Genuine Quantum Nonlocality in the Triangle Network*, Phys. Rev. Lett. **123**, 140401 (2019), [arXiv:1905.04902](https://arxiv.org/abs/1905.04902).
- **`[1907.10552]`**：T. Kriváchy, Y. Cai, D. Cavalcanti, A. Tavakoli, N. Gisin, and N. Brunner, *A neural network oracle for quantum nonlocality problems in networks*, npj Quantum Inf. **6**, 70 (2020), [arXiv:1907.10552](https://arxiv.org/abs/1907.10552).
- **`[1909.10519]`**：E. Wolfe, A. Pozas-Kerstjens, M. Grinberg, D. Rosset, A. Acín, and M. Navascués, *Quantum Inflation: A General Approach to Quantum Causal Compatibility*, Phys. Rev. X **11**, 021043 (2021), [arXiv:1909.10519](https://arxiv.org/abs/1909.10519).
- **`[2002.02773]`**：M. Navascués, E. Wolfe, D. Rosset, and A. Pozas-Kerstjens, *Genuine Network Multipartite Entanglement*, Phys. Rev. Lett. **125**, 240505 (2020), [arXiv:2002.02773](https://arxiv.org/abs/2002.02773).
- **`[2002.03970]`**：T. Kraft, S. Designolle, C. Ritz, N. Brunner, O. Gühne, and M. Huber, *Quantum Entanglement in the Triangle Network*, Phys. Rev. A **103**, L060401 (2021), [arXiv:2002.03970](https://arxiv.org/abs/2002.03970).
- **`[2104.10700]`**：A. Tavakoli, A. Pozas-Kerstjens, M.-X. Luo, and M.-O. Renou, *Bell nonlocality in networks*, Rep. Prog. Phys. **85**, 056001 (2022), [arXiv:2104.10700](https://arxiv.org/abs/2104.10700).
- **`[2202.00905]`**：M.-O. Renou and S. Beigi, *Network Nonlocality via Rigidity of Token-Counting and Color-Matching*, Phys. Rev. A **105**, 022408 (2022), [arXiv:2202.00905](https://arxiv.org/abs/2202.00905).
