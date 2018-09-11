**METHOD**

The method used here is **Alexnet**

**ALEXNET**

In 2012, AlexNet significantly outperformed all the prior competitors and won the challenge by reducing the top-5 error from 26% to 15.3%. The second place top-5 error rate, which was not a CNN variation, was around 26.2%.

**THE ARCHITECTURE**

It contains **5 convolutional layers** and **3 fully connected layers**. Relu is applied after very convolutional and fully connected layer. Dropout is applied before the first and the second fully connected year. The image size in the following architecutre chart should be 227 * 227 instead of 224 * 224, as it is pointed out by Andrei Karpathy in his famous CS231n Course. More insterestingly, the input size is 224 * 224 with 2 padding in the pytorch torch vision. The output width and height should be (224–11+4)/4 + 1=55.25! The explanation here is pytorch Conv2d apply floor operator to the above result, and therefore the last one padding is ignored.

![AlexNet Architecture](https://cdn-images-1.medium.com/max/800/0*xPOQ3btZ9rQO23LK.png)

**TRAINING**


The network takes 90 epochs in five or six days to train on two GTX 580 GPUs. SGD with learning rate 0.01, momentum 0.9 and weight decay 0.0005 is used. Learning rate is divided by 10 once the the accuracy plateaus. The leaning rate is descreased 3 times during the training process.

**NOTES**

* The accuracy obtained by AlexNet is **95.8%**
* AlexNet consists of **8 layers**
