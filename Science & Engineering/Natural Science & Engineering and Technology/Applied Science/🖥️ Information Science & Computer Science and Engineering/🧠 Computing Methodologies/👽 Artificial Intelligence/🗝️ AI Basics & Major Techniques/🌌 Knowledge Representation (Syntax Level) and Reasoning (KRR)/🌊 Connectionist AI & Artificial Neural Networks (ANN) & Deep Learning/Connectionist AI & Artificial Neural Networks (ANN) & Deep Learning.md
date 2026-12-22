# Connectionist AI & Artificial Neural Networks (ANN) & Deep Learning

[TOC]



## Res
### Related Topics
↗ [Information Theory](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🥸%20Information%20Theory/Information%20Theory.md)
↗ [Signal Processing](../../../../../🔑%20CS%20Core/EE%20Related%20Theories%20&%20Hardware%20Implementation/🍏%20Other%20EE%20Theories%20Related%20with%20CS/Signal%20Processing/Signal%20Processing.md)

↗ [Probability Theory & Statistics](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧐%20Mathematical%20Analysis%20%28&%20Analytical%20Mathematics%29/📐%20Measures%20%28Measure%20Theory%29/📊%20Probability%20Theory%20&%20Statistics/Probability%20Theory%20&%20Statistics.md)
↗ [Set Mapping & Function](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🤼‍♀️%20Mathematical%20Logic%20%28Foundations%20of%20Mathematics%29/🛒%20Set%20Theory%20&%20Axiomatic%20Set%20Theory/Set%20Mapping%20&%20Function/Set%20Mapping%20&%20Function.md)
↗ [Mathematical Analysis (& Analytical Mathematics)](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧐%20Mathematical%20Analysis%20%28&%20Analytical%20Mathematics%29/Mathematical%20Analysis%20%28&%20Analytical%20Mathematics%29.md)
↗ [Linear Algebra & Module-Like Algebraic Structure (模)](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧊%20Algebra/🎃%20Algebraic%20Structure%20&%20Abstract%20Algebra%20&%20Modern%20Algebra/Linear%20Algebra%20&%20Module-Like%20Algebraic%20Structure%20%28模%29/Linear%20Algebra%20&%20Module-Like%20Algebraic%20Structure%20%28模%29.md)

↗ [Neuroscience](../../../../../../Health%20Sciences%20and%20Medicine/Neuroscience/Neuroscience.md)

↗ [(Deep) Generative Models](../../Statistical%20%28Data-Driven%29%20Learning%20&%20Machine%20Learning%20%28ML%29/Probabilistic%20Modeling%20Distinction/🪽%20%28Deep%29%20Generative%20Models/%28Deep%29%20Generative%20Models.md)
↗ [LLM (Large Language Model)](../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/LLM%20%28Large%20Language%20Model%29.md)

↗ [AI (Data) Infrastructure & Machine Learning Systems](../../../🏗️%20AI%20%28Data%29%20Infrastructure%20&%20Machine%20Learning%20Systems/AI%20%28Data%29%20Infrastructure%20&%20Machine%20Learning%20Systems.md)
↗ [PyTorch](../../../🏗️%20AI%20%28Data%29%20Infrastructure%20&%20Machine%20Learning%20Systems/🛫%20Foundation%20Models%20&%20Development%20&%20SDKs/ML%20Programming%20&%20Frameworks/⭐️%20Python%20Based%20ML%20Libraries/📌%20PyTorch/PyTorch.md)
↗ [Tensorflow](../../../🏗️%20AI%20%28Data%29%20Infrastructure%20&%20Machine%20Learning%20Systems/🛫%20Foundation%20Models%20&%20Development%20&%20SDKs/ML%20Programming%20&%20Frameworks/Hybrid%20Languages%20&%20Cross%20Platforms/📌%20Tensorflow/Tensorflow.md)


### Learning Resource
#### Courses
🏫 [CS 231n Deep Learning for Computer Vision](../../../../../🗺%20CS%20Overview/💋%20Intro%20to%20Computer%20Science/👩🏼‍🏫%20Courses%20of%20Universities/Stanford/CS%20231n%20Deep%20Learning%20for%20Computer%20Vision/CS%20231n%20Deep%20Learning%20for%20Computer%20Vision.md)
🏫 https://cs230.stanford.edu
- Module 0: Preparation
	- [Software Setup](https://cs231n.github.io/setup-instructions/)
	- [Python / Numpy Tutorial (with Jupyter and Colab)](https://cs231n.github.io/python-numpy-tutorial/)
- Module 1: Neural Networks
	- [Image Classification: Data-driven Approach, k-Nearest Neighbor, train/val/test splits](https://cs231n.github.io/classification/)
		- L1/L2 distances, hyperparameter search, cross-validation
	- [Linear classification: Support Vector Machine, Softmax](https://cs231n.github.io/linear-classify/)
		- parameteric approach, bias trick, hinge loss, cross-entropy loss, L2 regularization, web demo
	- [Optimization: Stochastic Gradient Descent](https://cs231n.github.io/optimization-1/)
		- optimization landscapes, local search, learning rate, analytic/numerical gradient
	- [Backpropagation, Intuitions](https://cs231n.github.io/optimization-2/)
		- chain rule interpretation, real-valued circuits, patterns in gradient flow
	- [Neural Networks Part 1: Setting up the Architecture](https://cs231n.github.io/neural-networks-1/)
		- model of a biological neuron, activation functions, neural net architecture, representational power
	- [Neural Networks Part 2: Setting up the Data and the Loss](https://cs231n.github.io/neural-networks-2/)
		- preprocessing, weight initialization, batch normalization, regularization (L2/dropout), loss functions
	- [Neural Networks Part 3: Learning and Evaluation](https://cs231n.github.io/neural-networks-3/)
		- gradient checks, sanity checks, babysitting the learning process, momentum (+nesterov), second-order methods, Adagrad/RMSprop, hyperparameter optimization, model ensembles
	- [Putting it together: Minimal Neural Network Case Study](https://cs231n.github.io/neural-networks-case-study/)
		- minimal 2D toy data example
- Module 2: Convolutional Neural Networks
	- [Convolutional Neural Networks: Architectures, Convolution / Pooling Layers](https://cs231n.github.io/convolutional-networks/)
		- layers, spatial arrangement, layer patterns, layer sizing patterns, AlexNet/ZFNet/VGGNet case studies, computational considerations
	- [Understanding and Visualizing Convolutional Neural Networks](https://cs231n.github.io/understanding-cnn/)
		- tSNE embeddings, deconvnets, data gradients, fooling ConvNets, human comparisons
	- [Transfer Learning and Fine-tuning Convolutional Neural Networks](https://cs231n.github.io/transfer-learning/)

[CMU 11-785: Introduction to Deep Learning](https://csdiy.wiki/%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0/CMU11-785/)
- CMU 11-785 是一门非常“硬核”的深度学习核心课，整体风格扎实、节奏快、几乎没有“水内容”。课程从神经网络基础出发，逐步覆盖 CNN、RNN、Attention/Transformer、优化与泛化等核心主题，适合想把理论与实践一起打牢的同学。
- 这门课的学习体验更接近“研究生强度训练”：作业通常不只是套模板跑通，而是要求你理解模型行为、训练细节和实验设计。若你希望建立长期可迁移的深度学习能力（而非只会调几个现成 API），这门课的投入产出比很高。

[MIT 6.7960: Deep Learning](https://csdiy.wiki/%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0/MIT6-7960/)
- MIT 6.7960 的优势在于覆盖面相对更广：除了主流的 LLM/NLP 主线，也会涉及计算机视觉等任务与方法，适合希望建立“多方向通识”的学习者，而不是只押注单一赛道。
- 课程通常会把理论、模型设计和应用案例结合起来，帮助你理解“同一套深度学习思想”如何在不同任务中落地。对自学者来说，这门课的作业和项目也很适合做进阶练手。

[NYU DLSP21: NYU Deep Learning Spring 2021](https://csdiy.wiki/%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0/NYU-DLSP21/)
- 这门课最具辨识度的亮点是由 Yann LeCun 亲自授课。对很多同学而言，这是极少见的公开系统课程资源：可以完整地听到顶级学者从一线研究者视角讲解深度学习。
- 课程讲解兼顾理论与直觉，整体偏研究导向，适合已完成入门课后继续提升“问题意识”和“建模品味”。把它作为主线课程之外的高质量补充，会非常有价值。

🏫 [CS224N Natural Language Processing with Deep Learning](../../../../../🗺%20CS%20Overview/💋%20Intro%20to%20Computer%20Science/👩🏼‍🏫%20Courses%20of%20Universities/Stanford/CS224N%20Natural%20Language%20Processing%20with%20Deep%20Learning/CS224N%20Natural%20Language%20Processing%20with%20Deep%20Learning.md)
[CS224n: Natural Language Processing](https://csdiy.wiki/%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0/CS224n/)
- Stanford 的 NLP 入门课程，由自然语言处理领域的巨佬 Chris Manning 领衔教授。内容覆盖了词向量、RNN、LSTM、Seq2Seq 模型、机器翻译、注意力机制、Transformer 等等 NLP 领域的核心知识点。
- 5 个编程作业难度循序渐进，分别是词向量、word2vec 算法、Dependency parsing、机器翻译以及 Transformer 的 fine-tune。
- 最终的大作业是在 Stanford 著名的 SQuAD 数据集上训练 QA 模型，有学生的大作业甚至直接发表了顶会论文。

[CS224w: Machine Learning with Graphs](https://csdiy.wiki/%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0/CS224w/)

[CS285: Deep Reinforcement Learning](https://csdiy.wiki/%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0/CS285/)
CS285 这一课程现由 Sergey Levine 教授讲授，课程内容覆盖了深度强化学习领域的各方面内容，适合有一定机器学习基础的同学进行学习，具体要求包括了解马尔可夫决策过程（MDP）等。整门课程中含有较多的公式，上课前需要有一定的心理准备。此外，教授会根据每年最新的研究进展更新课程内容以及作业，课程中能感受到教授尝试将深度强化学习领域的所有基础知识以及最近的发展在短短的数节课中进行传达。

https://sites.google.com/view/berkeley-cs294-158-sp24/home
CS294-158-SP24 Deep Unsupervised Learning  | Spring 2024
About: This course will cover two areas of deep learning in which labeled data is not required: Deep Generative Models and Self-Supervised Learning.  Recent advances in generative models have made it possible to realistically model high-dimensional raw data such as natural images, audio waveforms and text corpora.  Strides in self-supervised learning have started to close the gap between supervised representation learning and unsupervised representation learning in terms of fine-tuning to unseen tasks.  This course will cover the theoretical foundations of these topics as well as their newly enabled applications.  
- If you want to peek ahead, this semester's offering will be fairly similar to [the previous offering](https://sites.google.com/view/berkeley-cs294-158-sp20/home).
- Instructors: [Pieter Abbeel](https://people.eecs.berkeley.edu/~pabbeel/), [Wilson Yan](https://wilson1yan.github.io/), [Kevin Frans](https://kvfrans.com/), [Philipp Wu](https://wuphilipp.github.io/)
#### Others
动手学深度学习, 李沐
🏠 https://zh.d2l.ai/index.html (ZH)
🏠 https://d2l.ai/index.html (EN)
🚧 https://github.com/d2l-ai/d2l-en (EN)
🚧 https://github.com/d2l-ai/d2l-zh (ZH)
👥 https://discuss.d2l.ai/c/chinese-version/16
🎬【跟着李沐【动手学深度学习】课程，大佬亲授全方面解读“花书”，带你从入门到精通（人工智能/深度学习/计算机视觉/图像处理）】 https://www.bilibili.com/video/BV1QP411j7jB/?share_source=copy_web&vd_source=7740584ebdab35221363fc24d1582d9d
- 面向中文读者的能运行、可讨论的深度学习教科书
- 含 PyTorch、NumPy/MXNet、TensorFlow 和 PaddlePaddle 实现
- 被全球 60 多个国家 400 多所大学用于教学

https://hrl.boyuai.com/chapter/intro
本书作者在上海交通大学致远学院和电子信息与电气工程学院为大三本科生开设强化学习课程。目前两个学院的强化学习课程在其培养方案中皆为 2 学分，包含了所有授课和实验的学时。在授课和批改学生的课程作业的过程中，我们发现强化学习对于学生和老师来说都是一个较难科目。对于学生，强化学习的理论部分属于机器学习大科目中进阶部分内容，涉及到的数学内容比一般有监督学习更加复杂，而对这些内容的真正理解离不开编程实验，没有第一手的编程实现和调试经验，很多强化学习的原理就无法真切体会。总得来说，对强化学习技术的扎实掌握离不开动手实践，而市面上目前尚未有较为权威的集强化学习原理和动手实践于一体的书籍。
基于在强化学习研究和教学中的浅薄经验，我们推出这本《动手学强化学习》，旨在探索一种更好的强化学习的教学方式，为中国强化学习的人才培养贡献一份力量。书中难免有错谬之处，还望广大读者不吝指正，我们感激不尽。

📖 花书 
https://www.deeplearningbook.org 花书官网  
https://github.com/exacity/deeplearningbook-chinese 花书中文版翻译  
https://github.com/MingchaoZhu/DeepLearning 花书原理推导及代码实现  
https://zhuanlan.zhihu.com/p/38431213 知乎花书各章笔记

🔥 📄 https://arc.net/folder/D0472A20-9C20-4D3F-B145-D2865C0A9FEE
Papers must know to understand the world of deep learning & AIGC

[Practical Deep Learning for Coders](https://course.fast.ai/) course from [fast.ai](https://www.fast.ai/)
This course is extremely practical and oriented in a top-down manner, meaning that you learn how to implement ideas in code and use all the relevant tools first, then dig deeper into the details afterwards to understand how everything works. If you’re new to the space and want to quickly get a working understanding of AI-related tools, how to use them, and how they work, start with these videos.

👍 👍 https://www.byhand.ai/
AI by Hand

https://www.fast.ai/
- **Courses**: [Practical Deep Learning for Coders](https://course.fast.ai/); [From Deep Learning Foundations to Stable Diffusion](https://course.fast.ai/Lessons/part2.html)
- **Software**: [fastai for PyTorch](https://docs.fast.ai/); [nbdev](https://nbdev.fast.ai/)
- **Book**: [Practical Deep Learning for Coders with fastai and PyTorch](https://www.amazon.com/Deep-Learning-Coders-fastai-PyTorch/dp/1492045527)
- **In the news**: [The Economist](https://www.economist.com/business/2018/10/25/new-schemes-teach-the-masses-to-build-ai); [The New York Times](https://www.nytimes.com/2018/11/18/technology/artificial-intelligence-language.html); [MIT Tech Review](https://www.technologyreview.com/s/611858/small-team-of-ai-coders-beats-googles-code/)

https://youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi&si=AUDMGwyz7-yL33Xd
Neural networks | 3Blue1Brown
- [But what is a neural network? | Deep learning chapter 1](https://youtu.be/aircAruvnKk?si=RiyEviyfGbC8YwS0)
- [Gradient descent, how neural networks learn | Deep Learning Chapter 2](https://youtu.be/IHZwWFHWa-w?si=DqZgN_65JZfHX-81)
- [Backpropagation, intuitively | Deep Learning Chapter 3](https://youtu.be/Ilg3gGewQ5U?si=yYl6Vi6Sb-NxWbh5)
- [Backpropagation calculus | Deep Learning Chapter 4](https://youtu.be/tIeHLnjs5U8?si=w84SrOkyDnMwKSk7)
- [Large Language Models explained briefly](https://youtu.be/LPZh9BOjkQs?si=7CRyWTVnx3BIGQGy)
- [Transformers, the tech behind LLMs | Deep Learning Chapter 5](https://youtu.be/wjZofJX0v4M?si=cLC36CWJiJPKQJgT)
	- 【【官方双语】GPT是什么？直观解释Transformer | 深度学习第5章-哔哩哔哩】 https://b23.tv/rcO76mO
- [Attention in transformers, step-by-step | Deep Learning Chapter 6](https://youtu.be/eMlx5fFNoYc?si=UqpVj1vDxOtWAnlc)
	- 【【官方双语】直观解释注意力机制，Transformer的核心 | 【深度学习第6章】-哔哩哔哩】 https://b23.tv/f0udg4P
- [How might LLMs store facts | Deep Learning Chapter 7](https://youtu.be/9-Jl0dxWQs8?si=jJPuNPfLV6AtWNJa)

👍 👍 👍Andrej Karpathy
🎬 [Neural Networks: Zero to Hero](https://youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ&si=zfnvhJmbQC26LAwN)
- https://youtu.be/VMj-3S1tku0?si=TDg1gcB9wF5OF3VK
	- The spelled-out intro to neural networks and backpropagation: building micrograd
- https://youtu.be/PaCmpygFfXo?si=Z845OJ-7Xo25WUeF
	- The spelled-out intro to language modeling: building makemore
- https://youtu.be/kCc8FmEb1nY?si=Dhj1moY2pHkyiCiT
	- Let's build GPT: from scratch, in code, spelled out.
- https://youtu.be/zduSFxRajkE?si=CjiI41S49hiXhUPs
	- Let's build the GPT Tokenizer
- https://youtu.be/l8pRSuU81PU?si=3E5YttKgEyNX5-Dg
	- Let's reproduce GPT-2 (124M)

Michael Nielsen
Neural Networks and Deep Learning

https://github.com/virtualxiaoman/MLDLRL?tab=readme-ov-file
Hello！这是我的学习笔记，主要是ML、DL、RL、CV、NLP、RS等AI相关的内容。笔记的仓库**可以直接下载下来看，无需经由我同意**。但是**请不要用于学习之外的用途**（比如不标注出处的转载、商业用途、大篇幅抄袭等），少量引用可以不注明出处，引用多了还是希望能注明出处是`virtual小满 https://github.com/virtualxiaoman/MLDLRL`。
1. [《鸢尾花书》](https://github.com/Visualize-ML) - 从加减乘除到机器学习
    - **推荐理由**：配图极其优秀，整体逻辑比较连贯，原理讲解很棒。我所见过的最想让你看懂的书籍，能看出作者的用心。
    - **缺陷**：有些啰嗦，没办法速通，代码写的也是一坨，甚至不肯格式化一下。
2. [《动手学深度学习》](https://zh.d2l.ai/) - 面向中文读者的能运行、可讨论的深度学习教科书，简称d2l
    - **推荐理由**：深度学习实操，除了部分大一点的模型我的电脑太辣鸡直接爆显存之外，基本都能直接运行，而且原理的讲解确实牛逼，社区也不错。
    - **缺陷**：虽然是中文，但是很有机翻的感觉。什么都放在d2l.py里了，代码逻辑比较混乱，需要自己重构一部分代码，但是起码也算是我目前见过的代码写得比较好的了。
3. [李宏毅深度学习教程 LeeDL Tutorial](https://github.com/datawhalechina/leedl-tutorial) - 李宏毅的深度学习课程
    - **推荐理由**：不是入门书，可以先看d2l再看这个。这个书提及了很多细节与问题，更多的是启发性思考，主要是讲解一些深度学习的原理。
    - **缺陷**：没有代码实现，然后感觉就是他的课的文字版，有些地方都没校验就直接放上去了，需要自己去看源视频。（因为我自己不喜欢看视频来学习，所以我看的是这个书，视频还是很不错的）
4. [Easier_DataScience](https://github.com/virtualxiaoman/Easier_DataScience) - [自荐]我写的一些便于MLDL等AI相关的module或是一些demo，希望调用或复用的时候更方便
    - **推荐理由**：方便调用，不用每次都写一遍
    - **缺陷**：还在更新中，有些模块还没写完或者还没测试，部分代码逻辑可能不够清晰，就当是自己的练手了。
5. [雷明-机器学习的数学](https://www.epubit.com/bookDetails?id=UB7812edb26d3f9) - 机器学习的数学基础
    - **推荐理由**：数学推导比较详细，适合想要深入了解的人。
    - **缺陷**：没图，全是公式。另外目前还没在网上找到电子书，我是买的纸质的。


### Other Resources
https://github.com/CastleDream/ValuedBook
深度学习过程中涉及到的一些从前本科学习过的内容的电子书
- [1. 基础知识](https://github.com/CastleDream/ValuedBook#1-%E5%9F%BA%E7%A1%80%E7%9F%A5%E8%AF%86)
    - [1.1 高等数学](https://github.com/CastleDream/ValuedBook#11-%E9%AB%98%E7%AD%89%E6%95%B0%E5%AD%A6)
    - [1.2 离散数学(图论)](https://github.com/CastleDream/ValuedBook#12-%E7%A6%BB%E6%95%A3%E6%95%B0%E5%AD%A6%E5%9B%BE%E8%AE%BA)
    - [1.3 线性代数](https://github.com/CastleDream/ValuedBook#13-%E7%BA%BF%E6%80%A7%E4%BB%A3%E6%95%B0)
    - [1.4 概率论与数理统计（信息论）](https://github.com/CastleDream/ValuedBook#14-%E6%A6%82%E7%8E%87%E8%AE%BA%E4%B8%8E%E6%95%B0%E7%90%86%E7%BB%9F%E8%AE%A1%E4%BF%A1%E6%81%AF%E8%AE%BA)
    - [1.5 数据结构](https://github.com/CastleDream/ValuedBook#15-%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84)
    - [1.6 数据库](https://github.com/CastleDream/ValuedBook#16-%E6%95%B0%E6%8D%AE%E5%BA%93)
    - [1.7 操作系统](https://github.com/CastleDream/ValuedBook#17-%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F)
    - [1.8 计算机网络](https://github.com/CastleDream/ValuedBook#18-%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%BD%91%E7%BB%9C)
    - [1.9 算法](https://github.com/CastleDream/ValuedBook#19-%E7%AE%97%E6%B3%95)
    - [1.10 计算机组成原理](https://github.com/CastleDream/ValuedBook#110-%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%BB%84%E6%88%90%E5%8E%9F%E7%90%86)
    - [1.11 计算机系统结构](https://github.com/CastleDream/ValuedBook#111-%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%B3%BB%E7%BB%9F%E7%BB%93%E6%9E%84)
    - [1.12 数字电路与逻辑设计](https://github.com/CastleDream/ValuedBook#112-%E6%95%B0%E5%AD%97%E7%94%B5%E8%B7%AF%E4%B8%8E%E9%80%BB%E8%BE%91%E8%AE%BE%E8%AE%A1)
    - [1.13 王道408考研书籍](https://github.com/CastleDream/ValuedBook#113-%E7%8E%8B%E9%81%93408%E8%80%83%E7%A0%94%E4%B9%A6%E7%B1%8D)
- [2. 工作需求——C++，算法等](https://github.com/CastleDream/ValuedBook#2-%E5%B7%A5%E4%BD%9C%E9%9C%80%E6%B1%82c%E7%AE%97%E6%B3%95%E7%AD%89)
    - [2.1 程序编译链接/计算机内存](https://github.com/CastleDream/ValuedBook#21-%E7%A8%8B%E5%BA%8F%E7%BC%96%E8%AF%91%E9%93%BE%E6%8E%A5%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%86%85%E5%AD%98)
    - [2.2 C/C++/Cmake相关/编译原理](https://github.com/CastleDream/ValuedBook#22--cccmake%E7%9B%B8%E5%85%B3%E7%BC%96%E8%AF%91%E5%8E%9F%E7%90%86)
    - [2.3 医学ITK/VTK相关](https://github.com/CastleDream/ValuedBook#23-%E5%8C%BB%E5%AD%A6itkvtk%E7%9B%B8%E5%85%B3)
    - [2.4 语音](https://github.com/CastleDream/ValuedBook#24-%E8%AF%AD%E9%9F%B3)
- [3. 深度学习和计算机视觉](https://github.com/CastleDream/ValuedBook#3-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E5%92%8C%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89)
    - [3.1 深度学习和机器学习](https://github.com/CastleDream/ValuedBook#31-%E6%B7%B1%E5%BA%A6%E5%AD%A6%E4%B9%A0%E5%92%8C%E6%9C%BA%E5%99%A8%E5%AD%A6%E4%B9%A0)
    - [3.2 计算机视觉](https://github.com/CastleDream/ValuedBook#32-%E8%AE%A1%E7%AE%97%E6%9C%BA%E8%A7%86%E8%A7%89)
    - [3.3 高性能计算](https://github.com/CastleDream/ValuedBook#33-%E9%AB%98%E6%80%A7%E8%83%BD%E8%AE%A1%E7%AE%97)
    - [3.4 PCL点云](https://github.com/CastleDream/ValuedBook#34-pcl%E7%82%B9%E4%BA%91)
    - [3.5 医学影像重建](https://github.com/CastleDream/ValuedBook#35-%E5%8C%BB%E5%AD%A6%E5%BD%B1%E5%83%8F%E9%87%8D%E5%BB%BA)
- [4. 优秀的github项目](https://github.com/CastleDream/ValuedBook#4-%E4%BC%98%E7%A7%80%E7%9A%84github%E9%A1%B9%E7%9B%AE)
    - [4.1 学习资料](https://github.com/CastleDream/ValuedBook#41-%E5%AD%A6%E4%B9%A0%E8%B5%84%E6%96%99)
    - [4.2 著名实验室](https://github.com/CastleDream/ValuedBook#42-%E8%91%97%E5%90%8D%E5%AE%9E%E9%AA%8C%E5%AE%A4)
    - [4.3 社畜救赎](https://github.com/CastleDream/ValuedBook#43-%E7%A4%BE%E7%95%9C%E6%95%91%E8%B5%8E)
    - [4.4 相关资源](https://github.com/CastleDream/ValuedBook#44-%E7%9B%B8%E5%85%B3%E8%B5%84%E6%BA%90)
- [5. 面试/Leetcode](https://github.com/CastleDream/ValuedBook#5-%E9%9D%A2%E8%AF%95leetcode)
- [6. 其他科学](https://github.com/CastleDream/ValuedBook#6-%E5%85%B6%E4%BB%96%E7%A7%91%E5%AD%A6)

https://distill.pub/

https://colah.github.io/

https://www.mit.edu/~amidi/
https://stanford.edu/~shervine/
- [15.003 ― Data Science Tools](https://www.mit.edu/~amidi/teaching/data-science-tools/)
- [15.003 - Modeling](https://www.mit.edu/~amidi/teaching/modeling/)
- [CS 221 ― Artificial Intelligence](https://stanford.edu/~shervine/teaching/cs-221/)
- [CS 229 ― Machine Learning](https://stanford.edu/~shervine/teaching/cs-229/)
- [CS 230 ― Deep Learning](https://stanford.edu/~shervine/teaching/cs-230/)
![](../../../../../../../../../Assets/Pics/Screenshot%202025-10-05%20at%2023.42.44.png)



## Intro
### Neuron, and The Connection of Information
↗ [Models of Computation & Abstract Machines & Beyond](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🤼‍♀️%20Mathematical%20Logic%20%28Foundations%20of%20Mathematics%29/😶‍🌫️%20Theory%20of%20Computation/📍%20Models%20of%20Computation%20&%20Abstract%20Machines%20&%20Beyond/Models%20of%20Computation%20&%20Abstract%20Machines%20&%20Beyond.md) "Artificial Neuron & Neuron Networks"

![computing.excalidraw | 800](../../../../../../../../../Assets/Illustrations/Philosophy/computing.excalidraw.md)

![|600](../../../../../../../../../Assets/Pics/Screenshot%202025-09-04%20at%2020.19.48.png)
<small><a>https://youtu.be/aircAruvnKk?si=RiyEviyfGbC8YwS0</a></small>

Features in data (数据特征): such **connections** between **informations** that leads to some semantic interpretation. 🤔


### Deep Learning & Artificial Neural Networks
> 📖 Artificial Intelligence: A Modern Approach, 4th ed.
> RUSSELL & NORVIG
> Chapter 22

**Deep learning** is a broad family of techniques for machine learning in which hypotheses take the form of complex algebraic circuits with tunable connection strengths. The word “deep” refers to the fact that the circuits are typically organized into many **layers**, which means that computation paths from inputs to outputs have many steps. Deep learning is currently the most widely used approach for applications such as visual object recognition, machine translation, speech recognition, speech synthesis, and image synthesis; it also plays a significant role in reinforcement learning applications (see Chapter 23).

Deep learning has its origins in early work that tried to model networks of neurons in the brain (McCulloch and Pitts, 1943) with computational circuits. For this reason, the networks trained by deep learning methods are often called **neural networks**, even though the resemblance to real neural cells and structures is superficial.

While the true reasons for the success of deep learning have yet to be fully elucidated, it has self-evident advantages over some of the methods covered in Chapter 19—particularly for high-dimensional data such as images. For example, although methods such as linear and logistic regression can handle a large number of input variables, the computation path from each input to the output is very short: multiplication by a single weight, then adding into the aggregate output. Moreover, the different input variables contribute independently to the output, without interacting with each other (Figure 22.1(a)). This significantly limits the expressive power of such models. They can represent only linear functions and boundaries in the input space, whereas most real-world concepts are far more complex.

![](../../../../../../../../../Assets/Pics/Screenshot%202026-02-21%20at%2021.05.30.png)

Decision lists and decision trees, on the other hand, allow for long computation paths that can depend on many input variables—but only for a relatively small fraction of the possible input vectors (Figure 22.1(b)). If a decision tree has long computation paths for a significant fraction of the possible inputs, it must be exponentially large in the number of input variables. The basic idea of deep learning is to train circuits such that the computation paths are long, allowing all the input variables to interact in complex ways (Figure 22.1(c)). These circuit models turn out to be sufficiently expressive to capture the complexity of real-world data for many important kinds of learning problems.

Section 22.1 describes simple feedforward networks, their components, and the essentials of learning in such networks. Section 22.2 goes into more detail on how deep networks are put together, and Section 22.3 covers a class of networks called convolutional neural networks that are especially important in vision applications. Sections 22.4 and 22.5 go into more detail on algorithms for training networks from data and methods for improving generalization. Section 22.6 covers networks with recurrent structure, which are well suited for sequential data. Section 22.7 describes ways to use deep learning for tasks other than supervised learning. Finally, Section 22.8 surveys the range of applications of deep learning.
#### Neural Network / Deep (Neural) Network (DNN)?
#neural_networks #deep_learning #DNN 

- **Neural Networks**: Slow learning, potentially very powerful, can learn very complex patterns. Can be prone to overfitting due to high density of the parameters.
- **Deep Networks**: Very large complex (neural) networks, but made up of many often heterogeneous types of networks that try to simplify the inputs, so that we can use a relatively small dense network to perform final decisions.


### The Technical Evolution of Neural Networks
↗ [The Development History of AI / 👉 Big Data, Deep Learning, AGI (2005–2017)](../../../The%20Development%20History%20of%20AI.md#👉%20Big%20Data,%20Deep%20Learning,%20AGI%20(2005–2017))
↗ [The Development History of AI /👉 From NLP to AGI: Boom of LLM (2017~)](../../../The%20Development%20History%20of%20AI.md#👉%20From%20NLP%20to%20AGI:%20Boom%20of%20LLM%20(2017~))
↗ [Natural Language Processing (NLP) /📜 A Brief History of The Technical Evolution Of Language Models](../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics.md#📜%20A%20Brief%20History%20of%20The%20Technical%20Evolution%20Of%20Language%20Models)
↗ [LLM (Large Language Model) /⭐ LLM Milestone Papers](../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/LLM%20%28Large%20Language%20Model%29.md#⭐%20LLM%20Milestone%20Papers)

![](../../../../../../../../../Assets/Pics/Screenshot%202025-09-01%20at%2010.56.49.png)
<small>
Zhao, W. X., Zhou, K., Li, J., Tang, T., Wang, X., Hou, Y., Min, Y., Zhang, B., Zhang, J., Dong, Z., Du, Y., Yang, C., Chen, Y., Chen, Z., Jiang, J., Ren, R., Li, Y., Tang, X., Liu, Z., … Wen, J.-R. (2025). A Survey of Large Language Models (arXiv:2303.18223). arXiv. <br><a>https://doi.org/10.48550/arXiv.2303.18223</a></small>



## Neural Network (NN) Basics & Foundations
> [!links]
> ↗ [Neural Network Models](2️⃣%20Neural%20Network%20Models%20🗿/Neural%20Network%20Models.md)

> [!TIP]
> https://youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi&si=AUDMGwyz7-yL33Xd
> Neural networks | 3Blue1Brown
> -  [But what is a neural network? | Deep learning chapter 1](https://youtu.be/aircAruvnKk?si=RiyEviyfGbC8YwS0)
> - [Gradient descent, how neural networks learn | Deep Learning Chapter 2](https://youtu.be/IHZwWFHWa-w?si=DqZgN_65JZfHX-81)
> - [Backpropagation, intuitively | Deep Learning Chapter 3](https://youtu.be/Ilg3gGewQ5U?si=yYl6Vi6Sb-NxWbh5)
> - [Backpropagation calculus | Deep Learning Chapter 4](https://youtu.be/tIeHLnjs5U8?si=w84SrOkyDnMwKSk7)
> - [Large Language Models explained briefly](https://youtu.be/LPZh9BOjkQs?si=7CRyWTVnx3BIGQGy)
> - [Transformers, the tech behind LLMs | Deep Learning Chapter 5](https://youtu.be/wjZofJX0v4M?si=cLC36CWJiJPKQJgT)
> - [Attention in transformers, step-by-step | Deep Learning Chapter 6](https://youtu.be/eMlx5fFNoYc?si=UqpVj1vDxOtWAnlc)
> - [How might LLMs store facts | Deep Learning Chapter 7](https://youtu.be/9-Jl0dxWQs8?si=jJPuNPfLV6AtWNJa)
> 
> 🔥 👍 https://youtu.be/VMj-3S1tku0?si=Yz0rVYWNIJqP39G1
> The spelled-out intro to neural networks and backpropagation | Andrej Karpathy
> This is the most step-by-step spelled-out explanation of backpropagation and training of neural networks. It only assumes basic knowledge of Python and a vague recollection of calculus from high school. Links:
> - micrograd on github: [https://github.com/karpathy/micrograd](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqblpTMk9PQTViUGt2RElMcEJNWmRTdkhUNnFRZ3xBQ3Jtc0ttV01BaEUtdW04bHF3UTlXNFQycWFiUUFjWGZ1TDZBWnNCWlA1WHpQckxmWE5rVHRvejNMWnFtd0k1M3JQRTN0RUhJRE5XSkRWeEVxeHNIc1VaTExVaXdxVVVUSUkwZEVJaXB3X3h4b0ZQNUJIR3dTUQ&q=https%3A%2F%2Fgithub.com%2Fkarpathy%2Fmicrograd&v=VMj-3S1tku0)
> - jupyter notebooks I built in this video: [https://github.com/karpathy/nn-zero-t...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbHFxeGdRcGVWdXhjLV9RbHQyZm94djdLYm4tUXxBQ3Jtc0tuS1JKOFBIcTRadWtVY1BBZFUtY3d6U09iZ29FcjR4R2c2MzgtSlRjZWlnOEkxUFUtVUlZaTNXSkFRUXJSaXBxNkVER3NSbTMzbG9iQnBuckl5WWNWU1hOUTdwSGtuNmNLbUhUNWg1c1dWanpCYkZNUQ&q=https%3A%2F%2Fgithub.com%2Fkarpathy%2Fnn-zero-to-hero%2Ftree%2Fmaster%2Flectures%2Fmicrograd&v=VMj-3S1tku0)
> - my website: [https://karpathy.ai](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbU9pTktUTXpQLU45U3AzbkZZdUlXUTdZZzdwQXxBQ3Jtc0ttQlU0QmJ3S05XNmJJYWFoa0ZNQmhQMnJUdGhlWG9RcDgtYzR4MUE2amhLLVBRQ2lzTTMyZUxtWG90bTU4a1pPWW9CaGY2dldoRXNweS1Qb3FFMzRsVDZYSVEyV0JoZVJfcE02N2pWVGJIVWVSdDlkNA&q=https%3A%2F%2Fkarpathy.ai%2F&v=VMj-3S1tku0)

![](../../../../../../../../../Assets/Pics/Screenshot%202023-01-28%20at%2012.50.14%20PM.png)


### 🎯 NN Modeling: Neuron and Neural Network
#### Mathematical Modeling of Neuron
↗ [Models of Computation & Abstract Machines & Beyond](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🤼‍♀️%20Mathematical%20Logic%20%28Foundations%20of%20Mathematics%29/😶‍🌫️%20Theory%20of%20Computation/📍%20Models%20of%20Computation%20&%20Abstract%20Machines%20&%20Beyond/Models%20of%20Computation%20&%20Abstract%20Machines%20&%20Beyond.md) "Artificial Neuron & Neuron Networks"

![](../../../../../../../../../Assets/Pics/Pasted%20image%2020260318160336.png)
<small><a>https://www.activestate.com/blog/neural-network-showdown-tensorflow-vs-pytorch/</a></small>

![](../../../../../../../../../Assets/Pics/Pasted%20image%2020260317221514.png)
<small><a>https://towardsdatascience.com/the-concept-of-artificial-neurons-perceptrons-in-neural-networks-fab22249cbfc/</a></small>

Linear Function
- ↗ [Linear Algebra & Module-Like Algebraic Structure (模)](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧊%20Algebra/🎃%20Algebraic%20Structure%20&%20Abstract%20Algebra%20&%20Modern%20Algebra/Linear%20Algebra%20&%20Module-Like%20Algebraic%20Structure%20%28模%29/Linear%20Algebra%20&%20Module-Like%20Algebraic%20Structure%20%28模%29.md)
- ↗ [Linear Map](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧊%20Algebra/🎃%20Algebraic%20Structure%20&%20Abstract%20Algebra%20&%20Modern%20Algebra/Linear%20Algebra%20&%20Module-Like%20Algebraic%20Structure%20%28模%29/Vector%20&%20Vector%20Space%20%28Linear%20Space%29/Linear%20Map.md)

Activation Function
- ↗ [Activation Functions (Transfer Functions)](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Activation%20Functions%20%28Transfer%20Functions%29.md)

↗ [Mathematical Analysis (& Analytical Mathematics)](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧐%20Mathematical%20Analysis%20%28&%20Analytical%20Mathematics%29/Mathematical%20Analysis%20%28&%20Analytical%20Mathematics%29.md)
↗ [Functional Analysis (泛函分析)](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧐%20Mathematical%20Analysis%20%28&%20Analytical%20Mathematics%29/🤯%20Advanced%20Analysis/Functional%20Analysis%20%28泛函分析%29/Functional%20Analysis%20%28泛函分析%29.md)
↗ [Function Approximation Theory](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧐%20Mathematical%20Analysis%20%28&%20Analytical%20Mathematics%29/🤯%20Advanced%20Analysis/Function%20Approximation%20Theory/Function%20Approximation%20Theory.md) "Universal Approximation Theorem"
#### Perceptron
> 🔗 https://medium.com/@abhishekjainindore24/perceptron-vs-neuron-single-layer-perceptron-and-multi-layer-perceptron-68ce4e8db5ea

A **perceptron** is the earliest form of a neural network unit, introduced by **Frank Rosenblatt** in 1958. It is a **binary classifier** that makes predictions based on a linear combination of input features. The perceptron algorithm was one of the first algorithms used to implement a simple neural network.

![](../../../../../../../../../Assets/Pics/Pasted%20image%2020260318161242.png)
<small><a>https://medium.com/@abhishekjainindore24/perceptron-vs-neuron-single-layer-perceptron-and-multi-layer-perceptron-68ce4e8db5ea</a></small>
##### MLP (Multi Layer Perceptrons)
![](../../../../../../../../../Assets/Pics/Screenshot%202023-01-29%20at%2012.54.02%20AM.png)
<small>fully connected, dense layer</small>

![](../../../../../../../../../Assets/Pics/Pasted%20image%2020260318161516.png)
<small><a>https://medium.com/@abhishekjainindore24/perceptron-vs-neuron-single-layer-perceptron-and-multi-layer-perceptron-68ce4e8db5ea</a></small>
#### Feed-Forward Neural Networks (FFNN)
> [!links]
> ↗ [Activation Functions (Transfer Functions)](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Activation%20Functions%20%28Transfer%20Functions%29.md)

> 📖 Artificial Intelligence: A Modern Approach, 4th ed.
> RUSSELL & NORVIG
> Chapter 22.1

A feedforward network, as the name suggests, has connections only in one direction—that is, it forms a directed acyclic graph with designated input and output nodes. Each node computes a function of its inputs and passes the result to its successors in the network. Information flows through the network from the input nodes to the output nodes, and there are no loops.

A recurrent network, on the other hand, feeds its intermediate or final outputs back into its own inputs. This means that the signal values within the network form a dynamical system that has internal state or memory. We will consider recurrent networks in Section 22.6.

Boolean circuits, which implement Boolean functions, are an example of feedforward networks. In a Boolean circuit, the inputs are limited to 0 and 1, and each node implements a simple Boolean function of its inputs, producing a 0 or a 1. In neural networks, input values are typically continuous, and nodes take continuous inputs and produce continuous outputs. Some of the inputs to nodes are parameters of the network; the network learns by adjusting the values of these parameters so that the network as a whole fits the training data.


### 🎯 NN Training: Gradient Descent & Back-propagation
> [!links]
> ↗ [Model Training (Classical ML & NN)](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Training%20%28Classical%20ML%20&%20NN%29.md)
> ↗ [Model Tuning & Hyperparameter Optimization (HPO)](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29.md)
> ↗ [Model Validation & Metrics](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Validation%20&%20Metrics/Model%20Validation%20&%20Metrics.md)
#### Parameter Initialization
```md
GPT 6.1Sol

https://docs.pytorch.org/docs/2.15/nn.init.html?utm_source=chatgpt.com


Deep Learning Parameter Initialization — Concept Map
│
├── 1. Basic Initialization
│   ├── Zero / Constant
│   │   └── For biases and special layers; hidden weights need symmetry breaking
│   └── Random (Uniform / Gaussian)
│       └── Requires careful scale selection; poor deep-network default
│
├── 2. Variance-Scaling Initialization [Core Methods]
│   │   Goal: Stabilize forward activations and backward gradients
│   │
│   ├── Xavier / Glorot → Tanh, Linear; also used with Sigmoid
│   │   ├── Normal:  $Var(W) = 2/(n_{in}+n_{out})$
│   │   └── Uniform: $U(-a,a)$, $a=\sqrt{6/(n_{in}+n_{out})}$
│   │
│   ├── He / Kaiming → ReLU, LeakyReLU, PReLU
│   │   ├── Normal:  $Var(W) = 2/[(1+\alpha^2)n_{in}]$
│   │   └── Uniform: $U(-a,a)$, $a=\sqrt{6/[(1+\alpha^2)n_{in}]}$
│   │       ($\alpha=0$ for ReLU; negative slope otherwise)
│   │
│   └── LeCun → SELU / Self-Normalizing Networks
│       ├── Normal:  $Var(W) = 1/n_{in}$
│       └── Uniform: $U(-a,a)$, $a=\sqrt{3/n_{in}}$
│
├── 3. Structural & Architecture-Aware Initialization
│   ├── Orthogonal → (Semi-)orthogonal matrices; useful for RNNs
│   │   └── Preserves norms in linear mappings, not universally
│   ├── Identity / Dirac → Identity mappings (IRNN / CNN)
│   ├── Gate-Aware → LSTM forget-gate bias often initialized to 1
│   └── Residual-Aware → Deep residual networks
│       ├── Zero-init last branch scale → Starts near identity
│       └── Fixup / ReZero / LayerScale / DeepNorm
│           → Control residual contribution and training stability
│
├── 4. Data-Dependent Initialization
│   ├── LSUV → Orthogonal init + layerwise unit-variance calibration
│   └── ActNorm → Initialize scale/shift from batch statistics
│
├── 5. Transformer & Large-Scale Initialization
│   ├── Small Gaussian / Truncated Normal
│   │   └── Model-specific std (e.g., 0.02); truncation resamples tails
│   ├── Depth-Scaled Initialization
│   │   └── GPT-2 residual projections:
│   │       $\sigma_{res}=\sigma_0/\sqrt{2L}$, $L$ = number of blocks
│   └── Width-Aware Parameterization ($\mu P$)
│       └── Coordinates initialization and learning-rate scaling
│           across model widths
│
├── 6. Parameter-Specific Conventions
│   ├── Biases → Usually 0 (with gate-specific exceptions)
│   ├── LayerNorm / BatchNorm → Scale = 1, Shift = 0
│   └── Embeddings / Output Heads → Model-specific scaling or tying
│
└── 7. Pre-trained Weight Transfer [Separate Paradigm]
    └── Load pretrained weights → Fine-tuning / Transfer Learning

Key Principles
├── Symmetry breaking → Avoid identical hidden-neuron weights
├── Signal propagation → Control activation and gradient scales
├── Fan mode → $fan_{in}$ for forward, $fan_{out}$ for backward stability
├── Architecture matters → Activation, depth, residual paths, gates
└── No universal best initializer → Match initialization to the model
```
#### Loss Function & Objective Function
> [!links]
> ↗ [Objective & Cost & Loss Functions](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)

A loss function $Loss(x,y,w)$ quantifies how unhappy we are with the weights $w$ of the model in the prediction task of output $y$ from input $x$. It is a quantity we want to minimize during the training process.
#### Optimization: Gradient Descent & Back-propagation (and Beyond)⭐ ⭐
> [!links]
> ↗ [Information Theory](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🥸%20Information%20Theory/Information%20Theory.md)
> ↗ [Probability Theory & Statistics](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧐%20Mathematical%20Analysis%20%28&%20Analytical%20Mathematics%29/📐%20Measures%20%28Measure%20Theory%29/📊%20Probability%20Theory%20&%20Statistics/Probability%20Theory%20&%20Statistics.md)
> 
> ---
> 
> ↗ [Differential Calculus & Derivative of Function](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧐%20Mathematical%20Analysis%20%28&%20Analytical%20Mathematics%29/Differential%20Calculus%20&%20Derivative%20of%20Function/Differential%20Calculus%20&%20Derivative%20of%20Function.md)
> ↗ [Model Tuning & Hyperparameter Optimization (HPO)](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29.md)
> 
> ![](../../../../../../../../../Assets/Pics/Pasted%20image%2020260809132349.png)
> <small>Example training process for neural networks supervised learning. <br> <a>https://medium.com/data-science-365/overview-of-a-neural-networks-learning-process-61690a502fa</a></small>
> 
> ↗ [Optimizers & Model Optimization](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Optimizers%20&%20Model%20Optimization.md) ⭐
> ↗ [Objective & Cost & Loss Functions](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)
> 
> ↗ [First-Order & Gradient Methods](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🧑‍🦯‍➡️%20Operations%20Research%20%28OR%29%20&%20Optimization%20&%20Rational%20Decision-Making/Mathematical%20Optimization%20%28Programming%29/🦋%20Optimization%20Algorithms%20&%20Computation/🐟%20Numerical%20Optimization/First-Order%20&%20Gradient%20Methods/First-Order%20&%20Gradient%20Methods.md)

> [!TIP]
> https://youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi&si=AUDMGwyz7-yL33Xd
> Neural networks | 3Blue1Brown
> -  [But what is a neural network? | Deep learning chapter 1](https://youtu.be/aircAruvnKk?si=RiyEviyfGbC8YwS0)
> - [Gradient descent, how neural networks learn | Deep Learning Chapter 2](https://youtu.be/IHZwWFHWa-w?si=DqZgN_65JZfHX-81)
> - [Backpropagation, intuitively | Deep Learning Chapter 3](https://youtu.be/Ilg3gGewQ5U?si=yYl6Vi6Sb-NxWbh5)
> - [Backpropagation calculus | Deep Learning Chapter 4](https://youtu.be/tIeHLnjs5U8?si=w84SrOkyDnMwKSk7)
> 
> 🔥 👍 https://youtu.be/VMj-3S1tku0?si=Yz0rVYWNIJqP39G1
> The spelled-out intro to neural networks and backpropagation | Andrej Karpathy
> This is the most step-by-step spelled-out explanation of backpropagation and training of neural networks. It only assumes basic knowledge of Python and a vague recollection of calculus from high school. Links:
> - 👍 micrograd on github: [https://github.com/karpathy/micrograd](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqblpTMk9PQTViUGt2RElMcEJNWmRTdkhUNnFRZ3xBQ3Jtc0ttV01BaEUtdW04bHF3UTlXNFQycWFiUUFjWGZ1TDZBWnNCWlA1WHpQckxmWE5rVHRvejNMWnFtd0k1M3JQRTN0RUhJRE5XSkRWeEVxeHNIc1VaTExVaXdxVVVUSUkwZEVJaXB3X3h4b0ZQNUJIR3dTUQ&q=https%3A%2F%2Fgithub.com%2Fkarpathy%2Fmicrograd&v=VMj-3S1tku0)
> - jupyter notebooks I built in this video: [https://github.com/karpathy/nn-zero-t...](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbHFxeGdRcGVWdXhjLV9RbHQyZm94djdLYm4tUXxBQ3Jtc0tuS1JKOFBIcTRadWtVY1BBZFUtY3d6U09iZ29FcjR4R2c2MzgtSlRjZWlnOEkxUFUtVUlZaTNXSkFRUXJSaXBxNkVER3NSbTMzbG9iQnBuckl5WWNWU1hOUTdwSGtuNmNLbUhUNWg1c1dWanpCYkZNUQ&q=https%3A%2F%2Fgithub.com%2Fkarpathy%2Fnn-zero-to-hero%2Ftree%2Fmaster%2Flectures%2Fmicrograd&v=VMj-3S1tku0)
> - my website: [https://karpathy.ai](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbU9pTktUTXpQLU45U3AzbkZZdUlXUTdZZzdwQXxBQ3Jtc0ttQlU0QmJ3S05XNmJJYWFoa0ZNQmhQMnJUdGhlWG9RcDgtYzR4MUE2amhLLVBRQ2lzTTMyZUxtWG90bTU4a1pPWW9CaGY2dldoRXNweS1Qb3FFMzRsVDZYSVEyV0JoZVJfcE02N2pWVGJIVWVSdDlkNA&q=https%3A%2F%2Fkarpathy.ai%2F&v=VMj-3S1tku0)

> 🤖 GPT 6.1 Sol

```tikz
\begin{document}
\begin{tikzpicture}[
    section/.style={
        draw=gray,
        line width=0.9pt,
        rounded corners=3pt,
        align=center,
        text width=4.4cm,
        minimum height=2.65cm,
        inner sep=6pt
    },
    stage/.style={
        draw=gray,
        line width=0.9pt,
        rounded corners=3pt,
        align=center,
        text width=5.1cm,
        minimum height=1.2cm,
        inner sep=6pt
    },
    theory/.style={
        draw=gray,
        line width=0.9pt,
        rounded corners=3pt,
        align=center,
        text width=4.4cm,
        minimum height=1.7cm,
        inner sep=6pt
    },
    connector/.style={
        ->,
        draw=gray,
        line width=1.0pt
    }
]

% Title
\node[font=\large\bfseries] at (0,6.0) {
    Learning Framework
};

% Learning Goals
\node[section] (goals) at (-3.1,4.5) {};

\node[align=center] at (-3.1,4.88) {
    \textbf{Learning Goals}\\[4pt]
    {\footnotesize Learning outcomes and}\\
    {\footnotesize evaluation criteria}
};

% Representation Learning
\node[
    draw=gray,
    line width=0.7pt,
    rounded corners=2pt,
    align=center,
    minimum width=3.65cm,
    minimum height=0.53cm,
    font=\small
] at (-3.1,3.78) {
    Representation Learning
};

% Model / Architecture
\node[section] (model) at (3.1,4.5) {
    \textbf{Model / Architecture}\\[6pt]
    {\footnotesize Hypothesis space}\\
    {\footnotesize and parameterization}
};

% Training Objective
\node[stage] (objective) at (0,2.05) {
    \textbf{Training Objective}\\[5pt]
    $\mathcal{L}(\theta;\mathcal{D})$
};

% Optimization
\node[stage] (optimization) at (0,0.24) {
    \textbf{Optimization}\\[5pt]
    $\theta^\star\in
    \arg\min_{\theta\in\Theta}
    \mathcal{L}(\theta;\mathcal{D})$
};

% Main workflow
\draw[connector]
    (goals.south) -- (objective.north west);

\draw[connector]
    (model.south) -- (objective.north east);

\draw[connector]
    (objective.south) -- (optimization.north);

% Theoretical Foundations
\draw[
    gray,
    dashed,
    line width=0.8pt
] (-5.7,-0.83) -- (5.7,-0.83);

\node[font=\bfseries] at (0,-1.30) {
    Cross-Cutting Theoretical Foundations
};

% Probability Theory
\node[theory] at (-3.1,-2.65) {
    \textbf{Probability Theory}\\[5pt]
    {\footnotesize Randomness and distributions}\\[2pt]
    {\footnotesize Conditional dependence}\\[2pt]
    {\footnotesize Probabilistic inference}
};

% Information Theory
\node[theory] at (3.1,-2.65) {
    \textbf{Information Theory}\\[5pt]
    {\footnotesize Uncertainty and information}\\[2pt]
    {\footnotesize Statistical dependence}\\[2pt]
    {\footnotesize Capacity and constraints}
};

\end{tikzpicture}
\end{document}
```


|维度|回答的问题|典型例子|
|---|---|---|
|Model Architecture|用什么计算结构？|MLP、CNN、RNN、Transformer|
|Learning Paradigm|训练信号从哪里来？|Supervised、Unsupervised、Self-supervised、RL|
|Training Objective|Loss 鼓励模型学会什么？|Classification、Reconstruction、Contrastive、Prediction|
|Learned Representation|学到了什么形式的表示？|Continuous Embedding、Discrete Code、Contextual Feature|

---
> 🤖 GPT polished

Artificial intelligence (AI): to re-create human intelligence.


The idea of **(machine) learning** based AI: to build a system such that it can learn rules automatically from the environment /data. Therefore, big data /data-driven methods.
- This is like statistics and probability theory: from data to learn a statistical model, treat that statistical model as the probabilistic model, and use the probabilistic model to predict next move.
- Against the idea of symbolic based AI, which is to manually design rules for a system to execute that handle the (specific) task well. It is natural to think that it is easy to design algorithm for a specific task, while it is very hard if we want to design rules for a very generalized task.


The intuition of **deep learning (DL)**, is to model such a learnable system as a neural network, and feed tons of data to it to learn such a pattern automatically, since (we hypothesize) this resembles how human intelligence works in principle. More formally (mathematically), a neural network is a **parameterized function**, built from simpler computations: (this is how we formally model the intelligence to be)
- neuron: typically $a = \phi(w^T x + b)$, a weighted sum plus a bias (affine map), followed by an activation function $\phi()$.
	- perceptron: a particular neuron with a hard threshold activation. The classical perceptron is not trained by ordinary backpropagation through that threshold; modern networks usually use differentiable or almost-everywhere differentiable activations.
	- multi-layer perceptron (MLP).
- neural layer: a vector-valued function, often computing multiple neurons in parallel, e.g. $h = \phi(Wx + b)$.
- neural net: a composition of layers (more generally, a **computational graph**), denoted by $f_{\theta}(x)$.


For the neural net:
- $x$: input to the neural net.
- $\theta$: all trainable parameters, including weights, biases, and any other trainable parameters. They determine which function in the model family is represented.
	- $W$ is a weight matrix; $w_{jk}$ is one scalar entry (one parameter **coordinate**), connecting input component $k$ to output unit $j$.
	- For a fully connected layer, $z = Wx + b$ is the **pre-activation vector**, and $h = \phi(z)$ is the **activation /representation**. A component of $h$ can be interpreted as a learned **feature**; the unit computing $h_j = \phi(w_j^T x + b_j)$ is a **neuron**.
- $\hat{y} = f_{\theta}(x)$: model output /prediction.


For the neural net to actually learn:
- Define the target ("ground truth") as $y$, and a scalar **loss function** $\ell(\hat{y}, y)$ that measures how undesirable the prediction is relative to the target. For one example, write $L(\theta; x,y) = \ell(f_{\theta}(x), y)$ to make its dependence on the parameters explicit.
- The objective depends on the task and learning setting:
	- **supervised learning**: use input-target pairs, e.g. classification or regression losses.
	- **unsupervised learning**: use **objectives** such as reconstruction or likelihood; an external ground-truth label $y$ is not generally required.
	- **reinforcement learning**: typically maximize **expected return**, often using surrogate losses for policy and value learning; it does not generally reduce to comparing every prediction with a fixed ground-truth label.
- 1️⃣ This is the ↗ [Training Objective & Representation (Feature) Learning](../../Statistical%20%28Data-Driven%29%20Learning%20&%20Machine%20Learning%20%28ML%29/Training%20Objective%20&%20Representation%20%28Feature%29%20Learning.md) problem --  to determine what exactly the learning objective is & what is the good representation of that objective?
	- ↗ [Objective & Cost & Loss Functions](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)


To design a good neural net towards that learning objective:
- Using supervised learning as the running example, the ideal goal is to minimize the **population risk** over the target data distribution $\mathcal{P}$: $$ \min_{\theta} R(\theta), \qquad R(\theta) = \mathbb{E}_{(x,y)\sim\mathcal{P}}[\ell(f_{\theta}(x), y)].$$
- We generally do not know $\mathcal{P}$, so we use a finite training set $\{(x_n,y_n)\}_{n=1}^{N}$ and minimize the **empirical risk**: $$ \min_{\theta} J(\theta), \qquad J(\theta) = \frac{1}{N}\sum_{n=1}^{N}\ell(f_{\theta}(x_n), y_n). $$
	- Training aims to reduce this objective; it does not generally guarantee finding a global minimum.
	- A **regularization** term may be added, e.g. $J(\theta) + \lambda\Omega(\theta)$. In practice, gradients are often estimated from mini-batches.
- Low training loss alone does not guarantee good performance on unseen data. We want **generalization** to the target distribution. **Inductive bias** means the assumptions or preferences that guide learning beyond the observed data. Architecture, regularization, and the training procedure can all introduce inductive biases.
	- The goal is a bias that matches useful structure in the problem, rather than simply "more bias". It helps the model learn from limited data, but does not guarantee recovering the function it would learn from unlimited data. (↗ [Model Validation & Metrics](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Validation%20&%20Metrics/Model%20Validation%20&%20Metrics.md))
- Different problems motivate different architecture considerations:
	- sequence modeling: how to use context, and how to respect causality when the task requires it?
	- grid /spatial modeling: how to use locality and spatial structure?
	- graph /network modeling: how to use connectivity and relationships?
	- tabular & structured modeling
	- multimodal modeling
	- etc.
- 2️⃣ These are <a>neural network architecture design</a> problems. (↗ [Neural Network Models](2️⃣%20Neural%20Network%20Models%20🗿/Neural%20Network%20Models.md))
	- ⭐️ **How does information flow in the forward computation?**
	- ⭐️ **How do gradients flow back through that computation during training?**
	- This is about ↗ [Information Theory](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🥸%20Information%20Theory/Information%20Theory.md) & ↗ [Training Objective & Representation (Feature) Learning](../../Statistical%20%28Data-Driven%29%20Learning%20&%20Machine%20Learning%20%28ML%29/Training%20Objective%20&%20Representation%20%28Feature%29%20Learning.md).


To effectively train a neural net towards that learning objective:
- typically use gradient descent & back-propagation

For a simple feedforward network with $M$ layers, define the layer activations $h_i$: $$ h_0 = x, \qquad h_i = f_i(h_{i-1};\theta_i), \qquad \hat{y} = h_M. $$
Then the whole neural net is written $f_{\theta} = f_M \circ f_{M-1} \circ \cdots \circ f_1$: **the rightmost function is applied first**. For the following derivation, use one example and write the loss as $L = \ell(h_M,y)$; all activation vectors and their gradients are column vectors.

==Backpropagation== computes gradients of the loss with respect to the parameters by applying the chain rule backward through the computational graph. **When parameters are not shared across layers, adjacent layers' weights are separate parameter variables; the chain rule follows intermediate activations, not a dependency $W_i \to W_{i+1}$.**
- For an affine-plus-activation layer, write $$z_i = W_i h_{i-1} + b_i, \qquad h_i = f_i(h_{i-1};\theta_i) = \phi_i(z_i).$$
- The forward dependency of the loss on $W_i$ follows the path $$W_i \to z_i \to h_i \to h_{i+1} \to \cdots \to h_M \to L.$$
The following diagram maps one affine-plus-elementwise-activation layer to its individual neurons. Orange annotations place each loss gradient beside the corresponding forward value.

```tikz
\begin{document}%
% Fixed opaque palette: identical contrast in light and dark page themes.
\definecolor{DiagramPaper}{HTML}{F8FAFC}%
\definecolor{DiagramInk}{HTML}{1F2937}%
\definecolor{DiagramForward}{HTML}{1D4ED8}%
\definecolor{DiagramOperation}{HTML}{0F766E}%
\definecolor{DiagramBackward}{HTML}{9A3412}%
\definecolor{DiagramConnection}{HTML}{5D77A0}%
\definecolor{DiagramValueFill}{HTML}{EDF2FF}%
\definecolor{DiagramOperationFill}{HTML}{E7F4F1}%
\definecolor{DiagramParameterFill}{HTML}{EEF2F6}%
\definecolor{DiagramAuxFill}{HTML}{F1F5F9}%
\definecolor{DiagramAuxLine}{HTML}{7A8798}%
\definecolor{DiagramAuxInk}{HTML}{526174}%
\definecolor{DiagramFrame}{HTML}{A8B2C0}%
\pgfdeclarelayer{diagrambackground}%
\pgfsetlayers{diagrambackground,main}%
\begin{tikzpicture}[
  font=\small, >=stealth, color=DiagramInk, text=DiagramInk, line width=0.8pt,
  value/.style={draw=DiagramForward, fill=DiagramValueFill, rounded corners=2pt,
    text width=1.7cm, minimum height=1.0cm, align=center},
  operation/.style={draw=DiagramOperation, fill=DiagramOperationFill, rounded corners=2pt,
    minimum width=1.75cm, minimum height=1.0cm, align=center},
  parameter/.style={draw=DiagramAuxLine, fill=DiagramParameterFill, rounded corners=2pt,
    inner sep=5pt, align=center},
  unit/.style={draw=DiagramForward, fill=DiagramValueFill, circle,
    minimum size=1.1cm, inner sep=2pt},
  forward/.style={->, draw=DiagramForward, line width=1pt}
]
% Vector view: the affine and activation operations together form f_i.
\node[font=\bfseries] at (6.1,3.2)
  {(a) One layer: vectors and trainable parameters};
\draw[draw=DiagramAuxLine, dashed, rounded corners=5pt]
  (2.1,-1.2) rectangle (10.6,1.1);
\node[fill=DiagramPaper, inner sep=3pt] at (7.5,1.1)
  {Layer $f_i$: affine + activation};
\node[value] (input) at (0.4,0)
  {$h_{i-1}$\\[-1pt]{\scriptsize previous layer output}};
\node[operation] (affine) at (3.5,0)
  {Affine\\$W_i h_{i-1}+b_i$};
\node[value, text width=2.1cm] (preactivation) at (6.3,0)
  {$z_i$\\[-1pt]{\scriptsize pre-activation}\\[-1pt]{\scriptsize vector}};
\node[operation] (activation) at (9.2,0)
  {Activation\\$\phi_i$};
\node[value] (output) at (12.2,0)
  {$h_i$\\[-1pt]{\scriptsize layer output vector}};
\node[parameter] (parameters) at (3.5,2.1)
  {Trainable parameters\\$\theta_i:\ W_i,\ b_i$};
\draw[forward] (parameters) -- (affine);
\draw[forward] (input) -- (affine);
\draw[forward] (affine) -- (preactivation);
\draw[forward] (preactivation) -- (activation);
\draw[forward] (activation) -- (output);
\node[text=DiagramBackward, font=\scriptsize] at (0.4,-0.95)
  {$g_{i-1}=\nabla_{h_{i-1}}L$};
\node[text=DiagramBackward, font=\scriptsize] at (6.3,-0.95)
  {$\delta_i=\nabla_{z_i}L$};
\node[text=DiagramBackward, font=\scriptsize] at (12.2,-0.95)
  {$g_i=\nabla_{h_i}L$};

% Scalar view: one row of W_i and one bias feed neuron j.
\node[font=\bfseries] at (6.1,-1.75)
  {(b) Zoom into neuron $j$ of layer $i$};
\draw[draw=DiagramAuxLine, dashed, rounded corners=5pt]
  (4.05,-5.65) rectangle (10.6,-3.35);
\node[fill=DiagramPaper, inner sep=3pt] at (7.3,-3.35)
  {Neuron $j$};
\node[unit] (infirst) at (0.4,-2.9) {$h_{i-1,1}$};
\node[unit] (ink) at (0.4,-4.5) {$h_{i-1,k}$};
\node[unit, font=\scriptsize] (inlast) at (0.4,-6.1) {$h_{i-1,d_{i-1}}$};
\node[unit, draw=DiagramOperation, fill=DiagramOperationFill] (sum) at (4.8,-4.5)
  {$\sum$};
\node[value, text width=1.05cm] (zj) at (6.9,-4.5)
  {$z_{i,j}$};
\node[operation] (phij) at (9.2,-4.5)
  {$\phi_i$\\[-1pt]{\scriptsize activation}};
\node[unit] (hj) at (12.2,-4.5) {$h_{i,j}$};
\node[parameter] (bias) at (4.8,-2.7) {$b_{i,j}$};
\draw[forward] (infirst) -- node[pos=0.52, above, sloped,
  fill=DiagramPaper, inner sep=2pt] {$w^{(i)}_{j1}$} (sum);
\draw[forward] (ink) -- node[pos=0.50, above,
  fill=DiagramPaper, inner sep=2pt] {$w^{(i)}_{jk}$} (sum);
\draw[forward] (inlast) -- node[pos=0.52, below, sloped,
  fill=DiagramPaper, inner sep=2pt] {$w^{(i)}_{j\,d_{i-1}}$} (sum);
\draw[forward] (bias) -- (sum);
\draw[forward] (sum) -- (zj);
\draw[forward] (zj) -- (phij);
\draw[forward] (phij) -- (hj);
\node[align=center, font=\scriptsize] at (0.4,-7.2)
  {Components of $h_{i-1}$\\only three are drawn};
\node[align=center, font=\scriptsize] at (3.45,-6.45)
  {Incoming edge weights\\row $j$ of $W_i$};
\node[align=center, font=\scriptsize] at (12.2,-5.85)
  {One component of $h_i$\\one neuron output};
\node[align=center] at (6.1,-8.2)
  {$w^{(i)}_{jk}=(W_i)_{jk},\quad h_{i-1,k}=(h_{i-1})_k,
    \quad b_{i,j}=(b_i)_j$\\[7pt]
   $z_{i,j}=\displaystyle\sum_{k=1}^{d_{i-1}}
     w^{(i)}_{jk}h_{i-1,k}+b_{i,j},
     \qquad h_{i,j}=\phi_i(z_{i,j})$};
% An opaque canvas prevents page themes from showing through the diagram.
\begin{pgfonlayer}{diagrambackground}
\path[fill=DiagramPaper, draw=DiagramFrame, line width=0.5pt,
  rounded corners=5pt]
  ([xshift=-8pt,yshift=-8pt]current bounding box.south west)
  rectangle
  ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

Here $d_i$ is the number of neurons in layer $i$; $j$ selects one of these neurons, and $k$ selects one component of its input. The scalar coordinates are $h_{i,j}=(h_i)_j$ and $z_{i,j}=(z_i)_j$. The parameter vector $\theta_i$ collects all entries of $W_i$ and $b_i$.

- With the parameters of layer $i$ collected into a vector $\theta_i$, the **chain rule** expands to:
  $$
  \nabla_{\theta_i}L
  = \left(\frac{\partial h_i}{\partial\theta_i}\right)^T
  \underbrace{
  \left(\frac{\partial h_{i+1}}{\partial h_i}\right)^T
  \cdots
  \left(\frac{\partial h_M}{\partial h_{M-1}}\right)^T
  \nabla_{h_M}\ell(h_M,y)
  }_{\nabla_{h_i}L}.
  $$
  For $i=M$, the product of later-layer Jacobians is empty and is interpreted as the identity. The transposes follow from the column-vector gradient convention; the rightmost factor acts first.

The following diagram shows computation for the entire layer. Every neuron in layer $i$ has the same affine-plus-elementwise-activation structure. The darker row makes one coordinate easier to read; the pale rows, their biases, and their incoming and outgoing connections participate in the same layer computation. The layer boundary groups these rows into $f_i$, and the brackets below collect complete columns into vector quantities. All backward formulas apply to entire vectors or matrices: $g_i$ and $\delta_i$ contain all neuron coordinates, $\nabla_{W_i}L$ is a $d_i\times d_{i-1}$ matrix, and $\nabla_{b_i}L$ is a $d_i$-vector. The numbered factors (1)-(4) match the expanded chain rule.

```tikz
\begin{document}%
% Fixed opaque palette: identical contrast in light and dark page themes.
\definecolor{DiagramPaper}{HTML}{F8FAFC}%
\definecolor{DiagramInk}{HTML}{1F2937}%
\definecolor{DiagramForward}{HTML}{1D4ED8}%
\definecolor{DiagramOperation}{HTML}{0F766E}%
\definecolor{DiagramBackward}{HTML}{9A3412}%
\definecolor{DiagramConnection}{HTML}{5D77A0}%
\definecolor{DiagramValueFill}{HTML}{EDF2FF}%
\definecolor{DiagramOperationFill}{HTML}{E7F4F1}%
\definecolor{DiagramParameterFill}{HTML}{EEF2F6}%
\definecolor{DiagramAuxFill}{HTML}{F1F5F9}%
\definecolor{DiagramAuxLine}{HTML}{7A8798}%
\definecolor{DiagramAuxInk}{HTML}{526174}%
\definecolor{DiagramFrame}{HTML}{A8B2C0}%
\pgfdeclarelayer{diagrambackground}%
\pgfsetlayers{diagrambackground,main}%
\begin{tikzpicture}[
  font=\small, >=stealth, color=DiagramInk, text=DiagramInk,
  neuron/.style={circle, draw=DiagramForward, fill=DiagramValueFill,
    minimum size=0.95cm, inner sep=1pt, font=\scriptsize},
  operation/.style={draw=DiagramOperation, fill=DiagramOperationFill,
    rounded corners=2pt, minimum width=0.85cm,
    minimum height=0.75cm, inner sep=3pt},
  faint/.style={draw=DiagramAuxLine, fill=DiagramAuxFill, text=DiagramAuxInk},
  forward/.style={->, draw=DiagramForward, line width=0.9pt},
  connection/.style={->, draw=DiagramConnection,
    line width=0.6pt},
  faintconnection/.style={->, draw=DiagramAuxLine, line width=0.6pt},
  backward/.style={->, dashed, draw=DiagramBackward, line width=0.95pt},
  factor/.style={fill=DiagramPaper, inner sep=2pt, font=\scriptsize},
  gradient/.style={text=DiagramBackward, fill=DiagramPaper,
    inner sep=3pt, align=center},
  labeltext/.style={font=\scriptsize, align=center}
]
\node[font=\bfseries] at (7.5,5.85)
  {Layer-wise forward and backward propagation};
\draw[forward] (-0.1,4.55) -- (15.2,4.55);
\node[fill=DiagramPaper, text=DiagramForward] at (7.5,5.1)
  {Forward, entire layer: $z_i=W_i h_{i-1}+b_i$,
   \quad $h_i=\phi_i(z_i)$};

% All neurons of layer i share the same affine-plus-activation structure.
% The darker middle row only makes the coordinate notation easier to read.
\draw[draw=DiagramOperation, dashed, rounded corners=4pt]
  (1.25,-3.05) rectangle (6.55,3.55);
\node[factor, text=DiagramOperation] at (3.9,3.55)
  {Layer $i$: all neurons};
\node[neuron] (inputone) at (0,2.0) {$h_{i-1,1}$};
\node[neuron] (inputk) at (0,0) {$h_{i-1,k}$};
\node[neuron] (inputlast) at (0,-2.0) {$h_{i-1,d_{i-1}}$};

% The other rows are drawn explicitly, including their bias inputs.
\foreach \tag/\row/\y in {one/1/2.0,last/{d_i}/-2.0} {
  \node[circle, faint, minimum size=0.75cm] (sum\tag) at (2.0,\y) {$\sum$};
  \node[fill=DiagramPaper, text=DiagramAuxInk, minimum width=0.8cm,
    minimum height=0.65cm, font=\small] (z\tag) at (3.3,\y) {$z_{i,\row}$};
  \node[operation, faint] (phi\tag) at (4.6,\y) {$\phi_i$};
  \node[neuron, faint] (h\tag) at (5.9,\y) {$h_{i,\row}$};
  \node[text=DiagramAuxInk] (bias\tag) at (2.0,\y+0.95) {$b_{i,\row}$};
  \foreach \source in {inputone,inputk,inputlast} {
    \draw[faintconnection] (\source) -- (sum\tag);
  }
  \draw[faintconnection] (bias\tag) -- (sum\tag);
  \draw[faintconnection] (sum\tag) -- (z\tag);
  \draw[faintconnection] (z\tag) -- (phi\tag);
  \draw[faintconnection] (phi\tag) -- (h\tag);
}
\node[circle, draw=DiagramOperation, fill=DiagramOperationFill,
  minimum size=0.75cm] (sumj) at (2.0,0) {$\sum$};
\node[fill=DiagramPaper, minimum width=0.8cm, minimum height=0.65cm]
  (zj) at (3.3,0) {$z_{i,j}$};
\node[operation] (phij) at (4.6,0) {$\phi_i$};
\node[neuron, draw=DiagramOperation, fill=DiagramOperationFill, line width=1.1pt]
  (hj) at (5.9,0) {$h_{i,j}$};
\node (biasj) at (2.0,0.95) {$b_{i,j}$};
\draw[forward] (inputone) -- (sumj);
\draw[forward] (inputk) -- node[factor, above, pos=0.5]
  {$w^{(i)}_{jk}$} (sumj);
\draw[forward] (inputlast) -- (sumj);
\draw[forward] (biasj) -- (sumj);
\draw[forward] (sumj) -- (zj);
\draw[forward] (zj) -- (phij);
\draw[forward] (phij) -- (hj);
\node[labeltext] at (3.9,-2.78)
  {All rows form $f_i$; $\theta_i:\ W_i,b_i$.};

\foreach \r/\y in {1/2.0,2/0,3/-2.0} {
  \node[neuron] (next\r) at (8.1,\y) {$h_{i+1,\r}$};
  \node (skip\r) at (9.35,\y) {$\cdots$};
  \node[neuron] (before\r) at (10.6,\y) {$h_{M-1,\r}$};
  \node[neuron] (out\r) at (12.8,\y) {$h_{M,\r}$};
}
\foreach \source in {hone,hlast} {
  \foreach \r in {1,2,3} { \draw[faintconnection] (\source) -- (next\r); }
}
\foreach \r in {1,2,3} { \draw[connection] (hj) -- (next\r); }
\foreach \s in {1,2,3} {
  \foreach \t in {1,2,3} { \draw[connection] (before\s) -- (out\t); }
}
\node[labeltext] at (0,4.0) {Previous layer\\$h_{i-1}$};
\node[labeltext] at (3.3,4.0) {Pre-activations\\$z_i$};
\node[labeltext] at (5.9,4.0) {Layer output\\$h_i$};
\node[labeltext] at (8.1,4.0) {Layer $i+1$\\$h_{i+1}$};
\node[labeltext] at (10.6,4.0) {Layer $M-1$\\$h_{M-1}$};
\node[labeltext] at (12.8,4.0) {Output\\$h_M=\hat y$};
\node[factor, text=DiagramForward] at (7.0,2.7) {$W_{i+1}$};
\node[factor, text=DiagramForward] at (11.7,2.7) {$W_M$};
\node[circle, draw=DiagramAuxLine, minimum size=0.8cm] (loss) at (15.1,0) {$L$};
\node (target) at (15.1,2.7) {$y$};
\draw[forward] (target) -- (loss);
\foreach \r in {1,2,3} { \draw[connection] (out\r) -- (loss); }
\node[factor] at (14.0,2.7) {$\ell\ (4)$};

% Brackets refer to complete columns, including the pale rows.
\foreach \x in {0,3.3,5.9,8.1,10.6,12.8} {
  \draw[draw=DiagramAuxLine, line width=0.6pt]
    (\x-0.5,-3.2) -- (\x-0.5,-3.45) --
    (\x+0.5,-3.45) -- (\x+0.5,-3.2);
  \draw[draw=DiagramAuxLine, densely dotted] (\x,-3.45) -- (\x,-4.3);
}
\node[anchor=west, fill=DiagramPaper, text=DiagramBackward, font=\bfseries]
  at (-0.6,-3.95) {Backward: entire vectors};
\node[gradient] (gprev) at (0,-4.65) {$g_{i-1}$};
\node[gradient] (delta) at (3.3,-4.65) {$\delta_i$};
\node[gradient] (gi) at (5.9,-4.65) {$g_i$};
\node[gradient] (gnext) at (8.1,-4.65) {$g_{i+1}$};
\node[gradient] (gskip) at (9.35,-4.65) {$\cdots$};
\node[gradient] (gbefore) at (10.6,-4.65) {$g_{M-1}$};
\node[gradient] (gout) at (12.8,-4.65) {$g_M$};
\node[gradient] (seed) at (15.1,-4.65) {$1$};
\draw[backward] (seed) -- node[factor, above] {$\nabla_{h_M}\ell\ (4)$} (gout);
\draw[backward] (gout) -- node[factor, above] {$J_M^T\ (3)$} (gbefore);
\draw[backward] (gbefore) -- (gskip);
\draw[backward] (gskip) -- (gnext);
\draw[backward] (gnext) -- node[factor, above] {$J_{i+1}^T\ (2)$} (gi);
\draw[backward] (gi) -- node[factor, above] {$\odot\,\phi_i'(z_i)$} (delta);
\draw[backward] (delta) -- node[factor, above] {$W_i^T$} (gprev);
\node[labeltext] at (15.1,-5.25) {$\partial L/\partial L$};

% All local backward results retain their vector or matrix shape.
\node[gradient] at (0,-5.55)
  {$g_{i-1}=W_i^T\delta_i$\\[3pt]{\scriptsize $d_{i-1}$-vector}};
\node[gradient] (weightgrad) at (1.1,-6.8)
  {Weight gradient\\[4pt]$\displaystyle
    \nabla_{W_i}L=\delta_i h_{i-1}^T$\\[4pt]
    {\scriptsize $d_i\times d_{i-1}$ matrix}};
\node[gradient] (biasgrad) at (5.4,-6.8)
  {Bias gradient\\[4pt]$\displaystyle
    \nabla_{b_i}L=\delta_i$\\[4pt]{\scriptsize $d_i$-vector}};
\draw[backward] (delta) -- node[factor, above left] {$h_{i-1}^T$} (weightgrad);
\draw[backward] (delta) -- node[factor, above right] {$I_{d_i}$} (biasgrad);
\node[align=center, text=DiagramBackward] at (11.4,-5.9)
  {$\displaystyle g_i=\nabla_{h_i}L,\qquad
     \delta_i=\nabla_{z_i}L$\\[7pt]
   $\displaystyle \delta_i=g_i\odot\phi_i'(z_i)$};
\node[align=center] at (11.3,-7.35)
  {$\displaystyle \nabla_{\theta_i}L
   =\underbrace{P_i^T}_{(1)}
    \underbrace{J_{i+1}^T}_{(2)}\cdots
    \underbrace{J_M^T}_{(3)}
    \underbrace{\nabla_{h_M}\ell(h_M,y)}_{(4)}$};
\node[align=center, font=\footnotesize] at (7.5,-8.75)
  {$P_i=\partial h_i/\partial\theta_i,\qquad
    J_k=\partial h_k/\partial h_{k-1}$\\[5pt]
   The dark row explains the notation; every row participates in the vector computations.\\[3pt]
   Only representative neurons are drawn; intervening layers are omitted.};
% An opaque canvas prevents page themes from showing through the diagram.
\begin{pgfonlayer}{diagrambackground}
\path[fill=DiagramPaper, draw=DiagramFrame, line width=0.5pt,
  rounded corners=5pt]
  ([xshift=-8pt,yshift=-8pt]current bounding box.south west)
  rectangle
  ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

$P_i$ maps changes in the parameters of layer $i$ to changes in its output; $J_k$ maps changes in the input of layer $k$ to changes in its output. For the affine-plus-elementwise-activation layer above,
$$
J_k = \operatorname{diag}(\phi_k'(z_k))W_k, \qquad
J_k^T g_k = W_k^T\bigl(g_k\odot\phi_k'(z_k)\bigr) = W_k^T\delta_k,
$$
where $\delta_k=\nabla_{z_k}L$. Thus each $J_k^T$ factor backpropagates through both the activation and the affine transformation of that layer.

In general, define the loss gradient with respect to the layer activation as $g_i = \nabla_{h_i}L$. The expanded product is evaluated recursively: starting with $g_M = \nabla_{h_M}\ell(h_M,y)$, propagate $$g_{i-1} = \left(\frac{\partial h_i}{\partial h_{i-1}}\right)^T g_i, \qquad i=M,\ldots,1.$$
Here $\partial h_i / \partial h_{i-1}$ is the Jacobian matrix, with entries $[\partial h_i / \partial h_{i-1}]_{jk} = \partial(h_i)_j / \partial(h_{i-1})_k$. The gradient with respect to the parameters belonging only to layer $i$ is then:
$$
\nabla_{\theta_i}L = \left(\frac{\partial h_i}{\partial\theta_i}\right)^T g_i.
$$

For the common layer $z_i = W_i h_{i-1} + b_i$, $h_i = \phi_i(z_i)$, with an elementwise activation:
- $W_i\in\mathbb{R}^{d_i\times d_{i-1}}$, $h_{i-1}\in\mathbb{R}^{d_{i-1}}$, and $z_i,b_i,h_i\in\mathbb{R}^{d_i}$.
- The gradient arriving from the loss /later layers is $g_i = \nabla_{h_i}L$.
- First backpropagate through the activation: $$\delta_i = \nabla_{z_i}L = g_i \odot \phi_i'(z_i),$$where $\odot$ means elementwise multiplication. For a non-elementwise operation, use its Jacobian-transpose product instead.
- Then backpropagate through the affine transformation: $$ \nabla_{W_i}L = \delta_i h_{i-1}^T, \qquad \nabla_{b_i}L = \delta_i, \qquad g_{i-1} = W_i^T\delta_i.$$
- Thus, for consecutive affine-plus-elementwise-activation layers: $$\delta_i = (W_{i+1}^T\delta_{i+1})\odot\phi_i'(z_i), \qquad i=M-1,\ldots,1,$$with $\delta_M = (\nabla_{h_M}\ell(h_M,y))\odot\phi_M'(z_M)$.

The forward pass computes intermediate values; the backward pass starts at the loss and uses those values to calculate gradients for layers $M,M-1,\ldots,1$. **For a mini-batch average loss, parameter gradients are averaged across its examples**. In a graph with branches or shared parameters, gradient contributions from all relevant paths are summed.

> [!TIP]
> For $$Y=XW+b$$
> 
> If we know: $$G_Y=\frac{\partial L}{\partial Y}$$
> 
> Then we know: $$G_W=X^\top G_Y, \\ G_b=\sum_i G_{Y,i}, \\ G_X=G_YW^\top$$

Backpropagation only computes raw gradients; an optimizer uses them to actually update parameters. For vanilla ==gradient descent==, with learning rate $\eta>0$: $$W_i^{\mathrm{new}} = W_i - \eta\nabla_{W_i}J, \qquad b_i^{\mathrm{new}} = b_i - \eta\nabla_{b_i}J.$$
- $\nabla_{W_i}J$ is the **gradient**, whereas $\Delta W_i = W_i^{\mathrm{new}} - W_i = -\eta\nabla_{W_i}J$ is the **parameter update**.
- We may write $W_i^{\mathrm{new}} = W_i + \Delta W_i$, but adding the positive gradient with a positive learning rate would be gradient ascent, not descent.
- Using a mini-batch gradient gives a stochastic gradient descent (SGD) update.
- Epoch and update: 
	- epoch: one feed round of the whole training set
	- update: one gradient update (for one feed input)

More generally, write $\theta_{t+1} = \theta_t + \eta_t d_t$, where $d_t$ is the update direction (contain raw gradient information); vanilla gradient descent uses $d_t = -\nabla_{\theta}J(\theta_t)$. To improve optimization:
- ⭐ choose the update direction using gradient history or adaptive scaling
	- e.g. momentum or Adam.
- ⭐ choose the learning rate /step size $\eta_t$, possibly using a **Learning Rate (LR) Schedule**.
	- two meanings for learning rates
		- during one model training, $\eta_i$ for all $\theta_i$
			- e.g. Adam
		- weight transfer for different model training
			- e.g. muP
- use curvature or other structural information where appropriate.
- ...
3️⃣ These are <a>optimization problems</a> (↗ [Optimizers & Model Optimization](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Optimizers%20&%20Model%20Optimization.md)).

#### Normalization, Scaling, & Standardization
> [!links]
> ↗ [Normalization](../../../../../../../../🧮%20Mathematics%20&%20Formal%20Science/🤼‍♀️%20Mathematical%20Logic%20%28Foundations%20of%20Mathematics%29/Proof%20Theory/Metatheory/Normalization.md)

post-norm -> pre-norm
layernorm -> rmsnorm
dropping bias

> 🤖 GPT 6.0

Normalization changes the **scale /distribution of values** so that the training becomes more stable and faster to converge. 

Complete taxonomy:
- The most important conceptual distinction is therefore **not the formula alone**. Ask:
	- "What object is this method normalizing?"
- **Input X** → feature normalization/scaling  
- **Hidden representation h** → activation normalization
- **Logits z** → distribution normalization (Softmax)  
- **Weights W** → parameter/weight normalization

| Category                                        | What is being normalized? | Representative methods                                 | Main goal                                   |
| ----------------------------------------------- | ------------------------- | ------------------------------------------------------ | ------------------------------------------- |
| **① Feature / Input Scaling**                   | Raw input X               | Min-Max, Z-score, RobustScaler, MaxAbs, L1/L2          | Put input features/vectors on useful scales |
| **② Activation / Representation Normalization** | Hidden activations h      | BatchNorm, LayerNorm, InstanceNorm, GroupNorm, RMSNorm | Improve optimization and training stability |
| **③ Probability / Distribution Normalization**  | Scores/logits z           | **Softmax**, Temperature Softmax, Log-Softmax          | Produce normalized distributions            |
| **④ Weight / Parameter Normalization**          | Model parameters W        | WeightNorm, SpectralNorm, Weight Standardization       | Control/reparameterize parameter scale      |

And their conceptual flow through a neural network can be pictured as:

```
RAW DATA
   │
   │ ① Feature normalization/scaling
   │   Min-Max / Z-score / Robust / L2
   ▼
┌───────────────┐
│ Neural Network│
│               │
│   Weights ◄──────── ④ Weight normalization
│      │        │       WeightNorm / SpectralNorm
│      ▼        │
│ Activations   │
│      │        │
│      └───────────── ② Activation normalization
│               │       BatchNorm / LayerNorm
│               │       GroupNorm / RMSNorm
└───────┬───────┘
        │
        ▼
      Logits
 [2.0, 1.0, 0.0]
        │
        │ ③ Distribution normalization
        │   Softmax
        ▼
  [0.665, 0.245, 0.090]
        │
        ▼
   Probabilities
```
##### Feature /Input Normalization

| Method                      | Year / Era           | Mathematical Expression                                                            | What It Does                                                                        | Advantages                                                              | Limitations                                                                        | Representative Uses                                                   |
| --------------------------- | -------------------- | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| **Min-Max Scaling**         | Classical            | $x' = a + \frac{(x-x_{\min})(b-a)}{x_{\max}-x_{\min}}$                             | Maps each feature to a predefined range, commonly $[0,1]$ or $[-1,1]$               | Simple; bounded output; preserves relative ordering                     | Highly sensitive to outliers; new data can fall outside the original range         | Neural-network inputs, kNN, distance-based models                     |
| **Z-score Standardization** | Classical            | $x' = \frac{x-\mu}{\sigma}$                                                        | Centers a feature at mean $0$ and scales it to standard deviation $1$               | Widely applicable; useful when feature scales differ substantially      | Mean and standard deviation are sensitive to outliers                              | Logistic regression, SVM, PCA, neural networks                        |
| **Mean Normalization**      | Classical            | $x' = \frac{x-\mu}{x_{\max}-x_{\min}}$                                             | Centers values around zero and scales them using the feature range                  | Simple; produces centered values                                        | Sensitive to outliers through both mean and range                                  | Basic ML preprocessing                                                |
| **Max-Abs Scaling**         | Classical            | $x' = \frac{x}{\max_i \lvert x_i \rvert}$                                          | Divides values by the largest absolute value so that $x' \in [-1,1]$                | Preserves zeros and sparse structure                                    | Highly sensitive to extreme values                                                 | Sparse matrices, text features                                        |
| **L1 Vector Normalization** | Classical            | $x' = \frac{x}{\lVert x\rVert_1},\quad \lVert x\rVert_1=\sum_i \lvert x_i\rvert$   | Rescales an entire sample/vector so its L1 norm equals $1$                          | Useful when relative proportions matter; works well with sparse vectors | Removes information about original vector magnitude                                | Text features, frequency vectors, sparse representations              |
| **L2 Vector Normalization** | Classical            | $x' = \frac{x}{\lVert x\rVert_2},\quad \lVert x\rVert_2=\sqrt{\sum_i x_i^2}$       | Rescales an entire sample/vector to unit Euclidean length                           | Especially useful with cosine similarity and dot products               | Removes information about original vector magnitude                                | Embeddings, information retrieval, text classification                |
| **Robust Scaling**          | Modern preprocessing | $x' = \frac{x-\operatorname{median}(x)}{Q_3-Q_1}$                                  | Centers using the median and scales using the interquartile range                   | Much less affected by outliers than mean/std-based scaling              | Does not remove outliers; may be less useful for approximately Gaussian clean data | Financial data, sensor data, datasets containing extreme observations |
| **Log Transformation**      | Classical            | $x' = \log(x+c)$                                                                   | Compresses large values and can reduce right skew                                   | Useful for variables spanning several orders of magnitude               | Requires handling zero and negative values; changes relationships nonlinearly      | Income, population, counts, long-tailed variables                     |
| **Box-Cox Transformation**  | 1964                 | $x' = \frac{x^\lambda-1}{\lambda}$ for $\lambda\neq0$; $x'=\log x$ for $\lambda=0$ | Uses a learned power transformation to reduce skewness and stabilize variance       | Flexible transformation for positive continuous variables               | Requires $x>0$; $\lambda$ must be estimated                                        | Regression preprocessing, skewed continuous variables                 |
| **Quantile Transformation** | Modern preprocessing | $x' = F_X(x)$ or $x'=\Phi^{-1}(F_X(x))$                                            | Uses the empirical CDF $F_X$ to map data to a uniform or Gaussian-like distribution | Handles unusual distributions and outliers effectively                  | Nonlinear; can distort distances and relationships between observations            | Highly skewed or non-Gaussian features                                |
##### Activation /Representation Normalization
> [!links]
> ↗ [Activation Functions (Transfer Functions)](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Activation%20Functions%20%28Transfer%20Functions%29.md)

| Method                                    | Year | Mathematical Expression                                                                                                 | Normalization Scope                                               | Main Idea                                                                                    | Advantages                                                                | Limitations                                                                                                 | Representative Uses                                     |
| ----------------------------------------- | ---: | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| **Batch Normalization (BatchNorm)**       | 2015 | $y_i=\gamma\frac{x_i-\mu_B}{\sqrt{\sigma_B^2+\epsilon}}+\beta$                                                          | Batch; typically same channel across batch and spatial dimensions | Normalizes activations using statistics computed from a mini-batch                           | Often accelerates and stabilizes training; allows larger learning rates   | Behavior depends on batch size; requires running statistics for inference; train/inference behavior differs | CNNs, classical deep networks                           |
| **Layer Normalization (LayerNorm)**       | 2016 | $y_i=\gamma_i\frac{x_i-\mu_L}{\sqrt{\sigma_L^2+\epsilon}}+\beta_i$                                                      | Features within one sample/token                                  | Computes normalization statistics independently for each sample rather than across the batch | Independent of batch size; same behavior during training and inference    | Can be less effective than BatchNorm for some CNN architectures                                             | Transformers, RNNs, sequence models                     |
| **Instance Normalization (InstanceNorm)** | 2016 | $y_{n,c,h,w}=\gamma_c\frac{x_{n,c,h,w}-\mu_{n,c}}{\sqrt{\sigma_{n,c}^2+\epsilon}}+\beta_c$                              | Spatial dimensions of each channel for each individual sample     | Normalizes every channel of every sample independently                                       | Removes instance-specific contrast information; independent of batch size | Can remove information useful for discriminative tasks                                                      | Neural style transfer, image generation                 |
| **Group Normalization (GroupNorm)**       | 2018 | $y_i=\gamma_i\frac{x_i-\mu_G}{\sqrt{\sigma_G^2+\epsilon}}+\beta_i$                                                      | Groups of channels within each sample                             | Divides channels into groups and computes statistics within each group                       | Stable with small batch sizes; independent of batch statistics            | Number of groups becomes a hyperparameter; may not outperform BatchNorm with large batches                  | Object detection, segmentation, CNNs with small batches |
| **RMS Normalization (RMSNorm)**           | 2019 | $\operatorname{RMS}(x)=\sqrt{\frac{1}{d}\sum_{j=1}^{d}x_j^2+\epsilon}$; $y_i=\gamma_i\frac{x_i}{\operatorname{RMS}(x)}$ | Features within one sample/token                                  | Simplifies LayerNorm by performing rescaling without subtracting the mean                    | Computationally simpler than LayerNorm; independent of batch size         | Does not explicitly re-center activations                                                                   | Transformers, large language models                     |
###### BatchNorm

###### LayerNorm

###### RMSNorm (Root Mean Square Normalization)
$$\operatorname{RMS}(x)=\sqrt{\frac{1}{d}\sum_{j=1}^{d}x_j^2+\epsilon}$$
$$y_i=\gamma_i\frac{x_i}{\operatorname{RMS}(x)}$$

##### Probability Normalization
| Method                               | Year / Era                     | Mathematical Expression                        | Input → Output                                         | Main Idea                                                                | Advantages                                                                 | Limitations                                                                                  | Representative Uses                                               |
| ------------------------------------ | ------------------------------ | ---------------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------ | -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| **Sum Normalization**                | Classical                      | $p_i=\frac{x_i}{\sum_j x_j}$                   | Positive values → values summing to $1$                | Divides each value by the total magnitude                                | Extremely simple; preserves relative ratios                                | Requires nonnegative/positive values for probability interpretation; zero total is undefined | Normalizing counts, frequencies, mixture weights                  |
| **Softmax / Normalized Exponential** | Classical                      | $p_i=\frac{e^{z_i}}{\sum_j e^{z_j}}$           | Arbitrary real logits → positive values summing to $1$ | Exponentiates logits and normalizes them into a categorical distribution | Differentiable; emphasizes larger scores; standard for categorical outputs | Can become overly confident; exponentials can overflow without numerical stabilization       | Multiclass classification, attention, categorical distributions   |
| **Temperature Softmax**              | Classical / modern usage       | $p_i=\frac{e^{z_i/T}}{\sum_j e^{z_j/T}}$       | Logits → adjustable probability distribution           | Introduces temperature $T$ to control distribution sharpness             | $T>1$ produces softer distributions; $T<1$ produces sharper distributions  | Requires choosing or learning $T$; does not fix all calibration problems                     | Knowledge distillation, calibration, attention, generative models |
| **Log-Softmax**                      | Modern standard implementation | $\log p_i=z_i-\log\left(\sum_j e^{z_j}\right)$ | Logits → normalized log-probabilities                  | Computes the logarithm of Softmax directly                               | Numerically stable when combined with log-likelihood objectives            | Output is log-probability rather than ordinary probability                                   | Classification, negative log-likelihood loss                      |
###### Softmax
$$p_i=\frac{e^{z_i}}{\sum_j e^{z_j}}$$

> 🔗 https://en.wikipedia.org/wiki/Softmax_function

##### Weight /Parameter Normalization

| Method                                    | Year | Mathematical Expression                                    | What Is Normalized?                     | Main Idea                                                                               | Advantages                                                                                              | Limitations                                                                                         | Representative Uses                                       |
| ----------------------------------------- | ---: | ---------------------------------------------------------- | --------------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| **Weight Normalization (WeightNorm)**     | 2016 | $w=g\frac{v}{\lVert v\rVert_2}$                            | Individual weight vectors               | Reparameterizes a weight vector into a magnitude $g$ and direction $v/\lVert v\rVert_2$ | Decouples weight magnitude from direction; does not depend on batch statistics                          | Not always as effective as activation normalization; adds reparameterization complexity             | Neural networks, recurrent models, generative models      |
| **Spectral Normalization (SpectralNorm)** | 2018 | $\bar{W}=\frac{W}{\sigma_{\max}(W)}$                       | Weight matrices                         | Divides a weight matrix by its largest singular value                                   | Controls operator norm and helps constrain Lipschitz behavior; effective for stabilizing discriminators | Estimating the largest singular value adds computation; commonly approximated using power iteration | GAN discriminators, stability-sensitive neural networks   |
| **Weight Standardization (WS)**           | 2019 | $\hat{W}_{i}=\frac{W_i-\mu_W}{\sqrt{\sigma_W^2+\epsilon}}$ | Weights, commonly convolutional filters | Standardizes weights to approximately zero mean and unit variance before convolution    | Can improve optimization; works well with GroupNorm in small-batch settings                             | Additional computation; benefits depend on architecture and accompanying normalization              | CNNs, micro-batch training, GroupNorm-based architectures |
###### WeightNorm

#### Regularization & Dropouts
↗ [Regularizers & Dropouts](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Regularizers%20&%20Dropouts.md)

Regularization tries to stop a model from fitting the training data **too closely**.



## Neural Networks Development
> [!links]
> ↗ [Statistical (Data-Driven) Learning & Machine Learning (ML)](../../Statistical%20%28Data-Driven%29%20Learning%20&%20Machine%20Learning%20%28ML%29/Statistical%20%28Data-Driven%29%20Learning%20&%20Machine%20Learning%20%28ML%29.md)
>

↗ [Dataset Preparation](1️⃣%20Datasets%20Preparation/Dataset%20Preparation.md)
↗ [LLM Training Datasets](../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/LLM%20Training,%20Utilization,%20and%20Evaluation/LLM%20Training/LLM%20Training%20Datasets.md)

↗ [Neural Network Models](2️⃣%20Neural%20Network%20Models%20🗿/Neural%20Network%20Models.md) ⭐
- ↗ [CNN (Convolutional Neural Network)](2️⃣%20Neural%20Network%20Models%20🗿/CNN%20%28Convolutional%20Neural%20Network%29/CNN%20%28Convolutional%20Neural%20Network%29.md)
	- ↗ [VGGNet](2️⃣%20Neural%20Network%20Models%20🗿/CNN%20%28Convolutional%20Neural%20Network%29/CNN%20Architecture%20Design/VGGNet.md)
	- ↗ [ResNet (Residual Networks)](2️⃣%20Neural%20Network%20Models%20🗿/CNN%20%28Convolutional%20Neural%20Network%29/CNN%20Architecture%20Design/ResNet%20%28Residual%20Networks%29.md)
	- etc.
- ↗ [RNN (Recurrent Neural Network)](2️⃣%20Neural%20Network%20Models%20🗿/RNN%20%28Recurrent%20Neural%20Network%29/RNN%20%28Recurrent%20Neural%20Network%29.md)
	- ↗ [LSTM (Long-Short Term Memories)](2️⃣%20Neural%20Network%20Models%20🗿/RNN%20%28Recurrent%20Neural%20Network%29/RNN%20Architecture%20Design/LSTM%20%28Long-Short%20Term%20Memories%29.md)
	- ↗ [RetNet (Retentive Network)](2️⃣%20Neural%20Network%20Models%20🗿/RNN%20%28Recurrent%20Neural%20Network%29/RNN%20Architecture%20Design/RetNet%20%28Retentive%20Network%29.md)
- ↗ [SSM (State-Space Model)](2️⃣%20Neural%20Network%20Models%20🗿/RNN%20%28Recurrent%20Neural%20Network%29/SSM%20%28State-Space%20Model%29/SSM%20%28State-Space%20Model%29.md)
- ↗ [Transformers](2️⃣%20Neural%20Network%20Models%20🗿/Transformers/Transformers.md) 🤔
	- ↗ [LLM (Large Language Model)](../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/LLM%20%28Large%20Language%20Model%29.md)
		- ↗ [OpenAI GPT](../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/🪜%20LLM%20Foundation%20Models%20List%20&%20Evaluation%20and%20Benchmarks%20&%20Leaderboard/Main%20Stream%20General%20Models/OpenAI%20GPT.md)
		- ↗ [Meta LLama](../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/🪜%20LLM%20Foundation%20Models%20List%20&%20Evaluation%20and%20Benchmarks%20&%20Leaderboard/Main%20Stream%20General%20Models/Meta%20LLama.md)
		- ↗ [DeepSeek](../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/🪜%20LLM%20Foundation%20Models%20List%20&%20Evaluation%20and%20Benchmarks%20&%20Leaderboard/Main%20Stream%20General%20Models/DeepSeek.md)
		- ↗ [Moonshot Kimi](../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/🪜%20LLM%20Foundation%20Models%20List%20&%20Evaluation%20and%20Benchmarks%20&%20Leaderboard/Main%20Stream%20General%20Models/Moonshot%20Kimi.md)
		- ↗ [Zhipu GLM](../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/🪜%20LLM%20Foundation%20Models%20List%20&%20Evaluation%20and%20Benchmarks%20&%20Leaderboard/Main%20Stream%20General%20Models/Zhipu%20GLM.md)
- ↗ [GNN (Graph Neural Network)](2️⃣%20Neural%20Network%20Models%20🗿/GNN%20%28Graph%20Neural%20Network%29/GNN%20%28Graph%20Neural%20Network%29.md)
↗ [(Deep) Generative Models](../../Statistical%20%28Data-Driven%29%20Learning%20&%20Machine%20Learning%20%28ML%29/Probabilistic%20Modeling%20Distinction/🪽%20%28Deep%29%20Generative%20Models/%28Deep%29%20Generative%20Models.md)

↗ [Model Training (Classical ML & NN)](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Training%20%28Classical%20ML%20&%20NN%29.md)
- ↗ [Model Tuning & Hyperparameter Optimization (HPO)](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29.md) 🤔
- ↗ [ML Training Management & Visualization](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/ML%20Training%20Management%20&%20Visualization/ML%20Training%20Management%20&%20Visualization.md)
- ↗ [Model Validation & Metrics](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Model%20Validation%20&%20Metrics/Model%20Validation%20&%20Metrics.md)
- ↗ [Models Combination](3️⃣%20Model%20Training%20%28Classical%20ML%20&%20NN%29/Models%20Combination/Models%20Combination.md)
↗ [LLM Training, Utilization, and Evaluation](../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/LLM%20Training,%20Utilization,%20and%20Evaluation/LLM%20Training,%20Utilization,%20and%20Evaluation.md)
- ↗ [Post-Training & Fine Tuning](../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/LLM%20Training,%20Utilization,%20and%20Evaluation/LLM%20Training/Post-Training%20&%20Fine%20Tuning/Post-Training%20&%20Fine%20Tuning.md)
- ↗ [Pre-Training](../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/LLM%20Training,%20Utilization,%20and%20Evaluation/LLM%20Training/Pre-Training/Pre-Training.md)

↗ [Process Monitoring](4️⃣%20Process%20Monitoring/Process%20Monitoring.md)

↗ [Deployment & Application](5️⃣%20Deployment%20&%20Application/Deployment%20&%20Application.md)



## Ref
[Deep Learning vs. Machine Learning]: https://dzone.com/articles/deep-learning-vs-machine-learning-the-hottest-topi

[What Is the Necessity of Bias in Neural Networks?]: https://www.turing.com/kb/necessity-of-bias-in-neural-networks#components-in-artificial-neural-networks
Components in artificial neural networks:
1.  **Inputs:** They’re usually represented as features of a dataset which are passed on to a neural network to make predictions.
2.  **Weights:** These are the real values associated with the features. They are significant as they tell the importance of each feature which is passed as an input to the [artificial neural network](https://www.turing.com/kb/importance-of-artificial-neural-networks-in-artificial-intelligence).
3.  **Bias:** Bias in a neural network is required to shift the activation function across the plane either towards the left or the right. We will cover it in more detail later.
4.  **Summation function:** It is defined as the function which sums up the product of the weight and the features with bias.
5.  **Activation function:** It is required to add non-linearity to the neural network model

[AAAI2024 | 分享10篇优秀论文，涉及图神经网络、大模型优化、表格分析等热门话题]: https://mp.weixin.qq.com/s/F7X8N_wUyZQNhDtIfHm17Q

[🎬 学了10年神经网络才敢说，入门第1周看这个]: http://xhslink.com/o/8OaGmWGk5Wz 

[91 【大模型凭什么能叠上百层？ - 阿栗学长 | 小红书 - 你的生活兴趣社区】 😆 JNlas5d4sBlegU9 😆]: https://www.xiaohongshu.com/discovery/item/6ae52fd3000000001202f2a0?source=webshare&xhsshare=pc_web&xsec_token=ABJS52We8RrksL_J9lF4fdAUNgH8PEKZwyrrPeLHeCMYw=&xsec_source=pc_share
- residual connection
- layernorm & rmsnorm
