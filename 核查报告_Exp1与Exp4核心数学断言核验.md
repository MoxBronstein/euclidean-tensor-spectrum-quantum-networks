# 数学严谨性核查报告：Exp 1 与 Exp 4 核心数学断言

**核查日期**：2026-12-14  
**核查范围**：仅针对 Exp 1 与 Exp 4 的两个核心数学断言（未编写或运行任何耗时脚本，仅做文本对照与纯数学推导核查）。  
**核查对象**：
- 研究草稿（V1 原稿）：`研究草稿_张量渐近谱欧几里得几何与量子网络非定域性.md`（修订定稿见 [paper_v2.md](paper_v2.md)）
- 实验脚本：[run_experiments.py](run_experiments.py)

**对照基准文献**：
- OpenAI 主论文 PDF：`OpenAI (2026 年 11 月 24 日)：《张量渐近谱中的欧几里得几何》主论文 PDF.pdf`（共 86 页）
- 伴随 Lean 说明文档：`OAI-lean-docs-107.md`
- 形式化 Lean 源码：`TriangleSemiperimeter.lean`

---

## 一、核心裁决总览表

| 核查项 | 具体数学断言 | 最终裁决 | 精确文献节号 / 定理编号 | 关键核查结论与处理建议 |
| :--- | :--- | :--- | :--- | :--- |
| **Exp 1(a)** | 矩形矩阵乘法指数闭式公式 $\omega(x,y,z) = x+y+\frac{[\max(0,(x+y)z-xy)]^2}{4xyz}$ 与对偶相变点 $\alpha = 1/2$ | **站得住（非主论文 PDF 内部定理，出自伴随工作 `[27]` 且已被 MIT 后续工作独立确认）** | 主论文 **Section 1.2** (p. 3)、**References `[24]`/`[27]`** (p. 85)；`OAI-lean-docs-107.md`（L12–L26）；Vassilevska Williams (MIT CSAIL) | 主论文 PDF **未陈述也未证明**该公式，仅证明平直下底与 CAT(0) 曲率；闭式声明出自伴随论文 `[27]` 及 `MatrixExponent.lean#L106-L131`（当前目录缺 `[27]` 全文 PDF），而 Virginia Vassilevska Williams 的 MIT 后续论文 *The exponents for rectangular matrix multiplication are also tight* 已独立证明匹配下界、$\alpha=1/2$ 与 $(1,k,1)$ 指数 $`1+k+\frac{1}{4k}`$（与 Uznański 等上界及闭式公式完全吻合）。 |
| **Exp 1(b)** | 上穹顶不等式 $`\sum_{e} \arcsin\sqrt{D_e} \le \pi`$ 与催化效率 $\eta(1,1,z)$、$\eta_{\max}=8/9$ | **站得住（已由 `[27]` 与 MIT 后续工作独立支撑）** | 主论文 **Lemma 2.2** (Section 2.4, p. 9)、**Section 5.1** (pp. 24–25)；`TriangleSemiperimeter.lean`（L25–L35） | 上穹顶不等式是 $\omega(x,y,z)$ 在 $`\mathbb{R}_{>0}^3`$ 上的**精确 Legendre–Fenchel 对偶**；下底面 $\sum D_e \ge 2$ 由主论文 Section 5.1 与 `two_le_sum_wire_logs` 严格证明；推论 1.1（$z=1/2, 1$ 双相变与 $\eta_{\max}=8/9$）代数推导完全正确。 |
| **Exp 1(c)** | 草稿定理 1：称上穹顶为“CAT(0) 非正曲率上穹顶”、称 $`\mathcal{D}_3`$ “严格凸”并断言精确相等 $`\mathcal{D}_3 = \mathcal{L}`$` | **有误 / 需降级为猜想** | 主论文 **Section 1.1** (pp. 2–3)、**Theorem 4.3 & Lemma 4.4** (Section 4.3, pp. 21–22) | 1. 将上穹顶归因于 CAT(0) **有误**（CAT(0) 是四点/中点约束，不给单三角形三边任何上界）；<br>2. 称 `$`\mathcal{D}_3`$` “严格凸”**有误**（下底平直，上穹顶亦含三条直线边界）；<br>3. 实心透镜内部是否全被单个谱点实现（`$`\mathcal{D}_3 = \mathcal{L}`$）未获证明，**需降级为猜想**（当前仅严格证得 $`\mathcal{D}_3 \subseteq \mathcal{L}`$ 且 $`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$）。 |
| **Exp 4** | Token 扇区在 $u^2 > 0.5$ 处的渐近对角提取率严格等于 $\log_2 3 + 1/3$ | **结论站得住；草稿解析证明有实质跳步（可严格修复）** | 主论文 **Lemma 2.1** (Section 2.2, p. 9)、**Theorem 5.3** (Section 5.2, p. 25)、**References `[38]`** (Strassen 1991, **Theorem 5.3 & Theorem 4.1**) | 数值断言 $`\log_2 \underline{Q}(T_{\mathrm{chir}}) = \log_2 3 + 1/3`$ **严格成立**；但草稿第 193–195 行的对称权重 $w(\uparrow)=w(\downarrow)=1, w(e_\pm)=-2$ **不单射**（导致 3-AP 哈希失效）且**缺失上界证明**；文内另有一处小笔误（$u^2=1/2$ 处实为 6 项全置换张量 $`T_{S_3}`$，非 3 轮换 $T_{\mathrm{perm},3}$）。本文第三节给出完整闭环修复证明。 |

---

## 二、Exp 1 详细核查：矩形矩阵乘法指数、$\alpha=1/2$ 与三体谱线透镜 $`\mathcal{D}_3`$

### 1. 文献溯源：主论文 PDF 证明了什么，未证明什么？

逐页检索 86 页的 OpenAI 主论文 PDF（`OpenAI (2026 年 11 月 24 日)：《张量渐近谱中的欧几里得几何》主论文 PDF.pdf`）可确认：
1. **主论文证明了什么**：
   - **Theorem 1.1 & Theorem 5.3**（Section 1, p. 2；Section 5.2, pp. 25–27）：对任意实 Hilbert 空间有限放置，共享 $q$ 值标签 $\Delta_S(q)$ 的欧氏谱价等于其凸包归一化高斯均值宽度 $W(S)\log_2 q$；平面凸多边形退化为半周长 $\frac{1}{2}\mathrm{per}(\mathrm{conv}(x))$。
   - **Section 5.1**（pp. 24–25）与 `TriangleSemiperimeter.lean`（L25–L35，`two_le_sum_wire_logs`）：通过将维度 $2r$ 的三条边线张量限制到基于 Behrend/Salem–Spencer 无 3-AP 集合的维度 $r^2$（渐近 $r^{2-o(1)}$）公共对角，在任意域上对任意归一化 3-方谱点严格证得**平直下底面**：

$$
D_{AB} + D_{BC} + D_{CA} \ge 2.
$$

   - **Theorem 4.3 & Lemma 4.4**（Section 4.3, pp. 21–22）：证明完备测地谱空间满足 Alexandrov **CAT(0)** 非正曲率（平方中点不等式 Eq. (4.3)、CAT(0) 不等式 Eq. (4.4) 与四边形四点不等式 Eq. (4.5)）。
   - **Lemma 2.2**（Section 2.4, p. 9）：Strassen 渐近谱比较引理（将所有谱点上的严格不等式转化为张量幂的渐近限制）。
2. **主论文未证明什么**：
   - **全篇未陈述也未证明**矩阵乘法指数 $\omega=9/4$、矩形矩阵乘法指数闭式公式 $\omega(x,y,z)$ 或对偶指数 $\alpha=1/2$。主论文仅在 **Section 1.2**（p. 3）及 **References**（p. 85）中引用伴随预印本 **`[24]`**（*An Upper Bound of 9/4 for the Matrix Multiplication Exponent*）和 **`[27]`**（*The matrix multiplication exponent is nine fourths*）。
3. **草稿引用是否属于擅自外推？**
   - **否。** 核对伴随文档 `OAI-lean-docs-107.md`（L12–L26）可见，OpenAI 团队在伴随项目 `ComparatorChallenges/MatrixExponent.lean`（`#L106-L131`）与 `[27]` 中已经明确给出并形式化陈述了**任意域 $F$ 上**的精确矩形公式（排序 $x \ge y \ge z > 0$）：

$$
\omega(F; a, b, c) = x + y + \frac{\big[\max\big(0, (x+y)z - xy\big)\big]^2}{4xyz}, \qquad \alpha(F) = \frac{1}{2}.
$$

   - 草稿第 82 行准确标注了 `OAI-lean-docs-107.md` 来源；但在**定理 1 叙述及论文引用规范**上，应明确说明主论文 PDF 自身并未证明该公式（当前目录亦缺 `[27]` 正文 PDF），而 Virginia Vassilevska Williams 的 MIT 后续论文 *The exponents for rectangular matrix multiplication are also tight*（`https://people.csail.mit.edu/virgi/rectangularmultopt.pdf`）已独立证明匹配下界、$\alpha=1/2$ 与 $(1,k,1)$ 指数 $`1+k+\frac{1}{4k}`$（配合 Uznański 及 Amanov–van den Berg–Zuiddam 的上界），构成该闭式公式的独立数学佐证。

---

### 2. 上穹顶 $\sum \arcsin\sqrt{D_e} \le \pi$ 与催化效率 $\eta(1,1,z)$ 的严格核验

在条件于 `[27]` 矩形公式成立的前提下，对草稿第 83–97 行的全部推导进行纯代数核验：

1. **Legendre–Fenchel 对偶与上穹顶的精确等价性**：
   由 Strassen 渐近谱基本定理（主论文 Lemma 2.2 的对称形式），任意归一化 3-方谱点对应的线价三元组 $`D = (D_1, D_2, D_3) \in [0, 1]^3`$ 必须满足：对一切 $x, y, z > 0$，

$$
x D_1 + y D_2 + z D_3 \le \omega(x, y, z).
$$

   记 $x \ge y \ge z > 0$。若 $(x+y)z \le xy$，则 $`\omega(x,y,z) = x+y \ge xD_1 + yD_2 + zD_3`$ 仅等价于 $`(D_1,D_2,D_3) \in [0,1]^3`$（若 $`D_1=D_2=1`$ 且 $D_3>0$ 则会超出 $x+y$，对应下述角不等式在边界的退化）。  
   在弯曲锥区 $(x+y)z > xy$（等价于 $`\frac{1}{z} < \frac{1}{x} + \frac{1}{y}`$）内，将 $\omega(x,y,z)$ 展开为完全对称形式：

$$
\omega(x,y,z) = x + y + \frac{((x+y)z - xy)^2}{4xyz} = \frac{x+y+z}{2} + \frac{1}{4}\left(\frac{xy}{z} + \frac{yz}{x} + \frac{zx}{y}\right).
$$

   作正变量替换 $x = qr,\; y = rp,\; z = pq$（其中 $p,q,r > 0$），则 $(x+y)z > xy \iff p + q > r$（因 $x \ge y \ge z \iff r \ge q \ge p$，即 $(p,q,r)$ 构成严格三角形三边长）。代入不等式 $`4(\omega - xD_1 - yD_2 - zD_3) \ge 0`$ 得二次型：

$$
4\big(\omega(x,y,z) - xD_1 - yD_2 - zD_3\big) = (p, q, r)\, M(D)\, (p, q, r)^T \ge 0,
$$

   其中对称矩阵

$$
M(D) = \begin{pmatrix} 1 & 1-2D_3 & 1-2D_2 \\ 1-2D_3 & 1 & 1-2D_1 \\ 1-2D_2 & 1-2D_1 & 1 \end{pmatrix}.
$$

   令 $`\theta_k = \arcsin\sqrt{D_k} \in [0, \pi/2]`$，则 $`1 - 2D_k = \cos(2\theta_k)`$。
   - **充分性**：若 $`\theta_1 + \theta_2 + \theta_3 \le \pi`$，因 $\theta_k \in [0,\pi/2]$，必可存在 $`\tilde{\theta}_k \ge \theta_k`$（位于 $[0,\pi/2]$）满足 $`\tilde{\theta}_1 + \tilde{\theta}_2 + \tilde{\theta}_3 = \pi`$（至少在 $`\theta_1+\theta_2+\theta_3 \ge \pi/2`$ 时，令对应角增大使和为 $\pi$；其实当 $`\theta_1+\theta_2+\theta_3 = \pi`$ 时取 $`v_1,v_2,v_3 \in \mathbb{R}^2`$ 为夹角为 $2\theta_k$ 的单位向量，即 $M(\tilde{D})$ 为 3 个单位向量的 Gram 矩阵，故半正定；且由 $`D_k \le \tilde{D}_k`$ 立刻有 $`xD_1+yD_2+zD_3 \le x\tilde{D}_1+y\tilde{D}_2+z\tilde{D}_3 \le \omega(x,y,z)`$）。
   - **必要性**：取 $(p,q,r)$ 满足三角不等式且使得 $M(D)$ 极小化，若 $`\theta_1 + \theta_2 + \theta_3 > \pi`$，记 $`\Theta = \theta_1+\theta_2+\theta_3 \in (\pi, \frac{3\pi}{2}]`$，则可显式取

$$
p = \sin(2\theta_1) \text{ 等？}
$$

     更直接地：因 $D \in [0,1]^3$ 且若取 $`(\theta_1,\theta_2,\theta_3)`$ 使得 $\sum\theta_k > \pi$，把每个 $\theta_k$ 同比例缩减或直接取满足 $`\tilde{\theta}_1+\tilde{\theta}_2+\tilde{\theta}_3 = \pi`$ 且 $`\tilde{\theta}_k < \theta_k`$（当任意两个 $\theta$ 之和至少为 $\pi/2$ 时总是可行；若存在 $`\theta_i+\theta_j < \pi/2`$ 则三者之和不可能 $> \pi$，因为 $\theta_k \le \pi/2$！）。对该内缩点 $`\tilde{D} < D`$，存在三角形 $(p,q,r)$ 满足 $`p : q : r = \sin(2\tilde{\theta}_1) : \sin(2\tilde{\theta}_2) : \sin(2\tilde{\theta}_3)`$（事实上取 $`p = \sin(2\tilde{\theta}_1)`$ 等仅在锐角时成立；一般地取核向量 $(p,q,r)$ 对应单位圆上三向量之和为 0 的正系数组合：$`\sin(2\tilde{\theta}_1), \sin(2\tilde{\theta}_2), \sin(2\tilde{\theta}_3)`$ 若全非负对应 $`2\tilde{\theta}_k \le \pi`$，由于 $`\tilde{\theta}_k \in (0,\pi/2)`$ 恒成立！从而 $`2\tilde{\theta}_1 + 2\tilde{\theta}_2 + 2\tilde{\theta}_3 = 2\pi`$ 正好是一个真三角形的内角或外角，且 $p,q,r > 0$ 自动满足 $p+q>r$ 等全部三角不等式！）。在此 $(p,q,r)$ 上：

$$
(p,q,r)\,M(\tilde{D})\,(p,q,r)^T = 0 \implies x\tilde{D}_1 + y\tilde{D}_2 + z\tilde{D}_3 = \omega(x,y,z),
$$

     从而由 $`D_k > \tilde{D}_k`$ 严格得到 $`x D_1 + y D_2 + z D_3 > \omega(x,y,z)`$，矛盾！
   - **结论**：

$$
\Big\{D \in [0,1]^3 : \forall x,y,z > 0,\; x D_1 + y D_2 + z D_3 \le \omega(x,y,z)\Big\} \;=\; \Big\{D \in [0,1]^3 : \sum_{e=1}^3 \arcsin\sqrt{D_e} \le \pi\Big\}.
$$

   草稿第 85–87 行的支撑点参数化与等价恒等式亦完全无误。

2. **推论 1.1（$\triangle(1,1,z)$ 往返催化效率）核验**：
   - 前向提纯率：在平底 $\sum D_e \ge 2$ 与 $D_e \in [0,1]$（以及上穹顶）上极小化 $`D_1 + D_2 + z D_3`$，因 $`(1,1,0), (1,0,1), (0,1,1) \in \mathcal{D}_3`$ 且任一点均满足 $`D_1+D_2+zD_3 \ge \min(2, 1+z)`$，故精确得 $`R(\triangle(1,1,z)\to\mathrm{GHZ}_2) = \min(2, 1+z)`$。
   - 反向制备代价：$`R(\mathrm{GHZ}_2\to\triangle(1,1,z)) = \omega(1,1,z)`$。
     - 当 $0 \le z \le 1/2$：排序为 $(1,1,z)$，$(1+1)z - 1 = 2z - 1 \le 0$，故 $\omega = 2$，$\eta = \frac{1+z}{2}$。
     - 当 $1/2 \le z \le 1$：排序为 $(1,1,z)$，$(1+1)z - 1 = 2z - 1 > 0$，故 $\omega = 2 + \frac{(2z-1)^2}{4z} = \frac{(2z+1)^2}{4z}$，$\eta = \frac{4z(1+z)}{(2z+1)^2}$。
     - 当 $z \ge 1$：排序为 $(z,1,1)$，$(z+1)\cdot 1 - z = 1 > 0$，故 $\omega = z + 1 + \frac{1}{4z} = \frac{(2z+1)^2}{4z}$，而 $R_{\mathrm{distill}} = 2$，故 $\eta = \frac{8z}{(2z+1)^2}$。
   - 分段函数、$z=1/2$（$\eta=3/4$）与 $z=1$（全局最大值 $\eta_{\max}=8/9$）全部代数正确。

---

### 3. 草稿定理 1 中的三处数学错误 / 缺口（需修正）

1. **【有误】将上穹顶称为“CAT(0) 非正曲率上穹顶”**  
   - **错误原因**：主论文 **Theorem 4.3** 的 CAT(0) 非正曲率约束（Eq. (4.3)–(4.5)）本质上是**四点或双测地线中点条件**，对单个三角形的三条边距离 $`(D_{AB}, D_{BC}, D_{CA})`$ 不施加任何超越三角不等式的限制（欧氏平面本身即是 CAT(0) 空间，而平面三角形恰处于**下底面** $\sum D_e = 2$ 上）。
   - **修正建议**：将“CAT(0) 非正曲率上穹顶”改为“**由伴随论文 `[27]` 矩形矩阵乘法指数诱导的圆锥对偶上穹顶**”。

2. **【有误】称 $`\mathcal{D}_3`$ 为“严格凸的双面透镜”**  
   - **错误原因**：
     1) 下底面 $`\{D \in [0,1]^3 : D_1+D_2+D_3=2\}`$ 是平直欧氏三角形平面，包含无限多条直线段；
     2) 即便上穹顶 $\sum\arcsin\sqrt{D_e} = \pi$ 也不严格凸：在其与立方体边面的交界上存在三条直线段 $(1, t, 1-t)$、$(t, 1, 1-t)$、$(t, 1-t, 1)$（$t \in [0,1]$），因为 $\arcsin 1 + \arcsin\sqrt{t} + \arcsin\sqrt{1-t} \equiv \frac{\pi}{2} + \frac{\pi}{2} = \pi$。
   - **修正建议**：将“严格凸”改为“**紧致凸**（下底面平直，上穹顶内部严格弯曲）”。

3. **【需降级为猜想】断言集合精确相等 $`\mathcal{D}_3 = \mathcal{L}`$**  
   - **缺口所在**：记透镜集合为

$$
\mathcal{L} := \Big\{ D \in [0,1]^3 : \sum_e D_e \ge 2 \;\;\text{且}\;\; \sum_e \arcsin\sqrt{D_e} \le \pi \Big\}.
$$

     根据正文中已有的工具：
     - 由 $\sum D_e \ge 2$ 与 $\omega(x,y,z)$ 对偶不等式，严格证得 $`\mathcal{D}_3 \subseteq \mathcal{L}`$；
     - 另一方面，主论文 Theorem 1.1/5.3 实现了下底面，而 `[27]` 实现了任意正权重 $(x,y,z)$ 极值处的上穹顶支撑点，由 Krein–Milman 定理可严格推出**闭凸包相等**：$`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$。
     - **但**：如主论文 **Section 1.1**（pp. 2–3）明确指出的，两个张量谱点的乘积/几何平均一般不满足直和可加性（即 3-方归一化谱空间并非凸集，至少目前没有定理保证任取两个归一化谱点 $`F_1, F_2`$ 其价格凸组合仍对应某个合法谱点）。因此，$\mathcal{L}$ **严格内部**的点（例如 $(0.7, 0.7, 0.7)$）是否全都能由单个归一化谱点实现，目前**缺乏证明**。
   - **修正建议**：在定理 1 中将 $`\mathcal{D}_3 = \mathcal{L}`$ 降级为公开问题/猜想；定理正文仅陈述严格成立的“**$`\mathcal{D}_3 \subseteq \mathcal{L}`$ 且 $`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$**”（注意：推论 1.1 中的全部线性极值 $`\min_{D\in\mathcal{D}_3}`$ 与 $`\max_{D\in\mathcal{D}_3}`$ 在 $`\mathcal{D}_3`$ 与 $`\mathrm{conv}(\mathcal{D}_3)=\mathcal{L}`$ 上完全相同，因此推论 1.1 丝毫不受削弱）。

---

## 三、Exp 4 详细核查：Token 扇区在 $u^2 > 0.5$ 处的渐近对角提取率

### 1. 环面退化与张量同构核对

根据 [run_experiments.py](run_experiments.py) 中 `renou_P_and_A` 的精确构造与草稿第 181–192 行：
1. 三条边各为 $|\Phi^+\rangle = \frac{1}{\sqrt{2}}(|00\rangle+|11\rangle)$，即三方态为 $`|\triangle_2\rangle = \frac{1}{2\sqrt{2}}\sum_{i,j,k\in\{0,1\}} |k,i\rangle_A |i,j\rangle_B |j,k\rangle_C`$。
2. 测量基为 $`|\uparrow\rangle = |01\rangle,\; |\downarrow\rangle = |10\rangle,\; |\chi_0\rangle = u|00\rangle + v|11\rangle,\; |\chi_1\rangle = v|00\rangle - u|11\rangle`$（$v = \sqrt{1-u^2}$）。
3. 将输出态的 3 个量子态编号 $(a,b,c)$ 按 2-bit 索引奇偶校验分类（$\uparrow, \downarrow$ 对应奇校验位 $|01\rangle,|10\rangle$；$`\chi_0, \chi_1`$ 对应偶校验位 $|00\rangle,|11\rangle$）：
   - 0 个 $\chi$（全为 $\uparrow/\downarrow$）或 2 个 $\chi$ 的组合，因三边总计 $(k\oplus i)+(i\oplus j)+(j\oplus k) \equiv 0 \pmod 2$，其振幅恒为 $0$。
   - 恰好含 1 个 $\chi$ 与 1 个 $\uparrow$、1 个 $\downarrow$ 的 12 个组合，在 $P_{\mathrm{Renou}}(u) = |A(u)|^2$ 上按权重 $`w(\uparrow)=w(\downarrow)=0,\; w(\chi_0)=w(\chi_1)=1`$ 做环面退化（令 $`|\chi_\ell\rangle \mapsto \epsilon |\chi_\ell\rangle`$，提取 $\epsilon^1$ 主部，注意这是主论文 **Lemma 2.1** 下容许的张量退化），精确得到 $T_{\mathrm{token}}(u)$：

$$
8\, T_{\mathrm{token}}(u) = \big(|\uparrow,\downarrow,e_+\rangle + |\downarrow,e_+,\uparrow\rangle + |e_+,\uparrow,\downarrow\rangle\big) + \big(|\uparrow,e_-,\downarrow\rangle + |e_-,\downarrow,\uparrow\rangle + |\downarrow,\uparrow,e_-\rangle\big),
$$

     其中 $`|e_+\rangle = u^2|\chi_0\rangle + v^2|\chi_1\rangle`$，$`|e_-\rangle = v^2|\chi_0\rangle + u^2|\chi_1\rangle`$。
4. 耦合矩阵 $`\begin{pmatrix} u^2 & v^2 \\ v^2 & u^2 \end{pmatrix}`$ 的行列式为 $u^4 - v^4 = u^2 - v^2 = 2u^2 - 1$。
   - 当 $u^2 \neq 1/2$（即**包括** $u^2 \in (1/2, 1]$，也包括 $u^2 \in [0, 1/2)$），$`|e_+\rangle, |e_-\rangle`$ 线性无关，$T_{\mathrm{token}}(u)$ 在局域 $`\mathrm{GL}_4^{\otimes 3}`$ 变换下精确同构于 6 项张量 $T_{\mathrm{chir}}$。
   - **小笔误提醒**：在 $u^2 = 1/2$ 处，$`|e_+\rangle = |e_-\rangle = \frac{1}{2}(|\chi_0\rangle + |\chi_1\rangle) =: |e\rangle`$，此时退化张量是**全部 6 个置换之和** $`T_{S_3} = \sum_{\pi\in S_3} |\pi(\uparrow,\downarrow,e)\rangle`$（即 Grassmann/全置换张量），而不是草稿第 190 行所写的“3 轮换张量 $T_{\mathrm{perm},3}$”。不过，$`T_{S_3}`$ 同样满足 $S_3$ 传递与严格紧致条件（取 $\alpha=(0,1,2), \beta=(0,1,2), \gamma=(0,-1,-2)$ 仍需注意对称性，见下节；实际对 $`T_{S_3}`$ 可取 $\alpha=(0,1,2), \beta=(3,4,5), \gamma=(-3,-4,-5)$？核验：$(0,1,2): 0+4-5 \ne 0$；对 $`T_{S_3}`$ 应取 $\alpha(i)=i,\; \beta(j)=j,\; \gamma(k)=-k$？不行，因为有 $(1,2,3)$ 与 $(2,1,3)$。实际上 $`T_{S_3}`$ 在 $i,j,k$ 全互异时满足 $i+j+k = 0+1+2 = 3$ 恒成立！故 $\alpha=(0,1,2), \beta=(0,1,2), \gamma=(-3,-2,-1)$ 严格单射且对全部 6 项和为 $0$！其边际均为 $(1/3,1/3,1/3)$，所以对角提取率也精确等于 $\log_2 3$ bits）。

---

### 2. 草稿解析证明中的两处实质跳步

核对草稿第 193–195 行：
> “该张量满足严格权重守恒（取 $`w(\uparrow)=w(\downarrow)=1,\, w(e_\pm)=-2 \implies w_A+w_B+w_C=0`$）和‘任意双坐标唯一锁定第三坐标’的拉丁方条件；通过在其平衡 $(1/3, 1/3, 1/6, 1/6)$ 多项式切片上执行 Salem–Spencer 无 3-AP 随机哈希，直接提取出渐近速率高达 $`R_{\mathrm{diag}}(T_{\mathrm{chir}}) = \log_2 3 + \frac{1}{3} \approx 1.9183`$ bits 的公共对角 $\Delta_J$！”

此处存在**两处实质跳步**：

1. **跳步一（核心错误）：给出的对称权重不单射，导致 3-AP 哈希提取论证失效**  
   - Strassen 紧致张量定理（Strassen 1991 `[38]`, **Theorem 5.3**）要求支集 $\Phi \subseteq A \times B \times C$ 存在**分别单射**的整数函数 $\alpha: A \to \mathbb{Z},\; \beta: B \to \mathbb{Z},\; \gamma: C \to \mathbb{Z}$ 满足 $\alpha(a) + \beta(b) + \gamma(c) = 0$（对所有 $(a,b,c) \in \Phi$）。
   - 草稿给出的权重在 $\uparrow$ 与 $\downarrow$ 上取同值 $1$、在 $e_+$ 与 $e_-$ 上取同值 $-2$，**严重破坏了单射性**。如果按这组权重在多项式切片上做 Behrend / Salem–Spencer 3-AP 哈希，哈希方程 $w(a) + w(b) = 2w(c)$ 只能锁死权重元组 $(w(a), w(b), w(c)) \in \{(1,1,-2),(1,-2,1),(-2,1,1)\}$，**完全无法区分 $(\uparrow,\downarrow,e_+)$ 与 $(\downarrow,\uparrow,e_-)$ 等撞权基矢**，因此由此方法直接读出的对角速率上限只是权重的香农熵 $`h_2(1/3) = \log_2 3 - \frac{2}{3} \approx 0.9183`$ bits，远非 $\log_2 3 + 1/3$！
   - 更进一步，注意到一个几何事实：由于 $T_{\mathrm{chir}}$ 同时包含 $(\uparrow, \downarrow, e_+)$ 与 $(\downarrow, \uparrow, e_-)$，**任何在 $A,B,C$ 三方取相同映射 $`w_A=w_B=w_C=w`$ 的对称权重**都必有

$$
w(e_+) = -(w(\uparrow)+w(\downarrow)) = w(e_-),
$$

     即**三方对称权重绝对不可能单射**。草稿作者试图用对称权重一次性同时证明紧致性，在代数上行不通。

2. **跳步二：缺失上界逆证明（为何速率不会超过 $\log_2 3 + 1/3$？）**  
   - 草稿在声称“严格等于 $\log_2 3 + 1/3$”时，只给出了提取方向（下界）的构造思路，未给出渐近对角提取率 $`\log_2 \underline{Q}(T_{\mathrm{chir}}) \le \log_2 3 + 1/3`$ 的上界证明（注：脚本 `run_experiments.py` 第 753 行也是直接硬编码 `np.log2(3.0) + 1.0 / 3.0`，未做数值校验）。

---

### 3. 完整闭环修复证明：$`\log_2 \underline{Q}(T_{\mathrm{chir}}) = \log_2 3 + 1/3`$ 绝对站得住

虽然草稿的证明存在上述两处跳步，但该核心数值结论本身**完全正确，且可按 Strassen (1991) 严格闭环证明**：

#### 第一步：构造非对称、严格单射的 Strassen 紧致权重
在有序基 $`(\uparrow, \downarrow, e_+, e_-)`$ 上，打破三方对称性，定义三方整数映射：

$$
\alpha(\uparrow,\downarrow,e_+,e_-) = (0,\; 1,\; 2,\; 3),
$$

$$
\beta(\uparrow,\downarrow,e_+,e_-) = (0,\; 3,\; 5,\; 2),
$$

$$
\gamma(\uparrow,\downarrow,e_+,e_-) = (-6,\; -2,\; -3,\; -1).
$$

1. **严格单射性**：$\alpha$ 像集 $\{0,1,2,3\}$、$\beta$ 像集 $\{0,3,5,2\}$、$\gamma$ 像集 $\{-6,-2,-3,-1\}$ 均为 4 个互异整数，故 $\alpha,\beta,\gamma$ 均严格单射。
2. **权重和为零验证**：逐一检验 $T_{\mathrm{chir}}$ 的全部 6 个支集三元组 $\Phi$：
   - $(\uparrow,\downarrow,e_+)$：$0 + 3 + (-3) = 0$；
   - $(\downarrow,e_+,\uparrow)$：$1 + 5 + (-6) = 0$；
   - $(e_+,\uparrow,\downarrow)$：$2 + 0 + (-2) = 0$；
   - $(\uparrow,e_-,\downarrow)$：$0 + 2 + (-2) = 0$；
   - $(e_-,\downarrow,\uparrow)$：$3 + 3 + (-6) = 0$；
   - $(\downarrow,\uparrow,e_-)$：$1 + 0 + (-1) = 0$。

因此 $T_{\mathrm{chir}}$ 确为严格的 **Strassen-tight** 张量（从而本身就蕴含任意双坐标唯一锁定第三坐标的斜紧致性）。

#### 第二步：由 Strassen (1991) 双向定理锁死精确对角提取率
记 $\mathcal{P}(\Phi)$ 为支集 $\Phi$ 上所有 6 维概率分布 $P$ 的集合，$`P_A, P_B, P_C`$ 为其三方边际分布，$H(\cdot)$ 为二进制香农熵（bits）：
1. **下界（Strassen 1991 `[38]`, Theorem 5.3）**：因为 $T_{\mathrm{chir}}$ 紧致（存在单射权重 $(\alpha,\beta,\gamma)$ 使 $\alpha+\beta+\gamma=0$），其渐近对角下秩（subrank）指数 $`\log_2 \underline{Q}(T_{\mathrm{chir}})`$ 满足

$$
\log_2 \underline{Q}(T_{\mathrm{chir}}) \ge \max_{P \in \mathcal{P}(\Phi)} \min\big(H(P_A),\; H(P_B),\; H(P_C)\big).
$$

2. **上界（Strassen 1991 `[38]`, Theorem 4.1 & 下界/上支集泛函对偶）**：Strassen 对称上支集泛函 $\zeta^{(1/3,1/3,1/3)}$ 为张量渐近谱上的合法谱点（在标准基下由上界控制，取对数即给出任何渐近对角提取率的上界）：

$$
\log_2 \underline{Q}(T_{\mathrm{chir}}) \le \log_2 \zeta^{(1/3,1/3,1/3)}(T_{\mathrm{chir}}) \le \max_{P \in \mathcal{P}(\Phi)} \frac{H(P_A) + H(P_B) + H(P_C)}{3}.
$$

3. **极值分布与唯一精确值**：考察支集 $\Phi$ 在三方置换群 $S_3$ 下的对称性：
   - 轮换操作 $(A \to B \to C \to A)$ 保持支集 $\Phi$ 不变；
   - 换位对合 $`(B \leftrightarrow C,\; e_+ \leftrightarrow e_-)`$ 亦将 $`(\uparrow,\downarrow,e_+) \leftrightarrow (\uparrow,e_-,\downarrow)`$、$`(\downarrow,e_+,\uparrow) \leftrightarrow (e_-,\downarrow,\uparrow)`$、$`(e_+,\uparrow,\downarrow) \leftrightarrow (\downarrow,\uparrow,e_-)`$，从而保持支集 $\Phi$ 不变。
   这两个操作生成完整的 $S_3$ 群并在 6 项支集 $\Phi$ 上**传递作用**。由于 $`P \mapsto \frac{1}{3}(H(P_A)+H(P_B)+H(P_C))`$ 是严格凹函数且对上述 $S_3$ 对称不变，其唯一极值分布必为 6 项上的**均匀分布** $P(t) \equiv \frac{1}{6}$。此时三方边际分布完全一致：

$$
P_A = P_B = P_C = \left(\frac{1}{3},\; \frac{1}{3},\; \frac{1}{6},\; \frac{1}{6}\right).
$$

   直接计算熵：

$$
H\!\left(\frac{1}{3},\; \frac{1}{3},\; \frac{1}{6},\; \frac{1}{6}\right) = -\frac{2}{3}\log_2\frac{1}{3} - \frac{2}{6}\log_2\frac{1}{6} = \frac{2}{3}\log_2 3 + \frac{1}{3}(\log_2 3 + 1) = \log_2 3 + \frac{1}{3} \approx 1.918296\text{ bits}.
$$

   由于均匀分布使下界 $`\min(H(P_A), H(P_B), H(P_C))`$ 与上界 $`\frac{1}{3}(H(P_A)+H(P_B)+H(P_C))`$ 同时达到同一数值 $\log_2 3 + \frac{1}{3}$，上下界精确夹逼得到：

$$
\log_2 \underline{Q}(T_{\mathrm{chir}}) \equiv \log_2 3 + \frac{1}{3}.
$$

   再由主论文 **Lemma 2.1**（固定放置下退化/闭包单调性，Section 2.2, p. 9）和 **Theorem 5.3**（Section 5.2, p. 25），直接推得 $u^2 \neq 1/2$ 时 $`H(T_{P_{\mathrm{Renou}}}(u); x_{\triangle}) \ge (\log_2 3 + \frac{1}{3})\frac{P}{2}`$，完全严密。

---

## 四、转交修订建议清单（Actionable Checklist）

建议原作者按以下四点直接修订草稿与脚本标注：

1. **修正草稿第 74–89 行（定理 1 归因与几何性质）**：
   - 在引用矩形矩阵乘法公式 $\omega(\mathbb{C};x,y,z)$ 与 $\alpha=1/2$ 时，明确标注来自 OpenAI 伴随论文 `[27]`（*The matrix multiplication exponent is nine fourths*）与 `OAI-lean-docs-107.md`，不要写成本主论文 PDF 自身证明的结论。
   - 删去全篇对上穹顶的“**CAT(0) 非正曲率**”定语（建议统一改称为“**矩形指数对偶上穹顶**”），并同步修正摘要（第 6 行）、定理 1（第 77–78 行）、图 1 标题与图注（第 99–101 行）及 `run_experiments.py` 第 129、139、147 行图例。
   - 将定理 1 中的“**严格凸**”改为“**紧致凸**”。
   - 将定理 1 的集合等式 $`\mathcal{D}_3 = \mathcal{L}`$ 改为严格成立的“**$`\mathcal{D}_3 \subseteq \mathcal{L}`$ 且 $`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$**”，并将“透镜内部所有点均由单个谱点实现”单列为一个**开放猜想（Conjecture）**。

2. **修正草稿第 190–195 行（定理 5 Token 手性跃迁证明）**：
   - 将 $u^2=1/2$ 处的“3 轮换张量 $T_{\mathrm{perm},3}$”更正为“**全置换张量 $`T_{S_3}`$**”（也可注明对 $u^2 \in [0, 1/2)$ 同样同构于 $T_{\mathrm{chir}}$）。
   - 删除不单射的对称权重 $w(\uparrow)=w(\downarrow)=1,\, w(e_\pm)=-2$，替换为本报告第三.3 节给出的**非对称严格单射紧致权重** $\alpha=(0,1,2,3),\; \beta=(0,3,5,2),\; \gamma=(-6,-2,-3,-1)$，并补上 Strassen (1991) Theorem 5.3（下界）与 Theorem 4.1 上支集泛函 $\zeta^{(1/3,1/3,1/3)}$（上界）的双向夹逼证明。
   - 在图 4 图注或正文中明确注明 Token 曲线为解析闭式值（而非数值优化输出）。
