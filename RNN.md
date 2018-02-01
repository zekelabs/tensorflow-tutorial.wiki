#### RNN Applications
* One to Many - Image captioning
* Many to One - Sentiment Analysis
* Many to Many - Object detection in Video Frames

#### Sequential data
* Image captioning
* Speech synthesis
* Music Generation
* Video games
* Language modeling

### Time Series data

### Markov Models
* Earlier markov models were used for modeling sequences
* As context window size grew, markov model become computationally impractical
* RNN are better than Markov models & others because they can capture the long range time dependencies in input data
* RNN acompolishes this because their hidden state captures information from long context window 7 doesn't have any limitation
* Input (0,1) - N is number of nodes in the hidden layer, 2^N is the number of states.
* If Output is 64 bit numbers - a single hidden layer of these nodes can represent 2^64^N

![](https://www.safaribooksonline.com/library/view/deep-learning/9781491924570/assets/dpln_0422.png)

![](https://www.safaribooksonline.com/library/view/deep-learning/9781491924570/assets/dpln_0423.png)