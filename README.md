# 几何张量谱与量子网络非定域性

**Euclidean Geometry in the Asymptotic Spectrum of Tensors and Quantum Network Nonlocality**

**Moxb（MoxBronstein）**（via AI 大语言模型协作生成，见文首声明）  
个人维护 · 公开研究记录（v2.3，非正式发表，未经同行评议）· 2026-12-27

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](#五快速复现-reproducibility)
[![Status](https://img.shields.io/badge/status-research__record%20(unreviewed)-blue.svg)](paper_v2.md)
[![PDF](https://img.shields.io/badge/PDF-paper__v2.pdf-red.svg)](paper_v2.pdf)
[![PDF (EN)](https://img.shields.io/badge/PDF%20(EN)-paper__v2__en.pdf-red.svg)](paper_v2_en.pdf)
[![EN](https://img.shields.io/badge/Markdown%20(EN)-paper__v2__en.md-blue.svg)](paper_v2_en.md)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25681212.svg)](https://doi.org/10.5281/zenodo.25681212)
[![License](https://img.shields.io/badge/License-Code%20MIT%20%7C%20Docs%20CC--BY%204.0-lightgrey.svg)](#六许可与引用-license--citation)

## 声明

**AI 使用披露：** 本研究记录的研究构思、数学推导、数值实验脚本与初稿撰写由 AI 大语言模型协作生成与交叉核验；数值实验由 [run_experiments.py](run_experiments.py) 独立复算并固化于 [numerical_results.json](numerical_results.json)，关键数学断言经人工审阅与独立核验（见 [核查报告_Exp1与Exp4核心数学断言核验.md](reviews/核查报告_Exp1与Exp4核心数学断言核验.md)）。Moxb（MoxBronstein）负责选题组织、结果核验、文字编辑与公开发布，为本仓库的维护负责人。

**诚实性与用途声明：** 本记录并非正式发表的学术论文，未经同行评议，亦不代表维护者的个人原创研究。它是一份公开的技术报告与可复现研究记录，旨在方便他人获取并复用其中的数学结论、对比数据与实验代码。本仓库为个人维护，非 OpenAI 或任何模型团队的官方产出，亦不构成任何官方背书。

> **English Abstract**  
> This public research record bridges the Euclidean spectral price framework of OpenAI (Nov 2026, *Euclidean geometry in the asymptotic spectrum of tensors*) [1]—the Triangle Semiperimeter Law, Gaussian Mean-Width Law, and Shifted Crossing / CAT(0) geometry—together with the rectangular matrix multiplication exponent formula from un-peer-reviewed preprints [3, 4] and upper bounds [5, 6], into quantum network entanglement, genuine network multiparty nonlocality (GNME), and Wolfe–Navascués quantum inflation [12, 13]. Key results include: (1) conditional on the rectangular-exponent lower bounds in [3, 4], a convex-hull characterization $`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$ of the tripartite network spectral wire lens bounded between the flat Euclidean floor ($`\sum D_e \ge 2`$) and the rectangular-exponent dual dome ($`\sum \arcsin\sqrt{D_e} \le \pi`$), yielding a conditional catalytic irreversibility ceiling $`\eta_{\max} = 8/9`$ with a dual phase transition at $`z = \alpha = 1/2`$; (2) a unified Euclidean semiperimeter bound $`R_{\mathrm{SLOCC}} \equiv 2`$ for arbitrary odd/even cycles $`C_N`$ saturated via Behrend sphere sets [10] (compared via the index-to-rate ratio $`2(N-1)/N`$ against deterministic LOCC tree packing at $`N/(N-1)`$, noting that Behrend extraction is post-selected SLOCC with exponentially decaying success probability), and a sharp Pythagorean interference Pareto arc with an asymmetric dead zone on $`C_4`$ cross-routing; (3) a discontinuous chiral transition at $`u^2 = 1/2`$ in the toric token sector of the Renou/RGB4 distribution [11] (proved via asymmetric injective Strassen weights [7] to jump from $`\log_2 3`$ to $`\log_2 3 + 1/3`$ bits); and (4) an algebraic demonstration (4D real orthonormal matrix basis identity, where $`O_3`$ is real antisymmetric so real weights rely on Renou's real symmetric POVM; for general complex POVMs it is equivalent to the signed Hermitian Pauli expansion) and finite-dimension numerical corroboration of why $`\mathrm{GL}`$ asymptotic spectra do not preserve the $`\mathbb{R}_{\ge 0}/\mathrm{PSD}`$ positivity cones required to witness dimension-free C/Q network nonlocality, motivating an orthogonal 2D phase diagram $`(c_{\mathrm{edge}}, V)`$.

---

## 一、研究动机与核心结果 (Motivation & Key Findings)

在无公共源量子网络中，独立源乘积约束使可实现态与关联分布构成非凸半代数簇，传统二分划割与线性 Bell 不等式大量失效。本记录将张量渐近谱中的欧氏几何对数谱价 $`H(T; x) = W(S)\log_2 F_S(T)`$ [1]（其中 $`S`$ 为包含坐标点集的任意正直径有限支撑超集，相容性保证乘积与 $`S`$ 无关）映射为量子网络的“边线–公共源–局域催化”几何字典：

1. **Exp 1｜三体谱线透镜 $`\mathcal{D}_3 \subseteq \mathcal{L}`$ 与催化不可逆性（定理 2、推论 2.1，条件性结论）**：  
   纯两体三角形网络 $`|\triangle(a,b,c)\rangle`$ 同构于矩形矩阵乘法张量 $`\langle 2^c, 2^a, 2^b\rangle`$。归一化线价三元组被夹在欧氏平底 $`\sum D_e \ge 2`$ [1] 与矩形指数对偶上穹顶 $`\sum \arcsin\sqrt{D_e} \le \pi`$（基于未经同行评议的预印本 [3] 及其衍生笔记 [4] 的匹配下界与 [5, 6] 上界形成条件性确立）之间。往返催化互化效率 $`\eta(1,1,z)`$ 在 $`z=\alpha=1/2`$ 与 $`z=1`$ 呈现双相变，条件性全局上限为 $`\eta_{\max} = 8/9`$。
2. **Exp 2｜$`C_4`$ 勾股量子干涉相变与费米子平移交叉检验（定理 4）**：  
   针对二分划割界均失效的四端子交叉流路由，二维欧氏谱平面给出紧致帕累托边界：$`|t-u| \le \rho_+ \le t+u`$ 内呈勾股圆弧 $`\rho_+^2 + \rho_-^2 = 2(t^2+u^2)`$，而 $`\rho_+ < |t-u|`$ 进入干涉零增益的非对称死区；整数动态规划（$`H=1200`$）验证费米子态计数 $`\log_2 D(H)/\sqrt{H} = 2.49260`$ 单调逼近解析极限 $`\pi/(\sqrt{3}\ln 2) \approx 2.61676`$。
3. **Exp 3｜基准态对比与 $`(c_{\mathrm{edge}}, V)`$ 二维联合相图（定理 5）**：  
   联合 $`64\times 64`$ 环形膨胀 SDP（复现 `GHZ2` 阈值 $`0.683018`$ 与 `W3` 阈值 $`0.760217`$，并勘正 Navascués et al. [13] 原文 `0.6803` 印刷笔误）、see-saw 迭代 $`\mu^2`$ 与欧氏催化下界，分离出正定单配性边界 $`V^*`$ 与纯态（$`V=1`$）催化容量边界 $`c_{\mathrm{edge}} = 0.50`$ 主导的四个物理相区；揭示 $`|RC_6\rangle \leftrightarrow |\mathrm{GHZ}_4\rangle`$ 的 $`1 : 1.125`$ 方向性催化不对等。
4. **Exp 4｜Renou / RGB4 手性谱跃迁与正定锥差异（定理 6、命题 7）**：  
   量子振幅谱价恒为 $`P`$，Born 平方后的 Token 扇区在 $`u^2=1/2`$ 处从 $`T_{S_3}`$（$`\log_2 3`$ bits）跃迁至紧致手性张量 $`T_{\mathrm{chir}}`$（经非对称单射权重与 Strassen 双向定理 [7] 证得 $`\log_2 3 + 1/3`$ bits），且 CVZ 量子泛函 [8] 数值饱和于 $`2.00000`$（受限于局域 4-输出维数 $`\log_2 4 = 2`$）；同时 $`m=4`$ 实符号网络以 $`\sim 10^{-16}`$ 浮点舍入精度重构 $`P_{\mathrm{Renou}}(u)`$ [11]（源于 4 维实矩阵标准正交基恒等展开；$`O_3`$ 为反对称算符，实数权重依赖 Renou 实对称 POVM，对一般复 POVM 等价于带符号的厄米泡利基展开），而受非负概率约束的经典模型（$`m=2,4,6`$）在非定域性未获证明区 $`u^2 \in (0.50,0.785)`$ 呈 $`\sim 0.02`$ 拱形残差（其物理解释尚待确定，LHV-Net [16] 暗示该区大概率非定域），并在 $`u^2 > 0.7850`$（Renou [11] 已从解析上严格证明对任意大 $`m\to\infty`$ 均无经典解）为代数谱与非负锥的分化提供定量佐证。
5. **Exp 5｜高维正单形均值宽度与环网 $`C_N`$ 速率对比（定理 3）**：  
   计算正 $`(N-1)`$-单形均值宽度 $`W(\Delta^{N-1})`$，定位 $`|W_N\rangle`$ 投影下界在 $`k=5`$ 处饱和于 $`1.488111`$ bits（第 2.4 节式 (12)）；在统一欧氏半周长框架下对比 Behrend 后选择渐近催化 SLOCC 代数指数（$`R \equiv 2`$，物理成功概率随拷贝数指数衰减）与确定性生成树 LOCC 打包速率（$`N/(N-1)`$，成功概率为 1）。

---

## 二、结论严谨性分级表 (Rigour & Provenance Classification)

下表按证明依赖层级对核心结论分级（参考文献编号与 [paper_v2.md](paper_v2.md) 第 6 节 `[1]`–`[17]` 一致；核验过程见 [核查报告_Exp1与Exp4核心数学断言核验.md](reviews/核查报告_Exp1与Exp4核心数学断言核验.md)）：

| 结论级别 | 涵盖核心结果 | 依据来源 / 证明路径 |
| :--- | :--- | :--- |
| **一、无条件严格证明** | • 任意图网络几何容量障碍定理（定理 1）、平直欧氏下底 $`\sum D_e \ge 2`$ 及 $`W(S)`$ 均值宽度律<br>• $`C_4`$ 交叉路由勾股帕累托边界与非对称死区（定理 4）<br>• Liouville 算符空间共享随机性–纠缠权衡不等式（定理 5）<br>• Behrend 球面哈希实现 $`R_{\mathrm{SLOCC}}(C_N \to \mathrm{GHZ}_2^{(N)}) = 2`$（定理 3）<br>• Renou Token 手性跃迁：$`\log_2 \underline{Q}(T_{S_3})=\log_2 3`$ 与 $`\log_2 \underline{Q}(T_{\mathrm{chir}}) = \log_2 3 + 1/3`$（定理 6）<br>• $`m=4`$ 实符号伪经典构造以机器精度重构 $`P_{\mathrm{Renou}}(u)`$（4 维实矩阵标准正交基恒等展开，命题 7） | OpenAI 主论文 [1]（Theorem 1.1, Lemma 2.1, Lemma 2.2, Theorem 4.1, Theorem 5.3）、`TriangleSemiperimeter.lean`、Strassen [7] Theorem 4.1 & 5.3、本记录第 3.2 节显式单射构造与算符展开 |
| **二、条件性结论（基于未经同行评议的预印本 [3] 及其衍生笔记 [4]，上界见 [5, 6]）** | • 矩形矩阵乘法指数闭式公式 $`\omega(F;x,y,z)`$ 与对偶指数 $`\alpha_F=1/2`$<br>• 上穹顶不等式 $`\sum \arcsin\sqrt{D_e} \le \pi`$ 与凸包刻画 $`\mathcal{D}_3 \subseteq \mathcal{L},\; \mathrm{conv}(\mathcal{D}_3)=\mathcal{L}`$（定理 2）<br>• 非对称三角网络 $`\triangle(1,1,z)`$ 双相变效率 $`\eta(1,1,z)`$ 与上限 $`\eta_{\max} = 8/9`$（推论 2.1）<br>• $`\lvert\mathrm{GHZ}_4\rangle \to \lvert RC_6\rangle`$ 逆催化代价 $`9/8 = 1.125`$ | OpenAI 伴随预印本 [3]（`OAI-lean-docs-107.md`，未同行评议）+ Vassilevska Williams [4]（基于 [3] 框架推导匹配下界、$`\alpha_F=1/2`$ 与 $`(1,k,1)`$ 指数 $`1+k+\frac{1}{4k}`$，未同行评议）+ Uznański [5] 与 Amanov–van den Berg–Zuiddam [6] 上界，结合本文 Legendre–Fenchel 对偶推导 |
| **三、数值发现与开放猜想** | • **开放猜想 1**：三体谱线透镜内部实现性（是否 $`\mathcal{D}_3 = \mathcal{L}`$）<br>• **开放猜想 2**：保半正定锥的“正定渐近谱”及联合欧氏容量–量子膨胀 SDP 混合可行域分析<br>• **数值校验发现**：6 比特 $`W_6`$ $`\mathrm{AME}(6,2)`$ 20 项三体边熵均为 $`3.000000`$ bits；$`64\times 64`$ 环形膨胀 SDP 精度与 Navascués [13] `0.6803` 笔误勘正；$`m=2,4,6`$ 经典非负三局域同伦 $`\ell_1`$ 误差曲线（作为 Renou [11] $`m\to\infty`$ 定理的定量佐证）；$`\lvert W_N\rangle`$ 下界 $`k=5`$ 平台 | [run_experiments.py](run_experiments.py) 与 [numerical_results.json](numerical_results.json) |

---

## 三、定稿图表一览 (Figures Gallery)

| 示意图 1：量子网络–欧氏张量谱字典 | 图 1：三体谱线透镜 $`\mathcal{L}`$ 与 $`\eta(1,1,z)`$ 双相变 |
| :---: | :---: |
| ![示意图 1](fig0_theory_dictionary.png) | ![图 1](fig1_spectral_lens_irreversibility.png) |

| 图 2：$`C_4`$ 勾股干涉边界与费米子态计数 | 图 3：基准态对比与 $`(c_{\mathrm{edge}}, V)`$ 二维联合相图 |
| :---: | :---: |
| ![图 2](fig2_pythagorean_routing_c4.png) | ![图 3](fig3_state_prep_inflation_vs_euclidean.png) |

| 示意图 2：多拷贝因果网络极限分岔范式 | 图 4：Renou 手性跃迁与正定锥对比 |
| :---: | :---: |
| ![示意图 2](fig4a_paradigm_bifurcation.png) | ![图 4](fig4_renou_rgb4_chiral_spectrum.png) |

| 图 5：高维单形均值宽度与环网 $`C_N`$ 速率对比 |
| :---: |
| ![图 5](fig5_high_dim_cycle_simplex_geometry.png) |

---

## 四、仓库文件结构 (Repository Layout)

```text
.
├── paper_v2.md                                   # 公开研究记录正文（v2.3，中文润色定稿，GitHub MathJax 兼容）
├── paper_v2.pdf                                  # 由 paper_v2.md 经 XeLaTeX 排版编译的中文 PDF 版
├── paper_v2_en.md                                # 公开研究记录英文版（v2.3，与中文版结构/编号严格对齐）
├── paper_v2_en.pdf                               # 由 paper_v2_en.md 经 XeLaTeX 排版编译的英文 PDF 版
├── reviews/
│   ├── referee2_audit.md                         # 对抗性审稿与证明核查清单
│   └── 核查报告_Exp1与Exp4核心数学断言核验.md      # Exp 1 与 Exp 4 数学严谨性核查与闭环修复记录
├── archive/
│   └── 研究草稿_张量渐近谱欧几里得几何与量子网络非定域性.md # 早期研究草稿归档
├── run_experiments.py                            # 全部 5 组实验与绘图复现脚本（支持 --only 局部重跑）
├── numerical_results.json                        # 实验数值结果快照
├── fig0_theory_dictionary.png                    # 示意图 1（§1.1 理论字典）
├── fig1_spectral_lens_irreversibility.png        # 图 1（Exp 1）
├── fig2_pythagorean_routing_c4.png               # 图 2（Exp 2）
├── fig3_state_prep_inflation_vs_euclidean.png    # 图 3（Exp 3）
├── fig4a_paradigm_bifurcation.png                # 示意图 2（§4 范式分岔）
├── fig4_renou_rgb4_chiral_spectrum.png           # 图 4（Exp 4）
├── fig5_high_dim_cycle_simplex_geometry.png      # 图 5（Exp 5）
├── requirements.txt                              # 锁定精确版本的 Python 依赖清单
├── CITATION.cff                                  # 标准研究记录引用元数据
├── LICENSE                                       # 代码 MIT 许可协议（含双许可范围说明）
├── LICENSE-DOCS                                  # 文档与图表 CC-BY 4.0 许可协议
├── .gitignore                                    # Git 忽略规则
└── README.md                                     # 项目说明文档
```

---

## 五、快速复现 (Reproducibility)

### 1. 环境安装

建议使用 Python 3.10+ 在独立虚拟环境中安装 `requirements.txt` 精确锁定的依赖（实测校验环境为 `D:\AgentTools\venvs\modeling`，含 `numpy==2.5.5`、`scipy==1.18.1`、`cvxpy==1.9.4`、`scs==3.3.2`、`matplotlib==3.11.2`）：

```bash
python -m venv .venv
# Windows PowerShell 激活：.venv\Scripts\Activate.ps1（Linux/macOS：source .venv/bin/activate）
pip install -r requirements.txt
```

### 2. 全量复现（约 8–9 分钟，与 `numerical_results.json` 实测 `total_runtime_s ≈ 535.4s` 一致，主要耗时在 Exp 3 的 $`64\times 64`$ SDP 与 Exp 4 的多起点 L-BFGS-B 同伦优化；仅重跑单模块如 `--only exp1 exp5` 为秒级）

```bash
python run_experiments.py
```

脚本运行结束后将自动更新 `fig1`–`fig5`（300 DPI）及 `numerical_results.json`。

### 3. `--only` 局部重跑（仅重跑指定实验并自动合并更新 JSON）

脚本支持通过 `--only` 指定 `exp1`–`exp5` 中的任意子集。局部运行完成后，脚本会自动读取现有的 `numerical_results.json` 并仅覆写本次重跑的实验键值（其余实验结果保留不变）：

```bash
# 例如仅重跑 Exp 1（秒级）与 Exp 5
python run_experiments.py --only exp1 exp5

# 或仅重跑 Exp 4（Renou CVZ 与非负/符号同伦优化）
python run_experiments.py --only exp4
```

---

## 六、许可与引用 (License & Citation)

- **双许可说明**：本仓库中的实验脚本与代码（`run_experiments.py` 等）采用 **[MIT License](LICENSE)**；研究记录文本、核查报告、数值快照与图表（`paper_v2.md`、`paper_v2.pdf`、`paper_v2_en.md`、`paper_v2_en.pdf`、`README.md`、`reviews/`、`fig0`–`fig5`、`fig4a`）采用 **[CC-BY 4.0](LICENSE-DOCS)**（署名 4.0 国际许可协议），欢迎在署名来源的前提下公开引用与复用。
- **引用元数据**：请参见仓库根目录的 [CITATION.cff](CITATION.cff)。
