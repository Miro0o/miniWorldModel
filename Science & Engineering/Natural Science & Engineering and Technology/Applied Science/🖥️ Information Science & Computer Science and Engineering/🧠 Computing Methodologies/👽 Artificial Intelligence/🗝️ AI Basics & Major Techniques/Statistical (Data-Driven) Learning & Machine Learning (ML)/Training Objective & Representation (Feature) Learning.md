# Training Objective & Representation (Feature) Learning

[TOC]



## Res
### Related Topics
↗ [Information Theory](../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🥸%20Information%20Theory/Information%20Theory.md)

↗ [Feature Engineering](../🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/1️⃣%20Datasets%20Preparation/Data%20Preprocessing/Feature%20Engineering/Feature%20Engineering.md)

↗ [Objective & Cost & Loss Functions](../🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)

↗ [Data Science](../../../../Data-Oriented%20&%20Human-Centered%20Technologies/Data%20Science/Data%20Science.md)
↗ [Data Mining](../../../../Data-Oriented%20&%20Human-Centered%20Technologies/Data%20Science/⛏️%20Data%20Mining/Data%20Mining.md)

↗ [Transfer Learning](../🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Transfer%20Learning.md)


### Learning Resources


### Other Resources



## Intro
> 🔗 https://en.wikipedia.org/wiki/Representation_learning

In [machine learning](https://en.wikipedia.org/wiki/Machine_learning "Machine learning") (ML), **representation learning** or **feature learning** is a set of techniques that allow a system to automatically discover the representations needed for [feature](https://en.wikipedia.org/wiki/Feature_\(machine_learning\) "Feature (machine learning)") detection or classification from raw data. This replaces manual [feature engineering](https://en.wikipedia.org/wiki/Feature_engineering "Feature engineering") and allows a machine to both learn the features and use them to perform a specific task.

Feature learning is motivated by the fact that ML tasks such as [classification](https://en.wikipedia.org/wiki/Statistical_classification "Statistical classification") often require input that is mathematically and computationally convenient to process. However, real-world data, such as image, video, and sensor data, have not yielded to attempts to algorithmically define specific features. An alternative is to discover such features or representations through examination, without relying on explicit algorithms.

Feature learning can be either supervised, unsupervised, or self-supervised:
- In [supervised feature learning](https://en.wikipedia.org/wiki/Supervised_feature_learning "Supervised feature learning"), features are learned using labeled input data. Labeled data includes input-label pairs where the input is given to the model, and it must produce the ground truth label as the output. This can be leveraged to generate feature representations with the model which result in high label prediction accuracy. Examples include supervised [neural networks](https://en.wikipedia.org/wiki/Neural_network_\(machine_learning\) "Neural network (machine learning)"), [multilayer perceptrons](https://en.wikipedia.org/wiki/Multilayer_perceptron "Multilayer perceptron"), and [dictionary learning](https://en.wikipedia.org/wiki/Dictionary_learning "Dictionary learning").
- In [unsupervised feature learning](https://en.wikipedia.org/wiki/Unsupervised_learning "Unsupervised learning"), features are learned with unlabeled input data by analyzing the relationship between points in the dataset. Examples include dictionary learning, [independent component analysis](https://en.wikipedia.org/wiki/Independent_component_analysis "Independent component analysis"), [matrix factorization](https://en.wikipedia.org/wiki/Matrix_decomposition "Matrix decomposition"), and various forms of [clustering](https://en.wikipedia.org/wiki/Cluster_analysis "Cluster analysis").
- In [self-supervised feature learning](https://en.wikipedia.org/wiki/Self-supervised_learning "Self-supervised learning"), features are learned using unlabeled data like unsupervised learning, however input-label pairs are constructed from each data point, enabling learning the structure of the data through supervised methods such as [gradient descent](https://en.wikipedia.org/wiki/Gradient_descent "Gradient descent"). Classical examples include [word embeddings](https://en.wikipedia.org/wiki/Word_embedding "Word embedding") and [autoencoders](https://en.wikipedia.org/wiki/Autoencoder "Autoencoder"). Self-supervised learning has since been applied to many modalities through the use of [deep neural network architectures](https://en.wikipedia.org/wiki/Deep_learning "Deep learning") such as [convolutional neural networks](https://en.wikipedia.org/wiki/Convolutional_neural_network "Convolutional neural network") and [transformers](https://en.wikipedia.org/wiki/Transformer_\(machine_learning_model\) "Transformer (machine learning model)").

> [!TIP] 🤖 GPT 6.0 Astra
> https://chatgpt.com/share/6ace2bdd-05a0-83ec-8ecc-c4ab93fd08dd
> 
> ↗ [Information Theory](../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🥸%20Information%20Theory/Information%20Theory.md)
> ↗ [Objective & Cost & Loss Functions](../🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)
> 
> ---
> 
> 从 Cross-Entropy 到 VAE、Information Bottleneck：深度学习中的信息论
> 
> 这五个概念其实不是相互独立的。它们有一条非常清晰的数学主线： $\boxed{ \text{Entropy} \rightarrow \text{KL Divergence} \rightarrow \text{Variational Inference} \rightarrow \text{VAE} }$
> 
> 另一条主线是：$\boxed{ \text{Mutual Information} \rightarrow \text{Information Bottleneck} \rightarrow \text{Representation Learning} }$
> 
> 两条主线最终会交汇：我们既希望神经网络学到有用的信息，又需要设计一个能够通过 Gradient Descent 和 Backpropagation 实际优化的目标函数。
> 
> ...
>
> 到现在你应该已经发现，这些方法背后存在同一个基本模式：
> $\boxed{ \text{定义概率模型} \rightarrow \text{构造可计算的 Loss} \rightarrow \text{通过 Backpropagation 优化参数} }$
> 
> 但是每种方法选择优化的对象不同。
> 
> 
> | 概念                      | 核心问题                      | 主要数学工具                  |
> | ----------------------- | ------------------------- | ----------------------- |
> | Cross-Entropy           | 如何让预测符合真实标签？              | Negative Log-Likelihood |
> | KL Divergence           | 如何让两个概率分布接近？              | $D_{\mathrm{KL}}(P\\Q)$ |
> | Variational Inference   | 如何近似难以计算的后验分布？            | $ELBO$                  |
> | VAE                     | 如何学习能生成数据的潜变量模型？          | Reconstruction + KL     |
> | Information Bottleneck  | 什么信息值得 Representation 保留？ | $I(X;Z)$、$I(Z;Y)$       |
> | Representation Learning | 如何学习对任务有用的内部特征？           | 多种训练目标与约束               |
>
> ....
> 
> 因此，我们可以把几者的关系进一步概括成：$\boxed{ \underbrace{\text{Information Theory}}_{\text{定义信息和约束}} + \underbrace{\text{Probability Theory}}_{\text{构造概率模型}} + \underbrace{\text{Optimization}}_{\text{寻找最优参数}} + \underbrace{\text{Neural Networks}}_{\text{提供函数表达能力}} }$
> 
> 最终得到现代深度学习中的大量方法。

> 🤖 GPT 6.1 Sol

```tikz

\begin{document}
\begin{tikzpicture}[x=1cm,y=1cm]

% White canvas for light and dark themes
\fill[white] (0,1.20) rectangle (19,17.9);

% Title
\node[font=\sffamily\bfseries\Large,text=black]
  at (9.5,17.34)
  {ML, Deep Learning and Representation Learning};

\node[font=\sffamily\small,text=black!65]
  at (9.5,16.90)
  {Method families, coupled design choices, and learned representations};

% --------------------------------------------------
% PART A: ML, DL, Representation Learning
% --------------------------------------------------

\draw[
  rounded corners=8pt,
  draw=black!70,
  line width=1.1pt,
  fill=black!2
] (0.65,12.35) rectangle (18.35,16.60);

\node[font=\sffamily\bfseries\large,text=black]
  at (9.5,16.21)
  {Machine Learning (ML)};

% Non-deep methods
\node[
  draw=blue!65!black,
  fill=blue!7,
  line width=0.9pt,
  rounded corners=5pt,
  text=black,
  align=center,
  minimum width=8.05cm,
  minimum height=1.30cm
] (classical) at (5.00,15.12)
{
  {\sffamily\bfseries Non-deep ML methods}\\[3pt]
  {\sffamily\small PCA, K-means: learn representations}\\[1pt]
  {\sffamily\small Linear classifiers, trees: mainly predict}
};

% Deep Learning
\node[
  draw=teal!65!black,
  fill=cyan!9,
  line width=0.9pt,
  rounded corners=5pt,
  text=black,
  align=center,
  minimum width=8.05cm,
  minimum height=1.30cm
] (deep) at (14.00,15.12)
{
  {\sffamily\bfseries Deep Learning (DL)}\\[3pt]
  {\sffamily\small MLP, CNN, RNN, Transformer}\\[1pt]
  {\sffamily\small Usually learns features across layers}
};

% Representation Learning
\node[
  draw=violet!65!black,
  fill=magenta!7,
  line width=1pt,
  rounded corners=5pt,
  text=black,
  align=center,
  minimum width=16.80cm,
  minimum height=1.20cm
] (repr) at (9.5,13.22)
{
  {\sffamily\bfseries
  Representation Learning: cross-cutting perspective}\\[4pt]
  {\sffamily\small
  Learn a useful mapping $z=f_{\theta}(x)$; not unique to DL}
};

\draw[->,line width=0.85pt,draw=blue!65!black]
  (5.00,14.46) -- (5.45,13.84);

\draw[->,line width=0.85pt,draw=teal!65!black]
  (14.00,14.46) -- (13.55,13.84);

\node[font=\sffamily\scriptsize,text=black,fill=white]
  at (5.32,14.20) {some};

\node[font=\sffamily\scriptsize,text=black,fill=white]
  at (13.70,14.20) {typically};

% --------------------------------------------------
% PART B: Four coupled design questions
% --------------------------------------------------

\node[
  font=\sffamily\bfseries\normalsize,
  text=black
] at (9.5,11.56)
{Four coupled design questions};

\node[
  font=\sffamily\scriptsize,
  text=black!68
] at (9.5,11.13)
{Different questions, but the available signals, task, and objective constrain each other};

% 1. Architecture
\node[
  draw=blue!65!black,
  fill=blue!7,
  line width=0.9pt,
  rounded corners=5pt,
  text=black,
  align=center,
  minimum width=4.08cm,
  minimum height=2.17cm
] (architecture) at (2.72,9.75)
{
  {\sffamily\bfseries\small 1. Model / Architecture}\\[6pt]
  {\sffamily\scriptsize What functions can it learn?}\\[6pt]
  {\sffamily\scriptsize Linear/prototype models,}\\[1pt]
  {\sffamily\scriptsize CNN, RNN, Transformer}
};

% 2. Paradigm
\node[
  draw=orange!72!black,
  fill=orange!9,
  line width=0.9pt,
  rounded corners=5pt,
  text=black,
  align=center,
  minimum width=4.08cm,
  minimum height=2.17cm
] (paradigm) at (7.24,9.75)
{
  {\sffamily\bfseries\small 2. Learning Paradigm}\\[6pt]
  {\sffamily\scriptsize Where does feedback come from?}\\[6pt]
  {\sffamily\scriptsize Supervised, unsupervised,}\\[1pt]
  {\sffamily\scriptsize self-supervised, RL}
};

% 3. Task
\node[
  draw=red!65!black,
  fill=red!7,
  line width=0.9pt,
  rounded corners=5pt,
  text=black,
  align=center,
  minimum width=4.08cm,
  minimum height=2.17cm
] (task) at (11.76,9.75)
{
  {\sffamily\bfseries\small 3. Task}\\[6pt]
  {\sffamily\scriptsize What should be accomplished?}\\[6pt]
  {\sffamily\scriptsize Classification, regression,}\\[1pt]
  {\sffamily\scriptsize clustering, dimensionality reduction}
};

% 4. Objective
\node[
  draw=green!55!black,
  fill=green!8,
  line width=0.9pt,
  rounded corners=5pt,
  text=black,
  align=center,
  minimum width=4.08cm,
  minimum height=2.17cm
] (objective) at (16.28,9.75)
{
  {\sffamily\bfseries\small 4. Training Objective}\\[6pt]
  {\sffamily\scriptsize What is optimized?}\\[6pt]
  {\sffamily\scriptsize CE, MSE, contrastive,}\\[1pt]
  {\sffamily\scriptsize clustering distortion, etc.}
};

% Coupling, not a rigid pipeline
\draw[<->,draw=black!65,line width=0.75pt]
  (9.33,9.75) -- (9.67,9.75);

\draw[<->,draw=black!65,line width=0.75pt]
  (13.85,9.75) -- (14.19,9.75);

% --------------------------------------------------
% PART C: Learned Representation
% --------------------------------------------------

\node[
  draw=violet!65!black,
  fill=magenta!7,
  line width=1pt,
  rounded corners=5pt,
  text=black,
  align=center,
  minimum width=15.0cm,
  minimum height=1.23cm
] (learned) at (9.5,7.63)
{
  {\sffamily\bfseries
  5. Learned Representation: $z=f_{\theta}(x)$}\\[4pt]
  {\sffamily\small
  Linear coordinates, discrete codes, visual/contextual embeddings}
};

\draw[->,draw=blue!65!black,line width=0.85pt]
  (2.72,8.66) -- (4.52,8.26);

\draw[->,draw=orange!72!black,line width=0.85pt]
  (7.24,8.66) -- (8.04,8.26);

\draw[->,draw=red!65!black,line width=0.85pt]
  (11.76,8.66) -- (10.96,8.26);

\draw[->,draw=green!55!black,line width=0.85pt]
  (16.28,8.66) -- (14.48,8.26);

% --------------------------------------------------
% PART D: Common pairings and crossovers
% --------------------------------------------------

\node[
  font=\sffamily\bfseries\normalsize,
  text=black
] at (9.5,6.59)
{Common pairings (not strict rules)};

% Supervised
\node[
  draw=orange!72!black,
  fill=orange!5,
  rounded corners=5pt,
  line width=0.8pt,
  text=black,
  align=center,
  minimum width=8.27cm,
  minimum height=1.24cm
] at (5.03,5.39)
{
  {\sffamily\bfseries\small Supervised learning}\\[4pt]
  {\sffamily\small Classification / regression
  $\rightarrow$ CE / MSE}
};

% Unsupervised
\node[
  draw=teal!65!black,
  fill=cyan!6,
  rounded corners=5pt,
  line width=0.8pt,
  text=black,
  align=center,
  minimum width=8.27cm,
  minimum height=1.24cm
] at (13.97,5.39)
{
  {\sffamily\bfseries\small Unsupervised learning}\\[4pt]
  {\sffamily\small Clustering / PCA
  $\rightarrow$ distortion / reconstruction}
};

% Self-supervised
\node[
  draw=green!55!black,
  fill=green!5,
  rounded corners=5pt,
  line width=0.8pt,
  text=black,
  align=center,
  minimum width=8.27cm,
  minimum height=1.24cm
] at (5.03,3.79)
{
  {\sffamily\bfseries\small Self-supervised learning}\\[4pt]
  {\sffamily\small Masked image $\rightarrow$ MSE;
  next-token $\rightarrow$ CE}
};

% Crossovers
\node[
  draw=red!65!black,
  fill=red!5,
  rounded corners=5pt,
  line width=0.8pt,
  text=black,
  align=center,
  minimum width=8.27cm,
  minimum height=1.24cm
] at (13.97,3.79)
{
  {\sffamily\bfseries\small Valid crossovers}\\[4pt]
  {\sffamily\small Constrained clustering;
  supervised reduction (LDA)}
};

% Notes
\node[
  font=\sffamily\small,
  text=black!78,
  align=center
] at (9.5,2.36)
{Task and supervision are related by their definitions, but are not identical.};

\node[
  font=\sffamily\scriptsize,
  text=black!65,
  align=center
] at (9.5,1.81)
{Data, initialization, optimization and regularization also affect the learned representation.};

\end{tikzpicture}
\end{document}
```


> 🤖 GPT 6.1 Sol
> https://chatgpt.com/share/6aeec052-65ec-83ee-b9d9-3a6b534c1d4d


### Training Objective & Feature Geometry
#### Tasks in ML & Training Objectives
↗ [ML Classification Algorithms](Supervised%20Learning/ML%20Classification%20Algorithms.md)
↗ [ML Regression Algorithms](Supervised%20Learning/ML%20Regression%20Algorithms.md)
↗ [Cluster Analysis](../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧐%20Mathematical%20Analysis%20%28&%20Analytical%20Mathematics%29/📐%20Measures%20%28Measure%20Theory%29/📊%20Probability%20Theory%20&%20Statistics/🏒%20Statistical%20Models%20&%20Statistical%20Inference/Cluster%20Analysis/Cluster%20Analysis.md)
↗ [Dimensionality Reduction (Data Compression)](Unsupervised%20Learning/Dimensionality%20Reduction%20%28Data%20Compression%29/Dimensionality%20Reduction%20%28Data%20Compression%29.md)
Next-token Prediction
Reconstruction
Contrastive Learning
etc.

#### Neural Collapse in Classification Tasks
NC & Terminal Phase of Training (TPT)
- $x\xrightarrow{f_\theta}z\xrightarrow{W,b}s \xrightarrow{\text{Softmax}}p$
	- representation /feature: $z, W$
- Intra-class Variability Collapse
- Simplex ETF
- Self-duality

Generalized Neural Collapse (GNC)
- Minimal Intra-class Variability
- Maximal Inter-class Separability
- Uniformity Gap
	- $\boxed{ \max\ \mathcal L_{\mathrm{HUG}} = \alpha\, \mathcal{HU}(\{\widehat\mu_c\}_{c=1}^{C}) - \beta\sum_{c=1}^{C} \mathcal{HU}(\{\widehat z_i\}_{i\in A_c}) }$
		- $\alpha\, \mathcal{HU}(\{\widehat\mu_c\}_{c=1}^{C})$ 鼓励类别中心在球面上尽可能均匀分布。
		- $-\beta\sum_c \mathcal{HU}(\{\widehat z_i\}_{i\in A_c})$ 通过最大化负的类内 Uniformity 项，鼓励同一个类别内部的样本集中，而不是散开。
	- 所以它的思想是：$\boxed{ \text{Maximize Inter-class Uniformity} - \text{Intra-class Uniformity} }$
	- Proxy-based Version。
		- Proxy 可以先理解为代表某个类别的可学习向量，例如 Classifier Weight：$\widehat w_c$
		- 于是将 Class Mean 的角色交给对应的 Proxy：
			- $\boxed{ \mathcal L_{\mathrm{P-HUG}} = \alpha\mathcal{HU}(\{\widehat w_c\}_{c=1}^{C}) - \beta\sum_{c=1}^{C} \mathcal{HU}(\{\widehat z_i\}_{i\in A_c},\widehat w_c) }$
		- 两种版本的主要区别是：
			- General Version 直接利用样本 Feature 和 Class Mean 描述几何结构；Proxy-based Version 则利用可学习的 Classifier Weight 作为类别代表。
	- 互信息（Mutual Information）
		- $I(\widehat Z;Y) = H(\widehat Z)-H(\widehat Z\mid Y)$
#### Loss & Objective Feature
> [!links]
> ↗ [Objective & Cost & Loss Functions](../🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)
> Softmax, Cross Entropy = Entropy + KL divergence


### Representation Learning
Deep learning is representation learning: 
- $x \xrightarrow{f_1}h_1 \xrightarrow{f_2}h_2 \xrightarrow{f_3}\cdots \xrightarrow{f_L}z$
- Compression, Abstraction, Conceptualization

supervised /unsupervised /self-supervised learning

Transfer learning, Adaptation, & fine-tuning



## Reconstruction-Based Learning
> [!TIP]
> $x\xrightarrow{Encoder}z \xrightarrow{Decoder}\widehat x$
> 
> minimize: $L=\sum_i\|x_i-\widehat x_i\|^2$


### K-means
Initialize Centers -> Assign Each Point to Nearest Center -> Update Centers by Cluster Means -> Repeat
K-means 是用有限个代表点近似整个数据集。


### PCA (Principal Component Analysis)
↗ [Principal Component Analysis (PCA)](../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧐%20Mathematical%20Analysis%20%28&%20Analytical%20Mathematics%29/📐%20Measures%20%28Measure%20Theory%29/📊%20Probability%20Theory%20&%20Statistics/🏒%20Statistical%20Models%20&%20Statistical%20Inference/Principal%20Component%20Analysis%20%28PCA%29/Principal%20Component%20Analysis%20%28PCA%29.md)

$x\xrightarrow{W}z\xrightarrow{W^\top}\widehat x$
Linear Autoencoding with Orthogonal Constraint
PCA 是用一个低维线性子空间近似整个数据集。


### Autoencoder
↗ [Autoencoders (AEs)](../🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/2️⃣%20Neural%20Network%20Models%20🗿/Autoencoders%20%28AEs%29/Autoencoders%20%28AEs%29.md)



## Similarity-Based Learning
> [!TIP]
> $x_1 - > \text{Encoder} -> z_1$
> $z_2 -> \text{Encoder} -> z_2$
> In latent space, constraint ($z_1$, $z_2$)
> 
> Loss is defined in the latent space.
> Prediction target evolves during training.

> 🤖 GPT 6.1 Sol
> https://chatgpt.com/share/6aeec6a1-287c-83ee-9f0b-6c74ad78b79e


### Contrastive Learning
> [!Example]
> example: Face Classification vs Face Verification
> 
> A contrastive perspective on classification:
> - 我们可以把 Classification 重新理解为：让输入和正确类别的 embedding 更相似，让输入和错误类别的 embedding 更不相似。

| 方法           | 主要思想                                              | 防止 Collapse 的关键设计                |
| ------------ | ------------------------------------------------- | -------------------------------- |
| SwAV         | 使用 Prototype / Cluster Assignment，交换不同 View 的预测目标 | Balanced Assignments 等约束         |
| SimSiam      | 让一个分支预测另一个分支的 Embedding                           | Predictor + Stop-Gradient        |
| BYOL         | Online Network 预测 Target Network 的 Representation | Predictor + EMA Target Network   |
| DINO         | Student 模仿 Teacher 产生的分布                          | Teacher EMA、Centering、Sharpening |
| Barlow Twins | 让 Cross-Correlation Matrix 接近 Identity            | Redundancy Reduction             |
| JEPA         | 根据 Context 预测 Target Representation               | 非对称预测、Target Encoder 等设计         |

#### Objective Loss
##### Pair-based Contrastive Loss (Absolute Contrastive)
###### Softmax + Cross Entropy
↗ [Objective & Cost & Loss Functions](../🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)

##### Triplet Learning (Relative Contrastive)

###### InfoNCE
↗ [Objective & Cost & Loss Functions](../🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)

Probability Distribution, Density Ratio, and Mutual Information

$L_{\text{InfoNCE}} = -\log \frac{ \exp\left( \operatorname{sim}(z,z^+)/\tau \right) }{ \exp\left( \operatorname{sim}(z,z^+)/\tau \right) + \displaystyle\sum_{i=1}^{N} \exp\left( \operatorname{sim}(z,z_i^-)/\tau \right) }$
$L_{\text{InfoNCE}} = -\log \frac{e^{s_+/\tau}} {e^{s_+/\tau}+\sum_i e^{s_i^-/\tau}}$
$I(X;Y)\ge\log N-\mathcal L_{\text{InfoNCE}}$

#### Self-Supervised Contrastive Learning
$\text{Positive close} \longleftrightarrow \text{small intra-class variability}$
$\text{Negative far} \longleftrightarrow \text{large inter-class separability}$

#### Data Augmentation

#### Hard Negative Mining


#### Representative Methods
> [!links]
> ↗ [Objective & Cost & Loss Functions](../🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)
##### SimCLR (Simple Framework for Contrastive Learning of Visual Representations)

##### MoCo (Momentum Contrastive Learning)


### Beyond Explicit Negatives
> [!links]
> ↗ [Objective & Cost & Loss Functions](../🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)

#### JEPA：Joint-Embedding Predictive Architecture

#### Barlow Twins: Self-Supervised Learning via Redundancy Reduction



## A Unified Framework for Loss Function & Objective
> [!links]
> ↗ [Objective & Cost & Loss Functions](../🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)
> 
> ↗ [Connectionist AI & Artificial Neural Networks (ANN) & Deep Learning](../🌌%20Knowledge%20Representation%20%28Syntax%20Level%29%20and%20Reasoning%20%28KRR%29/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning/Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning.md)
> ```tikz
> \begin{document}
> \begin{tikzpicture}[
>     section/.style={
>         draw=gray,
>         line width=0.9pt,
>         rounded corners=3pt,
>         align=center,
>         text width=4.4cm,
>         minimum height=2.65cm,
>         inner sep=6pt
>     },
>     stage/.style={
>         draw=gray,
>         line width=0.9pt,
>         rounded corners=3pt,
>         align=center,
>         text width=5.1cm,
>         minimum height=1.2cm,
>         inner sep=6pt
>     },
>     theory/.style={
>         draw=gray,
>         line width=0.9pt,
>         rounded corners=3pt,
>         align=center,
>         text width=4.4cm,
>         minimum height=1.7cm,
>         inner sep=6pt
>     },
>     connector/.style={
>         ->,
>         draw=gray,
>         line width=1.0pt
>     }
> ]
>
> % Title
> \node[font=\large\bfseries] at (0,6.0) {
>     Learning Framework
> };
>
> % Learning Goals
> \node[section] (goals) at (-3.1,4.5) {};
>
> \node[align=center] at (-3.1,4.88) {
>     \textbf{Learning Goals}\\[4pt]
>     {\footnotesize Learning outcomes and}\\
>     {\footnotesize evaluation criteria}
> };
>
> % Representation Learning
> \node[
>     draw=gray,
>     line width=0.7pt,
>     rounded corners=2pt,
>     align=center,
>     minimum width=3.65cm,
>     minimum height=0.53cm,
>     font=\small
> ] at (-3.1,3.78) {
>     Representation Learning
> };
>
> % Model / Architecture
> \node[section] (model) at (3.1,4.5) {
>     \textbf{Model / Architecture}\\[6pt]
>     {\footnotesize Hypothesis space}\\
>     {\footnotesize and parameterization}
> };
>
> % Training Objective
> \node[stage] (objective) at (0,2.05) {
>     \textbf{Training Objective}\\[5pt]
>     $\mathcal{L}(\theta;\mathcal{D})$
> };
>
> % Optimization
> \node[stage] (optimization) at (0,0.24) {
>     \textbf{Optimization}\\[5pt]
>     $\theta^\star\in
>     \arg\min_{\theta\in\Theta}
>     \mathcal{L}(\theta;\mathcal{D})$
> };
>
> % Main workflow
> \draw[connector]
>     (goals.south) -- (objective.north west);
>
> \draw[connector]
>     (model.south) -- (objective.north east);
>
> \draw[connector]
>     (objective.south) -- (optimization.north);
>
> % Theoretical Foundations
> \draw[
>     gray,
>     dashed,
>     line width=0.8pt
> ] (-5.7,-0.83) -- (5.7,-0.83);
>
> \node[font=\bfseries] at (0,-1.30) {
>     Cross-Cutting Theoretical Foundations
> };
>
> % Probability Theory
> \node[theory] at (-3.1,-2.65) {
>     \textbf{Probability Theory}\\[5pt]
>     {\footnotesize Randomness and distributions}\\[2pt]
>     {\footnotesize Conditional dependence}\\[2pt]
>     {\footnotesize Probabilistic inference}
> };
>
> % Information Theory
> \node[theory] at (3.1,-2.65) {
>     \textbf{Information Theory}\\[5pt]
>     {\footnotesize Uncertainty and information}\\[2pt]
>     {\footnotesize Statistical dependence}\\[2pt]
>     {\footnotesize Capacity and constraints}
> };
>
> \end{tikzpicture}
> \end{document}
> ```
>
> | 维度                     | 回答的问题          | 典型例子                                                  |
> | ---------------------- | -------------- | ----------------------------------------------------- |
> | Model Architecture     | 用什么计算结构？       | MLP、CNN、RNN、Transformer                               |
> | Learning Paradigm      | 训练信号从哪里来？      | Supervised、Unsupervised、Self-supervised、RL            |
> | Training Objective     | Loss 鼓励模型学会什么？ | Classification、Reconstruction、Contrastive、Prediction  |
> | Learned Representation | 学到了什么形式的表示？    | Continuous Embedding、Discrete Code、Contextual Feature |

> [!TIP]
> https://chatgpt.com/share/6afb308c-46f8-83ee-92c9-02331779ffc7
> 
> 核心是建立一个可以迁移到其他算法上的分析框架：$\text{Loss Design} = \text{Comparison Target} \times \text{Comparison Structure} \times \text{Similarity Geometry}$
> 
> 以后遇到一个新的 Loss，你都可以问：
> 第一，它在比较谁？ 是样本与可学习的类别 Proxy，还是样本与其他样本？
> 第二，它在要求什么关系？ 是 Positive 相对于 Negative 更好，还是每个正负关系分别达到阈值？
> 第三，它依赖什么几何量？ 是距离、未归一化内积，还是纯粹的角度？
> 当你能回答这三个问题时，即使没有见过一个 Loss 的具体名称，也通常可以理解它的基本设计逻辑。
> 
> 而将这一切联系到深度学习训练上，最终就是：$\text{Loss Function} \longrightarrow \text{Feature Gradients} \longrightarrow \text{Backpropagation} \longrightarrow \text{Representation Geometry}$
> 
> Loss Function 不仅决定模型要把答案预测成什么，还决定模型怎样组织它内部学到的 Feature Space。 这就是这节 Representation Learning Lecture 真正想传达的思想。

统一理解 Loss Function 的三个维度：

| 维度                   | 分类                                                                                                             | 核心问题        |
| -------------------- | -------------------------------------------------------------------------------------------------------------- | ----------- |
| Comparison Target    | Proxy-based / Proxy-free                                                                                       | 和谁比较？       |
| Comparison Structure | Pair / Triplet^[Pair Learning learns absolute pair relations, while Triplet Learning learns relative ranking.] | 怎么组织比较关系？   |
| Similarity Geometry  | Angular / Non-angular                                                                                          | 用什么方式衡量相似度？ |
这三个维度可以组合使用。

例如，一个 Loss 可以同时是：$\text{Proxy-free + Triplet + Angular}$
另一个 Loss 可以是：$\text{Proxy-based + Pair + Non-angular}$
注意，这不是三个只能选其一的类别，而是三个相互独立的分类维度。

你可以注意到，这实际上只有两个核心问题。
问题 1：和谁比较？
- Proxy-based：和可学习的 Classifier Weights 比较。
- Proxy-free：和其他样本的 Embeddings 比较。
问题 2：怎么比较？
- Relative：让正确对象相对于错误对象占优势。
- Absolute：每个判断分别达到自己的标准。

然后再加第三个问题：
问题 3：用什么衡量相似度？
- Angular：关注方向。
- Non-angular：允许长度和方向共同影响匹配关系。
这三个问题组合起来，就产生了 Lecture 的整个 Loss Function 分类系统。

|                    | Proxy-based Angular               | Proxy-based Non-angular | Proxy-free Angular       | Proxy-free Non-angular    |
| ------------------ | --------------------------------- | ----------------------- | ------------------------ | ------------------------- |
| Triplet / Relative | Normalized CE（SphereFace）         | Original Softmax CE     | Angular Triplet（FaceNet） | Triplet Loss              |
| Pair / Absolute    | 1-vs-all Angular BCE（SphereFace2） | Binary CE               | Angular Contrastive      | Contrastive Loss（Siamese） |


### Original CE & Normalized CE


### Binary CE & One-vs-All (OvA) BCE


### Non-Angular & Angular Triplet Loss


### Non-Angular & Angular Contrastive Loss



## Ref
