# Agents - Whitepaper Summary

Source: https://www.kaggle.com/whitepaper-agents
Saved PDF: `agents-whitepaper.pdf`
Title: Agents
Authors: Julia Wiesinger, Patrick Marlow, and Vladimir Vuskovic
Date: February 2025
Pages: 42

## Executive Summary

This whitepaper introduces generative AI agents as applications that extend language models by giving them tools, memory, orchestration, and the ability to act toward goals. A model alone can generate predictions from training data. An agent can observe, reason, choose tools, call external systems, and adapt its next step based on results.

The core message is that agents are not just larger prompts. They are cognitive architectures built from three main parts: a model, tools, and an orchestration layer. These parts let agents combine reasoning, logic, and access to external information so they can perform tasks that a standalone language model cannot complete reliably.

## What Is An Agent?

A generative AI agent is an application that attempts to achieve a goal by observing the world and acting on it with available tools.

Key properties:

- Autonomy: it can act without constant human instruction.
- Goal orientation: it works toward an objective.
- Tool use: it can access external systems and data.
- Planning: it can reason about the next action.
- Iteration: it can update decisions based on observations.

The paper focuses on agents built with generative AI models available at the time of publication.

## Core Architecture

The agent architecture has three essential components.

| Component | Role | Purpose |
| --- | --- | --- |
| Model | Decision maker | Uses language-model reasoning to interpret goals, choose actions, and produce responses. |
| Tools | External capabilities | Let the agent retrieve information, call APIs, execute code, and interact with real-world systems. |
| Orchestration layer | Cognitive architecture | Manages reasoning, planning, state, memory, tool selection, and the agent loop. |

## The Model

The model is the centralized reasoning engine. It may be:

- Small or large.
- General-purpose.
- Multimodal.
- Fine-tuned for a target task.
- One model or multiple models in the same system.

The right model depends on the use case. For production, the model should be evaluated against the agent's actual tasks, especially its ability to follow instructions, reason, and use tools correctly.

The paper notes that the model is usually not trained on the exact agent configuration. Developers can improve behavior by giving examples of tool use, reasoning steps, and expected task completion patterns.

## Tools

Tools bridge the gap between the model and the outside world. Without tools, a model is limited to its training data and cannot act directly.

Tools can:

- Retrieve real-time information.
- Query databases.
- Call APIs.
- Update records.
- Send messages.
- Run calculations.
- Support RAG workflows.

The whitepaper groups Google-supported tools into three main categories:

- Extensions.
- Functions.
- Data Stores.

## Orchestration Layer

The orchestration layer controls the process the agent follows. It governs how information is received, how the model reasons, how tools are selected, and how results influence future steps.

Responsibilities:

- Maintain state and memory.
- Run reasoning loops.
- Plan next actions.
- Choose tools.
- Manage stopping conditions.
- Feed observations back into the model.

The paper frames orchestration as the agent's cognitive architecture. Simple agents may use direct rules, while more advanced agents may use chained logic, probabilistic reasoning, or multi-step planning frameworks.

## Agents Vs. Models

| Model | Agent |
| --- | --- |
| Limited to training data. | Extends knowledge through external systems and tools. |
| Usually performs a single inference per query. | Maintains session history and supports multi-turn workflows. |
| No native tool implementation. | Tools are part of the architecture. |
| No native logic layer unless added by the user. | Includes orchestration and reasoning frameworks. |

The important distinction is that a model predicts. An agent uses a model inside a system that can reason, act, and observe.

## Cognitive Architectures

The paper compares an agent to a chef who observes available ingredients, reasons about the dish, acts, and adjusts based on feedback.

Agents operate similarly:

1. Receive information.
2. Reason about the task.
3. Choose an action.
4. Use a tool or produce a response.
5. Observe the result.
6. Continue until the task is complete.

Common reasoning frameworks:

- ReAct: alternates reasoning and action. The model thinks, selects a tool, observes the result, and repeats.
- Chain-of-Thought: encourages intermediate reasoning steps.
- Tree-of-Thoughts: explores multiple reasoning paths for strategic or exploratory tasks.

The whitepaper uses ReAct as a concrete example of an agent loop where the model emits thoughts, actions, action inputs, observations, and a final answer.

## Extensions

Extensions connect agents to APIs in a standardized way. They teach the agent:

- What an API can do.
- What arguments are required.
- How to call the endpoint.
- When the extension is useful.

Example: a flight-booking agent may use a Google Flights extension. Instead of writing brittle custom parsing code for every possible user phrasing, the extension gives the agent a structured way to reason about required parameters and API behavior.

Benefits:

- Agent-side execution.
- Useful for multi-hop API planning.
- Can be configured independently and reused.
- Examples help the model select the right extension.

The paper mentions Google's Code Interpreter extension as an example that can generate and execute Python code from natural language.

## Functions

Functions let the model produce structured function calls and arguments, but the actual execution happens client-side.

This differs from extensions:

- Extensions execute on the agent side.
- Functions are selected by the model but executed by the client application.

Use functions when:

- API calls must happen outside the agent runtime.
- Credentials should not be exposed to the agent infrastructure.
- Human review or batch timing is required.
- Additional transformation logic is needed.
- The developer wants tighter control over data flow.

The paper's travel example asks the model to produce a structured function call such as `display_cities`, returning cities and preferences as machine-readable arguments. The client app can then call Google Places or another service using those arguments.

## Data Stores

Data Stores give agents access to dynamic knowledge beyond model training data.

They are commonly implemented as vector databases or retrieval systems. They can contain:

- Website content.
- PDFs.
- Word documents.
- CSVs.
- Spreadsheets.
- HTML.
- TXT files.
- Structured and unstructured business data.

The typical RAG flow:

1. Convert the user query into embeddings.
2. Match query embeddings against a vector database.
3. Retrieve relevant content.
4. Pass retrieved content into the agent.
5. Let the agent answer or choose another action.

Data Stores reduce hallucination by grounding answers in retrieved factual content.

## Tool Recap

| Tool Type | Execution Location | Best For |
| --- | --- | --- |
| Extensions | Agent-side | API calls controlled directly by the agent, multi-hop planning, prebuilt integrations. |
| Functions | Client-side | Security-sensitive APIs, middleware execution, async flows, human review, custom data transformation. |
| Data Stores | Agent-side | RAG, document retrieval, structured and unstructured knowledge access. |

These tool types can be used independently or together.

## Improving Model Performance

The paper describes three approaches to help models choose and use tools better.

### In-Context Learning

The prompt includes tools and examples at inference time. The model learns how to use tools "on the fly" from the current context.

### Retrieval-Based In-Context Learning

The system retrieves the most relevant examples, tools, or supporting information from external memory and inserts them into the prompt.

### Fine-Tuning

The model is trained ahead of time on a larger set of examples so it better understands when and how to use specific tools.

The paper emphasizes tradeoffs across speed, cost, latency, and robustness. Strong production systems may combine all three.

## LangChain And LangGraph Example

The whitepaper includes a practical prototype using LangChain and LangGraph with Gemini.

The sample agent:

- Uses `gemini-2.0-flash-001`.
- Has a search tool backed by SerpAPI.
- Has a places tool backed by Google Places.
- Receives a multi-step question.
- Searches for a sports result.
- Uses that result to look up a stadium address.
- Produces a final answer grounded in tool outputs.

The point of the example is to show model, orchestration, and tools working together in a minimal agent loop.

## Vertex AI Production Applications

The production section explains that real applications need more than a local prototype.

Production agents need:

- User interfaces.
- Evaluation workflows.
- Testing tools.
- Debugging tools.
- Continuous improvement loops.
- Managed deployment.
- Monitoring.
- Infrastructure maintenance.

Vertex AI is presented as a managed environment for defining agent goals, instructions, tools, sub-agents, examples, and production behavior.

The sample Vertex AI architecture includes:

- Vertex Agent Builder.
- Vertex Extensions.
- Vertex Function Calling.
- Vertex Example Store.
- Supporting infrastructure for production-grade behavior.

## Main Takeaways

- Agents extend language models with tool use, orchestration, and external information.
- The agent's architecture is more important than the prompt alone.
- Tools are the key mechanism that connects models to real-world systems.
- Extensions are useful when the agent should call APIs directly.
- Functions are useful when the client application should execute calls.
- Data Stores are useful for retrieval and grounding.
- Orchestration is where memory, state, reasoning, and action selection happen.
- Reasoning frameworks such as ReAct, Chain-of-Thought, and Tree-of-Thoughts shape agent behavior.
- Targeted learning improves tool selection and task performance.
- Production agents require testing, debugging, evaluation, monitoring, and infrastructure support.
- Agent development should be iterative because every use case has different goals, tools, risks, and constraints.

## Practical Study Notes

When designing an agent, answer these questions:

1. What goal should the agent achieve?
2. What model is strong enough for the reasoning required?
3. Which tools does the agent need?
4. Should each tool be an extension, function, or data store?
5. Which actions should happen agent-side versus client-side?
6. What memory or session state is required?
7. Which reasoning pattern should drive orchestration?
8. What examples should be added for in-context learning?
9. Is retrieval needed to ground the answer?
10. How will this be tested and monitored in production?

## Relationship To The Course

This whitepaper is a foundational reference for the course because it explains the basic building blocks later expanded by the 5-Day AI Agents Intensive:

- Day 1 uses these foundations to introduce agent architecture.
- Later days go deeper into tools, MCP, memory, quality, observability, and production deployment.
- The newer `Introduction to Agents` whitepaper expands these ideas with Agent Ops, interoperability, identity, governance, and self-evolving systems.
