# Weight Initialization
Initial weight is one of the key to let neural network learn quickly and accurately.
There are some points to keep in mind.

## use random weights from uniform distribution or normal distribution.
Although setting initial weights all zero are better than all one, in most of the cases, random weights from uniform distribution or normal distribution is better.
It depends on the problems, but most of the case, normal distribution is better (truncated normal distribution might be even better.)

## range of probability distributions: don't use too small range
Having too small range of probability distribution is not a good idea. Try some variety of ranges to see the results.

# Additional materials
Dealing with initial weights is a matter.
[Understanding the difficulty of training deep feedforward neural networks(Glorot and Bengio, 2010)](http://proceedings.mlr.press/v9/glorot10a/glorot10a.pdf)

[Delving Deep into Rectifiers: Surpassing Human-Level Performance on ImageNet Classification (He et al., 2015)](https://arxiv.org/pdf/1502.01852v1.pdf)

[Batch Normalization: Accelerating Deep Network Training by
Reducing Internal Covariate Shift(Ioffe and Szegedy, 2015)](https://arxiv.org/pdf/1502.03167v2.pdf)