# Representation (Feature) Learning

[TOC]



## Res
### Related Topics
↗ [Information Theory](../../../../🧮%20Mathematics/🥸%20Information%20Theory/Information%20Theory.md)

↗ [Feature Engineering](../🌌%20Knowledge%20Representation%20(Syntax%20Level)%20and%20Reasoning%20(KRR)/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20(ANN)%20&%20Deep%20Learning/1️⃣%20Datasets%20Preparation/Data%20Preprocessing/Feature%20Engineering/Feature%20Engineering.md)

↗ [Objective & Cost & Loss Functions](../🌌%20Knowledge%20Representation%20(Syntax%20Level)%20and%20Reasoning%20(KRR)/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20(ANN)%20&%20Deep%20Learning/3️⃣%20Model%20Training%20(Classical%20ML%20&%20NN)/Model%20Tuning%20&%20Hyperparameter%20Optimization%20(HPO)/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)

↗ [Data Science](../../../../Data-Oriented%20&%20Human-Centered%20Technologies/Data%20Science/Data%20Science.md)
↗ [Data Mining](../../../../Data-Oriented%20&%20Human-Centered%20Technologies/Data%20Science/⛏️%20Data%20Mining/Data%20Mining.md)

↗ [Transfer Learning](../🌌%20Knowledge%20Representation%20(Syntax%20Level)%20and%20Reasoning%20(KRR)/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20(ANN)%20&%20Deep%20Learning/3️⃣%20Model%20Training%20(Classical%20ML%20&%20NN)/Transfer%20Learning.md)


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
> ↗ [Information Theory](../../../../🧮%20Mathematics/🥸%20Information%20Theory/Information%20Theory.md)
> ↗ [Objective & Cost & Loss Functions](../🌌%20Knowledge%20Representation%20(Syntax%20Level)%20and%20Reasoning%20(KRR)/🌊%20Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20(ANN)%20&%20Deep%20Learning/3️⃣%20Model%20Training%20(Classical%20ML%20&%20NN)/Model%20Tuning%20&%20Hyperparameter%20Optimization%20(HPO)/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)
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



## Contrastive Learning 



## Similarity-Based Learning



## Ref
