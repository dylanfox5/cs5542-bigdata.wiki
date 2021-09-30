# ICP5 - Wiki
## Objective
The objective of ICP5 was to take the cifar10 dataset and build a model based off of the source code given to us from the instructor. We were tasked with altering four hyperparameters to try and improve the model. After changing parameters most logical, we were to test the new model on five new images from the internet. 
## Implementation
To start this assignment, I began by importing the models based on the source code given to us from the instructor. Once imported, I downloaded the dataset and created train and test variables.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP5_DylanFox/images/libraries.png)

Next, I had trouble viewing the images of the dataset. The source code from the instructor contained a dataset that was slightly different than the cifar10 data. To fix this, I was able to find some help on the internet because cifar10 is a famous dataset. I felt this was okay because it did not contribute to the goal of the assignment; it was purely for my own personal sake.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP5_DylanFox/images/preview.png)

The cifar10 dataset contains many images of 10 classes. Our goal is to build a model to detect what image is part of which class. Now that I've seen the images, I move into creating the first model. This is the model from the source code, without containing any augmentation or drop off. Hence, it our baseline model. We will try to improve from here.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP5_DylanFox/images/model1.png)

After instantiating the model, we move into fitting the model with our test sets.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP5_DylanFox/images/model1-fit.png)

Shown below, we can see the results of our first model. We can see there is a considerable delta between our test and train accuracy/loss. Our goal is to maximize accuracy and minimize loss. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP5_DylanFox/images/model1-graph.png)

To do this, we can start by augmenting the data. This can be seen below, as given by the instructor. Augmenting the data will distort its image, thus, creating images that are slightly different that can improve our model. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP5_DylanFox/images/dataaug1.png)

In addition to data augmentation, we can add a drop off layer to our sequential model. This will randomly drop off a certain percentage of our data. This is done with the aims to reduce the overfitting of our model. In this second model, we implement our data augmentation and add a drop off layer with a 20% rate.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP5_DylanFox/images/model2.png)

Next, we move into fitting our second model with our test sets. At this point, we are using the same model as the instructor ended the last lecture with. From here, we must decide four hyperparameters to alter.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP5_DylanFox/images/model2-fit.png)

After fitting, we can take a look at the improve results of our new model.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP5_DylanFox/images/model2-graph.png)

Before moving on, we can test this model on an image from the internet. Similar to before, testing our model on an image proved difficult because our data and model were slightly different than the instructors. This was due to using a different dataset. Therefore, it took time figuring out how to test this model on a separate image. Thankfully, examples were shown from the same source as above. Below, we can see that our model fails to predict the image. Our image is of a deer, but the model predicts it is part of the 3rd class (cat). The deer class is of index 4.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP5_DylanFox/images/test1.png)

Despite this, we move onto improving our model. The four hyperparameters I chose to alter were: data augmentation rotation percentage, data augmentation zoom percentage, drop off rate, and number of epochs. I chose two parameters form the data augmentation layer because I believed that increasing from 10% to 30% could differentiate the images even more, thus covering more accuracy. I chose increasing the drop off rate because I believed there was still room to reduce the overfitting. Finally, I chose to increase the number of epochs because I did not see the model stagnate yet. I believe there was still room to train, thus increase the number of epochs.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP5_DylanFox/images/model3.png)

Therefore, I move into fitting the model with our test sets. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP5_DylanFox/images/model3-fit.png)

Finally, we can see our third model's results. Shown below, we can see that the model actually does not perform as well. This can be a sign that changing our chosen hyperparameters was not ideal. It is likely that we changed the parameters slightly too much and it began to overfit our data once again. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP5_DylanFox/images/model3-graph.png)

Nonetheless, we can move into testing our new model with five images from the internet. I chose (in order) a deer, horse, plane, ship, and a truck. I ran the same method as shown above to test the model on each image. As seen below, the model predicts each of these images is of class 0, which is an airplane. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP5_DylanFox/images/model3-results.png)

At this point, we know that our third model did not improve. This means we should retreat back to the second model and make different alterations to the hyperparameters than we just tested. Despite not improving, we did learn that changing the parameters that we did change was not the best course of action and we learn from it. 
## Video

[Here](https://youtu.be/OFnGJzrYxwc) is a link to my video explanation.

## Conclusion

To conclude, this assignment proved difficult but very helpful. Up until now, I found it difficult to understand various layers of a sequential model. I believed this assignment helped shine some light on the confusion. In addition, it was very interesting to work with image recognition, which I have yet to do until now. Although my model did not improve, I did learn how various hyperparameters will affect your model. Specifically, in my case, it did not improve the model. Despite this, we learn from our trials and try again. 