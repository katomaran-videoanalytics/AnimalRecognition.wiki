# INTRODUCTION

**Neural Architecture Search Net**

Google Brain researchers (B. Zoph and Q.V. Le, 2017) have released a new concept called Neural Architecture Search (NAS). Basically, it is used as a cell in a **Recurrent Neural Network** to learn its own architecture using **reinforcement learning**. For a given range of operations and hyperparameters, multiple sequences are realized to maximize the accuracy as a signal reward for a given dataset. The objective is to learn the best sequence of operations (given a maximal depth) to get an optimized architecture. A CNN architecture learned with **NAS** have reached the state-of-the-art test error rate on the CIFAR-10 dataset.

![NASNET](https://cdn-images-1.medium.com/max/800/0*E2Vw6v2pNRRlHN3Y.png)

> Architecture of the best convolutional modules learnt with NAS computing the next hidden state using the past one as input. Left: the Normal Cell is the module creating the feature maps. Right: the Reduction Cell is the module reducing the size of the feature maps by a factor of two (it replaces max-pooling layers).

The authors have applied this method to spatial object detection. The NASNet network has an architecture learned from the CIFAR-10 dataset and is trained with the 2012 ImageNet dataset. This model is used for feature maps generation and is stacked into the Faster R-CNN pipeline. Then the entire pipeline is retrained with the COCO dataset.

The best NASNet models for object recognition have obtained a **43.1% mAP** score over the test-dev dataset of the COCO challenge with an **IoU = 0.5**. The lighter version of the NASNet optimized for mobile have a  score over the same dataset.

![FCNN](https://cdn-images-1.medium.com/max/800/1*u8w4Ocl_1zF8Nu3zHRuILg.png)

> Example of object detection results. Comparison of Faster R-CNN pipelines one is using Inception-ResNet as feature maps generator (top) and the other the NASNet model (bottom).



**REFERENCE**
* https://arxiv.org/pdf/1611.01578.pdf
* https://arxiv.org/pdf/1707.07012v4.pdf