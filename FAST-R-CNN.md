# INTRODUCTION

**FAST REGION-BASED CONVOLUTIONAL NETWORK**

The same author of the previous model (R-CNN) solved some of the drawbacks of R-CNN to build a faster object detection algorithm and it was called **Fast R-CNN**. The approach is similar to the **R-CNN algorithm**. But, instead of feeding the **region proposals** to the CNN, we feed the input image to the CNN to generate a **convolutional feature map**. From the convolutional feature map, we identify the region of proposals and warp them into squares and by using a RoI pooling layer we reshape them into a fixed size so that it can be fed into a fully connected layer. From the RoI feature vector, we use a **softmax layer** to predict the class of the proposed region and also the offset values for the bounding box.

![FR-CNN](https://cdn-images-1.medium.com/max/800/1*0pMP3aY8blSpva5tvWbnKA.png)

The reason “Fast R-CNN” is **faster** than R-CNN is because you don’t have to feed 2000 region proposals to the convolutional neural network every time. Instead, the convolution operation is done only once per image and a feature map is generated from it.

![GRAPH](https://cdn-images-1.medium.com/max/800/1*m2QO_wbUPA05mY2q4v7mjg.png)

From the above graphs, you can infer that Fast R-CNN is significantly faster in training and testing sessions over R-CNN. When you look at the performance of Fast R-CNN during testing time, including region proposals slows down the algorithm significantly when compared to not using region proposals. Therefore, region proposals become bottlenecks in Fast R-CNN algorithm affecting its performance.

**REFERENCE**

* https://www.cv-foundation.org/openaccess/content_iccv_2015/papers/Girshick_Fast_R-CNN_ICCV_2015_paper.pdf