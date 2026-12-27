# 早期论文对抗性形式审稿与升级维护清单（Referee 2 + Proof Auditor）

* **对象**：*Euclidean Geometry in the Asymptotic Spectrum of Tensors and Quantum Network Nonlocality*（`euclidean-tensor-spectrum-quantum-networks` / `paper_v2_en.md` + `paper_v2.md` + `README.md` + `run_experiments.py`）
* **审稿日期**：2026-12-27
* **用途**：GitHub 仓库升级维护、证明补洞、术语勘正与归档结构对齐三部曲规范（仅审计，未修改任何源码）

## 修改优先级总览

* **P0（正文与 README 口径冲突 / 算符性质误标，必须修正）**：
  * [x] **条目 1（Abstract L15 & Theorem 2 L73–86 vs. README L22/L30/L50）**：`README.md` 已严谨地将 Theorem 2（$\mathrm{conv}(\mathcal{D}_3)=\mathcal{L}$）、Corollary 2.1（$\eta_{\max}=8/9$）与 $|\mathrm{GHZ}_4\rangle \to |RC_6\rangle$（$9/8$）标为**条件性结论**（依赖未经同行评议的预印本 [3, 4]），但 `paper_v2_en.md`（及 `paper_v2.md`）的 Abstract 与定理正文漏掉了“conditional”限定，仍写 `exact convex-hull characterization ... universal catalytic irreversibility ceiling`。必须将中英文正文摘要与定理陈述统一收紧为条件性表述，与 README 严谨性分级表完全对齐。
  * [x] **条目 2（Theorem 7 L337 vs. README L22/L37/L49）**：$O_3 = (|0\rangle\langle 1|-|1\rangle\langle 0|)/\sqrt{2}$ 是**实反对称（反厄米，$O_3^\dagger = -O_3$）算符**而非厄米算符！`README.md` 多处将其误称为 `4D Hermitian basis identity` / `4 维厄米算符实基恒等展开`。虽然 $\frac{1}{2}\sum_{\mu=0}^3 O_\mu\otimes O_\mu = \rho_{\Phi^+}$ 在代数上精确成立（实测误差 `1.57e-16`），但 $W_{a,\mu_k,\mu_i}=\frac{1}{2}\mathrm{Tr}[E_a(O_{\mu_k}\otimes O_{\mu_i})]\in\mathbb{R}$ 仅在 Renou 的**实对称 POVM** 下成立（对一般复厄米 POVM 会出现纯虚数项）；须修正 README 误称，并在 Theorem 7 中注明实对称 POVM 条件（或补充等价的厄米泡利基展开 $\rho_{\Phi^+}=\frac{1}{4}(I\otimes I+\sigma_x\otimes\sigma_x-\sigma_y\otimes\sigma_y+\sigma_z\otimes\sigma_z)$，对任意复 POVM 均保持实数符号权重）。

* **P1（证明跳步 / 缺失，必须补全显式步骤）**：
  * [x] **条目 3（Theorem 2 证明 L111–136 — 矩阵半正定与三角锥协正性缺口）**：正文仅验证了边界 $\sum\theta_k=\pi$ 上 $M(D)$ 为秩 2 半正定矩阵，未说明内部 $\sum\theta_k<\pi$ 为何仍满足 $(p,q,r)M(D)(p,q,r)^T\ge 0$。实测在偏斜内点 $\theta=(0.1,0.1,1.4)$（$\sum\theta_k=1.6<\pi$）处，$M(D)$ 自身存在显著负特征值 **`-0.93501`**，仅在满足三角不等式的正锥 $(p,q,r)$ 上保持协正（`min_quad = +0.07343`）。需补 2 行单调性收尾：对任意 $\sum\theta_k<\pi$ 的 $D$，增大角度至 $\tilde{\theta}_k\ge\theta_k$ 使 $\sum\tilde{\theta}_k=\pi$（从而 $\tilde{D}_k\ge D_k$），利用 $x,y,z>0$ 得 $xD_1+yD_2+zD_3 \le x\tilde{D}_1+y\tilde{D}_2+z\tilde{D}_3 \le \omega(x,y,z)$。
  * [x] **条目 4（Theorem 3 证明 L156–169 — Behrend 无进位进制条件与后选择概率）**：L167 仅用“球面无非平凡共线三点”（仅适用于 $N=3$）推导 $v_1+\dots+v_{N-1}=(N-1)u$，漏掉了两点：(a) 对 $N\ge 4$ 需援引欧氏球面的严格凸性（Cauchy–Schwarz 等号条件）且必须选定无进位进制 $M \ge (N-1)D_{\max}+1$ 防止 $N-1$ 项整数加法进位破坏坐标对应（从而引入依赖 $N$ 的亚多项式因子 $n^{1-o_N(1)}$）；(b) 正文未像 README（L22/L39）那样说明 Behrend 渐近 SLOCC 属于后选择协议、物理成功概率随拷贝数指数衰减（区别于确定性生成树 LOCC 的成功概率 $1$）。
  * [x] **条目 5（Theorem 4 L179–186 — 缺显式证明）**：Theorem 4 给出了 $C_4$ 勾股帕累托边界（Eq. 11）与非对称死区，但全文无显式证明块（仅口头援引 `[1] Eq. 2.3` 与 `[1] Theorem 4.1`）。需补写出固定 $\theta$ 时两交叉流对角距离 $A(\theta)=\|t\hat{v}_X+u\hat{v}_Y\|_2$、$B(\theta)=\|t\hat{v}_X-u\hat{v}_Y\|_2$ 满足 $A^2+B^2=2(t^2+u^2)$ 及 $|t-u|\le A,B\le t+u$，并给出对 $\cos\theta\in[-1,1]$ 取包络得到圆弧段与 $\rho_+<|t-u|$ 死区的显式 4 行推导。

* **P2（定理降级、披露对齐与仓库归档规范化）**：
  * [x] **条目 6（Theorem 7 降级）**：Theorem 7（L335–345）中仅 Part 1（$m=4$ 实符号网络精确重构）为代数命题，Parts 2–3 为概念与框架对比讨论；建议拆分为 **Proposition 7（$m=4$ 实符号张量网络重构）** + **Structural Remarks（多拷贝范式与维数敏感性对比）**。
  * [x] **条目 7（仓库归档与三部曲标准对齐）**：将目录从 `待处理/量子非定域性/几何张量谱与量子网络非定域性` 迁入 `papers/euclidean-tensor-spectrum-quantum-networks/`；整理子目录（`figures/` 存放 `fig*.png`，`reviews/` 存放 `核查报告_...md` 与本 `referee2_audit.md`，`archive/` 存放 `研究草稿_...md`）；清理 `__pycache__/`；确认 `numerical_results.json` 存在并与 `run_experiments.py` 一致；核对 `CITATION.cff` 版本号（如升级至 `v2.3`）。（注：`fig*.png` 保留在根目录以与 `run_experiments.py` 输出路径保持一致，全文图片引用已核对统一。）

## 一、对抗性证伪清单（每条一行）

1. **假设**：`paper_v2_en.md` Abstract（L15）与 Theorem 2（L73–86）无条件确立了 $\mathrm{conv}(\mathcal{D}_3)=\mathcal{L}$ 与催化上限 $\eta_{\max}=8/9$—**需要的证据**：核对文献 [1]–[6] 的同行评议状态以及 `README.md`（L22/L30/L50）的严谨性分级表—**证伪条件**：上穹顶依赖未经同行评议的预印本 [3] 及其衍生笔记 [4] 的矩形矩阵乘法指数下界，正文摘要遗漏了 `README.md` 已明确标注的 `conditional` 限定，存在文内口径不一致—**建议验证命令**：`grep -nE "conditional|universal catalytic|exact convex-hull" paper_v2_en.md README.md`。

2. **假设**：Theorem 7（L337）与 `README.md`（L22/L37/L49）中的 4 维实算符基 $\{O_0,O_1,O_2,O_3\}$ 是厄米算符基，可直接对任意量子 POVM 给出实数符号权重 $W_{a,\mu_k,\mu_i}\in\mathbb{R}$—**需要的证据**：检验 $O_3^\dagger$ 的厄米性以及 $\mathrm{Tr}[E_a(O_3\otimes O_2)]$ 对一般复厄米 POVM $E_a$ 的实虚部—**证伪条件**：**已证伪**；$O_3=(|0\rangle\langle 1|-|1\rangle\langle 0|)/\sqrt{2}$ 满足 $O_3^\dagger=-O_3$（反厄米而非厄米），虽 $\frac{1}{2}\sum_\mu O_\mu\otimes O_\mu=\rho_{\Phi^+}$ 精确成立（`1.57e-16`），但对含 $\sigma_y$ 分量的复厄米 POVM 会产生纯虚数张量元；需改称“实矩阵标准正交基（仅对实对称 POVM 保持实权重）”或改用带符号的厄米泡利基—**建议验证命令**：`python3 -c "import numpy as np; O3=np.array([[0,1],[-1,0]])/np.sqrt(2); print('Hermitian?', np.allclose(O3, O3.conj().T), 'Anti-Hermitian?', np.allclose(O3, -O3.conj().T))"`。

3. **假设**：Theorem 2 证明（L111–136）中由边界 $\sum\theta_k=\pi$ 处 $M(D)\succeq 0$ 可直接推出所有 $\sum\theta_k\le\pi$ 均满足二次型非负 $(p,q,r)M(D)(p,q,r)^T\ge 0$—**需要的证据**：检验内部偏斜点 $\theta=(0.1,0.1,1.4)$（$\sum\theta_k=1.6<\pi$）上 $M(D)$ 的最小特征值，并补齐内部点的单调性控制证明—**证伪条件**：内部点处 $M(D)$ 并非全局半正定（实测 $\lambda_{\min}(M) = -0.93501 < 0$），仅在满足三角不等式的正锥上协正（`min_quad = +0.07343`）；证明必须显式补出“由 $D_k\le\tilde{D}_k$ 支配到边界 $\sum\tilde{\theta}_k=\pi$”的 2 行单调性论证—**建议验证命令**：`python3 -c "import numpy as np; D=[np.sin(t)**2 for t in [0.1,0.1,1.4]]; M=np.array([[1,1-2*D[2],1-2*D[1]],[1-2*D[2],1,1-2*D[0]],[1-2*D[1],1-2*D[0],1]]); print('min_eig(M)=', np.linalg.eigvalsh(M)[0])"`。

4. **假设**：Theorem 3 证明（L167）仅凭“球面无非平凡共线三点”即可对所有 $N\ge 3$ 证明 $R_{\mathrm{SLOCC}}(C_N\to\mathrm{GHZ}_2^{(N)})\equiv 2$，且可直接与确定性 LOCC 打包速率 $N/(N-1)$ 同口径对比—**需要的证据**：检查 $N\ge 4$ 时整数加法 $v_1+\dots+v_{N-1}=(N-1)u$ 的无进位进制条件以及后选择成功概率—**证伪条件**：共线三点仅覆盖 $N=3$；对任意固定 $N\ge 4$ 需用欧氏球面严格凸性 + 无进位进制 $M\ge (N-1)D_{\max}+1$（带来 $N$ 依赖的 $n^{1-o_N(1)}$ 修正）；且正文未注明 Behrend 协议成功概率随拷贝数指数衰减（与确定性 LOCC 物理操作门槛不同）—**建议验证命令**：`grep -nE "collinear|post-selected|success probability|carry" paper_v2_en.md README.md`。

5. **假设**：Theorem 4（L179–186）的 $C_4$ 勾股帕累托边界（Eq. 11）已在文内给出自洽推导—**需要的证据**：检查 Theorem 4 后是否包含从 $A(\theta)=\|t\hat{v}_X+u\hat{v}_Y\|_2$、$B(\theta)=\|t\hat{v}_X-u\hat{v}_Y\|_2$ 取包络到 Eq. (11) 三分段公式的显式证明—**证伪条件**：Theorem 4 缺少证明块，审稿人无法直接核验 $\rho_+<|t-u|$ 死区边界与 $\sqrt{2(t^2+u^2)-\rho_+^2}$ 圆弧如何由 $\cos\theta\in[-1,1]$ 极值化得到—**建议验证命令**：`python3 -c "import numpy as np; t,u=1.5,0.5; th=np.linspace(0,np.pi,1000); A=np.sqrt(t**2+u**2+2*t*u*np.cos(th)); B=np.sqrt(t**2+u**2-2*t*u*np.cos(th)); print('max|A^2+B^2-2(t^2+u^2)|=', np.max(np.abs(A**2+B**2-2*(t**2+u**2))), 'range A:', A.min(), A.max())"`。

6. **假设**：Theorem 7（L335–345）整体构成严格数学定理，且仓库结构与 `papers/` 三部曲规范一致—**需要的证据**：核查 Theorem 7 三部分的数学可证性，并检查仓库根目录文件归档与 `numerical_results.json` 完整性—**证伪条件**：Theorem 7 的 Parts 2–3 属于定性框架对比而非数学定理（应降级为 Proposition 7 + Structural Remarks）；仓库目前仍在 `待处理/`、图片与草稿/核查报告混置根目录且含 `__pycache__/`，需按三部曲规范整理—**建议验证命令**：`ls -la` 并核对 `numerical_results.json` 与 `CITATION.cff`。

## 二、关键修补细则（可直接落地）

### 1. Theorem 2 内部点协正性 2 行补证（L136 前插入）
对任意 $D \in [0,1]^3$ 满足 $\sum_{k=1}^3 \theta_k < \pi$（$\theta_k = \arcsin\sqrt{D_k} \in [0,\pi/2]$），可单调增大各角至 $\tilde{\theta}_k \in [\theta_k, \pi/2]$ 使 $\sum_{k=1}^3 \tilde{\theta}_k = \pi$（当 $\sum\theta_k<\pi$ 且 $\theta_k\le\pi/2$ 时恒可实现，因上界和为 $3\pi/2>\pi$）。于是 $\tilde{D}_k = \sin^2\tilde{\theta}_k \ge D_k$，对一切 $x,y,z>0$ 有
$$
x D_1 + y D_2 + z D_3 \le x\tilde{D}_1 + y\tilde{D}_2 + z\tilde{D}_3 \le \omega(F; x,y,z),
$$
其中第二步由边界点 $\tilde{D}$ 处 $M(\tilde{D})\succeq 0$ 保证。此举绕开了内部点 $M(D)$ 可能出现负特征值的陷阱。

### 2. Theorem 7 与 README 算符基勘正（L337 & README L22/L37/L49）
* 将 README 中的 `4D Hermitian basis identity` / `4 维厄米算符实基恒等展开` 修正为 `4D real orthonormal matrix basis identity` / `4 维实矩阵标准正交基恒等展开`（或改用厄米泡利基的带符号展开 $\rho_{\Phi^+} = \frac{1}{4}(I\otimes I + \sigma_x\otimes\sigma_x - \sigma_y\otimes\sigma_y + \sigma_z\otimes\sigma_z)$，其对任意复厄米 POVM 均给出实数符号张量元 $W_{a,\mu_k,\mu_i}\in\mathbb{R}$）。
* 将 Theorem 7 拆分为 **Proposition 7（$m=4$ Signed Real Tensor-Network Reconstruction of $P_{\mathrm{Renou}}(u)$）** + 随后的 **Remarks（Parallel Multi-Copy Coding vs. Non-Fan-Out Inflation; Dimension-Sensitive Capacity vs. Dimension-Free Causal Structure）**。
