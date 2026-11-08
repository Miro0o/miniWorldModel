# Autoencoders (AEs)

[TOC]



## Res
### Related Topics


### Other Resources



## Intro
> 🔗 https://en.wikipedia.org/wiki/Autoencoder

An **autoencoder** is a type of [artificial neural network](https://en.wikipedia.org/wiki/Artificial_neural_network "Artificial neural network") used to learn [efficient codings](https://en.wikipedia.org/wiki/Feature_learning "Feature learning") of unlabeled data ([unsupervised learning](https://en.wikipedia.org/wiki/Unsupervised_learning "Unsupervised learning")). An autoencoder learns two functions: an encoding function that transforms the input data, and a decoding function that recreates the input data from the encoded representation. The autoencoder learns an efficient representation (encoding) for a set of data, typically for [dimensionality reduction](https://en.wikipedia.org/wiki/Dimensionality_reduction "Dimensionality reduction"), to generate lower-dimensional embeddings for subsequent use by other [machine learning](https://en.wikipedia.org/wiki/Machine_learning "Machine learning") algorithms.

Variants exist which aim to make the learned representations assume useful properties.[[2]](https://en.wikipedia.org/wiki/Autoencoder#cite_note-:0-2) Examples are regularized autoencoders (_sparse_, _denoising_ and _contractive_ autoencoders), which are effective in learning representations for subsequent [classification](https://en.wikipedia.org/wiki/Statistical_classification "Statistical classification") tasks, and [_variational_ autoencoders](https://en.wikipedia.org/wiki/Variational_autoencoder "Variational autoencoder"), which can be used as [generative models](https://en.wikipedia.org/wiki/Generative_model "Generative model"). Autoencoders are applied to many problems, including [facial recognition](https://en.wikipedia.org/wiki/Facial_recognition_system "Facial recognition system"), [feature detection](https://en.wikipedia.org/wiki/Feature_\(computer_vision\) "Feature (computer vision)"), [anomaly detection](https://en.wikipedia.org/wiki/Anomaly_detection "Anomaly detection"), and [learning the meaning of words](https://en.wikipedia.org/wiki/Word_embedding "Word embedding"). In terms of [data synthesis](https://en.wikipedia.org/wiki/Synthetic_data "Synthetic data"), autoencoders can also be used to randomly generate new data that is similar to the input (training) data.


### Applications



## AE Variations
### VAE (Variational Autoencoder)


### SAE (Sparse Autoencoder)


### DAE (Denoising Autoencoder)
AE 的训练目标不是恢复带噪声的输入，而是恢复干净的原始输入。

因此：
$L_{\text{DAE}} = \|x-D(E(\widetilde x))\|^2$

如果考虑整个数据分布和噪声随机性：
$\min_{\theta,\phi} \mathbb E_{x,\widetilde x} \left[ \|x-D_\phi(E_\theta(\widetilde x))\|^2 \right]$

这个目标会鼓励模型学会区分哪些是数据中的有用结构，哪些可能只是人为加入的扰动。


Learning by projecting noisy samples back to the data manifold.


### CAE (Contractive Autoencoder)


### Masked Modeling & MAE (Masked Autoencoder)
> 📄 He, Kaiming, et al. "Masked autoencoders are scalable vision learners." _2022 IEEE/CVF conference on computer vision and pattern recognition (CVPR)_. IEEE, 2022.



## Ref
