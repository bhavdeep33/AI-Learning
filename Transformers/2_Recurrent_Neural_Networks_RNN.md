### what is sequential data?

Sequential data is data in which the order of elements matters.

Examples:
- Words in a sentence.
- Characters in a paragraph.
- Daily stock prices.
- Sensor readings over time.
- Audio recordings.

Consider this sentence:
- I love learning Artificial Intelligence.

A computer can represent this sentence as a sequence of words:
- `I` : t1
- `love` : t2
- `learning` : t3
- `Artificial` : t4
- `Intelligence` : t5

An RNN processes these words one at a time, maintaining information from previously processed words.

## How does an RNN work?
Imagine reading a sentence one word at a time.
1. You read "I".
2. You remember "I".
3. You read "love".
4. You combine the new word with what you remember & update your understanding.
5. You read "learning".
6. You update your understanding again.

An RNN follows a similar idea.

It maintains something called a **Hidden State**.

The hidden state is a numerical representation of information the network has processed so far.

Each RNN cell receives two things:
- The current input.
- The previous hidden state.
It combines them to calculate a new hidden state.

Mathematically, we can represent this as:

$$
h_t = f(W_x x_t + W_h h_{t-1}+b)
$$

Where:
- $h_t$ — Current hidden state
- $h_{t-1}$ — Previous hidden state
- $x_t$ — Current input
- $W_x$ — Input weights
- $W_h$ — Recurrent weights
- $b$ — Bias
- $f$ — Activation function

The important idea is:
- The current state depends on the current input and the previous state.
- This allows an RNN to maintain information about earlier words.

## Vanishing Gradient Problem:
- Now imagine a much longer sentence:
`The student who was sitting in the classroom yesterday, after completing several difficult assignments, finally understood the complicated mathematical concept.`

- Suppose we want the model to connect `student` with `understood`.

- The relevant information is now separated by many words.

- RNNs have difficulty preserving information over long sequences. Because During training, neural networks use a process called Backpropagation to adjust their weights.

- In an RNN, information about earlier words must travel through many recurrent steps.

- During this process, gradients can become extremely small.

- When gradients become very small, earlier parts of the sequence receive very weak learning signals.

- As a result, the model may struggle to learn relationships between words that are far apart.

- This is known as the **vanishing gradient problem.**

There is also an important computational limitation:

**RNNs process tokens sequentially.**

They generally cannot process all sequence positions independently at the same time because each step depends on the previous hidden state.

This makes parallel training more difficult.

So researchers looked for better ways to handle long-range dependencies and sequence processing.