# Model Validation & Metrics

[TOC]



## Res
### Related Topics
↗ [Objective & Cost & Loss Functions](../Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)
↗ [LLM Foundation Models List & Evaluation and Benchmarks & Leaderboard](../../../../../Natural%20Language%20Processing%20%28NLP%29%20&%20Computational%20Linguistics/🦑%20LLM%20%28Large%20Language%20Model%29/🪜%20LLM%20Foundation%20Models%20List%20&%20Evaluation%20and%20Benchmarks%20&%20Leaderboard/LLM%20Foundation%20Models%20List%20&%20Evaluation%20and%20Benchmarks%20&%20Leaderboard.md)


### Other Resources



## Intro



## Error
### Training Error
> [!links]
> ↗ [Objective & Cost & Loss Functions](../Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Optimizers%20&%20Model%20Optimization/Objective%20&%20Cost%20&%20Loss%20Functions.md)
> 
> | Major category                                 | Explicit subcategories                                                                                       | Main purpose                                                                      | Representative canonical losses/objectives                                                                                                                                         | Important aliases, instances, or composites                                                                  | Key milestones                                                                                   |
> | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
> | **1. Classical supervised and probabilistic**  | Regression; robust regression; classification; probabilistic prediction; imbalance/calibration; distillation | Fit labels or conditional distributions                                           | L1/MAE, L2/MSE, Gaussian/Poisson NLL, Huber, quantile, cross-entropy, hinge, Brier, focal, label-smoothed CE, distillation KL                                                      | Logistic loss = binary cross-entropy; softmax CE = categorical NLL                                           | Least squares; maximum likelihood; information theory; SVMs; calibrated probabilistic prediction |
> | **2. Ranking and metric learning**             | Pairwise/listwise ranking; sample-based metric learning; proxy/angular margin                                | Order candidates and structure embedding spaces                                   | RankNet, ListNet, BPR, contrastive, triplet, lifted structured, N-pair, center, Proxy-NCA, CosFace, ArcFace, Circle, supervised contrastive                                        | Siamese/triplet networks specify sampling and architecture as well as a loss                                 | Learning to rank; face recognition; retrieval                                                    |
> | **3. Self-supervised representation learning** | Contrastive; self-distillation; redundancy reduction; clustering; masked reconstruction                      | Learn transferable representations without semantic labels                        | InfoNCE, NT-Xent, BYOL regression, SimSiam cosine loss, SwAV swapped prediction, DINO cross-entropy, Barlow Twins, VICReg, masked reconstruction                                   | CPC uses InfoNCE; SimCLR uses NT-Xent; MoCo uses queue-based InfoNCE                                         | Contrastive predictive coding; joint-embedding SSL; masked autoencoding                          |
> | **4. Generative-model objectives**             | AE/VAE; GAN; EBM/flow; diffusion/score; flow matching/consistency                                            | Learn a data distribution or transport noise into data                            | Reconstruction, ELBO, GAN minimax/non-saturating, LSGAN, Wasserstein critic, exact flow NLL, NCE, score matching, DDPM simple loss, EDM weighting, flow matching, consistency loss | WGAN-GP adds gradient penalty; DDIM normally reuses a DDPM-trained model and is not a distinct loss          | VAE/GAN; normalizing flows; diffusion; continuous-time transport                                 |
> | **5. Vision-specific**                         | Segmentation; detection/localization; restoration/perceptual quality                                         | Optimize spatial overlap, boxes, boundaries, or visual fidelity                   | Dice, generalized Dice, Tversky, focal Tversky, IoU/GIoU/DIoU/CIoU, Lovász-Softmax, Smooth L1, focal, quality focal, perceptual, SSIM                                              | Detection systems usually use a weighted classification + localization composite                             | Medical segmentation; dense detection; perceptual synthesis                                      |
> | **6. NLP and sequence**                        | Token prediction; structured sequence models; alignment-free labeling; sequence-level generation             | Model tokens, align variable-length sequences, or optimize whole-sequence quality | Autoregressive NLL, masked-LM CE, CRF NLL, CTC, sampled softmax/NCE, minimum-risk training, policy-gradient/SCST, unlikelihood                                                     | “Language-model loss” and teacher-forced seq2seq loss are token cross-entropy, not new mathematical families | Neural language modeling; CTC; seq2seq; Transformer pretraining                                  |
> | **7. Multimodal foundation models**            | Image-text contrast; matching; generative/composite pretraining                                              | Align modalities and learn conditional generation                                 | CLIP symmetric InfoNCE, SigLIP sigmoid loss, image-text matching BCE, captioning/conditional NLL, masked multimodal reconstruction                                                 | ALIGN uses a CLIP-like contrastive objective; ALBEF/BLIP combine several losses                              | CLIP/ALIGN; fusion encoders; vision-language assistants                                          |
> | **8. LLM alignment and reasoning**             | SFT/RM/RLHF; offline preference optimization; on-policy RL; verifiers/RLVR                                   | Make generations preferred, safe, or verifiably correct                           | SFT NLL, Bradley–Terry reward loss, KL-regularized RL, PPO clipped surrogate, DPO, IPO, KTO, ORPO, SimPO, RLOO, GRPO, DAPO, GSPO, outcome/process verifier losses                  | RLHF and RLVR are training paradigms; GRPO/DAPO/GSPO are related policy-optimization objectives              | Deep RL from preferences; InstructGPT; DPO; DeepSeekMath/R1; process supervision                 |


**Training error**: model error on the training data


### Generalization Error
> [!Links]
> ↗ [K-Folds Cross Validation](General%20Evaluation%20Metrics/K-Folds%20Cross%20Validation.md)
> ↗ [Supervised Learning Evaluation Metrics](General%20Evaluation%20Metrics/Supervised%20Learning%20Evaluation%20Metrics.md)

**Generalization error**: model error on new data

#### Bias & Variance Tradeoff
> 🔗 https://en.wikipedia.org/wiki/Bias%E2%80%93variance_tradeoff

In [statistics](https://en.wikipedia.org/wiki/Statistics "Statistics") and [machine learning](https://en.wikipedia.org/wiki/Machine_learning "Machine learning"), the **bias–variance tradeoff** describes the relationship between a model's complexity, the accuracy of its predictions, and how well it can make predictions on previously unseen data that were not used to train the model. In general, as the number of tunable parameters in a model increases, it becomes more flexible, and can better fit a training data set. That is, the model has lower error or lower [bias](https://en.wikipedia.org/wiki/Bias_of_an_estimator "Bias of an estimator"). However, for more flexible models, there will tend to be greater **variance** to the model fit each time we take a set of [samples](https://en.wikipedia.org/wiki/Sample_\(statistics\) "Sample (statistics)") to create a new training data set. It is said that there is greater [variance](https://en.wikipedia.org/wiki/Variance "Variance") in the model's [estimated](https://en.wikipedia.org/wiki/Estimation_theory "Estimation theory") [parameters](https://en.wikipedia.org/wiki/Statistical_parameter "Statistical parameter").

The **bias–variance dilemma** or **bias–variance problem** is the conflict in trying to simultaneously minimize these two sources of [error](https://en.wikipedia.org/wiki/Errors_and_residuals_in_statistics "Errors and residuals in statistics") that prevent [supervised learning](https://en.wikipedia.org/wiki/Supervised_learning "Supervised learning") algorithms from generalizing beyond their [training set](https://en.wikipedia.org/wiki/Training_set "Training set"):
- The [_bias_](https://en.wikipedia.org/wiki/Bias_of_an_estimator "Bias of an estimator") error is an error from erroneous assumptions in the learning [algorithm](https://en.wikipedia.org/wiki/Algorithm "Algorithm"). High bias can cause an algorithm to miss the relevant relations between features and target outputs ([underfitting](https://en.wikipedia.org/wiki/Overfitting#Underfitting "Overfitting")).
- The _[variance](https://en.wikipedia.org/wiki/Variance "Variance")_ is an error from sensitivity to small fluctuations in the training set. High variance may result from an algorithm modeling the random [noise](https://en.wikipedia.org/wiki/Noise_\(signal_processing\) "Noise (signal processing)") in the training data ([overfitting](https://en.wikipedia.org/wiki/Overfitting "Overfitting")).

The **bias–variance decomposition** is a way of analyzing a learning algorithm's [expected](https://en.wikipedia.org/wiki/Expected_value "Expected value") [generalization error](https://en.wikipedia.org/wiki/Generalization_error "Generalization error") with respect to a particular problem as a sum of three terms, the bias, variance, and a quantity called the _irreducible error_, resulting from noise in the problem itself.

![](../../../../../../../../../../../Assets/Pics/Pasted%20image%2020260922161826.png)

---
**Bias & variance Tradeoff in Deep Learning**

> 📄 Belkin, Mikhail, et al. "Reconciling modern machine-learning practice and the classical bias–variance trade-off." _Proceedings of the National Academy of Sciences_ 116.32 (2019): 15849-15854.
> 
> Breakthroughs in machine learning are rapidly changing science and society, yet our fundamental understanding of this technology has lagged far behind. Indeed, one of the central tenets of the field, the bias-variance trade-off, appears to be at odds with the observed behavior of methods used in the modern machine learning practice. The bias-variance trade-off implies that a model should balance under-fitting and over-fitting: rich enough to express underlying structure in data, simple enough to avoid fitting spurious patterns. However, in the modern practice, very rich models such as neural networks are trained to exactly fit (i.e., interpolate) the data. Classically, such models would be considered over-fit, and yet they often obtain high accuracy on test data. This apparent contradiction has raised questions about the mathematical foundations of machine learning and their relevance to practitioners.
> 
> In this paper, we reconcile the classical understanding and the modern practice within a unified performance curve. This “double descent” curve subsumes the textbook U-shaped biasvariance trade-off curve by showing how increasing model capacity beyond the point of interpolation results in improved performance. We provide evidence for the existence and ubiquity of double descent for a wide spectrum of models and datasets, and we posit a mechanism for its emergence. This connection between the performance and the structure of machine learning models delineates the limits of classical analyses, and has implications for both the theory and practice of machine learning.

![](../../../../../../../../../../../Assets/Pics/Screenshot%202026-09-22%20at%2016.23.29.png)
<small>Curves for training risk (dashed line) and test risk (solid line). (a) The classicalU-shaped risk curve arising from the bias-variance trade-off. (b) The double descent risk curve, which incorporates the U-shaped risk curve (i.e., the “classical” regime) together with the observed behavior from using high capacity function classes (i.e., the “modern” interpolating regime), separated by the interpolation threshold. The predictors to the right of the interpolation threshold have zero training risk.</small>

##### Bias–variance Decomposition of MSE (Mean Squared Error)

##### Approaches

##### Applications



## Underfitting & Overfitting
![](../../../../../../../../../../../Assets/Pics/Screenshot%202023-07-07%20at%209.19.22%20AM.png)


#### Errors & Complexity (Learning Curve & Testing Curve)
![Screenshot 2023-01-30 at 2.36.10 PM](../../../../../../../../../../../Assets/Pics/Screenshot%202023-01-30%20at%202.36.10%20PM.png)

![Screenshot 2023-01-30 at 2.37.22 PM](../../../../../../../../../../../Assets/Pics/Screenshot%202023-01-30%20at%202.37.22%20PM.png)


### Dealing with Over-fitting
If we notice that a model performs much better on a training dataset than on the test dataset, this observation is a strong indicator of **overfitting**. Overfitting means the model fits the parameters too closely with regard to the particular observations in the training dataset, but does not generalize well to new data; we say that the model has a **high variance**. The reason for the overfitting is that our model is too complex for the given training data. Common solutions to reduce the generalization error are as follows:
- Collect more training data
- Introduce a penalty for complexity via regularization
- Choose a simpler model with fewer parameters
- Reduce the dimensionality of the data

#### 1️⃣ Dropout Layers
↗ [Regularizers & Dropouts](../Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Regularizers%20&%20Dropouts.md)

#### 2️⃣ Noise Layers
🔗 https://keras.io/layers/noise/

#### 3️⃣ Regularizers
> [!links]
> ↗ [Regularizers & Dropouts](../Model%20Tuning%20&%20Hyperparameter%20Optimization%20%28HPO%29/Regularizers%20&%20Dropouts.md)

Regularizers are added to individual layers:
- kernel_regularizer: Controls the main weights (lines connecting the green nodes)
- bias_regularizer: Controls the bias weights (lines connecting the orange nodes)
- activity_regularizer: Controls based on layer output (o1 and o2)
##### L1 and L2 regularization as penalties against model complexity

We defined the squared L2 norm of our weight vector, w, as follows:
$$L2: \Vert w \Vert ^2_2 = \displaystyle\sum_{j=0}^n w_j^2$$

Another approach to reduce the model complexity is the related L1 regularization:
$$L1: \Vert w \Vert _1 = \displaystyle\sum_{j=0}^n |w_j|$$

Here, we simply replaced the square of the weights by the sum of the absolute values of the weights. **In contrast to L2 regularization, L1 regularization usually yields sparse feature vectors and most feature weights will be zero**. Sparsity can be useful in practice if we have a high-dimensional dataset with many features that are irrelevant, especially in cases where we have more irrelevant dimensions than training examples. In this sense, L1 regularization can be understood as a technique for feature selection.
#### 4️⃣ (Data) Dimensionality Reduction
↗ [Dimensionality Reduction (Data Compression)](../../../../Statistical%20%28Data-Driven%29%20Learning%20&%20Machine%20Learning%20%28ML%29/Unsupervised%20Learning/Dimensionality%20Reduction%20%28Data%20Compression%29/Dimensionality%20Reduction%20%28Data%20Compression%29.md)

An alternative way to reduce the complexity of the model and avoid overfitting is dimensionality reduction via feature selection, which is especially useful for un-regularized models. There are two main categories of dimensionality reduction techniques: **feature selection** and **feature extraction**. Via feature selection, we select a subset of the original features, whereas in feature extraction, we derive information from the feature set to construct a new feature subspace.

↗ [Feature Engineering](../../1️⃣%20Datasets%20Preparation/Data%20Preprocessing/Feature%20Engineering/Feature%20Engineering.md)


### Dealing with Under-fitting
#TODO 



## Precision & Recall Tradeoff
> 🔗 https://en.wikipedia.org/wiki/Precision_and_recall

![|300](../../../../../../../../../../../Assets/Pics/Pasted%20image%2020260922160307.png)

For ==classification tasks==, the terms _true positives_, _true negatives_, _false positives_, and _false negatives_ compare the results of the classifier under test with trusted external judgments. The terms _positive_ and _negative_ refer to the classifier's prediction (sometimes known as the _expectation_), and the terms _true_ and _false_ refer to whether that prediction corresponds to the external judgment (sometimes known as the _observation_).

Let us define an experiment from _P_ positive instances and _N_ negative instances for some condition. The four outcomes can be formulated in a 2×2 ==[contingency table](https://en.wikipedia.org/wiki/Contingency_table "Contingency table") or [confusion matrix](https://en.wikipedia.org/wiki/Confusion_matrix "Confusion matrix"),== as follows:

![](../../../../../../../../../../../Assets/Pics/Screenshot%202026-09-22%20at%2016.09.22.png)


### F-measure
> 🔗 https://en.wikipedia.org/wiki/Precision_and_recall#F-measure

A measure that combines precision and recall is the [harmonic mean](https://en.wikipedia.org/wiki/Harmonic_mean "Harmonic mean") of precision and recall, the ==traditional F-measure or balanced F-score==: $$F = 2 \cdot \frac{\mathrm{precision} \cdot \mathrm{recall}}{\mathrm{precision} + \mathrm{recall}}$$
This measure is approximately the average of the two when they are close, and is more generally the [harmonic mean](https://en.wikipedia.org/wiki/Harmonic_mean "Harmonic mean"), which, for the case of two numbers, coincides with the square of the [geometric mean](https://en.wikipedia.org/wiki/Geometric_mean "Geometric mean") divided by the [arithmetic mean](https://en.wikipedia.org/wiki/Arithmetic_mean "Arithmetic mean"). There are several reasons that the F-score can be criticized, in particular circumstances, due to its bias as an evaluation metric.[1](https://en.wikipedia.org/wiki/Precision_and_recall#cite_note-Powers2011-1) This is also known as the $F_1$ measure, because recall and precision are evenly weighted.

It is a special case of ==the general $F_\beta$ measure== (for non-negative real values of $\beta$): $$F_\beta = (1+\beta^2)\cdot \frac{\mathrm{precision}\cdot\mathrm{recall}}{\beta^2\cdot\mathrm{precision}+\mathrm{recall}}$$
Two other commonly used $F$ measures are the ==$F_2$ measure==, which weights recall higher than precision, and the ==$F_{0.5}$ measure==, which puts more emphasis on precision than recall.

The F-measure was derived by van Rijsbergen (1979) so that $F_\beta$ "measures the effectiveness of retrieval with respect to a user who attaches $\beta$ times as much importance to recall as precision". It is based on van Rijsbergen's effectiveness measure $E_\alpha = 1 - \frac{1}{\frac{\alpha}{P} + \frac{1-\alpha}{R}}$, the second term being the weighted harmonic mean of precision and recall with weights $(\alpha, 1-\alpha)$. Their relationship is $F_\beta = 1 - E_\alpha$ where $\alpha = \frac{1}{1+\beta^2}$


### Generalization to Continuous Distribution
> 🔗 https://en.wikipedia.org/wiki/Precision_and_recall#Generalisation_to_continuous_distributions

The classical definitions of precision, recall, and F-score are formulated for [binary classification](https://en.wikipedia.org/wiki/Binary_classification "Binary classification"), where each instance is either true or false. Many practical domains, however, produce inherently _continuous_ signals rather than discrete labels. Generalising these metrics to continuous distributions enables their direct application to such data without the information loss introduced by thresholding.[25](https://en.wikipedia.org/wiki/Precision_and_recall#cite_note-31)

Two motivating examples illustrate the limitation of binary frameworks:
- **Quantitative finance.** A model may output a continuous buy/sell signal proportional to its conviction for each asset at a given moment. Applying a fixed threshold (e.g. signal > 0.1 = buy) discards conviction magnitude and conflates strong and mild signals, limiting the model's ability to correctly distinguish a strong buy from a mild one.
- **DNA methylation analysis.** Sequencing tools detect differentially methylated regions whose underlying signal is continuous, typically ranging from −1 to +1. Forcing this into a binary framework introduces similar distortions by treating all positive deviations as equivalent regardless of magnitude.

---
Definitions

Let $x_i$ denote the expected (ground-truth) signal and $y_i$ the observed (predicted) signal at each data point $i$. Then, precision, recall, and F-score can be calculated as:

$\text{Precision} = \frac{\sum \frac{2x_i y_i}{x_i^2+y_i^2} y_i^2}{\sum y_i^2}$

$\text{Recall} = \frac{\sum \frac{2x_i y_i}{x_i^2+y_i^2} x_i^2}{\sum x_i^2}$

$F = \frac{\sum 2x_i y_i}{\sum x_i^2+y_i^2}$

Note, sums may be replaced with integrals for continuous distributions depending on other continuous variables (i.e. $\sum \rightarrow \int d\xi$, $x_i \rightarrow x(\xi)$, $y_i \rightarrow y(\xi)$).

These definitions reduce to the classical binary versions when $x_i,y_i \in {0,1}$. However, continuous metrics reveal a deeper mathematical elegance. Consider a completely wrong ML model with random signal. Traditional binary metrics, blind to magnitude and sign, can still award such a model positive precision, recall and/or F-score (even 25% or higher for dense signal). The continuous formulas, by contrast, return exactly 0 for precision, recall, and F-score in this situation – because when expected and observed signals do not correlate, the numerator terms cancel to zero



## Complexity
### Model Complexity
![Screenshot 2023-01-30 at 2.38.33 PM](../../../../../../../../../../../Assets/Pics/Screenshot%202023-01-30%20at%202.38.33%20PM.png)


> [!Example] 🤔 Model Complexity Example: Decision Tree
> ![Screenshot 2023-01-30 at 2.38.51 PM](../../../../../../../../../../../Assets/Pics/Screenshot%202023-01-30%20at%202.38.51%20PM.png)


### Data Complexity
![Screenshot 2023-01-30 at 2.39.50 PM](../../../../../../../../../../../Assets/Pics/Screenshot%202023-01-30%20at%202.39.50%20PM.png)



## Ref
[Precision & Recall | Wikipedia]: https://en.wikipedia.org/wiki/Precision_and_recall

[Overfitting and Underfitting | Kaggle]: https://www.kaggle.com/code/ryanholbrook/overfitting-and-underfitting#
