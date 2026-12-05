## What is Self-Attention?

We  understand that Attention allows a model to examine relationships between different words.

Self-Attention is a mechanism in which each element of a sequence can calculate how much it should attend to other elements of the same sequence.

Let's use another example:
- The bank of the river was beautiful.

Consider the word `bank`.

What does the word `bank` mean?
- It means the land alongside a river, not a financial institution.

How does the model understand this?

It examines the surrounding context:
- River
- Beautiful
- The
- Of
These words provide contextual information that helps determine the meaning of bank.

Now consider:
- I deposited money in the bank.

The context is different, so the representation of bank becomes different.

This is the power of Self-Attention.

### How does Self-Attention work internally?
This is where we introduce three important terms:
- Query (Q)
- Key (K)
- Value (V)

Imagine a search engine. You enter a search query: "Find information about transformer architecture."

The search engine compares your query against available information and retrieves relevant results.

Self-Attention uses a somewhat similar idea.
- `Query (Q)`: What information am I looking for?
- `Key (K)`: What information do I contain that might be relevant?
- `Value (V)`: What information can I contribute if selected?

Let's use our sentence:
- The animal didn't cross the road because it was too tired.

When the model processes `it`:
- Query: What information helps determine what it refers to?
- Keys: What information is represented by other words?
- Values: What contextual information can those words contribute?

The model compares the Query with the Keys and calculates attention scores. Higher scores generally mean greater attention.

These scores are converted into weights, which are used to combine the Values.

Here is the famous Self-Attention equation:

$$
Attention(Q,K,V)=
softmax\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

Let's understand each part.

- $QK^T$: Calculates similarity scores between queries and keys
- $\sqrt{d_k}$: Scales the scores
- $softmax$: Converts scores into normalized weights
- $V$: Supplies information to combine using those weights

So, in summary:
- Query and Key determine how much attention to give.
- Value provides the information being combined.

### A simplified numerical example
Suppose the word `it` has the following attention scores:

- The: 0.05
- animal: 0.65
- didn't: 0.05
- cross: 0.05
- road: 0.10
- because: 0.05
- it: 0.05

Notice that `animal` receives the highest attention weight.

This means information associated with `animal` contributes more strongly to the contextual representation of `it` in this simplified example.