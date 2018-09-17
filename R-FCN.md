### Introduction

**REGION-BASED FULLY CONVOLUTIONAL NETWORK**

**R-FCN** is a region-based object detection framework leveraging deep fully-convolutional networks, which is accurate and efficient. In contrast to previous region-based detectors such as Fast/Faster R-CNN that apply a costly per-region sub-network hundreds of times, our region-based detector is fully convolutional with almost all computation shared on the entire image. R-FCN can natually adopt powerful fully convolutional image classifier backbones, such as [ResNets](https://github.com/KaimingHe/deep-residual-networks), for object detection.

Fast R-CNN computes the feature maps from the whole image once. It then derives the region proposals (ROIs) from the feature maps directly. For every ROI, no more feature extraction is needed. That cuts down the process significantly as there are about 2000 ROIs. Following the same logic, R-FCN improves speed by reducing the amount of work needed for each ROI. The region-based feature maps are independent of ROIs and can be computed outside each ROI. The remaining work, which we will discuss later, is much simpler and therefore R-FCN is faster than Fast R-CNN or Faster R-CNN.

R-FCN was initially described in a [NIPS 2016 paper](https://arxiv.org/abs/1605.06409).

### Main Results

|                   | training data       | test data             | mAP   |
|-------------------|:-------------------:|:---------------------:|:-----:|
|R-FCN, ResNet-50  | VOC 07+12 trainval  | VOC 07 test           | 77.4% |
|R-FCN, ResNet-101 | VOC 07+12 trainval  | VOC 07 test           | 79.5% |



**RESULTS**

* Both Faster R-CNN +++ and R-FCN use ResNet-101 for feature extraction. (R-FCN uses multi-scale training.)

* R-FCN demonstrates **20x faster** than the Faster R-CNN.


![comp](https://cdn-images-1.medium.com/max/1600/1*YRdWvbmlqcTnD1yK-bAPXw.png)



**REFERENCE**

* https://medium.com/@jonathan_hui/understanding-region-based-fully-convolutional-networks-r-fcn-for-object-detection-828316f07c99

* https://www.robots.ox.ac.uk/~vgg/rg/papers/dai16nips.pdf
