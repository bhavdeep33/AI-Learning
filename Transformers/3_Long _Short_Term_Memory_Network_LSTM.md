
Keeping limitations of RNN in mind, Researchers developed an improved architecture called the **Long Short-Term Memory Network (LSTM).**

An LSTM is a special type of RNN designed to preserve important information over longer sequences.

It introduces a mechanism called a `Cell State`.

Think of it as a memory pathway that can carry information across multiple time steps.

### How does LSTM remember information?
An LSTM uses three important gates:

1. Forget Gate
- Decides what information from previous memory should be discarded.

2. Input Gate
- Decides what new information should be added to memory.

3. Output Gate
- Decides what information should be exposed as the current output.

Let's use a simple example.

Imagine reading:
`My name is Rahul. I live in India. I work as a software engineer.`

When processing the later part of the sentence, remembering the name `Rahul` might be useful.

The LSTM's gates help it preserve useful information and discard less relevant information.

Unlike a basic RNN, an LSTM provides a more effective mechanism for learning long-term dependencies.

However, LSTMs still have limitations:
- They process sequences sequentially.
- Long sequences can still be challenging.
- Training is difficult to parallelize across sequence positions.
- They have limited ability to directly connect distant positions.