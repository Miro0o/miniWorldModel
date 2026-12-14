# Attention & Efficient Operator Implementation

[TOC]



## Res
### Related Topics
↗ [DeepSeek](../../../../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/🪜%20LLM%20Foundation%20Models%20List%20&%20Evaluation%20and%20Benchmarks%20&%20Leaderboard/Main%20Stream%20General%20Models/DeepSeek.md)
↗ [Alibaba Qwen](../../../../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/🪜%20LLM%20Foundation%20Models%20List%20&%20Evaluation%20and%20Benchmarks%20&%20Leaderboard/Main%20Stream%20General%20Models/Alibaba%20Qwen/Alibaba%20Qwen.md)
↗ [Moonshot Kimi](../../../../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/🪜%20LLM%20Foundation%20Models%20List%20&%20Evaluation%20and%20Benchmarks%20&%20Leaderboard/Main%20Stream%20General%20Models/Moonshot%20Kimi.md)
↗ [Zhipu GLM](../../../../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/🪜%20LLM%20Foundation%20Models%20List%20&%20Evaluation%20and%20Benchmarks%20&%20Leaderboard/Main%20Stream%20General%20Models/Zhipu%20GLM.md)
↗ [MiniMax](../../../../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/🪜%20LLM%20Foundation%20Models%20List%20&%20Evaluation%20and%20Benchmarks%20&%20Leaderboard/Main%20Stream%20General%20Models/MiniMax.md)
↗ [StepFun](../../../../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/🪜%20LLM%20Foundation%20Models%20List%20&%20Evaluation%20and%20Benchmarks%20&%20Leaderboard/Other%20Models/StepFun.md)

↗ [LLM Infrastructure (Deployment & Inference)](../../../../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/LLM%20Infrastructure%20%28Deployment%20&%20Inference%29/LLM%20Infrastructure%20%28Deployment%20&%20Inference%29.md)
↗ [Machine Learning Compilation (MLC) & Operator Dev](../../../../../../../../🔑%20CS%20Core/👩‍💻%20Computer%20Languages%20&%20Programming%20Methodology/🧞‍♂️%20Programming%20Language%20Processing%20&%20Program%20Execution/🚮%20Program%20Transformation%20&%20Compilation%20Theory%20%28Compile-time%29/Machine%20Learning%20Compilation%20%28MLC%29%20&%20Operator%20Dev.md)


### Learning Resources
https://youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi&si=AUDMGwyz7-yL33Xd
Neural networks | 3Blue1Brown
- [Transformers, the tech behind LLMs | Deep Learning Chapter 5](https://youtu.be/wjZofJX0v4M?si=cLC36CWJiJPKQJgT)
	- 【【官方双语】GPT是什么？直观解释Transformer | 深度学习第5章-哔哩哔哩】 https://b23.tv/rcO76mO
- [Attention in transformers, step-by-step | Deep Learning Chapter 6](https://youtu.be/eMlx5fFNoYc?si=UqpVj1vDxOtWAnlc)
	- 【【官方双语】直观解释注意力机制，Transformer的核心 | 【深度学习第6章】-哔哩哔哩】 https://b23.tv/f0udg4P
- [How might LLMs store facts | Deep Learning Chapter 7](https://youtu.be/9-Jl0dxWQs8?si=jJPuNPfLV6AtWNJa)

#### Papers
https://attention-survey.github.io/
A Survey of Efficient Attention Methods:   Hardware-efficient, Sparse, Compact, and Linear Attention
- [Jintao Zhang](https://jt-zhang.github.io/)1, [Rundong Su](https://attention-survey.github.io/#)\*1, [Chunyu Liu](https://attention-survey.github.io/#)\*1, [Jia Wei](https://attention-survey.github.io/#)\*1, [Ziteng Wang](https://attention-survey.github.io/#)*1, [Haoxu Wang](https://attention-survey.github.io/#)\*1, [Pengle Zhang](https://attention-survey.github.io/#)1, [Huiqiang Jiang](https://attention-survey.github.io/#)1, [Haofeng Huang](https://attention-survey.github.io/#)1, [Chendong Xiang](https://attention-survey.github.io/#)1, [Haocheng Xi](https://haochengxi.github.io/)2, [Shuo Yang](https://andy-yang-1.github.io/)2, [Xingyang Li](https://attention-survey.github.io/#)3, [Yuezhou Hu](https://attention-survey.github.io/#)2, [Tianyu Fu](https://github.com/fuvty)1, [Tianchen Zhao](https://attention-survey.github.io/#)1, [Yicheng Zhang](https://attention-survey.github.io/#)1, [Boqun Cao](https://attention-survey.github.io/#)1, [Youhe Jiang](https://attention-survey.github.io/#)1, [Chang Chen](https://attention-survey.github.io/#)1, [Kai Jiang](https://attention-survey.github.io/#)1, [Huayu Chen](https://attention-survey.github.io/#)1, [Min Zhao](https://attention-survey.github.io/#)1, [Xiaoming Xu](https://attention-survey.github.io/#)1, [Yi Wu](https://attention-survey.github.io/#)4, [Fan Bao](https://attention-survey.github.io/#)4, [Jun Zhu](https://ml.cs.tsinghua.edu.cn/~jun/)1, [Jianfei Chen](https://ml.cs.tsinghua.edu.cn/~jianfei/)1
- 1 Tsinghua University 2 UC Berkeley 3 MIT 4 ShengShu  | \*Co-second authorship

Sparse Attention Mechanism
Blockwise Attention
Linformer
Reformer
Ring Attention
Longformer
Adaptive Sparse Span
Mamba


https://arxiv.org/abs/2507.19595
Efficient Attention Mechanisms for Large Language Models: A Survey (2026.Feb)
[Yutao Sun](https://arxiv.org/search/cs?searchtype=author&query=Sun,+Y), [Zhenyu Li](https://arxiv.org/search/cs?searchtype=author&query=Li,+Z), [Yike Zhang](https://arxiv.org/search/cs?searchtype=author&query=Zhang,+Y), [Tengyu Pan](https://arxiv.org/search/cs?searchtype=author&query=Pan,+T), [Bowen Dong](https://arxiv.org/search/cs?searchtype=author&query=Dong,+B), [Yuyi Guo](https://arxiv.org/search/cs?searchtype=author&query=Guo,+Y), [Jianyong Wang](https://arxiv.org/search/cs?searchtype=author&query=Wang,+J)


https://arxiv.org/abs/2603.15031
Attention Residuals
- [Kimi Team](https://arxiv.org/search/cs?searchtype=author&query=Kimi+Team): [Guangyu Chen](https://arxiv.org/search/cs?searchtype=author&query=Chen,+G), [Yu Zhang](https://arxiv.org/search/cs?searchtype=author&query=Zhang,+Y), [Jianlin Su](https://arxiv.org/search/cs?searchtype=author&query=Su,+J), [Weixin Xu](https://arxiv.org/search/cs?searchtype=author&query=Xu,+W), [Siyuan Pan](https://arxiv.org/search/cs?searchtype=author&query=Pan,+S), [Yaoyu Wang](https://arxiv.org/search/cs?searchtype=author&query=Wang,+Y), [Yucheng Wang](https://arxiv.org/search/cs?searchtype=author&query=Wang,+Y), [Guanduo Chen](https://arxiv.org/search/cs?searchtype=author&query=Chen,+G), [Bohong Yin](https://arxiv.org/search/cs?searchtype=author&query=Yin,+B), [Yutian Chen](https://arxiv.org/search/cs?searchtype=author&query=Chen,+Y), [Junjie Yan](https://arxiv.org/search/cs?searchtype=author&query=Yan,+J), [Ming Wei](https://arxiv.org/search/cs?searchtype=author&query=Wei,+M), [Y. Zhang](https://arxiv.org/search/cs?searchtype=author&query=Zhang,+Y), [Fanqing Meng](https://arxiv.org/search/cs?searchtype=author&query=Meng,+F), [Chao Hong](https://arxiv.org/search/cs?searchtype=author&query=Hong,+C), [Xiaotong Xie](https://arxiv.org/search/cs?searchtype=author&query=Xie,+X), [Shaowei Liu](https://arxiv.org/search/cs?searchtype=author&query=Liu,+S), [Enzhe Lu](https://arxiv.org/search/cs?searchtype=author&query=Lu,+E), [Yunpeng Tai](https://arxiv.org/search/cs?searchtype=author&query=Tai,+Y), [Yanru Chen](https://arxiv.org/search/cs?searchtype=author&query=Chen,+Y), [Xin Men](https://arxiv.org/search/cs?searchtype=author&query=Men,+X), [Haiqing Guo](https://arxiv.org/search/cs?searchtype=author&query=Guo,+H), [Y. Charles](https://arxiv.org/search/cs?searchtype=author&query=Charles,+Y), [Haoyu Lu](https://arxiv.org/search/cs?searchtype=author&query=Lu,+H), [Lin Sui](https://arxiv.org/search/cs?searchtype=author&query=Sui,+L), [Jinguo Zhu](https://arxiv.org/search/cs?searchtype=author&query=Zhu,+J), [Zaida Zhou](https://arxiv.org/search/cs?searchtype=author&query=Zhou,+Z), [Weiran He](https://arxiv.org/search/cs?searchtype=author&query=He,+W), [Weixiao Huang](https://arxiv.org/search/cs?searchtype=author&query=Huang,+W), [Xinran Xu](https://arxiv.org/search/cs?searchtype=author&query=Xu,+X), [Yuzhi Wang](https://arxiv.org/search/cs?searchtype=author&query=Wang,+Y), [Guokun Lai](https://arxiv.org/search/cs?searchtype=author&query=Lai,+G), [Yulun Du](https://arxiv.org/search/cs?searchtype=author&query=Du,+Y), [Yuxin Wu](https://arxiv.org/search/cs?searchtype=author&query=Wu,+Y), [Zhilin Yang](https://arxiv.org/search/cs?searchtype=author&query=Yang,+Z), [Xinyu Zhou](https://arxiv.org/search/cs?searchtype=author&query=Zhou,+X)


### Other Resources
🎬 https://youtu.be/4Bdc55j80l8?si=RlQTHWKJEfuNsqe7
Illustrated Guide to Transformers Neural Network: A step by step explanation
The AI Hacker

🎬 https://youtu.be/KJtZARuO3JY?si=wiF4ZkEs_b1qC8y_
Visualizing transformers and attention | Talk for TNG Big Tech Day '24
[Grant Sanderson](https://www.youtube.com/@GrantSanderson)

🎬 https://youtu.be/bQ5BoolX9Ag?si=rLHV7OLFC8IUyk3F
Decoder-Only Transformers, ChatGPTs specific Transformer, Clearly Explained!!!
🎬 https://youtu.be/zxQyTK8quyY?si=vvSM36i8tdvo_6z_
Transformer Neural Networks, ChatGPT's foundation, Clearly Explained!!!

👍 https://magazine.sebastianraschka.com/p/visual-attention-variants
A Visual Guide to Attention Variants in Modern LLMs
From MHA and GQA to MLA, sparse attention, and hybrid architectures

https://github.com/Purshow/Purshow_Notes/blob/main/Beyond_Residual/EN/Beyond_Residual_EN.md
Overview of Attention Architectures and Parameters:

| Model                 | Attention Mechanism                                                                                                                                                                             | Heads / KV Representation                                                                                                         | Head Dim                                                                                                                                                 | Layer Pattern                                                                                                                                                                                                   |
| :-------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Kimi K3**           | Kimi Delta Attention + Gated MLA full attention                                                                                                                                                 | KDA: 96 heads; MLA: 96 Q heads, KV latent rank=512, Q latent rank=1536                                                            | KDA: 128; MLA: QK=128 + 64, but both are NoPE; this likely retains the MLA design for infrastructure compatibility, V=128                                | 93 layers: 69 KDA + 24 Gated MLA; broadly 3 KDA : 1 MLA, with an additional Gated MLA in the final layer.                                                                                                       |
| **Qwen3.8-2.4T-A95B** | Gated DeltaNet linear attention + Gated Full Attention                                                                                                                                          | DeltaNet: 16 QK heads / 128 V heads; Full: 64 Q / 4 KV                                                                            | DeltaNet: 128; Full: 256, including 64 RoPE dimensions                                                                                                   | 92 layers: 23 × (3 DeltaNet + 1 Full).                                                                                                                                                                          |
| **DeepSeek-V4-Pro**   | CSA + HCA; Shared K=V MQA. CSA: 4× overlapping learned KV compression + Lightning Indexer top-1024; HCA: 128× non-overlapping compression + dense attention; both include local SWA             | 128 Q heads; 1 shared K=V representation; Q latent rank=1536; Indexer=64 heads, top-k=1024; grouped output: 16 groups / rank=1024 | 512 = 448 NoPE + 64 RoPE; Indexer=128                                                                                                                    | 61 layers: the first 2 are HCA, followed by alternating CSA/HCA, for a total of 31 HCA + 30 CSA; every layer additionally uses a local branch with window=128; there is also 1 MTP layer using SWA only         |
| **GLM-5.3**           | Inherits DSA on MLA from the GLM-5.2 base and uses IndexShare                                                                                                                                   | 64 Q heads; KV latent rank=512; Q latent rank=2048; Indexer: 32 heads; Sparse top-k=2048                                          | QK=192 NoPE + 64 RoPE; V=256; Indexer=128                                                                                                                | 78 layers, all DSA/MLA; the first three layers each run their own Indexer, after which the pattern is essentially 1 Full Indexer + 3 Shared, and the final 3 layers reuse the same top-k indices.               |
| **MAI-Thinking-1**    | GQA; Sliding Window + Full Attention                                                                                                                                                            | 80 Q / 8 KV                                                                                                                       | 128                                                                                                                                                      | 78 layers: 5 Local + 1 Global, i.e., 65 Local + 13 Global; Local window=512. Local uses RoPE, while Global is entirely NoPE.                                                                                    |
| **TML Inkling**       | GQA; Sliding Window + Full Attention                                                                                                                                                            | Global: 64 Q / 8 KV; Local: 64 Q / 16 KV                                                                                          | 128; Relative-position dim=16 (we will discuss the position story later), QK logits scale uses 1/d (fascinating)                                         | 66 layers = 11 × (5 Local + 1 Global), 55 Local + 11 Global; window=512; every layer uses kernel=4 Conv after the K/V projections and at the outputs of the Attention/MLP residual branches                     |
| **MiMo-V2.5-Pro**     | GQA; Sliding Window + Full Attention                                                                                                                                                            | 128 Q / 8 KV                                                                                                                      | QK=192; V=128; Q/K use Partial RoPE: 64-d RoPE + 128-d NoPE; V is multiplied by a fixed 0.612 (likely from (\approx \sqrt{\frac{6144}{128 \times 128}})) | 70 layers: 60 SWA + 10 Full, i.e., 6 Local : 1 Full; window=128; SWA additionally introduces a per-head attention-sink bias, allowing attention to assign useless probability mass to this bias and discard it. |
| **MiniMax-M3**        | MSA: blockwise sparse attention on GQA; each GQA group performs block retrieval independently                                                                                                   | 64 Q / 4 KV; Indexer: 4 Q heads, shared Index K                                                                                   | Attention=128 = 64 RoPE + 64 NoPE; Indexer=128                                                                                                           | 60 layers: the first 3 layers use Full GQA, and the remaining 57 use MSA. Each query group selects the top 16 blocks of 128 tokens each, i.e., about 2,048 tokens, with the local block forcibly included.      |
| **LongCat-2.0**       | LSA on MLA: first, fixed selection of (16 sink + 1,024 local window); blocks are first coarsely filtered, then tokens are selected within candidate blocks; two adjacent layers share one Index | 64 Q heads; KV latent rank=512; Q latent rank=1536; Indexer: 32 heads; top-k=2048                                                 | QK=128 NoPE + 64 RoPE; V=128; Indexer=128                                                                                                                | 38 layers; every two adjacent layers share an index.                                                                                                                                                            |
| **Hy3**               | GQA                                                                                                                                                                                             | 64 Q / 8 KV                                                                                                                       | 128                                                                                                                                                      | 80 GQA layers                                                                                                                                                                                                   |
| **DeepSeek-V3**       | MLA                                                                                                                                                                                             | 128 Q heads; KV latent rank=512; Q latent rank=1536                                                                               | QK=128 NoPE + 64 RoPE; V=128                                                                                                                             | 61 MLA layers                                                                                                                                                                                                   |
| **Gemma 4**           | GQA; Local/Global Hybrid; all Global layers use p-RoPE; the Global layers of the 12B/26B/31B models use K=V; E2B/E4B use cross-layer KV sharing                                                 | E2B: 8Q/1KV; E4B: 8Q/2KV; 12B: 16Q, Local 8KV / Global 1KV; 26B-A4B: 16Q, Local 8 / Global 2; 31B: 32Q, Local 16 / Global 4       | Local=256, full-dimensional RoPE; Global=512, including 128 RoPE + 384 NoPE                                                                              | E2B: 35 layers, 4L:1G, window=512; E4B: 42 layers, 5:1, window=512; 12B: 48 layers, 26B: 30 layers, and 31B: 60 layers, all 5:1 with window=1024; the final layer is Global in every model                      |
Beyond Residual Connection:

| Type        | Simplified Structure                                                                                               | Core Idea                                                                                                                     | Dynamics / Constraints                                                          | Representative Models                     |
| :---------- | :----------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------ | :---------------------------------------- |
| **PreNorm** | $x′=x+F(Norm(x))$                                                                                                  | One residual stream; a fixed identity shortcut accumulates layer outputs                                                      | Fixed identity; no learned residual mixing                                      | Most models other than those listed below |
| **HC**      | $\begin{aligned}R'&=H_{\mathrm{res}}\cdot R\&\quad+H_{\mathrm{post}}\cdot F(H_{\mathrm{pre}}\cdot R)\end{aligned}$ | Expands one residual stream into several; learns Read, Write, and residual mixing                                             | Hres is learned and data-dependent; flexible, but deep training can be unstable | HC                                        |
| **mHC**     | $H'_{\mathrm{res}}=\operatorname{Sinkhorn\text{-}Knopp}(H_{\mathrm{res}})$                                         | Constrains HC residual mixing to keep multiple residual streams stable in deep networks                                       | **Doubly stochastic matrices address HC's instability at depth**                | DeepSeek-V4-Pro, DeepSeek-V4.1-Flash      |
| **iHC**     | $H_{\mathrm{res}}=I$                                                                                               | **Replaces mHC's doubly stochastic matrix with the identity**, retaining Read / Write across multiple residual streams        | Hres=I; fixed identity residual mixing                                          | HY4-Preview                               |
| **GR**      | $H_{\mathrm{res}}=I + \text{channel-level Read}$                                                                   | **Channel-level Read**; gates dynamically control what a sublayer reads from the residual stream                              | Hres=I; **element-wise, data-dependent read gates**                             | Qwen3.8-Flash-Next                        |
| **AttnRes** | $h_l=\Sigma_i\alpha_{i\to l}\cdot v_i, \alpha=softmax(q_l \cdot k_i)$                                              | Replaces fixed residual accumulation with attention over earlier layers / blocks, selecting information for the current layer | Softmax weighting along depth; K3 uses Block AttnRes to reduce overhead         | Kimi K3                                   |
| **xHC**     |                                                                                                                    |                                                                                                                               |                                                                                 |                                           |
| **VWN**     |                                                                                                                    |                                                                                                                               |                                                                                 |                                           |



## Intro
> [!links]
> ↗ [LLM Infrastructure (Deployment & Inference)](../../../../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/LLM%20Infrastructure%20%28Deployment%20&%20Inference%29/LLM%20Infrastructure%20%28Deployment%20&%20Inference%29.md) "LLM Serving"
> ↗ [Machine Learning Compilation (MLC) & Operator Dev](../../../../../../../../🔑%20CS%20Core/👩‍💻%20Computer%20Languages%20&%20Programming%20Methodology/🧞‍♂️%20Programming%20Language%20Processing%20&%20Program%20Execution/🚮%20Program%20Transformation%20&%20Compilation%20Theory%20%28Compile-time%29/Machine%20Learning%20Compilation%20%28MLC%29%20&%20Operator%20Dev.md) "LLM Inference Workload"

> [!Abstract]
> ![|500](../../../../../../../../../../../../Assets/Pics/Pasted%20image%2020250920191324.png)
> <small>The Transformer - model architecture. <br> Vaswani, Ashish, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, and Illia Polosukhin. "Attention is all you need." Advances in neural information processing systems 30 (2017).</small>
> ---
> 
> ![](../../../../../../../../../../../../Assets/Pics/Pasted%20image%2020260404215455.png)
> <small><a>https://sebastianraschka.com/llm-architecture-gallery/</a></small>
> ---


> 🔗 https://en.wikipedia.org/wiki/Attention_(machine_learning)#Dot-product_attention
> 🔗 https://en.wikipedia.org/wiki/Transformer_(deep_learning)#Scaled_dot-product_attention

In [machine learning](https://en.wikipedia.org/wiki/Machine_learning "Machine learning"), **attention** is a method that determines the importance of each component in a sequence relative to the other components in that sequence. In [natural language processing](https://en.wikipedia.org/wiki/Natural_language_processing "Natural language processing"), importance is represented by "soft" weights assigned to each word in a sentence. More generally, attention encodes [vectors](https://en.wikipedia.org/wiki/Vector_\(mathematics_and_physics\) "Vector (mathematics and physics)") called [token](https://en.wikipedia.org/wiki/Lexical_token "Lexical token") [embeddings](https://en.wikipedia.org/wiki/Word_embedding "Word embedding") across a fixed-width [sequence](https://en.wikipedia.org/wiki/Context_window "Context window") that can range from tens to millions of tokens in size.

Unlike "hard" weights, which are computed during the backwards training pass, "soft" weights exist only in the forward pass and therefore change with every step of the input. Earlier designs implemented the attention mechanism in a serial [recurrent neural network](https://en.wikipedia.org/wiki/Recurrent_neural_network "Recurrent neural network") (RNN) language translation system, but a more recent design, namely the [transformer](https://en.wikipedia.org/wiki/Transformer_\(machine_learning_model\) "Transformer (machine learning model)"), removed the slower sequential RNN and relied more heavily on the faster parallel attention scheme.

Inspired by ideas about [attention in humans](https://en.wikipedia.org/wiki/Attention "Attention"), the attention mechanism was developed to address the weaknesses of using information from the [hidden layers](https://en.wikipedia.org/wiki/Hidden_layer "Hidden layer") of recurrent neural networks. Recurrent neural networks favor more recent information contained in words at the end of a sentence, while information earlier in the sentence tends to be [attenuated](https://en.wikipedia.org/wiki/Vanishing_gradient_problem "Vanishing gradient problem"). Attention allows a token equal access to any part of a sentence directly, rather than only through the previous state.

|             |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1950s–1960s | Psychology and biology of attention. [Cocktail party effect](https://en.wikipedia.org/wiki/Cocktail_party_effect "Cocktail party effect")[1](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-Cherry_1953-1) — focusing on content by filtering out background noise. [Filter model of attention](https://en.wikipedia.org/wiki/Broadbent%27s_filter_model_of_attention "Broadbent's filter model of attention"),[2](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-Broadbent-2) [partial report paradigm](https://en.wikipedia.org/wiki/Iconic_memory#Sperling's_partial_report_procedure "Iconic memory"), and [saccade control](https://en.wikipedia.org/wiki/Saccade "Saccade").[3](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-Kowler1995-3)                                                                                                                                                                                                                                                                                                                     |
| 1980s       | Sigma-pi units,[4](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-PDP-4) higher-order neural networks.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| 1990s       | _Fast weight controllers_ and dynamic links between neurons, anticipating key-value mechanisms in attention.[5](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-transform1992-5)[6](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-malsburg1981-6)[7](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-feldman1982-7)[8](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-hinton1987-8)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 1998        | The [bilateral filter](https://en.wikipedia.org/wiki/Bilateral_filter "Bilateral filter") was introduced in image processing. It uses pairwise affinity matrices to propagate relevance across elements.[9](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-tomasi1998-9)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| 2005        | Non-local means extended affinity-based filtering in image denoising, using Gaussian similarity kernels as fixed attention-like weights.[10](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-buades20052-10)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| 2014        | [seq2seq](https://en.wikipedia.org/wiki/Seq2seq "Seq2seq") with RNN + Attention.[11](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-bahdanau-11) Attention was introduced to enhance RNN encoder-decoder translation, particularly for long sentences. See Overview section.<br><br>Attentional Neural Networks introduced a learned feature selection mechanism using top-down cognitive modulation, showing how attention weights can highlight relevant inputs.[12](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-wang2014-12)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 2015        | Attention was extended to vision for image captioning tasks.[13](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-xu2015-13)[14](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-vinyals2015-14)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| 2016        | Self-attention was integrated into RNN-based models to capture intra-sequence dependencies.[15](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-cheng2016-15)[16](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-paulus2017-16)<br><br>Self-attention was explored in decomposable attention models for natural language inference[17](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-parikh2016-17) and structured self-attentive sentence embeddings.[18](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-lin2017-18)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 2017        | The [Transformer](https://en.wikipedia.org/wiki/Transformer_\(machine_learning_model\) "Transformer (machine learning model)") architecture introduced in the research paper [Attention is All You Need](https://en.wikipedia.org/wiki/Attention_Is_All_You_Need "Attention Is All You Need")[19](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-allyouneed-19) formalized scaled dot-product self-attention: $$A={\text{softmax}}\left({\frac {QK^{T}}{\sqrt {d_{k}}}}\right)V$$<br>Relation networks[20](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-santoro2017-20) and set Transformers[21](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-lee2019-21) applied attention to unordered sets and relational reasoning, generalizing pairwise interaction models.                                                                                                                                                                                                                                                                                                  |
| 2018        | Non-local neural networks[22](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-wang2018-22) extended attention to computer vision by capturing long-range dependencies in space and time. Graph attention networks[23](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-velickovic2018-23) applied attention mechanisms to graph-structured data.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| 2019–2020   | Efficient Transformers, including Reformer,[24](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-reformer2020-24) Linformer,[25](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-linformer2020-25) and Performer,[26](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-performer2020-26) introduced scalable approximations of attention for long sequences.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 2019+       | [Hopfield networks](https://en.wikipedia.org/wiki/Hopfield_network "Hopfield network") were reinterpreted as associative memory-based attention systems,[27](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-ramsauer2021-27) and [vision transformers](https://en.wikipedia.org/wiki/Vision_transformer "Vision transformer") (ViTs) achieved competitive results in image classification.[28](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-dosovitskiy2021-28)<br><br>Transformers were adopted across scientific domains, including [AlphaFold](https://en.wikipedia.org/wiki/AlphaFold "AlphaFold") for protein folding,[29](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-alphafold-29) CLIP for vision-language pretraining,[30](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-clip-30) and attention-based dense segmentation models like CCNet[31](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-ccnet-31) and DANet.[32](https://en.wikipedia.org/wiki/Attention_\(machine_learning\)#cite_note-danet-32) |


### 🤔 Standard Attention Computation & Architecture
 Intuition behind attention:
- ![](../../../../../../../../../../../../Assets/Pics/Screenshot%202026-10-07%20at%2010.43.34.png) ![](../../../../../../../../../../../../Assets/Pics/Screenshot%202026-10-07%20at%2010.43.52.png)

Computation behind attention:
- ![](../../../../../../../../../../../../Assets/Pics/Screenshot%202025-09-04%20at%2020.14.39.png) <small><a>https://poloclub.github.io/transformer-explainer/</a></small>


> 🤖 GPT 6.0 Astra
> https://chatgpt.com/share/6ac25c7b-bb90-83ec-ba0f-4928d10d5979 
> ![Transformer多头注意力流程图](../../../../../../../../../../../../Assets/Pics/Transformer多头注意力流程图.png)

#### Standard Scaled Dot-Product Attention (SDPA) (Attention is All You Need)
> 🔗 https://en.wikipedia.org/wiki/Attention_(machine_learning)#Standard_scaled_dot-product_attention

> 🔗 https://en.wikipedia.org/wiki/Transformer_(deep_learning)#Scaled_dot-product_attention

![](../../../../../../../../../../../../Assets/Pics/Pasted%20image%2020260404213907.png)


##### Masked (Causal) Attention & Bi-directional Attention
> 🔗 https://en.wikipedia.org/wiki/Attention_(machine_learning)#Masked_attention


##### Multi-Head Attention (MHA)
> 🔗 https://en.wikipedia.org/wiki/Attention_(machine_learning)#Multi-head_attention


##### Self-Attention & Cross-Attention


#### Bahdanau (Additive) Attention
> 🔗 https://en.wikipedia.org/wiki/Attention_(machine_learning)#Bahdanau_(additive)_attention


#### Luong Attention (general)
> 🔗 https://en.wikipedia.org/wiki/Attention_(machine_learning)#Luong_attention_(general)


### 🤓 Efficient Attention Implementation
> https://attention-survey.github.io/
> A Survey of Efficient Attention Methods:   Hardware-efficient, Sparse, Compact, and Linear Attention
> - [Jintao Zhang](https://jt-zhang.github.io/)1, [Rundong Su](https://attention-survey.github.io/#)\*1, [Chunyu Liu](https://attention-survey.github.io/#)\*1, [Jia Wei](https://attention-survey.github.io/#)\*1, [Ziteng Wang](https://attention-survey.github.io/#)*1, [Haoxu Wang](https://attention-survey.github.io/#)\*1, [Pengle Zhang](https://attention-survey.github.io/#)1, [Huiqiang Jiang](https://attention-survey.github.io/#)1, [Haofeng Huang](https://attention-survey.github.io/#)1, [Chendong Xiang](https://attention-survey.github.io/#)1, [Haocheng Xi](https://haochengxi.github.io/)2, [Shuo Yang](https://andy-yang-1.github.io/)2, [Xingyang Li](https://attention-survey.github.io/#)3, [Yuezhou Hu](https://attention-survey.github.io/#)2, [Tianyu Fu](https://github.com/fuvty)1, [Tianchen Zhao](https://attention-survey.github.io/#)1, [Yicheng Zhang](https://attention-survey.github.io/#)1, [Boqun Cao](https://attention-survey.github.io/#)1, [Youhe Jiang](https://attention-survey.github.io/#)1, [Chang Chen](https://attention-survey.github.io/#)1, [Kai Jiang](https://attention-survey.github.io/#)1, [Huayu Chen](https://attention-survey.github.io/#)1, [Min Zhao](https://attention-survey.github.io/#)1, [Xiaoming Xu](https://attention-survey.github.io/#)1, [Yi Wu](https://attention-survey.github.io/#)4, [Fan Bao](https://attention-survey.github.io/#)4, [Jun Zhu](https://ml.cs.tsinghua.edu.cn/~jun/)1, [Jianfei Chen](https://ml.cs.tsinghua.edu.cn/~jianfei/)1
> - 1 Tsinghua University 2 UC Berkeley 3 MIT 4 ShengShu  | \*Co-second authorship

In modern transformers, the attention operation is the only component with a time complexity of , whereas all other operations scale linearly as , where  denotes the sequence length. As sequence lengths in generative models (e.g., language and video generation) continue to increase, improving the efficiency of attention has become increasingly critical. Recently, numerous excellent works have been proposed to enhance the computational efficiency of attention operation. Broadly, these works can be classified into four categories: **(1) Hardware-efficient attention**: Optimizing attention computation efficiency by leveraging hardware characteristics. **(2) Sparse attention**: Selectively performing a subset of computations in attention while omitting others. **(3) Compact attention**: Compressing the KV cache of attention by weight sharing or low rank decomposition while keeping computational cost unchanged, as with a full‑sized KV cache. **(4) Linear attention**: Redesigning the computational formulation of attention to achieve  time complexity. In this paper, we present a comprehensive survey of these efficient attention methods.

![](../../../../../../../../../../../../Assets/Pics/Screenshot%202025-09-20%20at%2023.40.32.png)


---
> 🤖 GPT 6.0 Astra
> https://chatgpt.com/share/6acb5da7-95d4-83ec-b1b4-3763ed192d6e

它的四大类可以这样理解：
Standard Attention: $$\operatorname{softmax}(QK^\top/\sqrt d)V$$
Hardware-efficient
- 不改变需要关注的 token
- 把原来的计算做得更快

Compact
- 降低历史 K/V 的存储量
- 少存、少搬 KV

Sparse
- 不再关注所有历史 token
- 只计算被选中的位置

Linear
- 重新设计 Attention 公式
- 将历史压缩到递归状态


四大技术路线的本质区别

|路线|优化什么|主要收益|是否通常需要改模型|
|---|---|---|---|
|Hardware-efficient|GPU 计算和访存|延迟、吞吐、峰值显存|不需要|
|Compact|KV Cache 容量与带宽|Decode、长上下文、大 Batch|GQA/MLA 通常需要|
|Sparse|实际执行的 Attention 计算|长上下文 Prefill/Decode|视方法而定|
|Linear|Attention 数学结构|长序列计算、缓存扩展性|通常需要|

这四类不是互斥的。例如：
DeepSeek 的一套 Attention 实现可以同时具有 MLA 的 KV 压缩、DSA 的动态稀疏，以及 FlashMLA 的 GPU Kernel 优化。

所以我更建议你从两条维度理解现在的 Attention 技术：
模型算法层决定“需要计算什么”，Kernel/Runtime 层决定“在 GPU 上怎么高效完成”。

下面逐类展开。


### Hybrid Attention Arch in LLM
| 模型（讲义示例）        | Hybrid 组成                  | 比例  | 主要思路                    |
| --------------- | -------------------------- | --- | ----------------------- |
| Command A       | SWA + Full                 | 3:1 | 局部计算 + 全局交互             |
| Minimax M1      | Linear + Full              | 7:1 | 线性状态计算 + Full Attention |
| Qwen 3.5 / Next | Gated DeltaNet + Attention | 3:1 | 门控状态更新 + Full Attention |



## Hardware-Efficient Attention & Operator Optimization
> [!links]
> ↗ [LLM Infrastructure (Deployment & Inference)](../../../../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/LLM%20Infrastructure%20%28Deployment%20&%20Inference%29/LLM%20Infrastructure%20%28Deployment%20&%20Inference%29.md)
> ↗ [vLLM](../../../../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/LLM%20Infrastructure%20%28Deployment%20&%20Inference%29/LLM%20Inference%20&%20Serving%20-%20Engines%20&%20Solutions/vLLM.md)
> ↗ [SGLang](../../../../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/LLM%20Infrastructure%20%28Deployment%20&%20Inference%29/LLM%20Inference%20&%20Serving%20-%20Engines%20&%20Solutions/SGLang.md)
> 
> ↗ [Machine Learning Compilation (MLC) & Operator Dev](../../../../../../../../🔑%20CS%20Core/👩‍💻%20Computer%20Languages%20&%20Programming%20Methodology/🧞‍♂️%20Programming%20Language%20Processing%20&%20Program%20Execution/🚮%20Program%20Transformation%20&%20Compilation%20Theory%20%28Compile-time%29/Machine%20Learning%20Compilation%20%28MLC%29%20&%20Operator%20Dev.md) ⭐
> ↗ [AI (LLM) Compilers & GPU Operators DSL](../../../../../../../../🔑%20CS%20Core/👩‍💻%20Computer%20Languages%20&%20Programming%20Methodology/🛠️%20Programming%20Tool%20Chain/Compilation%20&%20Program%20Loading%20Tools/Compilers/🐌%20AI%20%28LLM%29%20Compilers%20&%20GPU%20Operators%20DSL/AI%20%28LLM%29%20Compilers%20&%20GPU%20Operators%20DSL.md)
> ↗ [NVIDIA TensorRT & TensorRT-LLM](../../../../../../../../🔑%20CS%20Core/👩‍💻%20Computer%20Languages%20&%20Programming%20Methodology/🛠️%20Programming%20Tool%20Chain/Compilation%20&%20Program%20Loading%20Tools/Compilers/🐌%20AI%20%28LLM%29%20Compilers%20&%20GPU%20Operators%20DSL/Tensor%20&%20Computation%20Graph/NVIDIA%20TensorRT%20&%20TensorRT-LLM/NVIDIA%20TensorRT%20&%20TensorRT-LLM.md)


### FlashAttention
🚧 https://github.com/dao-ailab/flash-attention

> [!Summary]
> **FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness**  
> Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, Christopher Ré  
> Paper: [https://arxiv.org/abs/2205.14135](https://arxiv.org/abs/2205.14135)
> ![](../../../../../../../../../../../../Assets/Pics/Pasted%20image%2020261019103130.png)
> 
> ---
> **FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning**  
> Tri Dao
> Paper: [https://tridao.me/publications/flash2/flash2.pdf](https://tridao.me/publications/flash2/flash2.pdf)
>
> ---
> FlashAttention-3 is optimized for Hopper GPUs (e.g. H100).
> Blogpost: [https://tridao.me/blog/2024/flash3/](https://tridao.me/blog/2024/flash3/)
> Paper: [https://tridao.me/publications/flash3/flash3.pdf](https://tridao.me/publications/flash3/flash3.pdf)
> 
> ---
> FlashAttention-4 (CuTeDSL)
> FlashAttention-4 is written in CuTeDSL and optimized for Hopper and Blackwell GPUs (e.g. H100, B200).

> 🤖 GPT 6.0 Astra
> https://chatgpt.com/share/6acb5da7-95d4-83ec-b1b4-3763ed192d6e


### SageAttention
🚧 https://github.com/thu-ml/sageattention

**SageAttention: Accurate 8-Bit Attention for Plug-and-play Inference Acceleration**  
Jintao Zhang, Jia Wei, Haofeng Huang, Pengle Zhang, Jun Zhu, Jianfei Chen  
Paper: [https://arxiv.org/abs/2410.02367](https://arxiv.org/abs/2410.02367)

**SageAttention2: Efficient Attention with Thorough Outlier Smoothing and Per-thread INT4 Quantization**  
Jintao Zhang, Haofeng Huang, Pengle Zhang, Jia Wei, Jun Zhu, Jianfei Chen  
Paper: [https://arxiv.org/abs/2411.10958](https://arxiv.org/abs/2411.10958)

**SageAttention3: Microscaling FP4 Attention for Inference and An Exploration of 8-Bit Training**  
Jintao Zhang, Jia Wei, Haoxu Wang, Pengle Zhang, Xiaoming Xu, Haofeng Huang, Kai Jiang, Jianfei Chen, Jun Zhu  
Paper: [https://arxiv.org/abs/2505.11594](https://arxiv.org/abs/2505.11594)


### FlashInfer
🚧 https://github.com/flashinfer-ai/flashinfer
**FlashInfer** is a library and kernel generator for inference that delivers state-of-the-art performance across diverse GPU architectures. It provides unified APIs for attention, GEMM, and MoE operations with multiple backend implementations including FlashAttention-2/3, cuDNN, CUTLASS, and TensorRT-LLM.

https://arxiv.org/pdf/2501.01005
FlashInfer: Efficient and Customizable Attention Engine for LLM Inference Serving
[Zihao Ye](https://arxiv.org/search/cs?searchtype=author&query=Ye,+Z), [Lequn Chen](https://arxiv.org/search/cs?searchtype=author&query=Chen,+L), [Ruihang Lai](https://arxiv.org/search/cs?searchtype=author&query=Lai,+R), [Wuwei Lin](https://arxiv.org/search/cs?searchtype=author&query=Lin,+W), [Yineng Zhang](https://arxiv.org/search/cs?searchtype=author&query=Zhang,+Y), [Stephanie Wang](https://arxiv.org/search/cs?searchtype=author&query=Wang,+S), [Tianqi Chen](https://arxiv.org/search/cs?searchtype=author&query=Chen,+T), [Baris Kasikci](https://arxiv.org/search/cs?searchtype=author&query=Kasikci,+B), [Vinod Grover](https://arxiv.org/search/cs?searchtype=author&query=Grover,+V), [Arvind Krishnamurthy](https://arxiv.org/search/cs?searchtype=author&query=Krishnamurthy,+A), [Luis Ceze](https://arxiv.org/search/cs?searchtype=author&query=Ceze,+L)



## Compact Attention
> [!links]
> ↗ [LLM Infrastructure (Deployment & Inference)](../../../../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/LLM%20Infrastructure%20%28Deployment%20&%20Inference%29/LLM%20Infrastructure%20%28Deployment%20&%20Inference%29.md) "KV Cache"


### MQA (Multi Query Attention)


### GQA (Group Query Attention)


### MLA (Multi-head Latent Attention)
> [!links]
> ↗ [Dimensionality Reduction (Data Compression)](../../../../../Statistical%20%28Data-Driven%29%20Learning%20&%20Machine%20Learning%20%28ML%29/Unsupervised%20Learning/Dimensionality%20Reduction%20%28Data%20Compression%29/Dimensionality%20Reduction%20%28Data%20Compression%29.md)



## Sparse Attention
> [!links]
> ↗ [MoE (Mixture of Experts) Architecture](../Transformer%20Architecture%20Design/MoE%20%28Mixture%20of%20Experts%29%20Architecture.md)

> 🤖 GPT 6.1 Sol
> https://chatgpt.com/share/6ace59a4-16f0-83ec-91ba-bcb18bbb172b (lec9)

Patterns
- local /sliding window attention
- global attention
- strided /dilated attention
- block space attention
- random /content-dependent sparse attention

Retained Attention Mass

Fixed selection
- Fixed attention
	- Longformer
	- BigBird
- Strided attention
Dynamic selection
- Top-K Selection
- LSH（Locality-Sensitive Hashing）
- Cluster-based Routing

### StreamingLLM


### MInference /FlexPrefill


### NSA (Native Sparse Attention）


### DSA (DeepSeek Sparse Attention)


### MoBA


### MSA (MiniMax Sparse Attention)


### QSA (Qwen Sparse Attention)



## Linear Attention
> [!links]
> ↗ [RNN (Recurrent Neural Network)](../../RNN%20%28Recurrent%20Neural%20Network%29/RNN%20%28Recurrent%20Neural%20Network%29.md)
> ↗ [GRU (Gated Recurrent Units)](../../RNN%20%28Recurrent%20Neural%20Network%29/RNN%20Architecture%20Design/GRU%20%28Gated%20Recurrent%20Units%29.md)
> 
> ↗ [SSM (State-Space Model)](../../RNN%20%28Recurrent%20Neural%20Network%29/SSM%20%28State-Space%20Model%29/SSM%20%28State-Space%20Model%29.md)
> ↗ [S4 (Structured State Space Sequence)](../../RNN%20%28Recurrent%20Neural%20Network%29/SSM%20%28State-Space%20Model%29/S4%20%28Structured%20State%20Space%20Sequence%29.md)
> ↗ [Mamba](../../RNN%20%28Recurrent%20Neural%20Network%29/SSM%20%28State-Space%20Model%29/Mamba.md)

> 🤖 GPT 6.1 Sol
> https://chatgpt.com/share/6ace59a4-16f0-83ec-91ba-bcb18bbb172b (lec9)


Kernel Based Linear Attention

Causal Linear Attention


### DeltaNet /Gated DeltaNet (GDN)


### KDA (Kimi Delta Attention)


### Kimi Linear



## Ref
[必看！Sebastian Raschka新博客盘点了所有主要注意力机制]: https://mp.weixin.qq.com/s/xm0EXBmn8QbyzBt3X4GY7A

[30 【KV cache: 使用大模型或做 agent 必须了解 - henryz | 小红书 - 你的生活兴趣社区】 😆 PJz3O7aUyw2ImIz 😆]: https://www.xiaohongshu.com/discovery/item/6ade18130000000025006227?source=webshare&xhsshare=pc_web&xsec_token=ABuQ2iHXSOiQCnRRE6FejzE_u3mqPQZ-xp2qcY3BPkaoc=&xsec_source=pc_share

[73 【大模型的知识藏在 FFN 里，不是注意力 - 阿栗学长 | 小红书 - 你的生活兴趣社区】 😆 qIuXVA0U5PVCgzk 😆]: https://www.xiaohongshu.com/discovery/item/6adf45d7000000001500e1eb?source=webshare&xhsshare=pc_web&xsec_token=ABHvxD3Xo98sa8bpG_eYRgPy5xxSoFZHaT6awkF3VRSNk=&xsec_source=pc_share
