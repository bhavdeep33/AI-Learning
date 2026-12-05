LLM stands for Large Language Model.

- Large: These models typically have a large number of learned parameters and are trained using substantial datasets and computational resources.
- Language: They work with human language, such as English, Hindi, and many other languages.
- Model: They are mathematical systems that learn patterns from training data.
An LLM is a type of deep learning model designed to process and generate language.

Examples include:
- GPT
- Claude
- Gemini
- Llama

### How does an LLM actually work?
Let's use a simple example.

Suppose you give AI this sentence:

"India is the capital of..."

What word might come next?

we might expect "Delhi."

An LLM learns statistical patterns from enormous amounts of text and uses its learned parameters and current context to estimate which token is likely to come next.

For example:

Input prompt : "The sun rises in the"

Possible next-token predictions

- `East`: 85%
- `Morning`: 10%
- `Sky`: 5%

Illustrative probabilities only, not actual model output.

The model selects a token, adds it to the existing text, and predicts the next token again.

It repeats this process until it produces a complete response.

This is called **Autoregressive Generation.**

### What makes LLMs special?
An LLM can perform many different language-related tasks using the same underlying model.

For example, consider these prompts:

- Explain gravity -> Explanation
- Translate this into Hindi -> Translation
- Write a Python function -> Code generation
- Summarize this document -> Summarization
- Find the sentiment -> Classification
- Solve this problem -> Reasoning

You don't necessarily need a separate model for every task. The same general-purpose LLM can handle all these tasks through instructions and context.

That's one reason LLMs have become so important.