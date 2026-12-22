# Model Tuning & Hyperparameter Optimization (HPO)

[TOC]



## Res
### Related Topics
↗ [Statistical (Data-Driven) Learning & Machine Learning (ML)](../../../../Statistical%20%28Data-Driven%29%20Learning%20&%20Machine%20Learning%20%28ML%29/Statistical%20%28Data-Driven%29%20Learning%20&%20Machine%20Learning%20%28ML%29.md)
↗ [LLM Training, Utilization, and Evaluation](../../../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/LLM%20Training,%20Utilization,%20and%20Evaluation/LLM%20Training,%20Utilization,%20and%20Evaluation.md)

↗ [Mathematical Optimization (Programming)](../../../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧑‍🦯‍➡️%20Operations%20Research%20%28OR%29%20&%20Optimization%20&%20Rational%20Decision-Making/Mathematical%20Optimization%20%28Programming%29/Mathematical%20Optimization%20%28Programming%29.md)
↗ [Numerical Optimization](../../../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧑‍🦯‍➡️%20Operations%20Research%20%28OR%29%20&%20Optimization%20&%20Rational%20Decision-Making/Mathematical%20Optimization%20%28Programming%29/🦋%20Optimization%20Algorithms%20&%20Computation/🐟%20Numerical%20Optimization/Numerical%20Optimization.md)


### Other Resources
【9.1 模型调参【斯坦福21秋季：实用机器学习中文版】】 https://www.bilibili.com/video/BV1vQ4y1e7LF/?share_source=copy_web&vd_source=7740584ebdab35221363fc24d1582d9d



## Intro
> [!links]
> ↗ [Supervised Learning](../../../../Statistical%20%28Data-Driven%29%20Learning%20&%20Machine%20Learning%20%28ML%29/Supervised%20Learning/Supervised%20Learning.md)
> ↗ [Unsupervised Learning](../../../../Statistical%20%28Data-Driven%29%20Learning%20&%20Machine%20Learning%20%28ML%29/Unsupervised%20Learning/Unsupervised%20Learning.md)
> ↗ [Reinforcement Learning (RL) & Sequential Decision Making](../../../../Statistical%20%28Data-Driven%29%20Learning%20&%20Machine%20Learning%20%28ML%29/Reinforcement%20Learning%20%28RL%29%20&%20Sequential%20Decision%20Making/Reinforcement%20Learning%20%28RL%29%20&%20Sequential%20Decision%20Making.md)

> [!links]
> ↗ [Models of Computation & Abstract Machines & Beyond](../../../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🤼‍♀️%20Mathematical%20Logic%20%28Foundations%20of%20Mathematics%29/😶‍🌫️%20Theory%20of%20Computation/📍%20Models%20of%20Computation%20&%20Abstract%20Machines%20&%20Beyond/Models%20of%20Computation%20&%20Abstract%20Machines%20&%20Beyond.md)
> 
> ![](../../../../../../../../../../../Assets/Pics/Pasted%20image%2020260318160336.png)
> <small><a>https://www.activestate.com/blog/neural-network-showdown-tensorflow-vs-pytorch/</a></small>
> 
> ![](../../../../../../../../../../../Assets/Pics/Pasted%20image%2020260317221514.png)
> <small><a>https://towardsdatascience.com/the-concept-of-artificial-neurons-perceptrons-in-neural-networks-fab22249cbfc/</a></small>

![](../../../../../../../../../../../Assets/Pics/Pasted%20image%2020260809132349.png)
<small>Example training process for neural networks supervised learning. <br> <a>https://medium.com/data-science-365/overview-of-a-neural-networks-learning-process-61690a502fa</a></small>


### Hyper Parameters
 >[!links]
 >Common LLM Hyperparameters Summery:
 >↗ [LLM Training, Utilization, and Evaluation](../../../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/LLM%20Training,%20Utilization,%20and%20Evaluation/LLM%20Training,%20Utilization,%20and%20Evaluation.md)

The weights that are being adjusted by our optimization algorithms are called “parameters”, and neural networks are known as “parameterized models”.

There is another dimension of neural networks that must be “optimized” as well to get good results, called ”hyperparameters”. This is related to the design of the neural network. Important hyperparameters include:
- Architecture (Dense networks, Long-Short-Term Memories, Convolutional Neural Networks, Autoencoders, Generative-Adversarial Networks, etc)
- \# of input nodes (usually constraints by the problem itself) §Input and output encoding.
- \# of hidden layers.
- Size of each hidden layer.
- Loss functions
- Transfer functions.
- Optimization functions and their parameters (learning rate, momentum, etc.)
- Dropouts and Regularizers.


### Model Tuning Metrics



## Manual Hyperparameter Tuning



## Automated Machine Learning (AutoML)
> 🔗 https://en.wikipedia.org/wiki/Automated_machine_learning

**Automated machine learning** (**AutoML**) is the process of [automating](https://en.wikipedia.org/wiki/Automation "Automation") the tasks of applying [machine learning](https://en.wikipedia.org/wiki/Machine_learning "Machine learning") to real-world problems. It is the combination of automation and ML.

AutoML potentially includes every stage from beginning with a raw dataset to building a machine learning model ready for deployment. AutoML was proposed as an [artificial intelligence](https://en.wikipedia.org/wiki/Artificial_intelligence "Artificial intelligence")-based solution to the growing challenge of applying machine learning. The high degree of automation in AutoML aims to allow non-experts to make use of machine learning models and techniques without requiring them to become experts in machine learning. Automating the process of applying machine learning end-to-end additionally offers the advantages of producing simpler solutions, faster creation of those solutions, and models that often outperform hand-designed models.

Common techniques used in AutoML include [hyperparameter optimization](https://en.wikipedia.org/wiki/Hyperparameter_optimization "Hyperparameter optimization"), [meta-learning](https://en.wikipedia.org/wiki/Meta-learning_\(computer_science\) "Meta-learning (computer science)") and [neural architecture search](https://en.wikipedia.org/wiki/Neural_architecture_search "Neural architecture search").


### Automated Hyperparameter Tuning & HPO (HyperParameter Optimization)
> 🔗 https://en.wikipedia.org/wiki/Hyperparameter_optimization

In machine learning, hyperparameter optimization[1] or tuning is the problem of choosing a set of optimal hyperparameters for a learning algorithm. A hyperparameter is a parameter whose value is used to control the learning process, which must be configured before the process starts.[2][3]

Hyperparameter optimization determines the set of hyperparameters that yields an optimal model which minimizes a predefined loss function on a given data set.[4] The objective function takes a set of hyperparameters and returns the associated loss.[4] Cross-validation is often used to estimate this generalization performance, and therefore choose the set of values for hyperparameters that maximize it.[5]
#### Search Space
![](../../../../../../../../../../../Assets/Pics/Screenshot%202023-01-31%20at%206.20.27%20PM.png)
#### HPO algorithms: Black-box or Multi-fidelity
![](../../../../../../../../../../../Assets/Pics/Screenshot%202023-01-31%20at%206.23.16%20PM.png)

**Black-box**: treats a training job as a black-box in HPO:
- Completes the training process for each trial

**Multi-fidelity**: modifies the training job to speed up the search
- Train on subsampled datasets
- Reduce modelsize (e.g less \#layers, \#channels) 
- Stop bad configuration earlier
##### 🗃️ Black-box
###### Grid Search

###### Random Search

###### Bayesian Optimization (BO)

##### ↔️ Multi-Fidelity
###### Successive Halving

###### Hyperband


### NAS (Neural Architecture Search)
construct a good neural network model.

↗️ [NAS (Neural Architecture Search)](NAS%20%28Neural%20Architecture%20Search%29.md) 



## Hyperparameter Transferability
### Standard Parameterization (SP)
Optimal Learning Rate is Architecture-dependent:
![](../../../../../../../../../../../Assets/Pics/Screenshot%202026-10-07%20at%2021.41.36.png)


### Maximal Update Parameterization（μP）
> [!links]
> ↗ [Operators on Inner Product Space](../../../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧊%20Algebra/🎃%20Algebraic%20Structure%20&%20Abstract%20Algebra%20&%20Modern%20Algebra/Linear%20Algebra%20&%20Module-Like%20Algebraic%20Structure%20%28模%29/Vector%20&%20Vector%20Space%20%28Linear%20Space%29/Inner%20Product%20Space/Operators%20on%20Inner%20Product%20Space.md) "SVD"
> 
> ↗ [Probabilistic Models (Distributions) & Stochastic Process](../../../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧐%20Mathematical%20Analysis%20%28&%20Analytical%20Mathematics%29/📐%20Measures%20%28Measure%20Theory%29/📊%20Probability%20Theory%20&%20Statistics/🏌🏻‍♂️%20Probabilistic%20Models%20%28Distributions%29%20&%20Stochastic%20Process/Probabilistic%20Models%20%28Distributions%29%20&%20Stochastic%20Process.md)
> ↗ [Random Walk](../../../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧐%20Mathematical%20Analysis%20%28&%20Analytical%20Mathematics%29/📐%20Measures%20%28Measure%20Theory%29/📊%20Probability%20Theory%20&%20Statistics/🏌🏻‍♂️%20Probabilistic%20Models%20%28Distributions%29%20&%20Stochastic%20Process/Random%20Walk/Random%20Walk.md)
> 
> ↗ [Connectionist AI & Artificial Neural Networks (ANN) & Deep Learning](../../Connectionist%20AI%20&%20Artificial%20Neural%20Networks%20%28ANN%29%20&%20Deep%20Learning.md) "normalization - RMSNorm"

> [!links]
> 🔗 maximal update parametrization (µP)
> https://github.com/microsoft/mup
> 
> [arxiv.org/abs/2203.03466](https://arxiv.org/abs/2203.03466)
 >📄 Yang, Ge, et al. "Tuning large neural networks via zero-shot hyperparameter transfer." _Advances in Neural Information Processing Systems_ 34 (2021): 17084-17097.
 
> [!TIP] 🤖 GPT 6.0 Astra
> https://chatgpt.com/share/6ac646c9-21c8-83ec-a729-c7b2505c6c2c (lec4 optimization)
> 
> Probabilistic perspective:
> ... tbd
> 
> Geometry perspective:
> $$\operatorname{RMS}(y) \le \underbrace{ \sqrt{ \frac{d_{\text{in}}}{d_{\text{out}}} } }_{\text{dimension effect}} \cdot \underbrace{ \|W\|_2 }_{\text{matrix amplification}} \cdot \underbrace{ \operatorname{RMS}(x) }_{\text{input scale}}.$$
> output scale 来自三件事：
> 1. 输入本身有多大；
> 2. 矩阵有多能放大；
> 3. input/output width 比例是多少。
> 
> μP 真正研究的就是：
> - 当模型 width 改变时，learning rate、初始化、weight update 应该怎样随 width 缩放，才能保持相似的 training dynamics？
> - 当 $d_{\text{in}}$、$d_{\text{out}}$ 改变时，$\|W\|_2$应该怎么跟着变，才能让 output RMS 保持稳定？
> 	- Stable features: $\operatorname{RMS}(Wx)=O(1)$
> - 对于 $\|\Delta W\|_2$ 同理
> 	- non-vanishing learning: $\operatorname{RMS}(\Delta Wx)=O(1)$

**Motivation**: 
- Stable optimum hyperparameters across scale (μTransfer)
- Improved loss at large scale due to improved hyperparameter tuning
- Stable training – significantly decreased danger of instability at large scale
- More predictable scaling due to μTransfer

**Basic idea**: if every operation in a model is controlled such that the outputs do not scale with model width, then we can change the model width without changing overall training dynamics.
- Forward activation calculation
- Backward gradient propagation
- Updates of the weights

![](../../../../../../../../../../../Assets/Pics/Screenshot%202026-10-07%20at%2021.49.09.png)

**Approach**
- Controlling the initialization
- Controlling the training

Deriving the maximal update principle
- **Stable features**: Their typical size stays bounded as width increases.
- **Non-vanishing learning**: A step still changes features by a useful amount.
- “Maximal” means the largest stable order as width grows.

**Solution**:
- control $\|\Delta W\|$ and $\|W\|$.
Deriving the $\mu P$ principle:
- $\operatorname{RMS}(y) \le \underbrace{ \sqrt{ \frac{d_{\text{in}}}{d_{\text{out}}} } }_{\text{dimension effect}} \cdot \underbrace{ \|W\|_2 }_{\text{matrix amplification}} \cdot \underbrace{ \operatorname{RMS}(x) }_{\text{input scale}} \implies \|W\|_2=\Theta\left( \frac{d_{out}}{d_{in}} \right)$
- $\operatorname{RMS}(y) \le \underbrace{ \sqrt{ \frac{d_{\text{in}}}{d_{\text{out}}} } }_{\text{dimension effect}} \cdot \underbrace{ \|\Delta W\|_2 }_{\text{matrix amplification}} \cdot \underbrace{ \operatorname{RMS}(x) }_{\text{input scale}} \implies \|\Delta W\|_2=\Theta\left( \frac{d_{out}}{d_{in}} \right)$



## Ref
