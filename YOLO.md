# INTRODUCTION

**YOU ONLY LOOK ONCE**

The YOLO model (J. Redmon et al., 2016)) directly predicts bounding boxes and class probabilities with a single network in a single evaluation. The simplicity of the YOLO model allows real-time predictions.

Initially, the model takes an image as input. It divides it into an SxS grid. Each cell of this grid predicts B bounding boxes with a confidence score. This confidence is simply the probability to detect the object multiply by the IoU between the predicted and the ground truth boxes.

![YOLO](https://cdn-images-1.medium.com/max/800/1*n09xW-miKM_0M62a8VsVjw.png)

> Example of application. The input image is divided into an SxS grid, B bounding boxes are predicted (regression) and a class is predicted among C classes (classification) over the most confident ones. Source: J. Redmon and al. (2016)


The CNN used is inspired by the GoogLeNet model introducing the inception modules. The network has 24 convolutional layers followed by 2 fully-connected layers. Reduction layers with 1x1 filters⁴ followed by 3x3 convolutional layers replace the initial inception modules. The Fast YOLO model is a lighter version with only **9 convolutional layers** and fewer number of filters. Most of the convolutional layers are pretrained using the ImageNet dataset with classification. Four convolutional layers followed by two fully-connected layers are added to the previous network and it is entirely retrained with the 2007 and 2012 PASCAL VOC datasets.

The YOLO model however predicts a high number of bounding boxes. Thus there are a lot of bounding boxes without any object. The Non-Maximum Suppression (NMS) method is applied at the end of the network. It consists in merging highly-overlapping bounding boxes of a same object into a single one. The authors noticed that there are still few false positive detected.

![COMP](https://cdn-images-1.medium.com/max/800/1*bBVa18sgJ2_L9Azxngibbw.png)

The YOLO model has a 63.7% mAP score over the 2007 PASCAL VOC dataset and a **57.9% mAP** score over the 2012 PASCAL VOC dataset. The Fast YOLO model has lower scores but they have both real time performances.

|          MODEL    |        mAP       | FPS             | REAL TIME SPEED   |
|-------------------|:-------------------:|:---------------------:|:-----:|
|FAST YOLO | 52.7%  | 155         | YES|
|YOLO | 63.4%  | 45           | YES |


The limitation of YOLO algorithm is that it struggles with small objects within the image, for example it might have difficulties in detecting a flock of birds. This is due to the spatial constraints of the algorithm.

**REFERENCE**
* https://pjreddie.com/darknet/yolo/
* https://hackernoon.com/understanding-yolo-f5a74bbc7967
