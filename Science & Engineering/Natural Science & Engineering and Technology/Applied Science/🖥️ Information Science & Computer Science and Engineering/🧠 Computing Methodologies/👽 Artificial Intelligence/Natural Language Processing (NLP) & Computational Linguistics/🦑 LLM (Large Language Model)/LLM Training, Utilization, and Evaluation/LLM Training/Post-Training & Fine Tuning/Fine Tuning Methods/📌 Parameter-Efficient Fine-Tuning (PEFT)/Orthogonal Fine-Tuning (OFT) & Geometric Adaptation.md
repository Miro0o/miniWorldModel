# Orthogonal Fine-Tuning (OFT) & Geometric Adaptation

[TOC]



## Res
### Related Topics


### Other Resources
https://arxiv.org/abs/2306.07280
Controlling Text-to-Image Diffusion by Orthogonal Finetuning
[Zeju Qiu](https://arxiv.org/search/cs?searchtype=author&query=Qiu,+Z), [Weiyang Liu](https://arxiv.org/search/cs?searchtype=author&query=Liu,+W), [Haiwen Feng](https://arxiv.org/search/cs?searchtype=author&query=Feng,+H), [Yuxuan Xue](https://arxiv.org/search/cs?searchtype=author&query=Xue,+Y), [Yao Feng](https://arxiv.org/search/cs?searchtype=author&query=Feng,+Y), [Zhen Liu](https://arxiv.org/search/cs?searchtype=author&query=Liu,+Z), [Dan Zhang](https://arxiv.org/search/cs?searchtype=author&query=Zhang,+D), [Adrian Weller](https://arxiv.org/search/cs?searchtype=author&query=Weller,+A), [Bernhard Schölkopf](https://arxiv.org/search/cs?searchtype=author&query=Sch%C3%B6lkopf,+B)

https://arxiv.org/abs/2506.19847
Orthogonal Finetuning Made Scalable
[Zeju Qiu](https://arxiv.org/search/cs?searchtype=author&query=Qiu,+Z), [Weiyang Liu](https://arxiv.org/search/cs?searchtype=author&query=Liu,+W), [Adrian Weller](https://arxiv.org/search/cs?searchtype=author&query=Weller,+A), [Bernhard Schölkopf](https://arxiv.org/search/cs?searchtype=author&query=Sch%C3%B6lkopf,+B)
Orthogonal finetuning (OFT) offers highly parameter-efficient adaptation while preventing catastrophic forgetting, but its high runtime and memory demands limit practical deployment. We identify the core computational bottleneck in OFT as its weight-centric implementation, which relies on costly matrix-matrix multiplications with cubic complexity. To overcome this, we propose OFTv2, an input-centric reformulation that instead uses matrix-vector multiplications (i.e., matrix-free computation), reducing the computational cost to quadratic. We further introduce the Cayley-Neumann parameterization, an efficient orthogonal parameterization that approximates the matrix inversion in the Cayley transform via a truncated Neumann series. These modifications allow OFTv2 to achieve up to 10x faster training and 3x lower GPU memory usage without compromising performance. In addition, we extend OFTv2 to support finetuning quantized foundation models and show that it outperforms the popular QLoRA in training stability, efficiency, and memory usage.



## Intro



## Ref
