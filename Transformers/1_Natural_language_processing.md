## why do we need Transformers?

First we need to understand How does a computer understand a sentence.

Consider this sentence:
- The animal didn't cross the road because it was too tired.

What does the word it refer to? -> `animal`

Now consider:
- The animal didn't cross the road because it was too narrow.

Now it refers to the -> `road`

Notice something interesting?

The word it is identical in both sentences. But its meaning changes depending on the surrounding words.

Humans understand this naturally because we consider context.

Computers, however, need mathematical mechanisms to learn these relationships.

This is one of the central challenges of Natural Language Processing (NLP).

### What is NLP?
Natural Language Processing is a field of AI concerned with enabling computers to process, understand, and generate human language.

Some NLP applications include:
- Language translation.
- Text summarization.
- Sentiment analysis.
- Speech recognition.
- Question answering.
- Chatbots.

And Transformers have become one of the most influential architectures in modern NLP.

### Before Transformers: How did computers process language?
Before Transformers became popular, researchers used several neural network architectures to process sequential data.

Two important architectures were:
1. Recurrent Neural Networks (RNNs).
2. Long Short-Term Memory Networks (LSTMs).

To understand why Transformers were introduced, we need to first understand these architectures.