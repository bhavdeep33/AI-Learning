In 2017, researchers published an influential paper titled: `Attention Is All You Need`

The paper introduced the Transformer architecture.

Its central idea was that sequence processing could be built around attention mechanisms rather than relying on recurrence.

### How it's different from other architectures?

A crucial advantage is that Transformers can calculate relationships between multiple positions in a sequence in parallel during training.

For example, consider:
`I love learning AI.`

An RNN processes:

`I → love → learning → AI`

A Transformer can process representations of all four positions together and calculate their relationships using self-attention.

This is one of the major reasons Transformers became so influential.

But here's a problem.

Consider:
- "Dog bites man."
- "Man bites dog."
The same words appear, but their order changes the meaning.

How does a Transformer know the position of each word?

### Positional Encoding

It uses **Positional Information.**

The model adds information about each token's position to its representation.

The original Transformer used sinusoidal positional encodings. Modern Transformer architectures also use other positional encoding techniques.

### Transformer Architecture

The original Transformer architecture has two major components:
1. Encoder
2. Decoder

**Encoder:** Processes the input and creates contextual representations.

**Decoder:** Generates output based on its previous tokens and information from the encoder.

For example, in the original machine translation task:

- Input: "How are you?"

- Output: "Comment allez-vous?"

The encoder processes the English sentence, and the decoder generates the French translation.

But Modern GPT models use a Decoder-only Transformer architecture. They don't use the original encoder-decoder structure.

Their primary job is to generate the next token based on previously available tokens.

This is why understanding Self-Attention is so important.

### Multi-Head Attention
So far, we've discussed one attention mechanism.

But what if we want the model to examine different types of relationships simultaneously?

That's where Multi-Head Attention comes in.

Imagine this sentence:
`Rahul gave his laptop to Amit because he needed it.`

Different attention heads can learn different relationships:
- One may focus on pronoun references.
- Another may focus on grammatical relationships.
- Another may focus on nearby contextual information.

These heads operate in parallel, and their outputs are combined.

### Feed Forward Network
After attention, Transformer blocks also contain a Feed Forward Network.

Think of it as another neural network that processes each token's representation.

Its purpose is to transform the information produced by attention into more useful representations.