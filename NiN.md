**METHOD**

The method used here is **NiN (NETWORK IN NETWORK)**

**NiN**

In this model, I explain the **Network In Network** paper by Min Lin, Qiang Chen, Shuicheng Yan (2013). This paper was quite influential in that it had a new take on convolutional filter design, which inspired the **Inception** line of deep architectures from **Google**.

**The idea of Network In Network**

This paper had a new take on how the convolution filters are designed and how we map extracted features to class scores. This formed the basis of the Inception architecture. Two new concepts were introduced in this CNN architecture design:

* **MLPconv:** Replaced linear filters with nonlinear Multi Linear Perceptrons to extract better features within the receipt field (see the figure above). This helped in better abstraction and accuracy.

* **Global Average Pooling:** Got rid of the fully connected layers at the end thereby reducing parameters and complexity. This was replaced by the creation of as many activation maps in the last layer as there are classes. This was followed by averaging these maps to arrive at final scores, which is passed to softmax. This is performant and more intuitive.

**MLPConv**

Traditional CNN architectures use linear filters to do the convolution and extract features out of images. The early layers try to extract primitive features like lines, edges, and corners, while the later layers build on early layers and extract higher-level features like eyes, ears, nose etc. These are called latent features.Now, there can be variations in each of those features - there can be many different variations in eyes alone for e.g.. A linear filter (for e.g. to detect eyes) tries to draw straight lines to extract these features. Thus conventional CNN implicitly makes the assumption that the latent concepts are linearly separable.


![LINEAR NIN](http://teleported.in/post_imgs/11-Network_In_Network_img1.png)


![NONLINEAR NIN](http://teleported.in/post_imgs/11-Network_In_Network_img2.png)

**Global Average Pooling**

In traditional CNN architectures, the feature maps of the last convolution layer are flattened and passed on to one or more fully connected layers, which are then passed on to softmax logistics layer for spitting out class probabilities. The issue with this approach is that it is hard to decode how the usual fully connected layers seen at the end of CNN architectures map to class probabilities. They are black boxes between the convolution layers and the classifier. They are also prone to overfitting and come with lots of parameters to train. An estimate says that the last FC layers contain 90% of the parameters of the network.

![globalpool](http://teleported.in/post_imgs/11-Network_In_Network_img3.png)

**The advantages of this approach are:**

* The mapping between the extracted features and the class scores is more intuitive and direct. The feature can be treated as category confidence.

* An implicit advantage is that there are no new parameters to train (unlike the FC layers), leading to less overfitting.

* Global average pooling sums out the spatial information, thus it is more robust to spatial translations of the input.

**Conclusion**

The paper demonstrated the state-of-the-art classification performances with NIN on **CIFAR-10** and **CIFAR-100**, and reasonable performances on **SVHN** and **MNIST datasets** but more importantly gave a new direction to the design of convolution filters.

**NOTES**

The accuracy obtained by **NiN** is **96.0**%.

**References:**

* https://arxiv.org/abs/1312.4400
* https://openreview.net/forum?id=ylE6yojDR5yqX
