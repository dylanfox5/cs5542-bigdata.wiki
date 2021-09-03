# ICP2 - Wiki

## Objective
The objective of ICP2 was to take a .txt file and write an output that lists all the unique words grouped by the letter they start with. For example, determine the words that start with 'a', 'b', 'c', and so on. We are to complete this task using the PySpark environment.

## Implementation
To start, we were given a brief explanation on how to implement the PySpark environment. The first step was to ensure I could set up the modules properly.

![](https://github.com/dylanfox5/CS5542-BigData/blob/main/ICP2_DylanFox/images/setup.png)

Next, I needed to create a Spark Session and upload the .txt file in order to read it.

![](https://github.com/dylanfox5/CS5542-BigData/blob/main/ICP2_DylanFox/images/environment.png)

Then, it was time to alter the data. I started by importing the string module that was to be used later. Then, I read the .txt file. Next, I flattened the data and split by each word. This allowed me to view the data word by word. In addition, I filtered out the punctuation and the empty string values to clean the data.

With the data now cleaned and split by word, I can map the words that start with the same character to each other. This allowed me to view all the words that start with the same character, despite duplication.

The final step was to filter out the duplicated words. I did this by using a set function that filtered the needed duplicates out. Finally, we have the data mapped and grouped by the character the word starts with.

![](https://github.com/dylanfox5/CS5542-BigData/blob/main/ICP2_DylanFox/images/logic.png)

The final step was to save it as a text file.

![](https://github.com/dylanfox5/CS5542-BigData/blob/main/ICP2_DylanFox/images/tf.png)

Here is a link to the output file.

[Output](https://github.com/dylanfox5/CS5542-BigData/blob/main/ICP2_DylanFox/part-00000)


## Video
Here is the link to my video explaining my code.

[Video](https://www.youtube.com/watch?v=EC3MBEgkbjM)

## Conclusion
Overall, I enjoyed this ICP. I thought it was interesting to work with the PySpark environment. In addition, it was enjoyable using the lambda function. This function helped me a lot and simplified my logic. It can be used to loop through each value of a variable and make it easier to complete complex steps. The most difficult part was dealing with the syntax of the PySpark modules. This was my first time using it, so it took some time adjusting to it. 