# ICP8 - Wiki

## Objective

The objective of ICP8 was to take the autoencoder algorithm built by the professor and add two layers to the encoder and decoder paths. This gives us a chance to understand how these models are affecting a generative model. 


## Implementation

Due to the algorithm already being built by the professor, I will focus on the encoder and decoder and the results. Starting with the encoder, I added a BatchNormalization and Dense layer to the path. 

I added a BatchNormalization layer because this is an efficient layer to use when working with Deep Learning. It normalizes each batch of the learning process, thus requiring less training iterations or epochs to produce a suitable training process. I added another Dense layer because it reinforces the bottleneck of the algorithm.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP8_DylanFox/images/encoder.png)

In the decoder path, I added two BatchNormalization layers. This is in similar reason to the reason above. This layer will normalize each batch of the learning process. It stabilizes each iteration, thus making each iteration or epoch more efficient -- hopefully, improving the results of our generative model. 

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP8_DylanFox/images/decoder.png)

Shown below, we can see the results of our new autoencoder.

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP8_DylanFox/images/graph1.png)

![](https://github.com/dylanfox5/cs5542-bigdata/blob/main/ICP8_DylanFox/images/graph2.png)

Specifically in the graph that generates the digits, we can see the representation is bit more clear-cut, or defined. This is most likely due to the normalization of the batches within our algorithm that we added. 

## Video

[Here](https://youtu.be/E644xcnP2cc) is a link to my video explanation.

## Conclusion

Overall, this ICP8 was interesting. It was my first time working with autoencoder and generative models. This is definitely a huge interest of mine, especially in the current state of the world. With new technologies, like NFTs, generative models are becoming more popular to produce computational art and other aspects. 

While going through this ICP, I did have trouble picking out new layers to add to the encoder and decoder paths. This is due to the fact that each size parameters must align with each other between the encoder and decoder. With not much experience before, this proved a bit tricky and took some time. After some research and trial/error, I began to understand more about how each layer is affecting one another. 