# Parameter-Efficient Fine-Tuning (PEFT)

[TOC]



## Res
### Related Topics
↗ [Model Tuning & Hyperparameter Optimization (HPO)](../../../../../../../🗝️%20AI%20Basics%20&%20Major%20Techniques/🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29.md)
↗ [Optimizers & Model Optimization](../../../../../../../🗝️%20AI%20Basics%20&%20Major%20Techniques/🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Optimizers%20&%20Model%20Optimization.md)
↗ [Objective & Cost & Loss Functions](../../../../../../../🗝️%20AI%20Basics%20&%20Major%20Techniques/🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)


### Learning Resources
https://huggingface.co/docs/peft/index
https://github.com/huggingface/peft


### Other Resources
https://arxiv.org/abs/2312.12148?dtid=oblgzzz000659
Parameter-Efficient Fine-Tuning Methods for Pretrained Language Models: A Critical Review and Assessment
- [Lingling Xu](https://arxiv.org/search/cs?searchtype=author&query=Xu,+L), [Haoran Xie](https://arxiv.org/search/cs?searchtype=author&query=Xie,+H), [Si-Zhao Joe Qin](https://arxiv.org/search/cs?searchtype=author&query=Qin,+S+J), [Xiaohui Tao](https://arxiv.org/search/cs?searchtype=author&query=Tao,+X), [Fu Lee Wang](https://arxiv.org/search/cs?searchtype=author&query=Wang,+F+L)

![](../../../../../../../../../../../../../Assets/Pics/Screenshot%202026-11-11%20at%2019.37.55.png)



## Intro
![](../../../../../../../../../../../../../Assets/Pics/Screenshot%202025-09-15%20at%2013.01.37.png)
<small>Zhao, W. X., Zhou, K., Li, J., Tang, T., Wang, X., Hou, Y., Min, Y., Zhang, B., Zhang, J., Dong, Z., Du, Y., Yang, C., Chen, Y., Chen, Z., Jiang, J., Ren, R., Li, Y., Tang, X., Liu, Z., … Wen, J.-R. (2025). _A Survey of Large Language Models_ (arXiv:2303.18223). arXiv. <br> <a>https://doi.org/10.48550/arXiv.2303.18223</a></small>

1. Full fine-tuning
2. Head-only
3. PEFT



## PEFT Catalog
> 🤖 GPT 6.1 Sol
> https://chatgpt.com/share/6af5dccf-eb34-83e8-99f2-eec19b356dac
> 
> 范围：2019–2026 年具有代表性的 PEFT 方法。
> 分类原则：按照参数更新机制分类；量化、多任务组合等作为横向扩展。
> 年份：优先使用论文首次公开年份，会议年份另注。
> 公式：核心数学机制或便于比较的简化结构式，并非全部训练算法的完整定义。


| 技术路线                                        | 核心思想                                      | 主要方法                                                                             |
| ------------------------------------------- | ----------------------------------------- | -------------------------------------------------------------------------------- |
| 1. Adapter-based Tuning                     | 在冻结网络中插入小型可训练模块                           | Houlsby Adapter、Pfeiffer Adapter、Parallel Adapter、Compacter、AdaptFormer、ConvPass |
| 2. Soft Prompt / Prefix Tuning              | 学习连续 Prompt Embeddings 或 Attention Prefix | Prefix-Tuning、Prompt Tuning、P-Tuning、P-Tuning v2、VPT、LLaMA-Adapter               |
| 3. Low-Rank / Structured Reparameterization | 用少量参数生成权重修正矩阵                             | LoRA、AdaLoRA、DyLoRA、DoRA、VeRA、PiSSA、KronA、LoHa、LoKr、FourierFT、RandLoRA           |
| 4. Orthogonal / Geometric Adaptation        | 用保持特定几何结构的变换更新权重                          | OFT、COFT、BOFT、HRA                                                                |
| 5. Feature Scaling / Modulation             | 学习缩放和偏移向量，调节中间特征                          | (IA)³、SSF、DiffFit                                                                |
| 6. Selective / Sparse Fine-Tuning           | 只更新原模型的指定层、参数或稀疏位置                        | BitFit、LayerNorm Tuning、Diff Pruning、Child-Tuning、SPT、SHiRA                      |
| 7. Side-Network Tuning                      | 在冻结 Backbone 外训练独立的小网络                    | Side-Tuning、Ladder Side-Tuning                                                   |
| 8. Quantization-Aware PEFT                  | 将低比特量化与少参数微调结合                            | QLoRA、LoftQ、QA-LoRA、IR-QLoRA                                                     |
| 9. Hybrid / Multi-Task / MoE PEFT           | 组合多个 Adapter、Prompt 或 LoRA，并学习组合策略        | AdapterFusion、UniPELT、AdaMix、ATTEMPT、LoraHub、X-LoRA、MixLoRA                      |


**从数学角度，如何真正理解这些路线之间的关系？**
最关键的是不要把不同的更新机制误认为完全互斥的算法类别。

假设一个预训练 Linear Layer 是：$y=W_0x+b$
其中 $W_0$ 冻结。

不同 PEFT 方法，实际上可以通过下面几个问题区分。

| 数学问题             | 对应路线               | 最典型的表达                               |
| ---------------- | ------------------ | ------------------------------------ |
| 能否额外学习一个函数？      | Adapter            | $h'=h+A_\phi(h)$                     |
| 能否通过输入条件影响模型？    | Prompt / Prefix    | $X'=[P;X]$                           |
| 能否只学习低维权重变化？     | LoRA               | $W=W_0+BA$                           |
| 能否限制权重的几何变换？     | OFT                | $W=W_0R^\top$                        |
| 能否只缩放现有 Feature？ | IA³ / SSF          | $h'=\gamma\odot h+\beta$             |
| 能否只修改部分参数？       | Selective / Sparse | $\theta=\theta_0+M\odot\Delta\theta$ |
| 能否把学习放在独立网络中？    | Side-Tuning        | $y=f_0(x)+g_\phi(x)$                 |
| 能否压缩 Base Model？ | QLoRA              | $W_0\rightarrow Q_4(W_0)$            |
| 能否组合多套适配参数？      | MoE / Fusion       | $\Delta h=\sum_i g_i(x)A_i(h)$       |


### 1. Adapter-based Tuning
> [!links]
> ↗ [Adapter Tuning](Adapter%20Tuning.md)

核心机制：在 Pretrained Model 中插入小型神经网络，保持原始 Backbone 的参数冻结。

| 方法 | 年份 | 原始论文来源 | 核心公式 | 简短解释 |
|---|---|---|---|---|
| Houlsby Adapter / Serial Adapter | 2019 | [Houlsby et al., Parameter-Efficient Transfer Learning for NLP](https://arxiv.org/abs/1902.00751) | $h'=h+W_{\mathrm{up}}\sigma(W_{\mathrm{down}}h)$ | 在 Transformer Block 内串行插入 Bottleneck Adapter，先降维、非线性变换，再升维并做 Residual Addition。 |
| Pfeiffer Adapter | 2020 | [Pfeiffer et al., MAD-X](https://aclanthology.org/2020.emnlp-main.617/) | $h'=h+W_{\mathrm{up}}\sigma(W_{\mathrm{down}}h)$ | 与 Houlsby Adapter 具有相近的 Bottleneck 结构，但采用更精简的插入位置；MAD-X 还将语言 Adapter 与任务 Adapter 模块化。 |
| Parallel Adapter | 2021（ICLR 2022） | [He et al., Towards a Unified View of Parameter-Efficient Transfer Learning](https://arxiv.org/abs/2110.04366) | $h'=h+F(h)+A_{\phi}(h)$ | 将 Adapter 与原 Transformer 子层并联，而不是串联；两条分支共同形成输出。 |
| Compacter | 2021 | [Mahabadi et al., Compacter](https://arxiv.org/abs/2106.04647) | $W=\sum_{i=1}^{n}A_i\otimes(u_iv_i^\top)$ | 用低秩矩阵与 Kronecker Product 压缩 Adapter 的权重表示，进一步减少可训练参数。 |
| AdaptFormer | 2022 | [Chen et al., AdaptFormer](https://arxiv.org/abs/2205.13535) | $h'=h+F_{\mathrm{FFN}}(h)+sA_{\phi}(h)$ | 面向 Vision Transformer，在 FFN 旁边加入轻量的并行 Adaptation Branch。 |
| ConvPass | 2022 | [Jie & Deng, Convolutional Bypasses Are Better Vision Transformer Adapters](https://arxiv.org/abs/2207.07039) | $h'=h+F(h)+\operatorname{ConvAdapter}_{\phi}(h)$ | 使用 Convolutional Bypass 作为视觉模型的 Adapter，引入卷积的局部空间归纳偏置。 |


### 2. Soft Prompt / Prefix Tuning
> [!links]
> ↗ [Prompt Tuning](Prompt%20Tuning.md)
> ↗ [Prefix Tuning](Prefix%20Tuning.md)

核心机制：不直接修改模型 Weight Matrix，而是学习可以影响模型处理过程的连续 Prompt 或 Prefix Parameters。

| 方法                               | 年份             | 原始论文来源                                                                                                          | 核心公式                                                      | 简短解释                                                                                  |
| -------------------------------- | -------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Prefix-Tuning                    | 2021           | [Li & Liang, Prefix-Tuning: Optimizing Continuous Prompts for Generation](https://arxiv.org/abs/2101.00190)     | $K'=[P_K;K],\quad V'=[P_V;V]$                             | 在 Transformer Attention 中注入可学习的连续 Prefix，使真实 Tokens 能够 Attend to 虚拟 Tokens。           |
| Prompt Tuning                    | 2021           | [Lester et al., The Power of Scale for Parameter-Efficient Prompt Tuning](https://arxiv.org/abs/2104.08691)     | $X'=[P;E(X)]$                                             | 只在输入 Embedding 层加入可学习的 Soft Prompt，冻结原模型。                                             |
| P-Tuning                         | 2021           | [Liu et al., GPT Understands, Too](https://arxiv.org/abs/2103.10385)                                            | $P=g_{\phi}(Z)$                                           | 使用 Prompt Encoder（例如 BiLSTM）生成连续 Prompt Embeddings，减轻人工设计 Prompt 的负担；原论文也研究了非冻结模型设置。  |
| P-Tuning v2 / Deep Prompt Tuning | 2021（ACL 2022） | [Liu et al., P-Tuning v2](https://arxiv.org/abs/2110.07602)                                                     | $P=\{P^{(1)},\ldots,P^{(L)}\}$                            | 将 Prompt Tuning 扩展到多个 Transformer Layers，而不只在输入层加入 Prompt，提高对 NLU 和序列标注任务的适用性。        |
| Visual Prompt Tuning (VPT)       | 2022           | [Jia et al., Visual Prompt Tuning](https://arxiv.org/abs/2203.12119)                                            | $H_0'=[P;E_{\mathrm{patch}}(X)]$                          | 在 Vision Transformer 的 Patch Embeddings 中加入可学习的 Prompt Tokens，包括 Shallow 和 Deep 两种方案。 |
| LLaMA-Adapter                    | 2023           | [Zhang et al., LLaMA-Adapter: Efficient Fine-tuning with Zero-init Attention](https://arxiv.org/abs/2303.16199) | $h'=h+g_{\phi}\operatorname{Attn}_{\mathrm{prompt}}(h,P)$ | 在高层 Transformer 中注入可学习 Prompt，并使用零初始化的 Attention Gating 控制适配信号。公式为结构示意。               |

### 3. Low-Rank / Structured Reparameterization 🤔
> [!links]
> ↗ [Low-Rank (LoRA) & Structured Reparameterization](Low-Rank%20%28LoRA%29%20&%20Structured%20Reparameterization.md)

核心思想：冻结预训练权重 $W_0$，通过低维参数或结构化参数表示模型的权重更新。

标准 LoRA：
$W=W_0+\Delta W,\qquad \Delta W=\frac{\alpha}{r}BA$

根据主要创新点，将相关方法分为四条子路线：

| 子路线 | 核心问题 | 代表方法 |
|---|---|---|
| 3.1 Parameterization & Expressivity | 如何表示 $\Delta W$？能够表达什么类型的权重更新？ | Intrinsic SAID、LoRA、KronA、VeRA、DoRA、RandLoRA、PVeRA |
| 3.2 Rank & Budget Allocation | 如何选择 Rank？如何给不同层分配参数预算？ | DyLoRA、AdaLoRA |
| 3.3 Initialization & Decomposition | 如何初始化可训练参数？如何利用预训练权重的结构？ | PiSSA |
| 3.4 Optimization & Training Efficiency | 如何改善优化、训练稳定性和内存效率？ | LoRA-FA、rsLoRA、LoRA+ |

> 注：分类依据是方法的主要创新点，并非严格互斥。例如 AdaLoRA 同时涉及 Parameterization 和 Rank Allocation，LoRA-FA 也改变了可训练参数空间。


**3.1 参数化结构与表达能力（Parameterization & Expressivity）**
研究问题：除了标准 LoRA 的 $\Delta W=BA$，还能使用什么数学结构表示权重更新？这些结构如何影响参数量、更新矩阵的 Rank 和表达能力？

| 方法 | 年份 | 原始论文来源 | 核心公式 | 主要创新点 | 简短解释 |
|---|---|---|---|---|---|
| Intrinsic SAID | 2020（ACL 2021） | [Aghajanyan et al., Intrinsic Dimensionality Explains the Effectiveness of Language Model Fine-Tuning](https://arxiv.org/abs/2012.13255) | $\theta=\theta_0+Pz,\quad z\in\mathbb R^d,\ d\ll D$ | Low-Dimensional Subspace | 将高维模型的参数更新限制在低维随机投影子空间中，为低维微调提供理论与实证依据。 |
| LoRA | 2021（ICLR 2022） | [Hu et al., LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685) | $W=W_0+\frac{\alpha}{r}BA$ | Low-Rank Factorization | 使用两个可训练的小矩阵生成低秩权重修正，满足 $\operatorname{rank}(BA)\leq r$，减少可训练参数。 |
| KronA | 2022 | [Edalati et al., KronA: Parameter Efficient Tuning with Kronecker Adapter](https://arxiv.org/abs/2212.10650) | $W=W_0+s(A\otimes B)$ | Kronecker Product | 使用 Kronecker Product 代替普通的低秩矩阵乘积，构造结构化权重更新。 |
| VeRA | 2023（ICLR 2024） | [Kopiczko et al., VeRA: Vector-based Random Matrix Adaptation](https://arxiv.org/abs/2310.11454) | $\Delta W=\operatorname{diag}(b)B_{\mathrm{rand}}\operatorname{diag}(d)A_{\mathrm{rand}}$ | Frozen Random Matrices + Trainable Vectors | 冻结并共享随机投影矩阵，仅训练缩放向量，进一步减少任务专属参数。 |
| DoRA | 2024 | [Liu et al., DoRA: Weight-Decomposed Low-Rank Adaptation](https://arxiv.org/abs/2402.09353) | $V=W_0+BA,\quad W=m\odot\frac{V}{\|V\|_{\mathrm{col}}}$ | Magnitude-Direction Decomposition | 将权重的 Magnitude 与 Direction 分离，使用 LoRA 更新 Direction，并单独学习 Magnitude。 |
| RandLoRA | 2025 | [Albert et al., RandLoRA: Full-rank Parameter-efficient Fine-tuning](https://arxiv.org/abs/2502.00987) | $\Delta W=\sum_i\Delta W_i$ | Full-Rank Update via Random Bases | 组合多个固定随机低秩基与可训练缩放参数，使整体权重更新能够具有 Full Rank，缓解标准 LoRA 的 Rank 限制。 |
| PVeRA | 2025（WACV 2026） | [Fillioux et al., PVeRA: Probabilistic Vector-Based Random Matrix Adaptation](https://arxiv.org/abs/2512.07703) | $z=\mu+\sigma\odot\epsilon,\quad\epsilon\sim\mathcal N(0,I)$ | Probabilistic Parameterization | 将 VeRA 扩展为概率式适配，通过学习参数分布而非单一确定性参数进行微调；公式展示通用重参数化采样机制。 |

**3.2 Rank 与参数预算分配（Rank & Budget Allocation）**
研究问题：标准 LoRA 需要人为指定 Rank $r$。但不同任务、不同 Transformer Layers 对适配容量的需求可能不同。能否动态选择 Rank，或将有限的参数预算分配给更重要的层？

| 方法 | 年份 | 原始论文来源 | 核心公式 | 主要创新点 | 简短解释 |
|---|---|---|---|---|---|
| DyLoRA | 2022（EACL 2023） | [Valipour et al., DyLoRA: Parameter Efficient Tuning of Pre-trained Models Using Dynamic Search-Free Low-Rank Adaptation](https://aclanthology.org/2023.eacl-main.239/) | $\Delta W_b=B_{[:,1:b]}A_{[1:b,:]}$ | Dynamic Rank | 训练时考虑多个截断 Rank，使同一个 LoRA Adapter 能够在训练后使用不同的 Rank，而不必为每个 Rank 单独训练。 |
| AdaLoRA | 2023 | [Zhang et al., AdaLoRA: Adaptive Budget Allocation for Parameter-Efficient Fine-Tuning](https://arxiv.org/abs/2303.10512) | $\Delta W=P\Lambda Q$ | Adaptive Rank Allocation | 使用类似 SVD 的参数化，并根据更新成分的重要性动态调整不同层的 Rank Budget，将参数分配给更重要的部分。 |

**3.3 初始化与预训练权重分解（Initialization & Decomposition）**
研究问题：标准 LoRA 通常随机初始化 $A$，并将 $B$ 初始化为零。能否利用预训练权重本身的数学结构，选择更有效的初始化方向，从而改善收敛速度和微调效果？

| 方法 | 年份 | 原始论文来源 | 核心公式 | 主要创新点 | 简短解释 |
|---|---|---|---|---|---|
| PiSSA | 2024 | [Meng et al., PiSSA: Principal Singular Values and Singular Vectors Adaptation](https://arxiv.org/abs/2404.02948) | $W_0=U_r\Sigma_rV_r^\top+W_{\mathrm{res}}$ | SVD-Based Initialization | 通过 SVD 提取预训练权重的 Principal Singular Components，用它们初始化可训练的低秩部分，并冻结 Residual Components，使微调从预训练权重的重要方向开始。 |

**3.4 优化、缩放与训练效率（Optimization & Training Efficiency）**
研究问题：在使用低秩参数化后，如何优化训练过程？包括减少 Activation Memory、改善高 Rank 下的训练尺度，以及为不同低秩矩阵设计合适的 Learning Rate。

| 方法      | 年份   | 原始论文来源                                                                                                                                | 核心公式                                                    | 主要创新点                       | 简短解释                                                                                    |
| ------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | --------------------------- | --------------------------------------------------------------------------------------- |
| LoRA-FA | 2023 | [Zhang et al., LoRA-FA: Memory-efficient Low-rank Adaptation for Large Language Models Fine-tuning](https://arxiv.org/abs/2308.03303) | $\Delta W=BA,\quad A\text{ fixed},\ B\text{ trainable}$ | Activation Memory Reduction | 冻结随机初始化的 Down-Projection $A$，仅训练 Up-Projection $B$，减少与 Adapter 训练相关的 Activation Memory。 |
| rsLoRA  | 2023 | [Kalajdzievski, A Rank Stabilization Scaling Factor for Fine-Tuning with LoRA](https://arxiv.org/abs/2312.03732)                      | $\Delta W=\frac{\alpha}{\sqrt r}BA$                     | Rank-Stabilized Scaling     | 将标准 LoRA 的 Scaling Factor 从 $\alpha/r$ 调整为 $\alpha/\sqrt r$，改善 Rank 增大时的更新尺度和训练表现。      |
| LoRA+   | 2024 | [Hayou et al., LoRA+: Efficient Low Rank Adaptation of Large Models](https://proceedings.mlr.press/v235/hayou24a.html)                | $\eta_B=\lambda\eta_A,\quad\lambda>1$                   | Differential Learning Rates | 保持 LoRA 的矩阵结构，但对 $A$ 和 $B$ 使用不同的 Learning Rates，改善优化效率和收敛表现。                            |
#### Other Structured Reparameterization

| 方法        | 年份                        | 原始论文来源                                                                                                                        | 核心公式                                 | 简短解释                                                                          |
| --------- | ------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ | ----------------------------------------------------------------------------- |
| LoHa      | 2021 数学来源；2023 用于 LyCORIS | [FedPara](https://arxiv.org/abs/2108.06098) / [LyCORIS](https://arxiv.org/abs/2309.14859)                                     | $\Delta W=(B_1A_1)\odot(B_2A_2)$     | 用两个低秩矩阵乘积的 Hadamard Product 生成更新。该数学形式源于 FedPara，后来用于 LyCORIS 的 LoHa Adapter。 |
| LoKr      | 2023                      | [LyCORIS: Navigating Text-To-Image Customization](https://arxiv.org/abs/2309.14859)                                           | $\Delta W=C\otimes D$                | 利用 Kronecker Product 表示权重更新，其中因子矩阵也可进一步低秩分解；是 LyCORIS 中的代表性方法。                |
| FourierFT | 2024                      | [Gao et al., Parameter-Efficient Fine-Tuning with Discrete Fourier Transform](https://proceedings.mlr.press/v235/gao24o.html) | $\Delta W=\mathcal F^{-1}(M\odot C)$ | 不直接训练整个权重修正矩阵，而是训练少量 Fourier Frequency Coefficients，再用逆变换重建更新。                |


### 4. Orthogonal / Geometry-Preserving Adaptation

核心机制：使用正交或反射变换更新权重，并保留特定的 Weight Geometry。

| 方法 | 年份 | 原始论文来源 | 核心公式 | 简短解释 |
|---|---|---|---|---|
| OFT | 2023 | [Qiu et al., Controlling Text-to-Image Diffusion by Orthogonal Finetuning](https://arxiv.org/abs/2306.07280) | $W=W_0R^\top,\quad R^\top R=I$ | 通过共享正交变换调整 Neuron Weight Directions，保留权重向量之间的长度、角度和距离。 |
| COFT | 2023 | [Qiu et al., Controlling Text-to-Image Diffusion by Orthogonal Finetuning](https://arxiv.org/abs/2306.07280) | $W=W_0R^\top,\quad R\in\mathcal C_{\epsilon}$ | 在 OFT 的正交性约束之外，增加限制变换范围的约束，提高微调稳定性；$\mathcal C_{\epsilon}$ 为约束集合的简写。 |
| BOFT | 2023（ICLR 2024） | [Liu et al., Parameter-Efficient Orthogonal Finetuning via Butterfly Factorization](https://arxiv.org/abs/2311.06243) | $R=\prod_{i=1}^{m}R_i,\quad R_i^\top R_i=I$ | 使用稀疏 Butterfly Factors 构造正交变换，比普通 OFT 的 Block-Diagonal Parameterization 具有不同的跨 Block 信息混合能力。 |
| HRA | 2024 | [Yuan et al., Householder Reflection Adaptation](https://arxiv.org/abs/2405.17484) | $H(v)=I-\frac{2vv^\top}{v^\top v},\quad R=\prod_iH(v_i)$ | 使用一系列可学习的 Householder Reflections 构造正交矩阵；从数学上建立 Orthogonal Adaptation 与 Low-Rank Adaptation 的联系。 |

### 5. Feature Scaling / Modulation

核心机制：不一定需要增加完整矩阵；只训练一些向量，就能够改变已有 Feature、Key、Value 或 FFN Activation 的尺度。

| 方法 | 年份 | 原始论文来源 | 核心公式 | 简短解释 |
|---|---|---|---|---|
| (IA)³ | 2022 | [Liu et al., Few-Shot Parameter-Efficient Fine-Tuning Is Better and Cheaper than In-Context Learning](https://arxiv.org/abs/2205.05638) | $K'=l_k\odot K,\quad V'=l_v\odot V$ | 用可训练向量缩放 Attention 的 Key、Value 和 FFN 中间激活，参数量很小。 |
| SSF | 2022 | [Lian et al., Scaling & Shifting Your Features](https://arxiv.org/abs/2210.08823) | $h'=\gamma\odot h+\beta$ | 使用 Feature-wise Scaling 和 Shifting 适配模型；适当条件下可合并进原权重用于推理。 |
| DiffFit | 2023 | [Xie et al., DiffFit: Unlocking Transferability of Large Diffusion Models](https://arxiv.org/abs/2304.06648) | $h'=s_{\phi}\odot h+b_{\phi}$ | 面向 Diffusion Models，仅训练指定 Bias 和新增的 Scaling Factors，公式为局部 Feature Modulation 的简化示意。 |


### 6. Selective / Sparse Fine-Tuning

核心机制：不是增加大型新模块，而是只让原模型的一小部分参数或权重更新位置参与训练。

| 方法 | 年份 | 原始论文来源 | 核心公式 | 简短解释 |
|---|---|---|---|---|
| Diff Pruning | 2020（ACL 2021） | [Guo et al., Parameter-Efficient Transfer Learning with Diff Pruning](https://arxiv.org/abs/2012.07463) | $\theta=\theta_0+z\odot\delta$ | 学习 Sparse Task-Specific Parameter Difference，利用可微的 $L_0$ 近似鼓励更新向量稀疏。 |
| Child-Tuning | 2021 | [Xu et al., Raise a Child in Large Language Model](https://aclanthology.org/2021.emnlp-main.749/) | $g'=M\odot\nabla_{\theta}\mathcal L$ | 根据 Mask 只让部分参数接收优化更新；重点是梯度选择，不必然直接减少所有训练内存。 |
| BitFit | 2021（ACL 2022） | [Ben Zaken et al., BitFit](https://aclanthology.org/2022.acl-short.1/) | $\theta_{\mathrm{train}}=\{b_1,\ldots,b_k\}$ | 冻结 Weight Matrices，仅更新 Bias Parameters，属于简单的 Partial Fine-Tuning。 |
| Sensitivity-Aware PEFT (SPT) | 2023 | [He et al., Sensitivity-Aware Visual Parameter-Efficient Fine-Tuning](https://openaccess.thecvf.com/content/ICCV2023/html/He_Sensitivity-Aware_Visual_Parameter-Efficient_Fine-Tuning_ICCV_2023_paper.html) | $M_i=\mathbf1[s_i\text{ belongs to Top-}k]$ | 依据参数对当前任务的 Sensitivity 选择重要位置，并分配有限的微调参数预算。 |
| LayerNorm Tuning | 2023（ICLR 2024） | [Zhao et al., Tuning LayerNorm in Attention](https://arxiv.org/abs/2312.11420) | $\operatorname{LN}_{\gamma,\beta}(h)=\gamma\odot\frac{h-\mu}{\sqrt{\sigma^2+\epsilon}}+\beta$ | 重点更新 Attention 中 LayerNorm 的可训练参数，例如 $\gamma,\beta$，而不是更新整个 Transformer。 |
| SHiRA | 2024 | [Bhardwaj et al., Sparse High Rank Adapters](https://proceedings.neurips.cc/paper_files/paper/2024/hash/18c0102cb7f1a02c14f0929089b2e576-Abstract-Conference.html) | $W=W_0+M\odot\Delta W$ | 只修改少量原始权重位置，形成 Sparse but Potentially High-Rank Update，兼顾快速切换和 Adapter 组合。 |


### 7. Side-Network Tuning

核心机制：额外训练一个轻量 Side Network，与冻结 Backbone 融合；部分方案可避免反向传播穿过整个 Backbone。

| 方法 | 年份 | 原始论文来源 | 核心公式 | 简短解释 |
|---|---|---|---|---|
| Side-Tuning | 2019（ECCV 2020） | [Zhang et al., Side-Tuning: A Baseline for Network Adaptation via Additive Side Networks](https://arxiv.org/abs/1912.13503) | $y=\alpha f_{\theta_0}(x)+(1-\alpha)g_{\phi}(x)$ | 保留预训练网络，同时训练一个独立的 Side Network，并融合两者的预测或表示。 |
| Ladder Side-Tuning (LST) | 2022 | [Sung et al., LST: Ladder Side-Tuning for Parameter and Memory Efficient Transfer Learning](https://arxiv.org/abs/2206.06522) | $s_l=G_{\phi,l}(s_{l-1},\operatorname{stopgrad}(h_l))$ | 通过 Ladder Connections 将冻结 Backbone 的中间表示送入 Side Network，减少需要反向传播穿过的网络部分。公式为结构示意。 |


### 8. Quantization-Aware PEFT

核心机制：在 PEFT 的基础上进一步压缩 Base Model，并考虑量化误差、Adapter 初始化与最终部署形式。

注意：量化是与 LoRA、Adapter 等更新机制可组合的维度，不完全是一条互斥的参数化路线。

| 方法 | 年份 | 原始论文来源 | 核心公式 | 简短解释 |
|---|---|---|---|---|
| QLoRA | 2023 | [Dettmers et al., QLoRA: Efficient Finetuning of Quantized LLMs](https://arxiv.org/abs/2305.14314) | $y=\operatorname{dequant}(Q_4(W_0))x+\frac{\alpha}{r}BAx$ | 冻结并以 4-bit 存储 Base Model，训练 LoRA Adapter；结合 NF4、Double Quantization 和 Paged Optimizers。 |
| QA-LoRA | 2023（ICLR 2024） | [Xu et al., QA-LoRA: Quantization-Aware Low-Rank Adaptation](https://arxiv.org/abs/2309.14717) | $W_{\mathrm{deploy}}=Q_b(W_0+\Delta W)$ | 结合 Group-wise Quantization 与低秩微调，使微调结果适合直接整合到量化模型中；公式为部署目标示意。 |
| LoftQ | 2023（ICLR 2024） | [Li et al., LoftQ: LoRA-Fine-Tuning-Aware Quantization](https://arxiv.org/abs/2310.08659) | $\min_{Q,A,B}\|W_0-Q-BA\|_F^2$ | 联合考虑 Base Weight Quantization 与 LoRA 初始化，降低两者组合时的初始权重近似误差。 |
| IR-QLoRA | 2024 | [Qin et al., Accurate LoRA-Finetuning Quantization via Information Retention](https://proceedings.mlr.press/v235/qin24b.html) | $\mathcal L_{\mathrm{total}}=\mathcal L_{\mathrm{task}}+\lambda\mathcal L_{\mathrm{retention}}$ | 通过 Information Calibration Quantization 与 Information Elastic Connection 减少量化和微调引起的信息损失；公式为目标思想示意，并非原论文完整损失函数。 |


### 9. Hybrid / Multi-Task / MoE PEFT

核心机制：同时利用多个 Adapter、Prompt 或 Low-Rank Experts，并训练或优化它们的组合方式。

| 方法 | 年份 | 原始论文来源 | 核心公式 | 简短解释 |
|---|---|---|---|---|
| AdapterFusion | 2020（EACL 2021） | [Pfeiffer et al., AdapterFusion: Non-Destructive Task Composition](https://arxiv.org/abs/2005.00247) | $h'=\sum_i\alpha_i(h)A_i(h)$ | 先分别训练多个 Task Adapters，再学习 Attention-based Fusion，将多任务知识组合起来。 |
| UniPELT | 2021（ACL 2022） | [Mao et al., UniPELT: A Unified Framework for Parameter-Efficient Language Model Tuning](https://arxiv.org/abs/2110.07577) | $\Delta h=g_AA(h)+g_LL(h)$ | 同时引入 Adapter、LoRA 和 Prefix-Tuning，并通过 Gating 控制不同 PEFT 分支；公式只展示部分分支。 |
| AdaMix | 2022 | [Wang et al., AdaMix: Mixture-of-Adaptations](https://arxiv.org/abs/2205.12410) | $\Delta h=A_z(h),\quad z\sim p(z)$ | 在训练中随机路由到不同 Adaptation Modules，并通过一致性训练和参数融合改善模型适配。 |
| ATTEMPT | 2022 | [Asai et al., ATTEMPT: Attentional Mixtures of Soft Prompts](https://aclanthology.org/2022.emnlp-main.446/) | $P(x)=\sum_i\alpha_i(x)P_i$ | 学习根据输入动态组合多个 Source-task Soft Prompts，以及新的 Target-task Prompt。 |
| LoraHub | 2023 | [Huang et al., LoraHub: Efficient Cross-Task Generalization via Dynamic LoRA Composition](https://arxiv.org/abs/2307.13269) | $\bar A=\sum_i c_iA_i,\quad\bar B=\sum_i c_iB_i$ | 组合预先训练的多个 LoRA，通过 Gradient-free Optimization 寻找新任务合适的组合系数。 |
| X-LoRA | 2024 | [Buehler & Buehler, X-LoRA: Mixture of Low-Rank Adapter Experts](https://arxiv.org/abs/2402.07148) | $\Delta h_{l,t}=\sum_i g_{l,t,i}(h)B_{l,i}A_{l,i}h_{l,t}$ | 使用 Token-level、Layer-wise Gating 动态组合多个已训练的 LoRA Experts。 |
| MixLoRA | 2024 | [Li et al., MixLoRA: Enhancing LLM Fine-Tuning with LoRA-based MoE](https://arxiv.org/abs/2404.15159) | $y=\sum_{i\in\operatorname{TopK}(g(x))}g_i(x)E_i(x)$ | 在冻结模型的 FFN 中构建 LoRA-based Experts，通过 Top-k Routing 实现 Sparse Mixture-of-Experts。 |



## Ref
