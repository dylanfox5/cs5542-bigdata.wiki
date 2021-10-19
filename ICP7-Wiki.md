# ICP7 - Wiki

## Objective

The objective of ICP7 was to take the KMeans clustering algorithm covered in class and determine a suitable number of clusters for a dataset. We are to determine this by visualizing the Elbow Plot that allows us to see an optimal k-value. After running the algorithm with different k-values, we are to compare the results.

## Implementation

Due to the KMeans clustering algorithm already being implemented by the instructor, I will focus on my findings of comparing different k-values. To start, I needed to choose a new dataset. I found this one that contains consumer age, annual income, and spending habits that allowed me to quickly run a KMeans algorithm on it. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP7_DylanFox/images/intro.png)

Due to this dataset containing categorical data, I needed to encode the Gender column. The Sklearn library imports an encoder.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP7_DylanFox/images/encode.png)

With the data prepped, we move into standardizing it. This is needed because it scales down the values of every column, making it easier to run a KMeans clustering on it.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP7_DylanFox/images/standardize.png)

Next, we can produce our elbow plot. Here, we can see that a k-value between 3 and 5 seems to be most optimal. Therefore, we will test k-values of 2, 3, 4, 5, and 6.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP7_DylanFox/images/elbow.png)

With 2 clusters, we can see that there is a bit of overlap between the two. While this data does segment into 2 clusters not too badly, we can see how the data is structured that we can segment even further. It's not terrible, but we can do better.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP7_DylanFox/images/2clusters.png)

With 3 clusters, we can still see some overlap with the clusters on the bottom. They aren't as nicely defined.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP7_DylanFox/images/3clusters.png)

Based on the data structured, you can make an argument for 4 clusters. As seen below, we see that it doesn't do an awful job. But, there is still some overlap and a lack of definition in the middle. With more data, this could be the most optimal.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP7_DylanFox/images/4clusters.png)

5 clusters seems to do a similar job to 4 clusters. An argument can be made for both values. With more data, I think we would start to see a smarter algorithm that favors 4 clusters.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP7_DylanFox/images/5clusters.png)

Finally, with 6 clusters, we can see that there is just too many clusters. With more clusters, there's more inertia. Based on the graph and elbow plot, we know that 6 is too many.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP7_DylanFox/images/6clusters.png)

## Video

[Here](https://youtu.be/AAXA4qA-K0s) is a link to my video explanation.

## Conclusion

As aforementioned, I believe that 4 or 5 clusters is the most ideal. The dataset that I used was very small. Therefore, it is possible to not be able to train as much as we'd like. With more data, it's very possible that these k-values start to lessen the overlap between clusters and start to become more accurate. I believe that 4 clusters is the ideal k-value. This is because the data can clustered into 4 groups rather nicely, while also lowering the inertia value. 

Overall, I think this ICP was very interesting. I've worked with KMeans clustering before so this wasn't too difficult. It's always nice to see the knowledge you have beforehand translate well in these situations. I think the toughest challenge I faced was figuring out how to encode the categorical data columns. Once I did that, it went rather smoothly. 