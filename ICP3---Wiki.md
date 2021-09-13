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
## Video
## Conclusion