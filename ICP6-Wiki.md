# ICP6 - Wiki

## Objective

The objective of ICP6 was to train a Recurrent Neural Network (RNN) model on a set of text, which would allow us to generate our own text based on the training. Thanks to the instructor, our RNN model was already made. We were tasked with finding a new dataset for training and making four alterations to the model.  

## Implementation

Due to the model already being built for us, I will primarily focus on the four alterations I made to it. The first change I made consisted of  adding another GRU layer to the model. After reading about RNN models online, I discovered that adding multiple layers will further increase abstractions, thus decreasing over-fitting. The second change I made was adding a Dropout layer with a dropout percentage of 10%. I decided to add this layer because it means the model will randomly drop 10% of the training data, thus decreasing over-fitting. Both these layers were aimed at combating the aspect of over-fitting and hopefully increasing the overall accuracy of our model.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP6_DylanFox/images/one-two.png)

The third change I made was simple. I decided to increase the amount of epochs from 10 to 20. This was simply to provide more iterations of fitting the model with our dataset. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP6_DylanFox/images/three.png)

The fourth and final change I made to the model was altering the temperature value of the generate_text function. With the inline comments, I read that a lower value results in a more predictable text, while a higher value results in a lower predictable text. After running the function with various values between 0.5-5.0, I discovered that a value of 0.5 resulted in text generation that was most natural, or human-like. I decided to stick with this value.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP6_DylanFox/images/four.png)

Finally, after making those four changes, we can test our new model out. As you can see below, the generated text from our model has done a decent job. Spelling and grammar are not bad. While the text may not make complete sense, we can see that the model knows how to structure words, grammar, nouns, etc. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP6_DylanFox/images/result.png)

## Video

[Here](https://youtu.be/EsgtDL5TdU8) is a link to my video explanation.

## Conclusion

Overall, I found this ICP to be very interesting. This was my first time working with text generation and found it very insightful. In addition, I did more reading regarding RNN models that helped shed more light on the subject. As I continue with these assignments, the concept of adding these layers makes more and more sense. One problem I ran into was adding a LSTM layer to my model. I planned to add one of these layers to the model, but I found trouble with how it outputs data in the model versus how a GRU layer outputs data. This lead to more issues outside of compiling the model and with fitting the model to our dataset. Eventually, I decided to stack another GRU layer on top of the one already there. Regardless of this issue, I believe I know why this occurred and decided to take a different path to simplify the objective. 
