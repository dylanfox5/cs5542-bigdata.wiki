# ICP3 - Wiki
## Objective
The objective of ICP3 was to take a dataset of tweets and complete a sentiment analysis assessment. To do this, we needed to preprocess the data to ensure it is ready to complete an analysis on the set. To complete the end goal of analyzing the sentiment, I conducted a Random Forest classification test.

## Implementation
The first step was to import some of the required modules to complete this task.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP3_DylanFox/images/libraries.png)

Next, we can take a look at our data by reading the file.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP3_DylanFox/images/dataset.png)

Here, we can see that we have a column for "label" and "tweet". The "label" column is referring to the sentiment value of that tweet. This is the value we will be predicting and using to train/test our data. 

Now we can start to preprocess the data. We need to first create variables that reference our "feature" (tweets) column and our "label" (label) column. After that, we can iterate through each tweet to remove punctuation, special characters, numbers, and Twitter profile mentions (@user). This will clean our data for analysis. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP3_DylanFox/images/preprocessing.png)

Next, we can import our libraries for Random Forest, prepare the data by vectorization, split our data into train and test sets, and run the analysis.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP3_DylanFox/images/tfidf-test-train.png)

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP3_DylanFox/images/randomforest.png)

Then, we take a look at the results of our analysis. The confusion matrix below tells us that we predicted accurately a total of 5921+210=6131 rows. On the other hand, we were inaccurate on 262 rows. This gives us a accuracy score of 0.959 which is good.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP3_DylanFox/images/rfresults.png)

To conduct further analysis of the data, we can look to create distributions of common words. To do this, we start by tokenizing the data into sentences and words. This is shown below.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP3_DylanFox/images/tokenization.png)

From here, we can import a library to conduct a distribution of the frequency of words. Before we do this, we must remove all punctuation and stop words to ensure accurate and relevant data. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP3_DylanFox/images/dist.png)

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP3_DylanFox/images/distgraph.png)

Another way of visualizing the frequency of words is through a wordcloud. A wordcloud is a quick and easy way to determine the most used words in a dataset. This is shown below. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP3_DylanFox/images/wordcloud.png)

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP3_DylanFox/images/worldcloudgraph.png)

To complete our analysis, we can complete a PoS and tag the words with their defined categorical structure to their respective sentence. This allows us to see how NLP will categorize each word.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP3_DylanFox/images/pos.png)

## Video

[Here](https://www.youtube.com/watch?v=R4cSUdnNd_I) is the link to my video explanation.

## Conclusion

To conclude, I believe this ICP assignment was very entertaining. Sentiment analysis has always been an interest of mine, so it was fun to actually apply it myself. I believe the most difficult part of the assignment was determining what preprocessing steps were needed to conduct the analysis. Once I figured that out, I needed to determine what sort of analysis to run. Due to the "label" column being sorted into two categories, I know I needed a Binary Classification. This was the reasoning behind my choice for the Random Forest Classification. Overall, I learned a lot about how to prepare the data for sentiment analysis and how to complete the analysis. 