An LLM can understand instructions and generate responses. But what if we want it to actually perform tasks?

Consider the personal finance application.

If we ask: "Analyze my spending this month and tell me where I can save money."

A basic LLM might respond with generic suggestions.

But an AI agent could:

1. Understand your request.
2. Access your finance application's transaction API.
3. Retrieve your transactions.
4. Calculate spending by category.
5. Identify unusually high expenses.
6. Generate personalized recommendations.
7. Present the results.

### What makes something an AI agent?

An AI agent generally combines several components:

- LLM	-> Understands instructions and helps decide what to do
- Tools -> Allows interaction with external systems
- Memory/state -> Maintains relevant information and task context
- Instructions -> Defines its role, boundaries, and objectives
- Execution loop -> Repeatedly observes results and decides next steps

For example, an agent might decide:
- I need transaction data.
- I have a tool to retrieve transactions.
- I'll call that tool.
- I received the transaction data.
- Now I'll calculate category-wise expenses.
- I'll formulate the final response.

This is the foundation of agentic systems.

### LLM vs AI agent:

**LLM**: 
- Primarily processes and generates content, Generates responses, Usually responds to a prompt, Doesn't inherently access external systems

**AI Agent**:
- Pursues a goal through multiple steps, Can use tools and perform actions, Can make decisions within a task, Can be connected to external systems

An agent can use an LLM as its decision-making engine, but an agent is not simply an LLM.

Also, not every agent uses an LLM. Some agents use rules, search algorithms, or other decision-making mechanisms.