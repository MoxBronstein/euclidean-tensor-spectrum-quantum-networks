# Euclidean Geometry in the Asymptotic Spectrum of Tensors and Quantum Network Nonlocality

**Moxb (MoxBronstein)** (co-authored via AI large language model collaboration; see the "Disclosures" section below)  
Individually maintained · Public research record (v2.3, unpublished, not peer-reviewed) · 2026-12-27  
Repository: https://github.com/MoxBronstein/euclidean-tensor-spectrum-quantum-networks

## Disclosures

**AI Usage Disclosure:** The research conception, mathematical derivations, numerical experiment scripts, and initial manuscript drafts of this research record were co-generated and cross-checked in collaboration with AI large language models. All numerical experiments were independently recomputed via [run_experiments.py](run_experiments.py) and frozen in [numerical_results.json](numerical_results.json), while key mathematical claims underwent manual review and independent verification (see the [Verification Report](reviews/核查报告_Exp1与Exp4核心数学断言核验.md)). Moxb (MoxBronstein) is responsible for topic selection, result verification, editorial revision, and public release, and serves as the sole maintainer of this technical record.

**Integrity and Scope Statement:** This record is not a formally published academic paper, has not undergone peer review, and does not represent original personal research by the maintainer. It is a public technical report and reproducible research record intended to make its mathematical conclusions, comparative data, and experimental code accessible for reuse by others. This repository is individually maintained, is not an official output of OpenAI or any model development team, and carries no official endorsement.

## Abstract

In quantum networks without a common source, product constraints arising from independent latent sources render the sets of realizable quantum states and correlation distributions non-convex semialgebraic sets, causing conventional bipartite-cut entanglement witnesses and linear Bell inequalities to fail broadly. This record introduces the Euclidean geometric framework for logarithmic spectral prices of tensors over real Hilbert spaces developed by OpenAI (November 2026)—comprising the Triangle Semiperimeter Law, the high-dimensional Gaussian Mean-Width Law, and the shifted crossing decomposition [1]—into quantum network state preparation and inputless correlation analysis, and systematically compares it against the Quantum Inflation hierarchy [12, 13]. Our main results are fourfold: (1) conditional on the rectangular matrix multiplication exponent lower bounds from un-peer-reviewed preprints [3, 4] (matching the upper bounds of [5, 6]), we give a convex-hull characterization $`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$ of the tripartite network spectral wire lens, deriving a conditional catalytic irreversibility ceiling $`\eta_{\max} = 8/9`$ and a dual phase transition for interconversion between the triangle network and $`\mathrm{GHZ}_2`$; (2) within a unified semiperimeter framework, we prove that the asymptotic catalytic SLOCC distillation rate of an arbitrary $`N`$-node cycle network $`C_N`$ saturates at $`R = 2`$, and derive a Pythagorean quantum interference Pareto boundary with an asymmetric dead zone for four-node cross-routing; (3) we uncover a discontinuous chiral transition at $`u^2 = 1/2`$ in the token sector of the Renou/RGB4 distribution family [11], where the asymptotic diagonal extraction rate jumps from $`\log_2 3`$ to $`\log_2 3 + 1/3`$ bits; and (4) through an $`m=4`$ signed real network reconstruction accurate to $`10^{-16}`$ alongside comparisons with nonnegative classical models, we dissect the mechanism by which algebraic asymptotic spectra erase both the nonnegative probability cone and the positive semidefinite cone, and construct a two-dimensional joint phase diagram $`(c_{\mathrm{edge}}, V)`$. All numerical experiments are fully reproducible (see Section 5.2).

---

## 1. Introduction and Theoretical Mapping: From Arithmetic Complexity Geometry to Quantum Network Causal Graphs

Conventional multipartite entanglement and Bell nonlocality place all observers under the causal influence of a single global common source. By contrast, in quantum networks and causal inference [15], observers located at spatially separated nodes $`V = \{v_1, \dots, v_N\}`$ are connected only by mutually independent local quantum or classical sources $`e \in E`$, forming a directed acyclic graph (DAG) or a quantum hypergraph network $`G = (V, E)`$. Because independent-source product constraints turn the sets of realizable states and correlation distributions into non-convex semialgebraic sets, traditional linear entanglement criteria based on global bipartitions largely cease to apply.

On the other hand, OpenAI (November 2026) in *Euclidean geometry in the asymptotic spectrum of tensors* [1] (hereafter referred to as the OpenAI main paper) established a theory of logarithmic spectral prices for multi-index tensors $`T \in \bigotimes_{v \in V} \mathbb{F}^{d_v}`$. Assigning spatial coordinates $`x = (x_1, \dots, x_r)`$ to tensor legs in an arbitrary real Hilbert space $`K`$ yields a family of local-linear monotone invariants (logarithmic spectral points) compatible with every finitely supported subset $`S \subset K`$:

```math
H(T; x) = W(S)\,\log_2 F_S(T), \tag{1}
```

which satisfy three core axioms and two geometric laws:

1. **Direct-Sum and Tensor-Product Rules**: $`F_S(X \otimes Y) = F_S(X)F_S(Y)`$ and $`F_S(X \oplus Y) = F_S(X) + F_S(Y)`$, whence $`H(X \otimes Y; x) = H(X; x) + H(Y; x)`$. Under the local linear restriction $`X \le Y`$ corresponding to stochastic local operations and classical communication (SLOCC), the spectral price is monotonically non-increasing: $`H(X; x) \le H(Y; x)`$.
2. **Euclidean Two-Point Distance Law and Multi-Point Mean-Width Law ([1] Theorem 1.1, Theorem 5.3)**: The spectral price of a binary maximally entangled wire $`E_{uv}(2) = |00\rangle_{uv} + |11\rangle_{uv}`$ between two nodes equals their Euclidean distance $`\|x_u - x_v\|_2`$. The spectral price of a $`\mathrm{GHZ}`$-type diagonal tensor $`\Delta_S(q) = \sum_{j=1}^q \bigotimes_{v \in S} |j\rangle_v`$ sharing a $`q`$-dimensional common label across a node subset $`S \subseteq V`$ equals the normalized Gaussian mean width of the convex hull $`\mathrm{conv}(x_S)`$:

```math
H(\Delta_S(q); x) = W(\{x_v : v \in S\}) \log_2 q, \qquad W(S) = \sqrt{2\pi}\,\mathbb{E}_{g \sim \mathcal{N}(0, I_D)}\!\left[\max_{s \in S} \langle g, s - s_0 \rangle\right]. \tag{2}
```

   For convex polygons in the plane (including triangles, formally verified in `TriangleSemiperimeter.lean`), the mean width reduces to the semiperimeter: $`W(\{x_1, \dots, x_k\}) = \frac{1}{2}\mathrm{per}(\mathrm{conv}(x))`$; for configurations on higher-dimensional simplices, the full high-dimensional Gaussian supremum integral is required.
3. **Non-Positive Curvature CAT(0) and Shifted Crossing Decomposition ([1] Section 3–4)**: Geodesic paths isometrically embeddable into the spectral space satisfy joint convexity (Corollary 3.4); the shifted decomposition of the four-terminal two-wire crossing tensor $`E_{X_+X_-}(d_X) \otimes E_{Y_+Y_-}(d_Y)`$ (Theorem 4.1) forces the two-dimensional spectral plane to obey the parallelogram law, whereby any complete geodesic spectral space satisfies the Alexandrov CAT(0) four-point non-positive curvature condition (Theorem 4.3, Lemma 4.4).

### 1.1 Dictionary Between Quantum Network Primitives and Euclidean Tensor Spectra

![Schematic 1: Structural correspondence dictionary between quantum network physical primitives and OpenAI's Euclidean asymptotic tensor spectral prices](fig0_theory_dictionary.png)

Schematic 1: Structural correspondence dictionary between quantum network physical primitives and OpenAI's Euclidean asymptotic tensor spectral prices.

This dictionary establishes the following structural correspondence: a node embedding $`x : V \to \mathbb{R}^D`$ in Euclidean space serves as a unified geometric parametrization of continuous hyperplane cuts and nonlocal spectral functionals. Whenever the physical nodes are placed in distinct Euclidean configurations (line segments, triangles, tetrahedra, or regular $`(N-1)`$-simplices), each coordinate assignment induces a valid resource-distribution inequality for the quantum network.

---

## 2. Geometric Obstructions in State Preparation, Catalytic Irreversibility, and High-Dimensional Network Boundaries

### 2.1 Universality Under Catalysis and Border Closure

Consider an arbitrary graph network $`G = (V, E)`$ in which each edge $`e = (u, v)`$ distributes a pure bipartite entangled state $`|\psi_e\rangle_{uv}`$ of Schmidt rank $`r_e`$ (corresponding to an edge capacity of $`C_e = \log_2 r_e`$ entangled bits, or ebits), and each node performs arbitrary local linear operations (encompassing all deterministic or probabilistic SLOCC protocols, the borrowing and return of any quantum catalyst $`|C\rangle`$, and approximate preparation in the Zariski-closure sense).

**Theorem 1 (Fundamental Geometric Obstruction Theorem).** *If a target state $`|\Psi\rangle`$ can be prepared from the network state $`\bigotimes_{e \in E} |\psi_e\rangle`$ via arbitrary asymptotic catalytic or border SLOCC, then for every dimension $`D \ge 1`$ and every real Euclidean embedding $`x : V \to \mathbb{R}^D`$, one necessarily has*

```math
H(|\Psi\rangle; x) \le \sum_{e=(u,v) \in E} \|x_u - x_v\|_2 \,\log_2 r_e. \tag{3}
```

*Proof.* For any nonzero quantum catalyst $`|C\rangle`$, Strassen's spectral point axioms [7] give $`1 \le C \le R(C)`$, hence $`F_S(C) \ge F_S(1) = 1 > 0`$ and $`H(C; x) \ge 0`$ is finite. By multiplicativity $`F_S(\Psi^{\otimes m} \otimes C) = F_S(\Psi)^m F_S(C)`$, taking logarithms on both sides and dividing by $`m \to \infty`$ causes the logarithmic contribution of the catalyst $`|C\rangle`$ to vanish as $`\frac{1}{m}H(C; x) \to 0`$. Lemma 2.1 of the OpenAI main paper [1] (stability under Zariski closure for a fixed embedding) further guarantees that the same spectral price upper bound persists under border degenerations. $`\blacksquare`$

---

### 2.2 Tripartite Network Spectral Wire Lens $`\mathcal{D}_3`$ and Catalytic Irreversibility

For the three-node triangle network $`J = \{A, B, C\}`$, the bipartite entanglement resource state $`|\triangle(a, b, c)\rangle = |\Phi^+_{2^a}\rangle_{AB} \otimes |\Phi^+_{2^b}\rangle_{BC} \otimes |\Phi^+_{2^c}\rangle_{CA}`$ is isomorphic in the computational basis to Strassen's rectangular matrix multiplication tensor $`\langle 2^c, 2^a, 2^b \rangle`$ (under the index assignment where $`A`$ holds $`(k,i)`$, $`B`$ holds $`(i,j)`$, and $`C`$ holds $`(j,k)`$).

Mapping each normalized spectral point $`\varphi`$ satisfying $`\varphi(\mathrm{GHZ}_2) = \varphi(\Delta_J(2)) = 2`$ to its wire-price triple $`D = (D_{AB}, D_{BC}, D_{CA}) \in [0, 1]^3`$, where $`D_{uv} = \log_2 \varphi(E_{uv}(2))`$, we characterize the tripartite network wire-price body $`\mathcal{D}_3`$ by combining two ingredients: first, the flat lower floor established in the OpenAI main paper [1] (Section 5.1 and `TriangleSemiperimeter.lean`); second, the characterization of the rectangular matrix multiplication exponent $`\omega(F; x,y,z)`$ over an arbitrary field—where upper bounds were established by Uznański [5] and Amanov–van den Berg–Zuiddam [6], matching lower bounds along with the dual exponent $`\alpha_F = 1/2`$ and the $`(1,k,1)`$ exponent $`1+k+\frac{1}{4k}`$ were independently proved by Vassilevska Williams (MIT CSAIL) [4], and the closed-form formula over arbitrary fields was also announced in the OpenAI companion work [3] (`MatrixExponent.lean`, indexed in `OAI-lean-docs-107.md`).

**Theorem 2 (Convex-Hull and Conditional Dual-Boundary Characterization of the Tripartite Spectral Wire Lens $`\mathcal{D}_3`$).** *Define the compact convex body*

```math
\mathcal{L} := \Big\{ (D_{AB}, D_{BC}, D_{CA}) \in [0, 1]^3 \;:\; D_{AB} + D_{BC} + D_{CA} \ge 2 \;\;\text{and}\;\; \arcsin\sqrt{D_{AB}} + \arcsin\sqrt{D_{BC}} + \arcsin\sqrt{D_{CA}} \le \pi \Big\}. \tag{4}
```

1. *Flat Euclidean lower floor (unconditional): By [1] Section 5.1 and `TriangleSemiperimeter.lean`, every normalized spectral point satisfies $`\sum_e D_e \ge 2`$, and every point on the flat bottom face $`\{D \in [0,1]^3 : \sum_e D_e = 2\}`$ is realized by a planar triangle configuration ([1] Theorem 1.1, Theorem 5.3).*
2. *Rectangular-exponent dual upper dome and convex-hull characterization (conditional on the un-peer-reviewed preprints [3, 4], with upper bounds from [5, 6]): The tripartite wire-price body $`\mathcal{D}_3 \subset [0, 1]^3`$ satisfies*

```math
\mathcal{D}_3 \subseteq \mathcal{L}, \qquad \mathrm{conv}(\mathcal{D}_3) = \mathcal{L}. \tag{5}
```

*Moreover, every exposed point on both the flat lower floor and the dual upper dome ($`\sum_e \arcsin\sqrt{D_e} = \pi`$) is realized by a valid normalized spectral point. The set $`\mathcal{L}`$ is compact and convex but not strictly convex: in addition to the flat floor, the intersection of the upper dome with the faces of the unit cube contains the three line segments $`(1,t,1-t)`$, $`(t,1,1-t)`$, and $`(t,1-t,1)`$ for $`t\in[0,1]`$.*

*Remark (Attribution and curvature clarification).* The OpenAI main paper [1] neither states nor proves the rectangular matrix multiplication exponent $`\omega(x,y,z)`$ itself, citing only its companion preprints [2, 3] (where [3] gives $`\omega_F = 9/4`$ and the dual exponent range $`1/2 \le \alpha_F \le 2/3`$; see [4] Corollary 2). Because the full PDF of [3] is not included in this repository, its closed-form scope can only be confirmed from `OAI-lean-docs-107.md`; however, Vassilevska Williams's MIT note [4] independently proves the matching lower bound together with $`\alpha_F=1/2`$ and the $`(1,k,1)`$ exponent $`1+k+\frac{1}{4k}`$, matching the upper bounds of [5, 6] and thus providing independent literature support for the upper dome. Furthermore, the Alexandrov CAT(0) condition in [1] Theorem 4.3 is inherently a four-point and geodesic-midpoint curvature constraint and imposes no upper bound on the side lengths of a single triangle; the algebraic origin of the upper dome $`\sum \arcsin\sqrt{D_e} = \pi`$ is the Legendre–Fenchel duality of the rectangular matrix multiplication exponent rather than CAT(0) curvature.

**Open Conjecture 1 (Interior Realizability of the Tripartite Spectral Wire Lens).** Does $`\mathcal{D}_3 = \mathcal{L}`$ hold identically, or does the strict interior of $`\mathcal{L}`$ contain points that cannot be realized by any single normalized spectral point? As noted in [1] Section 1.1 (pp. 2–3), the geometric mean of two spectral points generally fails to preserve direct-sum additivity; consequently, support functions and the Krein–Milman theorem currently yield only $`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$, leaving the realizability of arbitrary interior points open.

*Proof of Theorem 2.*

1. **Flat lower floor**: Starting from triple $`2r`$-dimensional wires $`\langle 2r, 2r, 2r\rangle`$, applying Behrend / Salem–Spencer sets free of three-term arithmetic progressions (3-AP-free) [10] extracts $`\Delta_J(r^2)`$ at logarithmic rate $`2 \log r`$, forcing every normalized spectral point to satisfy $`D_{AB} + D_{BC} + D_{CA} \ge 2`$. Conversely, any planar triangle $`(x_A, x_B, x_C) \subset \mathbb{R}^2`$ normalized to perimeter $`P = 2`$ yields $`D_{uv} = \|x_u - x_v\|_2`$, filling out the entire planar triangle $`\{D_{AB} + D_{BC} + D_{CA} = 2,\; 0 \le D_e \le 1\}`$ centered at $`(2/3, 2/3, 2/3)`$.

2. **Rectangular-exponent dual upper dome**: From the closed-form rectangular matrix multiplication exponent over any field $`F`$ (ordered as $`x \ge y \ge z > 0`$; see [3–6]),

```math
\sup_{D \in \mathcal{D}_3} (x D_1 + y D_2 + z D_3) = \omega(F; x, y, z) = x + y + \frac{\big[\max\big(0, (x+y)z - xy\big)\big]^2}{4xyz}, \tag{6}
```

whose dual exponent is $`\alpha(F) = 1/2`$. Within the curved cone $`(x+y)z > xy`$ (equivalently, $`\frac{1}{z} < \frac{1}{x} + \frac{1}{y}`$), expanding the objective into symmetric form gives

```math
\omega(F; x, y, z) = \frac{x+y+z}{2} + \frac{1}{4}\left(\frac{xy}{z} + \frac{yz}{x} + \frac{zx}{y}\right).
```

Making the positive substitution $`x = qr,\; y = rp,\; z = pq`$ (where $`(p,q,r) \in \mathbb{R}_{>0}^3`$ satisfy the triangle inequalities), the inequality $`xD_1+yD_2+zD_3 \le \omega(F; x,y,z)`$ holds for all $`x,y,z>0`$ if and only if the quadratic form is nonnegative:

```math
4\big(\omega(x,y,z) - xD_1 - yD_2 - zD_3\big) = (p, q, r)\, M(D)\, (p, q, r)^T \ge 0,
```

where

```math
M(D) = \begin{pmatrix} 1 & 1-2D_3 & 1-2D_2 \\ 1-2D_3 & 1 & 1-2D_1 \\ 1-2D_2 & 1-2D_1 & 1 \end{pmatrix}.
```

Setting $`\theta_k = \arcsin\sqrt{D_k} \in [0, \pi/2]`$ (so that $`1 - 2D_k = \cos(2\theta_k)`$), when $`\sum_{k=1}^3 \theta_k = \pi`$ the matrix $`M(D)`$ degenerates into the rank-2 positive semidefinite Gram matrix of three planar unit vectors separated by angles $`2\theta_k`$ (hence $`M(D) \succeq 0`$ globally on $`\mathbb{R}^3`$). For any interior point $`D \in [0,1]^3`$ with $`\sum_{k=1}^3 \theta_k < \pi`$, although $`M(D)`$ itself can have negative eigenvalues on $`\mathbb{R}^3`$ (copositive only on the triangle cone), one may monotonically increase each angle to $`\tilde{\theta}_k \in [\theta_k, \pi/2]`$ with $`\sum_{k=1}^3 \tilde{\theta}_k = \pi`$ (always achievable since $`3\pi/2 > \pi`$), yielding $`\tilde{D}_k = \sin^2\tilde{\theta}_k \ge D_k`$. Then for all $`x, y, z > 0`$,
```math
x D_1 + y D_2 + z D_3 \le x\tilde{D}_1 + y\tilde{D}_2 + z\tilde{D}_3 \le \omega(F; x, y, z),
```
where the second inequality follows from $`M(\tilde{D}) \succeq 0`$. Moreover, the envelope theorem provides an explicit parametrization of the dome's supporting points:

```math
\begin{aligned}
1 - D_1 &= -\frac{(xy - xz - yz)(xy - xz + yz)}{4x^2 y z}, \\
1 - D_2 &= -\frac{(xy - xz - yz)(xy + xz - yz)}{4x y^2 z}, \\
1 - D_3 &= \frac{(xy - xz + yz)(xy + xz - yz)}{4x y z^2}.
\end{aligned}
```

Direct algebraic verification (maximum error $`4.44 \times 10^{-16}`$ across 50 random sample points) confirms that this surface satisfies the rank-2 boundary condition of a $`3\times 3`$ correlation matrix:

```math
(1 - D_{AB}) + (1 - D_{BC}) + (1 - D_{CA}) + 2\sqrt{(1 - D_{AB})(1 - D_{BC})(1 - D_{CA})} = 1 \;\Longleftrightarrow\; \sum_{e} \arcsin\sqrt{D_e} = \pi. \tag{7}
```

Conversely, if a point $`D \in [0,1]^3`$ satisfies $`\sum_k \theta_k > \pi`$, shrinking each angle to $`\tilde{\theta}_k < \theta_k`$ such that $`\sum_k \tilde{\theta}_k = \pi`$ and evaluating along the corresponding triangle null vector $`(p,q,r)`$ yields $`x D_1 + y D_2 + z D_3 > x\tilde{D}_1 + y\tilde{D}_2 + z\tilde{D}_3 = \omega(x,y,z)`$. Therefore, the inequality $`\sum_e \arcsin\sqrt{D_e} \le \pi`$ gives a necessary and sufficient dual characterization of the upper-bounding closed convex body. This dome attains its maximum total price $`\sum D_e = \omega(1,1,1) = 9/4`$ at the equilateral point $`(3/4, 3/4, 3/4)`$ and meets the flat Euclidean floor at the three bipartite-cut vertices $`(1,1,0), (1,0,1), (0,1,1)`$. $`\blacksquare`$

**Corollary 2.1 (Catalytic Irreversibility and Dual Phase Transition Between the Triangle Network and $`\mathrm{GHZ}_2`$ — conditional on [3, 4]).** *Because every linear objective attains the same maximum and minimum over the compact set $`\mathcal{D}_3`$ and its closed convex hull $`\mathrm{conv}(\mathcal{D}_3) = \mathcal{L}`$, the following catalytic rates are independent of Open Conjecture 1 (though they remain conditional on the upper-dome characterization of $`\omega(F; 1,1,z)`$ in Theorem 2). Consider the asymmetric bipartite-entangled triangle $`\triangle(1, 1, z)`$ (with 1 ebit on two edges and $`z \ge 0`$ ebits on the third). By Strassen's asymptotic spectral extremum theorem ([1] Lemma 2.2), the forward distillation rate is $`R(\triangle(1,1,z) \to \mathrm{GHZ}_2) = \min(2, 1+z)`$ and the reverse formation cost is $`R(\mathrm{GHZ}_2 \to \triangle(1,1,z)) = \omega(F; 1, 1, z)`$, yielding the piecewise formula for the round-trip catalytic conversion efficiency $`\eta(1, 1, z)`$:*

```math
\eta(1, 1, z) = \begin{cases} \dfrac{1+z}{2}, & 0 \le z \le \dfrac{1}{2} \quad\text{(linear regime: }z \le \alpha=1/2\text{)}, \\[8pt] \dfrac{4z(1+z)}{(2z+1)^2}, & \dfrac{1}{2} \le z \le 1 \quad\text{(curved-dome regime: nonlinearity of }\omega\text{ activates)}, \\[8pt] \dfrac{8z}{(2z+1)^2}, & z \ge 1 \quad\text{(excess regime: distillation saturates at }2\text{ ebits)}. \end{cases} \tag{8}
```

This efficiency curve exhibits two phase-transition kinks at $`z = \alpha = 1/2`$ ($`\eta = 3/4`$) and $`z = 1`$ (the equilateral peak), with a global catalytic efficiency ceiling of $`\eta_{\max} = \frac{8}{9} \approx 0.8889`$. Even with unbounded copies and an arbitrary nonzero quantum catalyst, at least a $`1/9`$ fraction of entanglement is irreversibly lost when converting between cyclic bipartite sources and a tripartite common source.

![Figure 1: Tripartite spectral wire lens and catalytic irreversibility phase transition in the asymmetric triangle network](fig1_spectral_lens_irreversibility.png)

Figure 1: Left: three-dimensional geometry of the tripartite normalized spectral wire lens $`\mathcal{L} \subset [0,1]^3`$, showing the orange flat Euclidean semiperimeter floor, the blue rectangular-exponent dual upper dome $`\sum \arcsin\sqrt{D_e} = \pi`$, and the dashed $`\Delta\Sigma = 1/4`$ arch-height line connecting $`(2/3,2/3,2/3)`$ to $`(3/4,3/4,3/4)`$. Right: forward distillation rate, reverse formation cost, and round-trip catalytic efficiency $`\eta(1,1,z)`$ for the asymmetric network $`\triangle(1,1,z)`$, displaying the dual phase transition at $`z=1/2`$ and $`z=1`$ together with the $`8/9`$ ceiling (maximum error $`4.44 \times 10^{-16}`$ across 50 random samples; discrete grid peak $`\eta_{\max} = 0.888594`$ at $`z=0.9980`$).

---

### 2.3 Multi-Node Cycle Networks $`C_N`$ and the $`C_4`$ Pythagorean Quantum Interference Routing Boundary

Generalizing from the triangle ($`N=3`$) to an arbitrary single-loop cycle network $`C_N`$, deterministic spanning-tree packing under local operations and classical communication (LOCC)—which consumes $`N-1`$ edges per ebit of $`\mathrm{GHZ}_2^{(N)}`$—achieves an amortized distillation rate of only $`N/(N-1)`$. Once asymptotic catalytic SLOCC is permitted, Euclidean semiperimeter geometry and number-theoretic set coding yield a universal limit:

**Theorem 3 (Euclidean Semiperimeter Bound and Behrend Asymptotic SLOCC Saturation for Multi-Node Cycles $`C_N`$).**

1. *Euclidean geometric upper bound: For a cycle network $`C_N`$ composed of equal-weight bipartite sources, Crofton's hyperplane intersection formula implies $`W(\{x_1, \dots, x_N\}) \le \frac{1}{2}\sum_{j=1}^N \|x_j - x_{j+1}\|_2`$ in any Euclidean space $`\mathbb{R}^D`$ (with equality if and only if $`\{x_j\}`$ are the vertices of a planar convex $`N`$-gon; [1] Section 5.2, p. 27), whence $`R_{\mathrm{SLOCC}}(C_N \to \mathrm{GHZ}_2^{(N)}) \le 2`$.*
2. *Asymptotic SLOCC saturation: Using Behrend Euclidean-sphere integer sets $`B`$ of size $`|B| = n^{1-o(1)}`$ [10], for all $`N \ge 3`$ (whether odd or even cycles),*

```math
R_{\mathrm{SLOCC}}\big(C_N \to \mathrm{GHZ}_2^{(N)}\big) \equiv 2. \tag{9}
```

*Remark.* As far as deriving the cycle capacity bound $`R \le 2`$ alone is concerned, applying the bipartite entanglement-entropy cut bound to any degree-2 vertex already suffices; the significance of the Euclidean polygonal semiperimeter law and Crofton's formula is that they unify capacity obstructions across all $`C_N`$ as well as general cyclic or crossing networks within a continuous convex-hull mean-width framework.

*Proof.* For any fixed $`N \ge 3`$, by strict convexity of the Euclidean sphere (the equality case of Cauchy–Schwarz), if $`v_1, \dots, v_{N-1}, u`$ all lie on the same sphere $`S^{d-1}(R)`$, then $`v_1 + \dots + v_{N-1} = (N-1)u`$ holds if and only if $`v_1 = \dots = v_{N-1} = u`$. Choosing a Behrend sphere integer set $`B \subset \{0,\dots,D_{\max}\}^d`$ and encoding vectors in a **carry-free base** $`M \ge (N-1)D_{\max} + 1`$ ensures that $(N-1)$-term integer addition generates no carries across digits, preserving the coordinate-wise vector equality at the cost of an $`N`$-dependent subpolynomial factor $`n^{1-o_N(1)}`$. On the $`N`$ $`n`$-dimensional edge indices $`(i_1, \dots, i_N) \in [n]^N`$ of $`C_N`$, each node applies a local SLOCC projection enforcing $`i_{j+1} - i_j \in B`$ (for the first $`N-1`$ nodes) and $`i_1 - i_N \in \{-(N-1)u : u \in B\}`$ (for the $`N`$-th node). The first $`N-1`$ differences then sum to $`(N-1)u`$, and spherical strict convexity forces all adjacent differences to be equal, uniquely isolating $`n^{2-o_N(1)}`$ mutually disjoint diagonal terms and yielding rate $`2`$ as $`n \to \infty`$. $`\blacksquare`$

As the number of nodes $`N`$ grows, the deterministic edge-disjoint spanning-tree LOCC packing rate $`N/(N-1) \to 1`$ (success probability strictly $`1`$) decays steadily, whereas the Behrend sphere-hashing asymptotic SLOCC algebraic exponent remains constant at $`R \equiv 2`$. Note that these correspond to distinct physical operation classes: Behrend asymptotic SLOCC extraction is a **post-selected probabilistic protocol** whose physical success probability decays exponentially with the number of copies $`m \to \infty`$. The ratio of the post-selected asymptotic SLOCC exponent to the deterministic LOCC packing rate satisfies $`\frac{2(N-1)}{N} \to 2\times`$ (see Figure 5, right). This stands in contrast to the classical-locality arguments of Renou et al. [11], where odd and even cycles exhibit structural differences: at the level of catalytic asymptotic SLOCC state preparation, odd and even cycles share the exact same rate limit.

Furthermore, in a four-node network ($`C_4`$ with vertices $`\{X_+, X_-, Y_+, Y_-\}`$), all bipartite-cut rank bounds and Kraft entropic criteria fail, and only genuine Euclidean spectral points capture the following interference phenomenon. Consider a coherent superposition or relay decomposition of two orthogonal crossing communication flows $`|\Phi^+\rangle_{X_+ X_-}^{\otimes nt} \otimes |\Phi^+\rangle_{Y_+ Y_-}^{\otimes nu}`$:

```math
|T_{\mathrm{cross}}\rangle = |T_+\rangle + |T_-\rangle, \tag{10}
```

where $`|T_+\rangle`$ crosses only the horizontal relay cut $`X_+Y_+ \mid X_-Y_-`$ (logarithmic rank at most $`n\rho_+`$) and $`|T_-\rangle`$ crosses only the vertical relay cut $`X_+Y_- \mid X_-Y_+`$ (logarithmic rank at most $`n\rho_-`$). Any single bipartite cut index degenerates to the trivial constraint $`\rho_+, \rho_- \ge 0`$, since the other summand can carry full rank across that cut.

**Theorem 4 (Pythagorean Quantum Interference Phase Transition and Asymmetric Dead Zone in $`C_4`$ Cross-Routing).** *In the two-dimensional Euclidean spectral plane of [1], place $`(X_+, X_-, Y_+, Y_-)`$ at $`(\hat{v}_X, -\hat{v}_X, \hat{v}_Y, -\hat{v}_Y)`$ with relative angle $`\theta \in (0, \pi)`$ ($`\langle \hat{v}_X, \hat{v}_Y \rangle = \cos\theta`$), and place the two relay decomposition centers at $`\pm \varepsilon_\pm z_\pm`$ along $`z_\pm = \frac{t\hat{v}_X \pm u\hat{v}_Y}{\|t\hat{v}_X \pm u\hat{v}_Y\|_2}`$. Extremizing the spectral sum bound ([1] Eq. 2.3) over $`\cos\theta \in [-1, 1]`$ and combining with the fermionic shifted-crossing construction of [1] Theorem 4.1 yields the piecewise Pareto boundary for $`(\rho_+, \rho_-)`$:*

```math
\rho_-(\rho_+) \ge \begin{cases} t + u, & 0 \le \rho_+ < |t - u| \quad\text{(asymmetric dead zone: zero interference gain)}, \\[6pt] \sqrt{2(t^2 + u^2) - \rho_+^2}, & |t - u| \le \rho_+ \le t + u \quad\text{(Pythagorean quantum interference arc)}, \\[6pt] 0, & \rho_+ > t + u. \end{cases} \tag{11}
```

*Proof.* For any fixed relative angle $`\theta \in [0, \pi]`$, define the two diagonal relay lengths
```math
A(\theta) := \|t\hat{v}_X + u\hat{v}_Y\|_2 = \sqrt{t^2 + u^2 + 2tu\cos\theta}, \qquad B(\theta) := \|t\hat{v}_X - u\hat{v}_Y\|_2 = \sqrt{t^2 + u^2 - 2tu\cos\theta}.
```
They identically obey the parallelogram law $`A(\theta)^2 + B(\theta)^2 = 2(t^2 + u^2)`$ and sweep the exact interval $`|t - u| \le A(\theta), B(\theta) \le t + u`$ as $`\cos\theta`$ ranges over $`[-1, 1]`$. Under the spectral sum bound ([1] Eq. 2.3), taking the envelope over $`\cos\theta \in [-1, 1]`$ yields:
(i) for $`|t - u| \le \rho_+ \le t + u`$, matching $`A(\theta) = \rho_+`$ gives the lower bound $`\rho_- \ge B(\theta) = \sqrt{2(t^2 + u^2) - \rho_+^2}`$ (the Pythagorean circular arc);
(ii) for $`0 \le \rho_+ < |t - u|`$, the constraint saturates at the endpoint $`A(\theta) = |t - u|`$ ($`\theta \to 0`$ or $`\pi`$), where $`B(\theta) = t + u`$, producing the flat asymmetric dead zone $`\rho_- \ge t + u`$; and
(iii) for $`\rho_+ > t + u`$, the bound reduces to the trivial condition $`\rho_- \ge 0`$. $`\blacksquare`$

Classical incoherent time-sharing can only trade off along the straight line $`\rho_+ + \rho_- = t + u`$; by contrast, within the window $`|t-u| \le \rho_+ \le t+u`$, quantum superposition exploits operator cross-terms to compress the bandwidth cost onto the $`L^2`$ Pythagorean arc $`\rho_+^2 + \rho_-^2 = 2(t^2 + u^2)`$ (in the symmetric case, $`(\sqrt{2}, \sqrt{2})`$ beats $`t+u`$ across both cuts simultaneously). When one demand exceeds the other beyond $`\rho_+ < |t-u|`$, Euclidean angle optimization forces $`\theta \to 0`$ or $`\pi`$, coherent interference disappears, and the boundary enters the flat dead zone.

![Figure 2: Pythagorean quantum interference Pareto boundary for C4 cross-routing and fermionic shifted-crossing state-counting check](fig2_pythagorean_routing_c4.png)

Figure 2: Left: Pythagorean quantum interference Pareto curves and classical convex hulls for symmetric ($`t=1,u=1`$) and asymmetric ($`t=1.5,u=0.5`$) traffic demands. Right: numerical verification via integer dynamic programming (up to fermionic mode cutoff $`H=1200`$) of the intermediate state dimension $`D(H)`$ in [1] Theorem 4.1, where $`\log_2 D(H)/\sqrt{H}`$ reaches $`2.49260`$ at $`H=1200`$ and converges monotonically with $`O(\ln H/\sqrt{H})`$ corrections toward the analytic constant $`c = \pi / (\sqrt{3}\ln 2) \approx 2.61676`$.

---

### 2.4 Benchmark Multipartite Entangled States and the Shared-Randomness Trade-Off Inequality

Applying the high-dimensional mean-width law to the multipartite benchmark states $`W_N, RC_6, \mathrm{GHZ}_4, \mathrm{AME}(6,2)`$ yields the spectral-price envelopes for preparing multipartite target states from pure bipartite sources under catalytic asymptotic SLOCC:

1. **Geometric envelope and $`k=5`$ core saturation of the $`N`$-qubit $`|W_N\rangle`$ state**: For any subset $`S \subseteq V`$ ($`|S| \ge 2`$), locally projecting the qubits in $`V \setminus S`$ onto $`|0\rangle`$ yields $`|W_{|S|}\rangle`$. Combining Vrana–Christandl diagonal extraction [9] with the border degeneration $`\Delta_V(2) \ge_{\mathrm{border}} |W_N\rangle`$ gives

```math
\max_{\substack{S \subseteq V \\ |S| \ge 2}} \left[ h_2\!\left(\frac{1}{|S|}\right)\, W\big(\{x_v : v \in S\}\big) \right] \;\le\; H(|W_N\rangle; x) \;\le\; W\big(\{x_v : v \in V\}\big). \tag{12}
```

On the unit-edge regular $`(N-1)`$-simplex $`\Delta^{N-1}`$, one-dimensional numerical quadrature $`W(\Delta^{N-1}) = \sqrt{\pi}\int_{-\infty}^\infty x\,N\,\phi(x)\,\Phi(x)^{N-1}\,dx`$ shows that $`W(\Delta^{N-1}) \sim \sqrt{2\pi\ln N}`$ grows with $`N`$ (see `numerical_results.json`: `W(2)=1.000000`, `W(3)=1.500000`, `W(4)=1.824520`, `W(5)=2.061301`). However, the lower-bound factor $`h_2(1/k)W(\Delta^{k-1})`$ attains its global maximum $`1.488111`$ bits at $`k = 5`$ (for $`k=2,3,4,5`$, the values are $`1.0000, 1.3774, 1.4802, 1.4881`$), so the lower bound remains frozen at $`1.488111`$ for all $`N \ge 5`$ (Figure 5, left). This indicates that the entanglement core of $`|W_N\rangle`$ certifiable solely via local projections is concentrated on a 5-party subspace at large $`N`$.

2. **Comparison of three strongly entangled 6-qubit (3-ququart) benchmark states: $`RC_6`$ vs. $`\mathrm{GHZ}_4`$ vs. $`\mathrm{AME}(6,2)`$**: In the triangle network, consider three 6-qubit pure states (grouped into three $`d=4`$ local ququarts) sharing identical bipartite marginal entropies $`(2, 2, 2)`$ ebits: the 6-qubit ring cluster state $`|RC_6\rangle`$ (three Bell pairs coupled by local $`CZ`$ gates), the four-dimensional $`|\mathrm{GHZ}_4\rangle`$ state, and the absolutely maximally entangled state $`|\mathrm{AME}(6,2)\rangle`$ constructed from the 6-vertex wheel graph $`W_6`$ (verified numerically to have von Neumann entropy $`3.000000`$ bits across all $`\binom{6}{3}=20`$ three-qubit reduced density matrices).
   - **Single-copy and LOSR hierarchy ([13, 14])**: Using polar-decomposition alternating optimization (see-saw) and a 6-qubit ($`64\times 64`$) Ring-Inflation semidefinite program (SDP), we reproduce and verify that $`|RC_6\rangle`$ achieves a two-state convex-hull overlap of $`\mu^2 = 1.000000`$ (lying inside the shared-randomness-free independent network $`\Delta_I`$), whereas both $`|\mathrm{GHZ}_4\rangle`$ and $`|\mathrm{AME}(6,2)\rangle`$ have $`\mu^2 \le 0.500000`$. For the 3-qubit states $`|\mathrm{GHZ}_2\rangle`$ and $`|W_3\rangle`$, the see-saw $`\mu^2`$ values are $`0.500000`$ and $`0.666667`$, respectively, while the $`64\times 64`$ Ring-Inflation SDP yields unconditional LOSR fidelity upper bounds of $`0.683018`$ (analytic value $`\frac{1+\sqrt{3}}{4} = 0.683013`$) and $`0.760217`$. (Note: verification revealed a typographical error on p. 4 of Navascués et al. [13], where $`\frac{1+\sqrt{3}}{4}`$ was misprinted as `0.6803` instead of `0.683013`.)
   - **Catalytic asymptotic Euclidean spectral layer ([1, 3, 4])**: Under the triangle semiperimeter law, all three states share the same Euclidean spectral price $`H(|\Psi\rangle; x_{\triangle}) = P`$ (minimum symmetric edge capacity $`c_{\min}^{\mathrm{Eucl}} = 1.0`$ ebit). Nevertheless, reverse catalytic conversion exhibits a directional asymmetry: $`|RC_6\rangle \to 1\,\mathrm{GHZ}_4`$ is achievable at rate $`1`$, whereas $`|\mathrm{GHZ}_4\rangle \to |RC_6\rangle`$ must pay the additional rectangular-exponent dual cost $`\omega(1,1,1)/2 = 9/8 = 1.125`$.

**Theorem 5 (Shared-Randomness–Entanglement Mean-Width Trade-Off Inequality in Liouville Space).** *In the Liouville operator space (via vectorization $`\rho \mapsto |\rho\rangle\!\rangle`$), consider a correlation network [14] equipped with global shared randomness $`\Lambda`$ of information content $`B_\Lambda = \log_2 |\Lambda|`$ bits. If each edge distributes a mixed bipartite state of operator Schmidt rank $`R_{\mathrm{op}}(\sigma_{uv})`$ alongside $`|\Lambda|`$ classical broadcast labels, then for any Euclidean embedding $`x: V \to \mathbb{R}^D`$,*

```math
H\big(|\rho\rangle\!\rangle; x\big) \;\le\; \sum_{(u,v) \in E} \|x_u - x_v\|_2 \,\log_2 R_{\mathrm{op}}(\sigma_{uv}) \;+\; W\big(\{x_v\}_{v \in V}\big) \cdot B_\Lambda. \tag{13}
```

*Corollary.* Embedding the tripartite classically correlated state $`\rho_k^C = \frac{1}{k}\sum_{j=0}^{k-1} |jjj\rangle\langle jjj|`$ of Kraft et al. [14] into an equilateral triangle of perimeter $`P`$ (edge length $`P/3`$), its Liouville vector is $`\Delta_J(k)`$ with Euclidean spectral price $`H(|\rho_k^C\rangle\!\rangle; x_{\triangle}) = \frac{P}{2}\log_2 k`$. Substituting into (13) with $`B_\Lambda=0`$ yields $`\frac{P}{2}\log_2 k \le \frac{P}{3}\sum_{e} C_e \implies \frac{1}{3}\sum_{e} C_e \ge \frac{1}{2}\log_2 k`$. Thus, even under arbitrary local CPTP/linear operations and asymptotic multi-copy catalysis, preparing a $`k`$-state classical correlation without shared randomness ($`B_\Lambda=0`$) requires at least $`\frac{1}{2}\log_2 k`$ operator-bits per edge on average (corresponding to a geometric mean operator Schmidt rank $`\ge \sqrt{k}`$ and total three-edge capacity $`\ge \frac{3}{2}\log_2 k`$), while the Euclidean cost per bit of global shared randomness is precisely the Gaussian mean width $`W(x)`$. $`\blacksquare`$

| Target Quantum State | Local Dimension | $`\mu^2`$ (See-Saw) | Navascués Eq. (9) Analytic Bound | Ring-Inflation SDP Bound | Euclidean Pure-State Catalytic Min Edge Capacity $`c_{\min}^{\mathrm{Eucl}}`$ | Physical Verdict (Single-Copy LOSR vs. Asymptotic Catalytic SLOCC) |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| $`\lvert\mathrm{GHZ}_2\rangle`$ | $`2 \subset 4`$ | `0.500000` | `0.9372` ($`\frac{4}{33}(6+\sqrt{3})`$) | `0.683018` ($`\frac{1+\sqrt{3}}{4}`$) | `0.500000` ebit | Single-copy forbidden; pure asymptotic requires $`0.5`$ ebit/edge (sum $`1.5`$) |
| $`\lvert W_3\rangle`$ | $`2 \subset 4`$ | `0.666667` | — | `0.760217` (SCS SDP) | `[0.459148, 0.500000]` ebit | Single-copy forbidden; border-SLOCC degenerates from $`\mathrm{GHZ}_2`$ |
| $`\lvert\mathrm{GHZ}_4\rangle`$ | $`4`$ | `0.500000` | `0.855226` | — | `1.000000` ebit | Single-copy forbidden; asymptotically distillable from $`RC_6`$ (1:1) |
| $`\lvert RC_6\rangle`$ | $`4`$ | `1.000000` | — | `1.000000` (preparable) | `1.000000` ebit | Inside $`\Delta_I`$; reverse preparation from $`\mathrm{GHZ}_4`$ costs $`1.125\times`$ |
| $`\lvert\mathrm{AME}(6,2)\rangle`$ | $`4`$ | `0.500000` | — | — (6-qubit high-dim open) | `1.000000` ebit | All 20 tripartite marginal entropies equal $`3.000000`$ bits; outside single-copy $`\Delta_C`$ |

![Figure 3: Fidelity comparison for benchmark tripartite states and the two-dimensional joint phase diagram](fig3_state_prep_inflation_vs_euclidean.png)

Figure 3: Left: side-by-side comparison of single-copy see-saw fidelity, Ring-Inflation LOSR upper bounds, and Euclidean asymptotic minimum single-edge capacities across five benchmark states. Right: four physical phase regimes of the white-noise mixture $`\rho_V = V|\psi\rangle\langle\psi| + (1-V)\mathbb{I}/8`$ in the $`(c_{\mathrm{edge}}, V)`$ parameter plane, where the horizontal boundaries $`V^*_{\mathrm{GHZ}} = \frac{1+2\sqrt{3}}{7} \approx 0.6377`$ ($`V^*_W \approx 0.7260`$) are determined by dimension-free single-copy Ring-Inflation LOSR positivity, and the vertical boundary $`c_{\mathrm{edge}} = 0.50`$ (along with the $`W_3`$ threshold band $`[0.4591, 0.50]`$) marks the Euclidean semiperimeter capacity lower bound for pure states ($`V=1`$) under asymptotic catalytic SLOCC (not extrapolated as a single-copy threshold for mixed states at $`V<1`$).

---

## 3. From States to Correlations: Probability Tensor Embedding of Renou/RGB4 and Chiral Spectral Transitions

We now shift the framework from quantum states to joint probability distribution tensors $`T_P = \sum_{a,b,c} P(a,b,c)\,|a,b,c\rangle`$ observed in inputless quantum networks, exemplified by the RGB4 (Renou–Gisin–Beigi four-output) family of Renou et al. (2019) [11] and Tavakoli et al. (2022) [15].

### 3.1 Geometric Network Inequalities for Finite Channel Capacities

For an inputless joint probability distribution $`P(a_1, \dots, a_N)`$ on an arbitrary graph network $`G = (V, E)`$:

- If generated by independent classical latent variables $`\{ \lambda_e \}`$ with alphabet sizes $`m_e`$, the conditional probability matrices form a tensor contraction of nonnegative rank at most $`m_e`$, so the algebraic tensor rank satisfies $`T_P \le \bigotimes_{e \in E} E_e(m_e)`$.
- If generated by independent bipartite quantum sources of local dimension $`d_e`$ (or operator Schmidt rank $`R_{\mathrm{op}}(\rho_e) \le d_e^2`$), then $`\mathrm{Tr}[(\bigotimes_e \rho_e)(\bigotimes_v E^{(v)}_{a_v})]`$ expresses $`T_P`$ as a real linear tensor network with bond dimensions $`R_{\mathrm{op}}(\rho_e)`$.

This yields the **Euclidean geometric network capacity inequality**: under any Euclidean node embedding $`x: V \to \mathbb{R}^D`$, every probability tensor generated by such a finite-capacity network must obey

```math
H(T_P; x) \le \sum_{e=(u,v) \in E} C_e\,\|x_u - x_v\|_2, \tag{14}
```

where $`C_e = \log_2 m_e`$ (bits) for classical models and $`C_e = \log_2 R_{\mathrm{op}}(\rho_e) \le 2\log_2 d_e`$ for quantum models. Any observed violation of (14) rules out common-source-free network models below the specified edge capacities even under unbounded block coding (any explanation via a common multipartite source $`\Delta_V(M)`$ incurs a mean-width cost of at least $`W(x)\log_2 M`$).

### 3.2 Amplitude–Probability Asymmetry and Chiral Spectral Transition in the Renou/RGB4 Family

In the triangle network, Renou et al. [11] distribute two-qubit Bell states $`|\Phi^+\rangle = \frac{1}{\sqrt{2}}(|00\rangle+|11\rangle)`$ along all three edges and have each party measure in the same $`u`$-dependent orthonormal basis ($`u \in (0, 1)`$, $`v = \sqrt{1-u^2}`$), consisting of token basis vectors and two-component superpositions:

```math
|\uparrow\rangle = |01\rangle, \quad |\downarrow\rangle = |10\rangle, \quad |\chi_0\rangle = u|00\rangle + v|11\rangle, \quad |\chi_1\rangle = v|00\rangle - u|11\rangle.
```

Inspection of Theorem 1 on p. 2 of [11] shows that the factor $`6\sqrt{2}`$ in the numerator is a typographical misprint; the classical locality threshold root satisfying the cubic equation $`4(u^2)^3 + 9(u^2) - 9 = 0`$ is $`u_{\max}^2 = \frac{-3 + (9+6\sqrt{3})^{2/3}}{2(9+6\sqrt{3})^{1/3}} \approx 0.78500326`$, and for $`u_{\max}^2 < u^2 < 1`$ the distribution $`P_{\mathrm{Renou}}(u)`$ admits no classical trilocal model of any dimension.

Simultaneously embedding the quantum amplitude tensor $`T_{\mathcal{A}}(u)`$ and the experimentally observable probability tensor $`T_{P_{\mathrm{Renou}}}(u) = |\mathcal{A}|^2`$ into OpenAI's Euclidean spectral geometry yields the following transition:

**Theorem 6 (Amplitude Invariance and Token Chiral Transition in the Renou/RGB4 Family).**

1. *$`O(4)`$-invariant rigidity of the amplitude tensor: Because the measurement basis matrix $`U(u) \in O(4)`$ is locally orthogonal and invertible, $`T_{\mathcal{A}}(u) = U(u)^{\otimes 3}|\triangle_2\rangle`$ is locally isomorphic to $`\langle 2,2,2\rangle`$ for all $`u \in [0, 1]`$; hence its triangular Euclidean spectral price stays fixed at the maximum $`H(T_{\mathcal{A}}(u); x_{\triangle}) \equiv P`$.*
2. *Token chiral jump under Born-squared degeneration: Applying a toric degeneration to the probability tensor $`T_{P_{\mathrm{Renou}}}(u)`$ in the computational basis with weights $`w(\uparrow) = w(\downarrow) = 0`$ and $`w(\chi_0) = w(\chi_1) = 1`$ (i.e., scaling $`|\chi_\ell\rangle \mapsto \epsilon|\chi_\ell\rangle`$ and taking the leading $`\epsilon^1`$ term under the closure monotonicity of [1] Lemma 2.1) isolates the 12-term token sector $`T_{\mathrm{token}}(u)`$:*

```math
8\,T_{\mathrm{token}}(u) = \big(|\uparrow,\downarrow,e_+\rangle + |\downarrow,e_+,\uparrow\rangle + |e_+,\uparrow,\downarrow\rangle\big) + \big(|\uparrow,e_-,\downarrow\rangle + |e_-,\downarrow,\uparrow\rangle + |\downarrow,\uparrow,e_-\rangle\big), \tag{15}
```

*where $`|e_+\rangle = u^2|\chi_0\rangle + v^2|\chi_1\rangle`$ and $`|e_-\rangle = v^2|\chi_0\rangle + u^2|\chi_1\rangle`$. The determinant of the coupling matrix $`\begin{pmatrix} u^2 & v^2 \\ v^2 & u^2 \end{pmatrix}`$ is $`2u^2 - 1`$:*

- *At the classical symmetric singularity $`u^2 = \frac{1}{2}`$: the determinant vanishes ($`2u^2 - 1 = 0`$), so $`|e_+\rangle = |e_-\rangle =: |e\rangle`$, the rank collapses to $`1`$, and $`T_{\mathrm{token}}(1/\sqrt{2})`$ degenerates into the 6-term full permutation tensor $`T_{S_3} = \sum_{\pi \in S_3} |\pi(\uparrow,\downarrow,e)\rangle`$, whose asymptotic diagonal extraction rate equals $`\log_2 3 \approx 1.5850`$ bits.*
- *For all $`u^2 \in [0, 1] \setminus \{\frac{1}{2}\}`$ (including the entire regime $`u^2 \in (\frac{1}{2}, 1)`$): $`2u^2 - 1 \neq 0`$ makes $`\{|e_+\rangle, |e_-\rangle\}`$ linearly independent; after a local $`\mathrm{GL}_4^{\otimes 3}`$ change of basis, $`T_{\mathrm{token}}(u)`$ becomes isomorphic to the 6-term Strassen tight chiral tensor $`T_{\mathrm{chir}}`$, whose asymptotic diagonal extraction rate (logarithmic subrank exponent) satisfies*

```math
\log_2 \underline{Q}(T_{\mathrm{chir}}) = \log_2 3 + \frac{1}{3} \approx 1.9183 \text{ bits}, \tag{16}
```

*whence $`H(T_{P_{\mathrm{Renou}}}(u); x_{\triangle}) \ge (\log_2 3 + \frac{1}{3})\frac{P}{2}`$. Moreover, under BFGS optimization incorporating the full $`\{\chi_0, \chi_1\}^3`$ quantum block, the Christandl–Vrana–Zuiddam (CVZ) quantum functional [8] remains saturated at $`\log_2 F_{(1/3,1/3,1/3)}(T_{P_{\mathrm{Renou}}}(u)) = 2.00000`$ throughout $`u^2 \in [0.50, 0.99]`$.*

*Proof of Theorem 6(2) (Asymmetric injective weights and Strassen two-sided sandwich).*

1. **Construction of injective Strassen tight weights**: Because $`T_{\mathrm{chir}}`$ contains both $`(\uparrow,\downarrow,e_+)`$ and $`(\downarrow,\uparrow,e_-)`$, any party-symmetric weight $`w_A = w_B = w_C = w`$ would force $`w(e_+) = -(w(\uparrow)+w(\downarrow)) = w(e_-)`$ and cannot be injective. Breaking symmetry across the ordered basis $`(\uparrow, \downarrow, e_+, e_-)`$, we choose the tripartite integer assignments

```math
\begin{aligned}
\alpha(\uparrow,\downarrow,e_+,e_-) &= (0,\; 1,\; 2,\; 3), \\
\beta(\uparrow,\downarrow,e_+,e_-) &= (0,\; 3,\; 5,\; 2), \\
\gamma(\uparrow,\downarrow,e_+,e_-) &= (-6,\; -2,\; -3,\; -1).
\end{aligned}
```

Their image sets $`\{0,1,2,3\}`$, $`\{0,3,5,2\}`$, and $`\{-6,-2,-3,-1\}`$ are each injective, and checking every triple in the 6-element support $`\Phi`$ of $`T_{\mathrm{chir}}`$ verifies $`\alpha(a)+\beta(b)+\gamma(c) = 0`$:

```math
\begin{aligned}
(\uparrow,\downarrow,e_+):\; 0+3-3=0, \quad (\downarrow,e_+,\uparrow):\; 1+5-6=0, \quad (e_+,\uparrow,\downarrow):\; 2+0-2=0, \\
(\uparrow,e_-,\downarrow):\; 0+2-2=0, \quad (e_-,\downarrow,\uparrow):\; 3+3-6=0, \quad (\downarrow,\uparrow,e_-):\; 1+0-1=0.
\end{aligned}
```

Hence $`T_{\mathrm{chir}}`$ satisfies the tightness condition of Strassen [7] Theorem 5.3. For $`T_{S_3}`$ at $`u^2=1/2`$, choosing the injective weights $`\alpha(\uparrow,\downarrow,e)=(0,1,2)`$, $`\beta(\uparrow,\downarrow,e)=(0,1,2)`$, and $`\gamma(\uparrow,\downarrow,e)=(-3,-2,-1)`$ likewise yields zero sum on every permutation, giving the extraction rate $`\log_2 3`$ by the same symmetry argument below.

2. **Two-sided sandwich via upper and lower bounds**: Let $`\mathcal{P}(\Phi)`$ denote the set of all 6-dimensional probability distributions $`P`$ supported on $`\Phi`$, with tripartite marginals $`P_A, P_B, P_C`$, and let $`H(\cdot)`$ denote the binary Shannon entropy (in bits).

   - **Lower bound ([7] Theorem 5.3)**: By tightness of $`T_{\mathrm{chir}}`$, 3-AP-free hash extraction on the asymptotic polynomial slice of the corresponding type class yields

```math
\log_2 \underline{Q}(T_{\mathrm{chir}}) \ge \max_{P \in \mathcal{P}(\Phi)} \min\big(H(P_A),\; H(P_B),\; H(P_C)\big).
```

   - **Upper bound ([7] Theorem 4.1 upper support functional)**: Since the symmetric upper support functional $`\zeta^{(1/3,1/3,1/3)}`$ is a valid spectral point in the asymptotic spectrum of tensors,

```math
\log_2 \underline{Q}(T_{\mathrm{chir}}) \le \log_2 \zeta^{(1/3,1/3,1/3)}(T_{\mathrm{chir}}) \le \max_{P \in \mathcal{P}(\Phi)} \frac{H(P_A) + H(P_B) + H(P_C)}{3}.
```

   - **Unique extremal distribution**: Both the cyclic shift $`(A \to B \to C \to A)`$ and the transposition involution $`(B \leftrightarrow C,\; e_+ \leftrightarrow e_-)`$ leave $`\Phi`$ invariant, generating an $`S_3`$ group that acts transitively on the 6 triples of $`\Phi`$. By strict concavity of Shannon entropy and $`S_3`$-invariance, the unique maximizer must be the uniform distribution $`P \equiv \frac{1}{6}`$, whose marginals are all $`(\frac{1}{3},\frac{1}{3},\frac{1}{6},\frac{1}{6})`$. Thus the lower and upper bounds coincide at

```math
H\!\left(\frac{1}{3},\frac{1}{3},\frac{1}{6},\frac{1}{6}\right) = \frac{2}{3}\log_2 3 + \frac{1}{3}(\log_2 3 + 1) = \log_2 3 + \frac{1}{3}.
```

Combining [1] Lemma 2.1 (degeneration monotonicity) with Theorem 5.3 (semiperimeter law) immediately yields $`H(T_{P_{\mathrm{Renou}}}(u); x_{\triangle}) \ge (\log_2 3 + \frac{1}{3})\frac{P}{2}`$. $`\blacksquare`$

The same mechanism generalizes via $`(2k+1)`$-ary cyclic token distributions to arbitrary odd-cycle networks $`C_{2k+1}`$ as in Renou et al. [11].

---

## 4. Deeper Theoretical Comparison: Quantum Inflation vs. Asymptotic Tensor Spectra

The right panel of Figure 4 reveals a striking phenomenon: why do $`u^2 = 0.50`$ (which admits a classical 2-bit model) and $`u^2 = 0.90`$ (for which Renou et al. [11] proved no classical trilocal model of any dimension exists) attain the exact same spectral price $`2.0000`$ under the CVZ quantum functional? The following proposition isolates the algebraic mechanism, followed by structural remarks comparing the two paradigms.

**Proposition 7 ($`m=4`$ Signed Real Tensor-Network Reconstruction of $`P_{\mathrm{Renou}}(u)`$).** *Expanding the two-qubit Bell density matrix $`\rho_{\Phi^+}`$ in the 4-dimensional **real orthonormal matrix basis** $`O_0 = |0\rangle\langle 0|,\; O_1 = |1\rangle\langle 1|,\; O_2 = \frac{|0\rangle\langle 1|+|1\rangle\langle 0|}{\sqrt{2}},\; O_3 = \frac{|0\rangle\langle 1|-|1\rangle\langle 0|}{\sqrt{2}}`$ gives the exact algebraic identity $`\rho_{\Phi^+} = \frac{1}{2}\sum_{\mu=0}^3 O_\mu \otimes O_\mu`$. Note that $`O_3`$ is **real antisymmetric (anti-Hermitian, $`O_3^\dagger = -O_3`$)** rather than Hermitian; consequently, defining the local node tensors $`W_{a, \mu_k, \mu_i} = \frac{1}{2}\mathrm{Tr}[E_a(O_{\mu_k} \otimes O_{\mu_i})]`$ yields **real** signed weights $`W_{a,\mu_k,\mu_i} \in \mathbb{R}`$ specifically because Renou's measurement operators $`E_a`$ are real symmetric POVM elements (for a general complex Hermitian POVM containing $`\sigma_y`$ components, $`O_3`$ introduces purely imaginary terms; one may equivalently adopt the signed Hermitian Pauli expansion $`\rho_{\Phi^+} = \frac{1}{4}(I\otimes I + \sigma_x\otimes\sigma_x - \sigma_y\otimes\sigma_y + \sigma_z\otimes\sigma_z)`$, which preserves real signed weights for arbitrary complex POVMs). Because $`O_2, O_3`$ contain negative entries, this yields a 2-bit/edge ($`m=4`$) signed real pseudo-classical network model reproducing $`P_{\mathrm{Renou}}(u)`$ across all $`u^2 \in [0, 1]`$ (measured $`\ell_1`$ error $`1.38\times 10^{-16} \sim 3.76\times 10^{-16}`$). Because the Strassen–OpenAI spectral framework permits arbitrary invertible linear basis changes ($`\mathrm{GL}`$) over $`\mathbb{R}`$ or $`\mathbb{C}`$, it retains neither the probability nonnegativity constraint ($`P_A(a|\beta,\gamma) \ge 0`$) of classical latent-variable models nor the positive semidefinite ($`\mathrm{PSD}`$) cone of quantum theory.*

In the numerical test shown in Figure 4 (right), using hierarchical parameter embedding ($`m=2 \hookrightarrow 4 \hookrightarrow 6`$) and bidirectional homotopy search with analytic gradients, the nonnegative classical trilocal model converges at $`u^2 = 0.50`$ ($`m=4`$ error $`7.65\times 10^{-5}`$, $`m=6`$ error $`2.90\times 10^{-5}`$) and forms a smooth, monotonic ($`m=6 \le m=4 \le m=2`$) arch-shaped residual band across the interval (for $`m=4, 6`$, peaking around $`0.0245 / 0.0235`$ at $`u^2 = 0.68`$, dropping to $`\approx 0.0221 / 0.0221`$ at $`u^2 = 0.785`$, $`\approx 0.0205 / 0.0204`$ at $`u^2 = 0.82`$, $`\approx 0.0170 / 0.0170`$ at $`u^2 = 0.90`$, and approaching $`0.0020`$ at $`u^2 = 0.99`$). Two regimes must be carefully distinguished:
- **Unproven-nonlocality regime $`u^2 \in (0.50, 0.785)`$**: Theoretically, neither classical realizability nor universal nonlocality has yet been proved across this interval. Neural-network searches via LHV-Net [16] suggest that a substantial portion of this region is likely nonlocal as well, and the token-counting rigidity framework of Renou–Beigi [17] is advancing toward it. Consequently, the physical interpretation of the $`\sim 0.01\text{–}0.024`$ residual for $`m=4, 6`$ in this regime remains open—it may stem from finite alphabet capacity ($`m \le 6`$) or reflect genuine nonlocality.
- **Strictly nonlocal regime $`u^2 > u^2_{\max} \approx 0.7850`$**: Renou et al. [11] proved that no nonnegative classical trilocal model exists for any classical latent dimension $`m \to \infty`$. The nonzero residual throughout this region (contrasted with the $`\sim 10^{-16}`$ error of the $`m=4`$ signed real network) directly confirms the fundamental separation between algebraic signed rank and the nonnegative probability cone.

**Structural Remarks (Multi-Copy Paradigm and Dimension Sensitivity).** Beyond the positivity-cone obstruction established in Proposition 7, two further structural differences prevent asymptotic tensor spectra from directly serving as dimension-free C/Q nonlocality witnesses:

1. **Parallel multi-copy coding ($`G^{\otimes m}`$) vs. non-fan-out inflation**: The multi-copy limit $`\lim_{m\to\infty} \frac{1}{m}H(T^{\otimes m})`$ of OpenAI's asymptotic spectrum stacks $`m`$ copies of the network in parallel under a fixed causal topology, allowing each party to perform joint entangling linear operations across all $`m`$ received subsystems. By contrast, in Wolfe et al.'s Quantum Inflation [12], thought experiments prohibit joint cross-copy measurements and instead dismantle the original network, rewiring multiple independent copies of the sources across duplicate measurement devices at each observer: classical fan-out inflation permits copying latent variables to multiple devices (yielding inequalities violable by quantum mechanics), whereas quantum non-fan-out inflation respects the no-cloning theorem and leverages entanglement monogamy together with operator commutation $`[H^{i,j}, H^{k,l}]=0`$ to pin down dimension-free quantum feasibility boundaries.

2. **Dimension-sensitive capacity vs. dimension-free causal structure**: Asymptotic tensor spectra measure logarithmic dimensions and channel capacities (once unbounded source dimensions $`d_e \to \infty`$ are allowed, the Euclidean upper bound for any distribution degenerates to $`+\infty`$), whereas Quantum Inflation is independent of Hilbert-space dimension (or latent alphabet size) and specializes in testing nonlocality and genuine network entanglement under fixed causal topology and positivity cones.

![Schematic 2: Bifurcation of two multi-copy causal network limits and their orthogonal integration](fig4a_paradigm_bifurcation.png)

Schematic 2: Bifurcation of two multi-copy causal network limits and the orthogonal integration logic underlying the two-dimensional $`(c_{\mathrm{edge}}, V)`$ phase diagram.

![Figure 4: CVZ saturation, token chiral transition, and nonnegative classical cone vs. algebraic signed rank in the Renou family](fig4_renou_rgb4_chiral_spectrum.png)

Figure 4: Left: for the Renou distribution family $`P_{\mathrm{Renou}}(u)`$ over $`u^2 \in [0.50, 0.99]`$, the amplitude spectral price remains $`H/(P/2) \equiv 2`$, the probability CVZ quantum functional saturates at $`2.00000`$, and the token sector undergoes the chiral jump $`\log_2 3 \to \log_2 3 + 1/3`$ at $`u^2=0.5`$ (note: the red token curve plots the exact closed-form analytic values locked by Theorem 6 rather than numerical fits). Right: comparison between the 2-bit ($`m=4`$) signed real tensor network ($`\ell_1`$ error $`\sim 10^{-16}`$ everywhere) and nonnegative classical trilocal models ($`m=2,4,6`$, exhibiting $`m=6 \le m=4 \le m=2`$ monotonicity under hierarchical-embedding bidirectional homotopy optimization): the physical interpretation of the $`\sim 0.02`$ arch-shaped residual over $`u^2 \in (0.50, 0.785)`$ remains open, whereas the nonzero residual for $`u^2 > 0.785`$ confirms the divergence between algebraic signed rank and the nonnegative probability cone in light of Renou's $`m \to \infty`$ impossibility theorem.

---

## 5. High-Dimensional Geometric Extensions and Outlook

As a natural extension of this geometric framework to higher-dimensional multi-node networks, Figure 5 summarizes the regular $`(N-1)`$-simplex mean-width law $`W(\Delta^{N-1})`$, the Euclidean spectral-price envelope of $`|W_N\rangle`$ states, and entanglement distillation rate comparisons on arbitrary $`N`$-node cycle networks $`C_N`$.

![Figure 5: High-dimensional regular simplex mean-width law, |W_N> envelope, and cycle-network rate comparison](fig5_high_dim_cycle_simplex_geometry.png)

Figure 5: Left: Gaussian mean width $`W(\Delta^{N-1})`$ of the regular $`(N-1)`$-simplex ($`N=2\dots 16`$, taking values $`1.0000, 1.5000, 1.8245`$ at $`N=2,3,4`$) alongside its asymptote $`\sqrt{2\pi\ln N}`$, highlighting the plateau of the $`|W_N\rangle`$ Euclidean lower bound at $`k=5`$ ($`1.488111`$ bits). Right: comparison on $`N=3\dots 12`$ cycle networks between the Behrend sphere-hashing post-selected asymptotic catalytic SLOCC algebraic exponent ($`R \equiv 2`$, physical success probability decaying exponentially with copies) and the deterministic edge-disjoint spanning-tree LOCC packing rate ($`N/(N-1)`$, success probability $`1`$), showing the $`2(N-1)/N \to 2\times`$ ratio.

### 5.1 Key Conclusions and Open Directions

1. **Complementary architecture of geometric invariants and causal inflation**: OpenAI's (2026) Euclidean tensor geometry [1] (augmented by the rectangular matrix multiplication exponent characterization [3–6]) furnishes quantum networks with a non-convex, dimension-sensitive, and catalytically invariant system of capacity bounds (exemplified by the $`\mathcal{D}_3`$ lens and the $`C_4`$ Pythagorean boundary). Together with Wolfe–Navascués Quantum Inflation [12, 13], the two frameworks constrain the feasible region along the orthogonal axes of "channel resource capacity" and "probabilistic positivity and monogamy," forming a unified two-dimensional phase diagram.
2. **Two open mathematical problems**:
   - **Open Conjecture 1 (Interior realizability of the tripartite lens)**: Does $`\mathcal{D}_3 = \mathcal{L}`$ hold strictly, or does the interior of $`\mathcal{L}`$ contain a region unrealizable by any single normalized spectral point?
   - **Open Conjecture 2 (Positivity-preserving asymptotic spectra)**: Constructing a "positive asymptotic spectrum" restricted to completely positive trace-preserving (CPTP) maps, or embedding mean-width tests directly onto the operator correlation matrices of Navascués's Ring Inflation, promises to yield analytic Euclidean network Bell inequalities in the joint "finite edge capacity + genuine nonlocality" regime.

### 5.2 Data and Code Availability

The complete source code for all numerical verifications in this technical record—including sampling of the $`\mathcal{L}`$-dome identity, $`H=1200`$ fermionic state counting, the 6-qubit $`W_6`$ $`\mathrm{AME}(6,2)`$ construction, the $`64\times 64`$ Ring-Inflation SCS SDP, Renou homotopy fitting, and high-dimensional simplex Gaussian quadrature—is frozen in [run_experiments.py](run_experiments.py), with numerical snapshots archived in [numerical_results.json](numerical_results.json). Together with all figures (`fig0`–`fig5`, `fig4a`) and the independent [Verification Report](reviews/核查报告_Exp1与Exp4核心数学断言核验.md), these materials are publicly available at https://github.com/MoxBronstein/euclidean-tensor-spectrum-quantum-networks and are fully reproducible as documented.

---

## 6. References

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
