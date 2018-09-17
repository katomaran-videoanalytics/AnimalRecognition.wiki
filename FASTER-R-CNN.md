# INTRODUCTION

**FASTER REGION-BASED CONVOLUTIONAL NETWORK**

Both of the above algorithms(R-CNN & Fast R-CNN) uses selective search to find out the region proposals. Selective search is a slow and time-consuming process affecting the performance of the network. Therefore, Shaoqing Ren et al. came up with an object detection algorithm that eliminates the selective search algorithm and lets the network learn the region proposals.

![FASRCNN](https://cdn-images-1.medium.com/max/800/1*pSnVmJCyQIRKHDPt3cfnXA.png)

Similar to Fast R-CNN, the image is provided as an input to a convolutional network which provides a convolutional feature map. Instead of using selective search algorithm on the feature map to identify the region proposals, a separate network is used to predict the region proposals. The predicted region proposals are then reshaped using a RoI pooling layer which is then used to classify the image within the proposed region and predict the offset values for the bounding boxes.

**COMPARISON OF TEST TIME SPEED OF OBJECT DETECTION ALGORITHMS**

![COMP](https://cdn-images-1.medium.com/max/800/1*4gGddZpKeNIPBoVxYECd5w.png)

From the above graph, you can see that Faster R-CNN is much **faster** than it’s predecessors. Therefore, it can even be used for real-time object detection.

**REFERENCE**
* https://papers.nips.cc/paper/5638-faster-r-cnn-towards-real-time-object-detection-with-region-proposal-networks.pdf

* https://ieeexplore.ieee.org/document/7485869/