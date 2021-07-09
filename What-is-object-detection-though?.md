Let's start from the beginning. I think at this point we know more or less what an image classifier is. It is a tool which helps us to tell whether a picture contains an object of a certain class or not. However, image classification has an interesting down side that I will briefly cover.

1. Image Classification models cannot tell WHERE that object was located in the picture. Just a percentage of how present its features are. 

This problem is what object detection models attempt to solve and the key point to differentiate them. If that wasn't illustrative enough here is a picture 

![Object detection versus Image Classification](https://github.com/DimasVeliz/detection-api/blob/main/assets/img/detectionVSClassification.png)

Image classification can be done in several ways, ranging from kNN (k-nearest neighbors), to decision trees to Deep Neural Networks. However, Object detection requires more complex approaches as it contains the image classification task and the localization of each identified object. 

In General, Object Detection tasks are performed using CNN (Convolutional Neural Networks) which are a particular form of DNN. The convolution is nothing more than a buzzword :) that I will try to summarize later on (although you don't need to understand that in order to use a CNN).

There are many popular object detection architectures, they differ in the way that the Neural Network behind is organized (number of layers, amount of neurons, amount of filters….)

We, however, will use the simplest one, as it is fast and an out-of-the-box solution. Its name is YOLO, which stands for You Only Look Once. Yolo, as of today, has released 3 major versions, v2,v3 and v4. The versions have shown differences in accuracy and speed. We will use the v4 to build our system.


To interact with CNN or any other type of ML models the community has built several tools. These tools exist to facilitate their configuration, creation, modification and hyper-parameter-tuning. Among them, we can mention PyTorch, TensorFlow and Darknet, but they can be potentially built by anyone with enough knowledge about this topic.

Both Darknet and Tensorflow provide an API to do object detection, you are required to give them some data, they will forward this data through the CNN and the output layer will give you the desired results. Important to mention that their API is NOT a web API.

If you have any question about the differences between API and WebAPIs write them here
/*
*/
