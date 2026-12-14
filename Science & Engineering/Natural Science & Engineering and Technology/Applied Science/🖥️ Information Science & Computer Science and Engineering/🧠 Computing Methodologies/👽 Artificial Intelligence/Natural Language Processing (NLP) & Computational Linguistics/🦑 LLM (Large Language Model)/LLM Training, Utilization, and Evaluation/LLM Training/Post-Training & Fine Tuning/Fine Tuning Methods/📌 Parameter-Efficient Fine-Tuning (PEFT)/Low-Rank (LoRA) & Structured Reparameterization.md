# Low-Rank (LoRA) & Structured Reparameterization

[TOC]



## Res
### Related Topics
↗ [Linear Map](../../../../../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧊%20Algebra/🎃%20Algebraic%20Structure%20&%20Abstract%20Algebra%20&%20Modern%20Algebra/Linear%20Algebra%20&%20Module-Like%20Algebraic%20Structure%20%28模%29/Vector%20&%20Vector%20Space%20%28Linear%20Space%29/Linear%20Map.md)
↗ [Operators on Inner Product Space](../../../../../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧊%20Algebra/🎃%20Algebraic%20Structure%20&%20Abstract%20Algebra%20&%20Modern%20Algebra/Linear%20Algebra%20&%20Module-Like%20Algebraic%20Structure%20%28模%29/Vector%20&%20Vector%20Space%20%28Linear%20Space%29/Inner%20Product%20Space/Operators%20on%20Inner%20Product%20Space.md) "SVD"


### Learning Resources


### Other Resources



## Intro
> [!quote] 🤖 GPT 6.0 Astra
> https://chatgpt.com/share/6ac339b7-0594-83ec-9040-af3fe3980e92
> 所以通常有两种部署方式：
> 
> ```
> 方式 A
> Base Model
>   +
> LoRA adapter
> 
> 优点：
> 可以动态切换 LoRA
> 
> 方式 B
> Base Model + LoRA
>         ↓
>       Merge
>         ↓
> Merged Model
> 优点：
> 推理结构更简单
> ```


### LoRA Based Fine Tuning Catalog
> 🤖 GPT 6.1 Sol
> https://chatgpt.com/share/6af5dccf-eb34-83e8-99f2-eec19b356dac

核心思想：冻结预训练权重 $W_0$，通过低维参数或结构化参数表示模型的权重更新。

标准 LoRA：
$W=W_0+\Delta W,\qquad \Delta W=\frac{\alpha}{r}BA$

根据主要创新点，将相关方法分为四条子路线：

| 子路线                                  | 核心问题                           | 代表方法                                               |
| ------------------------------------ | ------------------------------ | -------------------------------------------------- |
| 1 Parameterization & Expressivity    | 如何表示 $\Delta W$？能够表达什么类型的权重更新？ | Intrinsic SAID、LoRA、KronA、VeRA、DoRA、RandLoRA、PVeRA |
| 2 Rank & Budget Allocation           | 如何选择 Rank？如何给不同层分配参数预算？        | DyLoRA、AdaLoRA                                     |
| 3 Initialization & Decomposition     | 如何初始化可训练参数？如何利用预训练权重的结构？       | PiSSA                                              |
| 4 Optimization & Training Efficiency | 如何改善优化、训练稳定性和内存效率？             | LoRA-FA、rsLoRA、LoRA+                               |

> 注：分类依据是方法的主要创新点，并非严格互斥。例如 AdaLoRA 同时涉及 Parameterization 和 Rank Allocation，LoRA-FA 也改变了可训练参数空间。


**1 参数化结构与表达能力（Parameterization & Expressivity）**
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

**2 Rank 与参数预算分配（Rank & Budget Allocation）**
研究问题：标准 LoRA 需要人为指定 Rank $r$。但不同任务、不同 Transformer Layers 对适配容量的需求可能不同。能否动态选择 Rank，或将有限的参数预算分配给更重要的层？

| 方法 | 年份 | 原始论文来源 | 核心公式 | 主要创新点 | 简短解释 |
|---|---|---|---|---|---|
| DyLoRA | 2022（EACL 2023） | [Valipour et al., DyLoRA: Parameter Efficient Tuning of Pre-trained Models Using Dynamic Search-Free Low-Rank Adaptation](https://aclanthology.org/2023.eacl-main.239/) | $\Delta W_b=B_{[:,1:b]}A_{[1:b,:]}$ | Dynamic Rank | 训练时考虑多个截断 Rank，使同一个 LoRA Adapter 能够在训练后使用不同的 Rank，而不必为每个 Rank 单独训练。 |
| AdaLoRA | 2023 | [Zhang et al., AdaLoRA: Adaptive Budget Allocation for Parameter-Efficient Fine-Tuning](https://arxiv.org/abs/2303.10512) | $\Delta W=P\Lambda Q$ | Adaptive Rank Allocation | 使用类似 SVD 的参数化，并根据更新成分的重要性动态调整不同层的 Rank Budget，将参数分配给更重要的部分。 |

**3 初始化与预训练权重分解（Initialization & Decomposition）**
研究问题：标准 LoRA 通常随机初始化 $A$，并将 $B$ 初始化为零。能否利用预训练权重本身的数学结构，选择更有效的初始化方向，从而改善收敛速度和微调效果？

| 方法 | 年份 | 原始论文来源 | 核心公式 | 主要创新点 | 简短解释 |
|---|---|---|---|---|---|
| PiSSA | 2024 | [Meng et al., PiSSA: Principal Singular Values and Singular Vectors Adaptation](https://arxiv.org/abs/2404.02948) | $W_0=U_r\Sigma_rV_r^\top+W_{\mathrm{res}}$ | SVD-Based Initialization | 通过 SVD 提取预训练权重的 Principal Singular Components，用它们初始化可训练的低秩部分，并冻结 Residual Components，使微调从预训练权重的重要方向开始。 |

**4 优化、缩放与训练效率（Optimization & Training Efficiency）**
研究问题：在使用低秩参数化后，如何优化训练过程？包括减少 Activation Memory、改善高 Rank 下的训练尺度，以及为不同低秩矩阵设计合适的 Learning Rate。

| 方法      | 年份   | 原始论文来源                                                                                                                                | 核心公式                                                    | 主要创新点                       | 简短解释                                                                                    |
| ------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | --------------------------- | --------------------------------------------------------------------------------------- |
| LoRA-FA | 2023 | [Zhang et al., LoRA-FA: Memory-efficient Low-rank Adaptation for Large Language Models Fine-tuning](https://arxiv.org/abs/2308.03303) | $\Delta W=BA,\quad A\text{ fixed},\ B\text{ trainable}$ | Activation Memory Reduction | 冻结随机初始化的 Down-Projection $A$，仅训练 Up-Projection $B$，减少与 Adapter 训练相关的 Activation Memory。 |
| rsLoRA  | 2023 | [Kalajdzievski, A Rank Stabilization Scaling Factor for Fine-Tuning with LoRA](https://arxiv.org/abs/2312.03732)                      | $\Delta W=\frac{\alpha}{\sqrt r}BA$                     | Rank-Stabilized Scaling     | 将标准 LoRA 的 Scaling Factor 从 $\alpha/r$ 调整为 $\alpha/\sqrt r$，改善 Rank 增大时的更新尺度和训练表现。      |
| LoRA+   | 2024 | [Hayou et al., LoRA+: Efficient Low Rank Adaptation of Large Models](https://proceedings.mlr.press/v235/hayou24a.html)                | $\eta_B=\lambda\eta_A,\quad\lambda>1$                   | Differential Learning Rates | 保持 LoRA 的矩阵结构，但对 $A$ 和 $B$ 使用不同的 Learning Rates，改善优化效率和收敛表现。                            |

**Other Structured Reparameterization**

| 方法        | 年份                        | 原始论文来源                                                                                                                        | 核心公式                                 | 简短解释                                                                          |
| --------- | ------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ | ----------------------------------------------------------------------------- |
| LoHa      | 2021 数学来源；2023 用于 LyCORIS | [FedPara](https://arxiv.org/abs/2108.06098) / [LyCORIS](https://arxiv.org/abs/2309.14859)                                     | $\Delta W=(B_1A_1)\odot(B_2A_2)$     | 用两个低秩矩阵乘积的 Hadamard Product 生成更新。该数学形式源于 FedPara，后来用于 LyCORIS 的 LoHa Adapter。 |
| LoKr      | 2023                      | [LyCORIS: Navigating Text-To-Image Customization](https://arxiv.org/abs/2309.14859)                                           | $\Delta W=C\otimes D$                | 利用 Kronecker Product 表示权重更新，其中因子矩阵也可进一步低秩分解；是 LyCORIS 中的代表性方法。                |
| FourierFT | 2024                      | [Gao et al., Parameter-Efficient Fine-Tuning with Discrete Fourier Transform](https://proceedings.mlr.press/v235/gao24o.html) | $\Delta W=\mathcal F^{-1}(M\odot C)$ | 不直接训练整个权重修正矩阵，而是训练少量 Fourier Frequency Coefficients，再用逆变换重建更新。                |


**Quantization-Aware PEFT**
核心机制：在 PEFT 的基础上进一步压缩 Base Model，并考虑量化误差、Adapter 初始化与最终部署形式。
注意：量化是与 LoRA、Adapter 等更新机制可组合的维度，不完全是一条互斥的参数化路线。

| 方法 | 年份 | 原始论文来源 | 核心公式 | 简短解释 |
|---|---|---|---|---|
| QLoRA | 2023 | [Dettmers et al., QLoRA: Efficient Finetuning of Quantized LLMs](https://arxiv.org/abs/2305.14314) | $y=\operatorname{dequant}(Q_4(W_0))x+\frac{\alpha}{r}BAx$ | 冻结并以 4-bit 存储 Base Model，训练 LoRA Adapter；结合 NF4、Double Quantization 和 Paged Optimizers。 |
| QA-LoRA | 2023（ICLR 2024） | [Xu et al., QA-LoRA: Quantization-Aware Low-Rank Adaptation](https://arxiv.org/abs/2309.14717) | $W_{\mathrm{deploy}}=Q_b(W_0+\Delta W)$ | 结合 Group-wise Quantization 与低秩微调，使微调结果适合直接整合到量化模型中；公式为部署目标示意。 |
| LoftQ | 2023（ICLR 2024） | [Li et al., LoftQ: LoRA-Fine-Tuning-Aware Quantization](https://arxiv.org/abs/2310.08659) | $\min_{Q,A,B}\|W_0-Q-BA\|_F^2$ | 联合考虑 Base Weight Quantization 与 LoRA 初始化，降低两者组合时的初始权重近似误差。 |
| IR-QLoRA | 2024 | [Qin et al., Accurate LoRA-Finetuning Quantization via Information Retention](https://proceedings.mlr.press/v235/qin24b.html) | $\mathcal L_{\mathrm{total}}=\mathcal L_{\mathrm{task}}+\lambda\mathcal L_{\mathrm{retention}}$ | 通过 Information Calibration Quantization 与 Information Elastic Connection 减少量化和微调引起的信息损失；公式为目标思想示意，并非原论文完整损失函数。 |


### Original LoRA
https://arxiv.org/abs/2106.09685
LoRA: Low-Rank Adaptation of Large Language Models
- [Edward J. Hu](https://arxiv.org/search/cs?searchtype=author&query=Hu,+E+J), [Yelong Shen](https://arxiv.org/search/cs?searchtype=author&query=Shen,+Y), [Phillip Wallis](https://arxiv.org/search/cs?searchtype=author&query=Wallis,+P), [Zeyuan Allen-Zhu](https://arxiv.org/search/cs?searchtype=author&query=Allen-Zhu,+Z), [Yuanzhi Li](https://arxiv.org/search/cs?searchtype=author&query=Li,+Y), [Shean Wang](https://arxiv.org/search/cs?searchtype=author&query=Wang,+S), [Lu Wang](https://arxiv.org/search/cs?searchtype=author&query=Wang,+L), [Weizhu Chen](https://arxiv.org/search/cs?searchtype=author&query=Chen,+W)

> An important paradigm of natural language processing consists of large-scale pre-training on general domain data and adaptation to particular tasks or domains. As we pre-train larger models, full fine-tuning, which retrains all model parameters, becomes less feasible. Using GPT-3 175B as an example -- deploying independent instances of fine-tuned models, each with 175B parameters, is prohibitively expensive. We propose Low-Rank Adaptation, or LoRA, which freezes the pre-trained model weights and injects trainable rank decomposition matrices into each layer of the Transformer architecture, greatly reducing the number of trainable parameters for downstream tasks. Compared to GPT-3 175B fine-tuned with Adam, LoRA can reduce the number of trainable parameters by 10,000 times and the GPU memory requirement by 3 times. LoRA performs on-par or better than fine-tuning in model quality on RoBERTa, DeBERTa, GPT-2, and GPT-3, despite having fewer trainable parameters, a higher training throughput, and, unlike adapters, no additional inference latency. We also provide an empirical investigation into rank-deficiency in language model adaptation, which sheds light on the efficacy of LoRA. We release a package that facilitates the integration of LoRA with PyTorch models and provide our implementations and model checkpoints for RoBERTa, DeBERTa, and GPT-2 at [this https URL](https://github.com/microsoft/LoRA).

> 🤖 GPT 6.1 Sol
> https://chatgpt.com/share/6af5dccf-eb34-83e8-99f2-eec19b356dac



## QLoRA
> [!links]
> 🚧 https://github.com/artidoro/qlora?tab=readme-ov-file
> 📄 https://arxiv.org/abs/2305.14314 (paper)
> 🤗 https://huggingface.co/timdettmers (Adapter Weights)
> 🚗 https://huggingface.co/timdettmers (demo)

"QLoRA: Efficient Finetuning of Quantized LLMs", an effort to democratize access to LLM research.

QLoRA uses [bitsandbytes](https://github.com/TimDettmers/bitsandbytes) for quantization and is integrated with Hugging Face's [PEFT](https://github.com/huggingface/peft) and [transformers](https://github.com/huggingface/transformers/) libraries. QLoRA was developed by members of the [University of Washington's UW NLP group](https://twitter.com/uwnlp?s=20).

 >[!quote] 🤖 GPT 6.0 Astra
 >https://chatgpt.com/share/6ac339b7-0594-83ec-9040-af3fe3980e92
 >
 >QLoRA 可以简单理解成：
 >$\text{QLoRA} = \text{Quantization} + \text{LoRA}$
 >
 >普通 LoRA:
 >```
 >Base Model
 >FP16 / BF16
 >+
 >LoRA
 >FP16/BF16
 >```
 >
 >QLoRA：
 >```
 >Base Model
 >4-bit quantized
 >冻结
 >+
 >LoRA
 >BF16 / FP16
 >训练
 >```
 >
 >所以一个 7B 模型：
 >FP16 权重大约需要：
 >$7B \times 2 bytes \approx 14GB$
 >
 >如果量化到 4-bit，理论权重大小大约：
 >$7B \times 0.5 bytes \approx 3.5GB$
 >
 >再加上量化元数据、激活值等，实际会更多一些。
 >这也是为什么很多人可以在消费级 GPU 上微调 7B、14B，甚至更大的模型。



## Ref
