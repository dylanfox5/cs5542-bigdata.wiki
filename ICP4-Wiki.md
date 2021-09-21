# ICP4 - Wiki
## Objective

The objective of ICP4 was to use the same dataset as the previous week, a Twitter dataset containing tweets that were classified as racist vs. not racist. The goal was to complete a sentiment analysis using the Keras library and Deep Learning. 

## Implementation

To start this ICP4, I started by implementing the libraries that I will be using.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP4_DylanFox/images/libraries.png)

The next step was set a seed and read the data. The purpose of setting a seed is it allows us to reproduce our results. If we did not set a seed, each time the model was ran, it would produce new results. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP4_DylanFox/images/seed-data.png)

Then, we head into preprocessing our data. We need to remove special characters, punctuation, stop words, and convert to lower case. This will allow us to seamlessly analyze our data, free of debris.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP4_DylanFox/images/preprocessing.png)

Next, we move into the step of splitting our data into train and test sets. I used an 80-20 split. After that, I created a graph to view the "sentiments" of all our data. We can see that the vast majority of our data is categorized as a 0 (not racist). This is important to note because our end results should reflect the true nature of our data.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP4_DylanFox/images/train-test.png)

After splitting our data, we move into tokenizing and padding each dataset variable. This will prepare our data for the Sequential model from the Keras library. This deep learning model expects our data to be converted into numbers (tokenizing) and should be of the same size (padding). Due to the max character limit of a tweet being 280, I used this number as the max length for the padding method. This means, if a tweet is less than 280 characters, trailing zeros will be truncated to the end so that each tweet is of the same size.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP4_DylanFox/images/tokenize-pad.png)

To create our model, we need to instantiate a Sequential model from the Keras library. After that, we must create an Embedding layer. After researching how to do this, I decided to use a customize Embedding layer to simplify my code. There are other options, such as GloVe or word2vec libraries, that have pretrained data to improve the accuracy. These datasets show relationships between words in a vectorized form, perfect for the Sequential model. 

After an embedding layer is created, I instantiate a Flatten and Dense layer and add them to my model. I use an activation method of sigmoid because our sentiment analysis is a classification problem.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP4_DylanFox/images/create-layer.png)

Finally, I fit the model on my training set and then evaluate it on my test set. I used 10 epochs, which resulted in an accuracy of 96%

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP4_DylanFox/images/fit-eval.png)

After conducting the model, we can check how efficient it was using 10 epochs. With the graphs below, we can see that our test set does well consistently throughout 10 epochs. This means that there isn't much difference in accuracy across each one.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP4_DylanFox/images/graphs.png)

## Video

[Here](https://youtu.be/P0nSYdlR_cs) is the link to my video explanation.

## Conclusion

To conclude, I believe this assignment may have been the most challenging, yet. This is due to the fact I have never worked with the Keras library nor deep learning techniques before. Although figuring out how these technologies work took time, completing a sentiment analysis made it easier to conceive because of my experience with this type of analyses. Overall, I learned more about how deep learning works and how multiple layers can be used together to create a machine learning model. 