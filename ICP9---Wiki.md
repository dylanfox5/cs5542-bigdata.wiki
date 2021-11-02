# ICP9 - Wiki

## Objective

The objective of ICP9 was to take any dataset of our choice and perform a linear regression upon the data. We are looking to find the Mean Squared Error, Y-Intercept, and Slope of the line of best fit. 

## Implementation

Implementing this algorithm was relatively simple.

We start by importing the required libraries, defining our dataset, and taking a look at the data we are working with.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP9_DylanFox/images/intro.png)

From here, we define our feature and label. For this dataset, I defined my feature as the age of Home. With this feature, I'll be predicting the price of a home. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP9_DylanFox/images/linear-regression.png)

From the image above, we can see the results of our line regression algorithm. 

Slope: -0.24603642
Y-Intercept: 43.09578407534933
MSE: 156.14

In addition, we can display this line across our graph. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP9_DylanFox/images/graph.png)

## Video

[Here](https://youtu.be/T1BG02OBOXs) is my video submission. 

## Conclusion

Overall, I found this ICP to pretty simple but important. Linear Regression is an easy method to implement quickly when you are dealing with continuous data. With this sort of analysis, you can quickly get an idea of what your predictions may look like. 

With the values that we found, they look to be accurate when compared with our line of best graph. Our graph has a slightly negative slope and looks to be crossing the Y-axis at about 43. With a MSE value of 156.14, I would argue that our prediction is OK. Our datasets are not large. When we think about the margin of error we probably have with each prediction, the sum of all those squares would most likely result in a value similar to 156. I say this value is OK because this can easily be improved. There are other features that we can implement. We can easily move into creating a multi-variable regression to incorporate and improve accuracy. 
