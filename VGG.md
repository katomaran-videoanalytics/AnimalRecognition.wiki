**METHOD**

The method used here is **VGG16 and VGG19**.

In 2014, 16 and 19 layer networks were considered very deep (although we now have the ResNet architecture which can be successfully trained at depths of 50-200 for ImageNet and over 1,000 for CIFAR-10).

**VGG** 

VGG network is characterized by its simplicity, using only **3×3 convolutional layers** stacked on top of each other in increasing depth. Reducing volume size is handled by max pooling. Two fully-connected layers, each with 4,096 nodes are then followed by a softmax classifier.


![VGG](https://www.pyimagesearch.com/wp-content/uploads/2017/03/imagenet_vgg16.png)


**Visualization of VGG architecture**


![VGG](https://qph.fs.quoracdn.net/main-qimg-30abbdf1982c8cb049ac65f3cf9d5640)

Unfortunately, there are two major drawbacks with VGGNet:

* It is painfully **slow** to train.
* The network architecture weights themselves are quite **large** (in terms of disk/bandwidth).
* Due to its depth and number of fully-connected nodes, VGG is over **533MB** for **VGG16** and **574MB** for **VGG19**. This makes deploying VGG a tiresome task.

We still use VGG in many deep learning image classification problems; however, smaller network architectures are often more desirable (such as SqueezeNet, GoogLeNet, etc.).

**NOTES**

* The accuracy obtained by VGGNet is **96.8%**.

**REFERENCE**

* https://arxiv.org/pdf/1409.1556.pdf