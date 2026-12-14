# 张量渐近谱中的欧几里得几何与量子网络非定域性

**Euclidean Geometry in the Asymptotic Spectrum of Tensors and Quantum Network Nonlocality**  
**Author / 作者**：Carbon Neon Hydrogen

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](#快速复现-reproducibility)
[![Status](https://img.shields.io/badge/Manuscript-V2%20Verified-brightgreen.svg)](paper_v2.md)
[![PDF](https://img.shields.io/badge/PDF-paper__v2.pdf-red.svg)](paper_v2.pdf)

> **English Abstract**  
> We bridge the Euclidean spectral price framework of OpenAI (Nov 2026, *Euclidean geometry in the asymptotic spectrum of tensors*)—specifically the Triangle Semiperimeter Law, Gaussian Mean-Width Law, and Shifted Crossing / CAT(0) geometry—together with the exact rectangular matrix multiplication exponent from companion work `[27]` and independent lower-bound confirmation by Vassilevska Williams (MIT), into quantum network entanglement, genuine network multiparty nonlocality (GNME), and Wolfe–Navascués quantum inflation. Our main results establish: (1) an exact convex-hull characterization $`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$ of the tripartite network spectral wire lens bounded between the flat Euclidean floor ($\sum D_e \ge 2$) and the rectangular-exponent dual dome ($\sum \arcsin\sqrt{D_e} \le \pi$), yielding a universal catalytic irreversibility ceiling $\eta_{\max} = 8/9$ with a dual phase transition at $z = \alpha = 1/2$; (2) a unified Euclidean semiperimeter bound $R_{\mathrm{SLOCC}} \equiv 2$ for arbitrary odd/even cycles $C_N$ saturated via Behrend sphere sets (vs. $N/(N-1)$ for deterministic LOCC tree packing), and a sharp Pythagorean interference Pareto arc with an asymmetric dead zone on $C_4$ cross-routing; (3) a discontinuous chiral transition at $u^2 = 1/2$ in the toric token sector of the Renou/RGB4 distribution (strictly proved via asymmetric injective Strassen weights to jump from $\log_2 3$ to $\log_2 3 + 1/3$ bits); and (4) an explicit numerical and algebraic demonstration of why $\mathrm{GL}$ asymptotic spectra erase the $`\mathbb{R}_{\ge 0}/\mathrm{PSD}`$ positivity cones required to witness dimension-free C/Q network nonlocality, motivating an orthogonal 2D phase diagram $(c_{\mathrm{edge}}, V)$.

---

## 一、研究动机与核心物理发现 (Motivation & Key Findings)

在无公共源的量子网络（如三角形网络、$C_4$ 路由、多节点环网）中，独立源乘积约束使可实现态与关联分布构成**非凸半代数簇**，传统二分划割与线性 Bell 不等式大量失效。本项目将张量渐近谱中的欧氏几何对数谱价 $`H(T; x) = W(S)\log_2 F_S(T)`$ 系统映射为量子网络的“边线–公共源–局域催化”资源几何字典：

1. **Exp 1｜三体谱线透镜 $`\mathcal{D}_3 \subseteq \mathcal{L}`$ 与催化不可逆性**：  
   纯两体三角形网络 $|\triangle(a,b,c)\rangle$ 同构于矩形矩阵乘法张量 $\langle 2^c, 2^a, 2^b\rangle$。归一化线价三元组被精确夹在欧氏平底 $\sum D_e \ge 2$ 与矩形指数对偶上穹顶 $\sum \arcsin\sqrt{D_e} \le \pi$（出自 `[27]` 并经 MIT Vassilevska Williams 独立确认匹配下界与 $\alpha=1/2$）之间。往返催化互化效率 $\eta(1,1,z)$ 在 $z=\alpha=1/2$ 与 $z=1$ 呈现双相变，全局上限锁死在 $\eta_{\max} = 8/9$。
2. **Exp 2｜$C_4$ 勾股量子干涉相变与费米子平移交叉检验**：  
   针对任何二分划割界均退化失效的四端子交叉流路由，二维欧氏谱平面给出紧致帕累托边界：$|t-u| \le \rho_+ \le t+u$ 内呈现勾股圆弧 $`\rho_+^2 + \rho_-^2 = 2(t^2+u^2)`$，而 $`\rho_+ < |t-u|`$ 进入干涉零增益的**非对称死区**；整数动态规划（$H=1200$）验证费米子态计数 $\log_2 D(H)/\sqrt{H} = 2.49260$ 单调逼近解析极限 $\pi/(\sqrt{3}\ln 2) \approx 2.61676$。
3. **Exp 3｜基准态对比与 $(c_{\mathrm{edge}}, V)$ 二维联合相图**：  
   联合 $64\times 64$ 环形膨胀 SDP（复现 `GHZ2` 阈值 $0.683018$ 与 `W3` 阈值 $0.760217$，并指出 Navascués `[2002.02773]` 原文 `0.6803` 系 `0.6830` 笔误）、See-Saw SVD $\mu^2$ 与欧氏催化下界，分离出“正定单配性边界 $V^*$”与“纯态（$V=1$）催化容量边界 $c_{\mathrm{edge}} = 0.50$”正交主导的四个物理相区；揭示 $`|RC_6\rangle \leftrightarrow |\mathrm{GHZ}_4\rangle`$ 的 $1 : 1.125$ 方向性催化不对称性。
4. **Exp 4｜Renou / RGB4 手性谱跃迁与“正定锥鸿沟”**：  
   量子振幅谱价恒为 $P$，Born 平方后的 Token 扇区在 $u^2=1/2$ 处从 $`T_{S_3}`$（$\log_2 3$ bits）不连续跃迁至紧致手性张量 $T_{\mathrm{chir}}$（**非对称单射权重 + Strassen 双向定理严格锁死 $\log_2 3 + 1/3$ bits**），且 CVZ 量子泛函全程饱和于 $2.00000$；另一方面，利用负算符基构造的 $m=4$ 实符号网络全程以 $\sim 10^{-16}$ 精度精确重构 $P_{\mathrm{Renou}}(u)$，而受非负概率约束的经典模型（$m=2,4,6$）不仅在非定域性未获证明区 $u^2 \in (0.50,0.785)$ 呈现 $\sim 0.02$ 拱形残差（其物理解释尚待确定，LHV-Net `[1907.10552]` 等数值工作暗示该区大概率非定域），更在 $u^2 > 0.7850$（Renou 证明对任意大 $m\to\infty$ 均无经典解）彻底暴露出代数谱与非负锥的本质鸿沟。
5. **Exp 5｜高维正单形均值宽度与环网 $C_N$ 速率提升**：  
   精确计算正 $(N-1)$-单形均值宽度 $W(\Delta^{N-1})$，定位 $|W_N\rangle$ 投影下界在 $k=5$ 处饱和于 $1.488111$ bits；在统一欧氏半周长框架下对比 Behrend 渐近催化 SLOCC 提纯速率（$R \equiv 2$）与确定性生成树 LOCC 打包速率（$N/(N-1)$）。

---

## 二、结论严谨性分级表 (Rigour & Provenance Classification)

为确保学术转述零歧义，下表按证明依赖层级对核心结论进行明确分级（详见 [核查报告](核查报告_Exp1与Exp4核心数学断言核验.md) 与 [paper_v2.md](paper_v2.md)）：

| 结论级别 | 涵盖核心结果 | 依据来源 / 证明路径 |
| :--- | :--- | :--- |
| **一、无条件严格证明** | • 任意图网络几何容量障碍定理、平直欧氏下底 $\sum D_e \ge 2$ 及 $W(S)$ 均值宽度律<br>• $C_4$ 交叉路由勾股帕累托边界与非对称死区（定理 3）<br>• Liouville 算符空间共享随机性–纠缠权衡不等式（定理 4）<br>• Behrend 球面哈希实现 $`R_{\mathrm{SLOCC}}(C_N \to \mathrm{GHZ}_2^{(N)}) = 2`$`（定理 2）<br>• Renou Token 手性跃迁：`$`\log_2 \underline{Q}(T_{S_3})=\log_2 3`$ 与 $`\log_2 \underline{Q}(T_{\mathrm{chir}}) = \log_2 3 + 1/3`$`（定理 5）<br>• `$m=4$ 实符号伪经典构造以机器精度重构 $P_{\mathrm{Renou}}(u)$（定理 6） | OpenAI 主论文（Theorem 1.1, Lemma 2.1, Lemma 2.2, Theorem 4.1, Theorem 5.3）、`TriangleSemiperimeter.lean`、Strassen (1991) `[38]` Theorem 4.1 & 5.3、本文第三章显式单射构造与算符展开 |
| **二、基于 `[27]` 闭式刻画并经 MIT 独立工作确认** | • 矩形矩阵乘法指数闭式公式 $\omega(F;x,y,z)$ 与对偶指数 $\alpha=1/2$<br>• 上穹顶不等式 $\sum \arcsin\sqrt{D_e} \le \pi$ 与凸包刻画 $`\mathcal{D}_3 \subseteq \mathcal{L},\; \mathrm{conv}(\mathcal{D}_3)=\mathcal{L}`$`（定理 1）<br>• 非对称三角网络 `$\triangle(1,1,z)$ 双相变效率 $\eta(1,1,z)$ 与天花板 $\eta_{\max} = 8/9$`（推论 1.1）<br>• `$`\lvert\mathrm{GHZ}_4\rangle \to \lvert RC_6\rangle`$ 逆催化代价 $9/8 = 1.125$ | OpenAI 伴随论文 `[27]`（`OAI-lean-docs-107.md`）+ Vassilevska Williams (MIT CSAIL, *The exponents for rectangular matrix multiplication are also tight*, 独立证明匹配下界与 $\alpha=1/2$ 及 $(1,k,1)$ 指数 $`1+k+\frac{1}{4k}`$) + Uznański / Amanov–van den Berg–Zuiddam 上界，结合本文 Legendre–Fenchel 对偶推导 |
| **三、数值发现与开放猜想** | • **开放猜想 1**：三体谱线透镜内部实现性（是否严格有 $`\mathcal{D}_3 = \mathcal{L}`$`）<br>• **开放猜想 2**：保半正定锥的“正定渐近谱”及联合容量–非定域性解析 Bell 不等式<br>• **数值校验发现**：6 比特 `$W_6$ $\mathrm{AME}(6,2)$ 20 项三体边熵全为 $3.000000$ bits；$64\times 64$ 环形膨胀 SDP 精度与 Navascués `0.6803` 笔误勘正；$m=2,4,6$ 经典非负三局域同伦 $\ell_1$ 误差曲线；$`\lvert W_N\rangle`$ 下界 $k=5$ 饱和平台 | [run_experiments.py](run_experiments.py) 与 [numerical_results.json](numerical_results.json) |

---

## 三、定稿图表一览 (Figures Gallery)

| 图 1：三体谱线透镜 $\mathcal{L}$ 与 $\eta(1,1,z)$ 双相变 | 图 2：$C_4$ 勾股干涉边界与费米子态计数 |
| :---: | :---: |
| ![fig1](fig1_spectral_lens_irreversibility.png) | ![fig2](fig2_pythagorean_routing_c4.png) |

| 图 3：基准态对比与 $(c_{\mathrm{edge}}, V)$ 二维联合相图 | 图 4：Renou 手性跃迁与正定锥 $\ell_1$ 鸿沟 |
| :---: | :---: |
| ![fig3](fig3_state_prep_inflation_vs_euclidean.png) | ![fig4](fig4_renou_rgb4_chiral_spectrum.png) |

| 图 5：高维单形均值宽度与环网 $C_N$ 速率增益 |
| :---: |
| ![fig5](fig5_high_dim_cycle_simplex_geometry.png) |

---

## 四、仓库文件结构 (Repository Layout)

```text
.
├── paper_v2.md                                   # 修订版完整研究论文定稿（V2）
├── paper_v2.pdf                                  # 由 paper_v2.md 导出的排版整洁 PDF 版
├── 核查报告_Exp1与Exp4核心数学断言核验.md          # Exp 1 与 Exp 4 数学严谨性核查与闭环修复记录
├── run_experiments.py                            # 全部 5 组实验与绘图复现脚本（支持 --only 局部重跑）
├── numerical_results.json                        # 最新固化的实验数值结果快照
├── fig1_spectral_lens_irreversibility.png        # 图 1（Exp 1）
├── fig2_pythagorean_routing_c4.png               # 图 2（Exp 2）
├── fig3_state_prep_inflation_vs_euclidean.png    # 图 3（Exp 3）
├── fig4_renou_rgb4_chiral_spectrum.png           # 图 4（Exp 4）
├── fig5_high_dim_cycle_simplex_geometry.png      # 图 5（Exp 5）
├── requirements.txt                              # Python 依赖清单
├── .gitignore                                    # Git 忽略规则
└── README.md                                     # 项目说明文档
```

---

## 五、快速复现 (Reproducibility)

### 1. 环境安装

建议使用 Python 3.10+：

```bash
pip install -r requirements.txt
```

### 2. 一键全量复现（约 8–9 分钟，与 `numerical_results.json` 实测 `total_runtime_s ≈ 535.4s` 一致，主要耗时在 Exp 3 的 $64\times 64$ SDP 与 Exp 4 的多起点 L-BFGS-B 同伦优化；仅重跑单模块如 `--only exp1 exp5` 为秒级）

```bash
python run_experiments.py
```

脚本运行结束后将自动更新全部 5 张 300-DPI 图表及 `numerical_results.json`。

### 3. `--only` 局部重跑（仅重跑指定实验并自动合并更新 JSON）

脚本支持通过 `--only` 指定 `exp1`–`exp5` 中的任意子集。局部运行完成后，脚本会自动读取现有的 `numerical_results.json` 并仅覆写本次重跑的实验键值（其余实验结果保留不变）：

```bash
# 例如仅重跑 Exp 1（毫秒级）与 Exp 5
python run_experiments.py --only exp1 exp5

# 或仅重跑 Exp 4（Renou CVZ 与非负/符号同伦优化）
python run_experiments.py --only exp4
```
