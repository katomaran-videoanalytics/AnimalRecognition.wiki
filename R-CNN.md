# INTRODUCTION

**REGION-BASED CONVOLUTIONAL NETWORK (R-CNN)**

To bypass the problem of selecting a **huge number of regions**, Ross Girshick etal. proposed a method where we use selective search to extract just **2000 regions **from the image and he called them **region proposals**. Therefore, now, instead of trying to classify a huge number of regions, you can just work with 2000 regions. These 2000 region proposals are generated using the **selective search** algorithm which is written below.

```
Selective Search:

1. Generate initial sub-segmentation, we generate many candidate regions
2. Use greedy algorithm to recursively combine similar regions into larger ones 
3. Use the generated regions to produce the final candidate region proposals
```

**R-CNN**

![R-CNN1](https://cdn-images-1.medium.com/max/800/1*REPHY47zAyzgbNKC6zlvBQ.png)


These 2000 candidate region proposals are warped into a square and fed into a convolutional neural network that produces a **4096**-dimensional feature vector as output. The CNN acts as a feature extractor and the output dense layer consists of the features extracted from the image and the extracted features are fed into an **SVM** to classify the presence of the object within that candidate region proposal. In addition to predicting the presence of an object within the region proposals, the algorithm also predicts four values which are offset values to increase the precision of the bounding box. For example, given a region proposal, the algorithm would have predicted the presence of a person but the face of that person within that region proposal could’ve been cut in half. Therefore, the offset values help in adjusting the bounding box of the region proposal.

![R-CNN2](https://cdn-images-1.medium.com/max/800/1*NX5yYTi-eQjP0pMWs3UbUg.png)

**Problems with R-CNN**
* It still takes a **huge amount of time** to train the network as you would have to classify 2000 region proposals per image.
* It cannot be implemented real time as it takes around **47 seconds** for each test image.
* The selective search algorithm is a **fixed algorithm**. Therefore, no learning is happening at that stage. This could lead to the generation of bad candidate region proposals.

**REFERENCE:**

https://arxiv.org/pdf/1311.2524.pdf

https://ivi.fnwi.uva.nl/isis/publications/2013/UijlingsIJCV2013/UijlingsIJCV2013.pdf