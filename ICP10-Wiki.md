# ICP10 - Wiki

## Objective

The objective of ICP10 was to utilize the OpenAI Python environment and the Game library to stimulate the CartPole game. This game consists of a pole balancing on a cart. The objective is to balance the pole on top of the cart. We were tasked with building a DQN to achieve this game. 


## Implementation

To start off, we need to load the appropriate libraries to access the game simulator. This proved to be a very tricky task. Due to using the Google Colab IDE, the standard way of implementing this simulator did not function as expected. To work around these technicalities, I did a bit of research to figure out how others worked around this. In order to visualize the game, we needed to wrap the game environment with another display library. This allowed us to visualize our results now. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP10_DylanFox/images/setup.png) 

From there, we can move into defining our DQN model. Due to my lack of experience and knowledge with this topic, I found it helpful to compare what others have done to accomplish simulating this game using a DQN model. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP10_DylanFox/images/one.png)

As we can see above, we define a function that will simulate and solve our game. We design the constructor with parameters to learn the game as it plays each time. With using a Sequential Model, we can create a stack of layers that will train our algorithm. In addition, we define methods that will help the algorithm remember what actions to take in future games. 

Next, we can look at the code that runs the program. With plans to train or run this simulator hundreds of times, this will determine the average number of ticks it took for the game to solve for each 100 play throughs of the game. A tick represents how long the game runs before solving.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP10_DylanFox/images/two.png)

Finally, we can look at our results. Because visualizing our results is formatted in a video, I decided for the purpose of this wiki to use the print formatted results. Shown below, we can see that after 500 play throughs of the game, it still did not solve. This is due to the reason that 500 is too small of a value. With more training, the DQN does train enough to solve the game. As we can see from the output, the average ticks decreased over time, meaning that it did slightly improve as training continued. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP10_DylanFox/images/three.png)


## Video

[Here](https://youtu.be/pFuz8UTuGmQ) is my video explanation.


## Conclusion

Overall, I think this was one of the more difficult ICPs we have completed. This is primarily due to the fact that the Google Colab IDE did not mesh well with the OpenAI environment. Even after spending many hours researching as to why, I'm still not 100% sure. In addition, the source code provided by the professor was much simpler than what this ICP turned out to be. Therefore, it became difficult to determine next steps as I could not reference the source code and be effective. 

Nonetheless, this was still very interesting. I have never worked with the OpenAI environment before, nor game simulation. This peaked my interest, and I think I'd like to continue to look into this sort of work in the future. This did provide some useful experience working with DQN models because as I said before, I have never worked with this sort of thing until now. 
