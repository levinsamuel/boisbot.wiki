The results of the prediction have not been good. Here are some ideas how to improve it.

## Suggestions copied from the article:

original implementation instructions and suggestions below are from: https://machinelearningmastery.com/text-generation-lstm-recurrent-neural-networks-python-keras/

> 10 Extension Ideas to Improve the Model
Below are 10 ideas that may further improve the model that you could experiment with are:
> 
> - Predict fewer than 1,000 characters as output for a given seed.
> - Remove all punctuation from the source text, and therefore from the models’ vocabulary.
> - Try a one hot encoded for the input sequences.
> - Train the model on padded sentences rather than random sequences of characters.
> - Increase the number of training epochs to 100 or many hundreds.
> - Add dropout to the visible input layer and consider tuning the dropout percentage.
> - Tune the batch size, try a batch size of 1 as a (very slow) baseline and larger sizes from there.
> - Add more memory units to the layers and/or more layers.
> - Experiment with scale factors (temperature) when interpreting the prediction probabilities.
> - Change the LSTM layers to be “stateful” to maintain state across batches.
> - Did you try any of these extensions? Share your results in the comments.

## Try word-based prediction

Try the most common words and predict those only.

## Tweets may not be enough data, try SBNation articles also

https://www.sbnation.com/authors/jon-bois