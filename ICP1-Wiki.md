# ICP1 - Wiki

## Objective
ICP1's objective was to complete three analyses of a dataset. These analyses were aimed to conduct exploratory analysis of the data. After conducting these analyses, we should have gained insight and knowledge into patterns and trends of how the data was composed.

## Implementation
To start, we were given some sample code that explored the beginnings of the data. This included looking at the data and determining the shape and types of variables.

![Head and Shape code](https://github.com/dylanfox5/CS5542-BigData/blob/main/ICP1_DylanFox/images/head-shape.png)

![Column types](https://github.com/dylanfox5/CS5542-BigData/blob/main/ICP1_DylanFox/images/types.png)

For the first analysis, I chose to run a simple histogram of the "radius_mean" column. This can be run for any column of the user's choosing. When you are first given data, it's important to understand how your data is distributed. If we look at the "radius_mean" column, we can see that the data is distributed in a normal fashion -- maybe even a little skewed. But, this is important because this will dictate what sorts of analyses we will run as we start to determine the important features and predictions.

![Hist code](https://github.com/dylanfox5/CS5542-BigData/blob/main/ICP1_DylanFox/images/hist-code.png)

![Hist graph](https://github.com/dylanfox5/CS5542-BigData/blob/main/ICP1_DylanFox/images/hist.png)

The next analysis, I chose to run a boxplot of the "radius_mean" column. Similarly to the first analysis, this can be run for any column that is needed. I chose the "radius_mean" to stay consistent. Looking at the plot, we can compare it to the histogram to verify our data. We can see that there are a number of outliers towards the top. When compared to our histogram, this makes sense as the histogram values decrease as the x-value increases. This is important because it allows us to verify our initial analysis and to see more of the data. We can see that the bulk of our data hover in that 12-16 range.

![box code](https://github.com/dylanfox5/CS5542-BigData/blob/main/ICP1_DylanFox/images/boxplot-code.png)

![box code](https://github.com/dylanfox5/CS5542-BigData/blob/main/ICP1_DylanFox/images/box.png)

For our final analysis, I conducted a pearson correlation between each possible column variable combination. This will allow us to see which columns are positively or negatively correlated. This is an important analysis because it gives us an early indicator of which values are similar. Because this dataset has around 30 columns, we will eventually want to decrease that number to determine our important features. If two columns are highly correlated, we may be able to dispose of one and not decrease our overall variance of the data by too much.

![corr code](https://github.com/dylanfox5/CS5542-BigData/blob/main/ICP1_DylanFox/images/corr-code.png)

![](https://github.com/dylanfox5/CS5542-BigData/blob/main/ICP1_DylanFox/images/corr.png)

## Video Link
Here is the link to my video explaining the data.

[Video](https://youtu.be/YyJn27oJUlw)

## Conclusion
From completing this ICP, I've started to think more like a data scientist again. I've completed analyses of datasets before, but it's been awhile. When presented with a dataset, we must understand where to start and what patterns to look for. The exploratory phase of any dataset is usually consistent among any dataset. We need to determine how it is distributed, what values are correlated, and any patterns that may arise. Because we were not given a final target variable to predict, our goal is to only understand the data.

Some challenges I faced were determining what sort of analyses to conduct. I wasn't completely sure how complex to get. I figured completing these three analyses, though relatively simple, would suffice because they are needed for further exploration of the data. Another challenge I faced, as aforementioned, was starting to think like a data scientist again. 