# Introduction to Agents - Whitepaper Summary

Source: https://www.kaggle.com/whitepaper-introduction-to-agents
Saved PDF: `introduction-to-agents-whitepaper.pdf`
Title: Introduction to Agents
Authors: Alan Blount, Antonio Gulli, Shubham Saboo, Michael Zimmermann, and Vladimir Vuskovic
Date: November 2025
Pages: 54

## Executive Summary

The whitepaper explains AI agents as the next step after standalone language models. A model alone can reason and generate text, but an agent combines a model with tools, orchestration, runtime services, memory, policies, and observability so it can pursue goals over multiple steps.

The central thesis is that production agents are not just prompts. They are software systems that repeatedly assemble context, call a model, choose actions, observe results, and update context until a goal is complete. The engineering challenge is making this loop reliable, secure, measurable, and governable.

## Core Idea

Traditional AI systems mostly respond to direct prompts. Agents are different because they can:

- Accept a high-level goal.
- Plan intermediate steps.
- Use tools and APIs.
- Observe tool results.
- Revise the plan as new information arrives.
- Persist state and memory across a workflow.

The developer role changes from writing every deterministic step to designing the environment in which the agent operates: instructions, tools, context, policies, evaluation, and deployment boundaries.

## Agent Architecture

The whitepaper presents four major parts of an agent system.

| Component | Role | Main Responsibility |
| --- | --- | --- |
| Model | Brain | Reasoning, planning, decision-making, context interpretation. |
| Tools | Hands | Retrieval, API calls, database access, code execution, external actions. |
| Orchestration layer | Nervous system | Runs the think-act-observe loop, manages state, memory, policies, and control flow. |
| Deployment and services | Body and legs | Hosting, scaling, monitoring, logging, security, access interfaces, and runtime reliability. |

The agent is best understood as a context-management system. It curates the model's attention by deciding what instructions, user input, history, tool outputs, memory, and grounding data should be included at each step.

## The Agentic Problem-Solving Loop

The whitepaper describes a five-step process:

1. Get the mission: receive a high-level goal from a user or event.
2. Scan the scene: inspect available context, memory, tools, and environmental state.
3. Think it through: reason about the next step or multi-step plan.
4. Take action: call a tool, API, function, database, or other agent.
5. Observe and iterate: add the result to context and repeat until the mission is complete.

This becomes the core think-act-observe loop. For example, a support agent answering "Where is my order?" may find the order, extract tracking information, query the carrier, then synthesize a final response.

## Taxonomy Of Agentic Systems

| Level | Name | Capability |
| --- | --- | --- |
| 0 | Core reasoning system | A language model alone. It can reason from training data but has no live tools or memory. |
| 1 | Connected problem-solver | Uses external tools such as search, APIs, databases, or RAG to retrieve current facts. |
| 2 | Strategic problem-solver | Handles multi-step goals and performs context engineering between steps. |
| 3 | Collaborative multi-agent system | A coordinator delegates subgoals to specialized agents. |
| 4 | Self-evolving system | Identifies missing capabilities and can create or modify tools or agents. |

The taxonomy helps scope ambition. Not every task needs a multi-agent system. The correct level depends on task complexity, risk, required autonomy, and production constraints.

## Model Design

The model should be selected for the actual task, not only for generic benchmark scores.

Important criteria:

- Reasoning quality for the target workflow.
- Reliability with tool use.
- Latency.
- Cost.
- Support for multimodal inputs if needed.
- Upgrade path as models evolve.

The whitepaper recommends model routing for production systems. A high-capability model can handle planning and hard reasoning, while faster and cheaper models handle classification, extraction, summarization, or other high-volume subtasks.

## Tool Design

Tools connect the agent to reality.

Main tool categories:

- Retrieval tools: RAG, vector databases, knowledge graphs, Google Search, and NL2SQL.
- Action tools: APIs, workflow calls, email, calendar, CRM updates, ticketing systems, and code execution.
- Human-in-the-loop tools: confirmation prompts, clarification requests, approval steps, or UI input requests.

Tool contracts must be explicit. The model needs to know what a tool does, what parameters it accepts, what each parameter means, and what response format it returns.

The whitepaper points to OpenAPI-style schemas and Model Context Protocol (MCP) as practical ways to expose tools to agents.

## Orchestration Layer

The orchestration layer controls agent behavior. It decides how autonomous the agent should be and how much of the workflow should remain deterministic.

Core orchestration concerns:

- When to call the model.
- When to call tools.
- How to store and retrieve state.
- How to assemble context for each model call.
- How to apply system instructions, persona, and domain rules.
- How to log and trace each step.
- How to combine deterministic business rules with probabilistic model reasoning.

The paper distinguishes simple no-code or low-code builders from code-first frameworks such as Google's Agent Development Kit (ADK). For mission-critical systems, the important requirements are openness, control, observability, and the ability to combine model flexibility with hard-coded constraints.

## Memory And Context

The paper treats memory as part of orchestration.

Short-term memory:

- Current conversation or task state.
- Recent action-observation pairs.
- Active session, thread, or scratchpad.

Long-term memory:

- Persistent knowledge across sessions.
- User preferences.
- Prior task outcomes.
- Retrieved memories from vector stores, search indexes, or other memory systems.

Context engineering is the skill of selecting and shaping the right context for each model call. Good context improves reliability and reduces noise.

## Multi-Agent Design Patterns

The paper recommends specialist agents instead of a single oversized "super-agent" for complex workflows.

Common patterns:

- Coordinator pattern: a manager agent routes subtasks to specialists and combines results.
- Sequential pattern: each agent passes output to the next agent in a pipeline.
- Iterative refinement pattern: a generator creates output and a critic evaluates or improves it.
- Human-in-the-loop pattern: the workflow pauses for human approval before risky actions.

The key benefit is separation of concerns. Each agent can be simpler, easier to test, and more focused.

## Deployment And Runtime Services

A local agent prototype is not enough for production. Production agents need:

- Hosted runtime.
- Session persistence.
- Memory services.
- Logging and tracing.
- Security boundaries.
- Data privacy and residency controls.
- Monitoring for cost, latency, and reliability.

The whitepaper mentions purpose-built managed options such as Vertex AI Agent Engine, as well as standard deployment targets such as Cloud Run, GKE, and containerized application stacks.

## Agent Ops

Agent Ops is the operational discipline for building, evaluating, debugging, deploying, and governing stochastic agent systems.

The paper frames Agent Ops as an evolution of DevOps, MLOps, and GenAIOps.

Key practices:

- Define business KPIs before optimizing.
- Track goal completion, user satisfaction, latency, cost, and business impact.
- Use golden datasets for repeatable evaluation.
- Use an LLM-as-judge with rubrics for quality scoring.
- Have domain experts review evaluation outputs.
- Compare development versions against production versions before rollout.
- Use A/B deployments for safer production changes.
- Convert human feedback and bug reports into permanent test cases.

The key shift is from simple pass/fail testing to quality evaluation.

## Observability And Debugging

OpenTelemetry-style traces are emphasized as essential.

Useful traces show:

- Prompt and context sent to the model.
- Model reasoning or selected next action where available.
- Tool chosen.
- Tool parameters.
- Raw tool response.
- Follow-up decision.

Traces answer why a run failed. Metrics show what is happening at scale, but traces explain the path that produced a specific output.

## Interoperability

The whitepaper separates tools from agents. Tools are transactional capabilities. Agents are autonomous problem-solvers that may run their own workflows.

### Agents And Humans

Human interaction can happen through:

- Chat interfaces.
- Rich UIs powered by structured agent output.
- Human-in-the-loop approval and clarification flows.
- Computer-use tools that operate an interface.
- Dynamic UI generation or UI-control protocols.
- Real-time multimodal interaction through voice, video, camera, and microphone.

### Agents And Agents

For agent-to-agent interoperability, the paper discusses Agent2Agent (A2A). A2A lets agents advertise capabilities through an Agent Card and communicate through task-oriented, often asynchronous interactions.

This enables Level 3 systems where one agent delegates work to another specialized agent rather than just calling a simple function.

### Agents And Money

The paper notes that autonomous purchases and transactions require new trust mechanisms. Protocols such as AP2 and x402 are discussed as emerging ways to represent user intent, delegated authority, auditability, and machine-to-machine payment.

## Security

The main security tension is utility versus risk. Useful agents need autonomy and tool access, but that creates the possibility of harmful actions or data leaks.

The recommended posture is defense in depth.

Security layers:

- Deterministic guardrails outside the model.
- Policy engines for hard limits.
- Explicit user confirmation for risky actions.
- Guard models that inspect proposed plans, inputs, and outputs.
- Prompt injection and jailbreak defenses.
- Sensitive data leakage checks.
- Managed security services such as Model Armor where appropriate.

The model's judgment should not be the only security boundary.

## Agent Identity And Least Privilege

The whitepaper argues that agents are a new class of principal, distinct from users and service accounts.

Agent identity enables:

- Verifiable identity for each agent.
- Least-privilege permissions.
- Delegated authority from users.
- Smaller blast radius if an agent is compromised.
- Auditable access to tools, APIs, data, and other agents.

The paper references identity standards such as SPIFFE and emphasizes separating user identity, service identity, and agent identity.

## Enterprise Governance

As agents multiply, organizations risk agent sprawl. The paper recommends a central control plane or gateway.

The control plane should:

- Mediate user-to-agent traffic.
- Mediate agent-to-tool calls through standards such as MCP.
- Mediate agent-to-agent calls through standards such as A2A.
- Enforce authentication and authorization.
- Centralize logs, metrics, and traces.
- Maintain a registry of approved agents and tools.
- Support lifecycle controls such as review, publication, versioning, and access policy.

The goal is to turn many isolated agents into a managed ecosystem.

## Cost And Reliability

Enterprise agents must be reliable and cost-effective.

Important infrastructure choices:

- Scale-to-zero for irregular workloads.
- Dedicated capacity for latency-sensitive or mission-critical agents.
- SLAs for production runtimes.
- Monitoring for cost and performance.
- Compliance with security, regulatory, residency, and sovereignty requirements.

## Learning And Self-Evolution

Agents can degrade as environments, policies, APIs, and user expectations change. The paper describes learning as a way to keep agents useful over time.

Learning signals:

- Session logs.
- Traces.
- Tool interactions.
- Human-in-the-loop feedback.
- Updated policies and regulations.
- Critiques from other agents.

Learning outputs:

- Better prompts.
- Better few-shot examples.
- Improved memory retrieval.
- New or modified tools.
- Updated schemas.
- Reconfigured multi-agent workflows.

The whitepaper also describes an "Agent Gym" as an off-production simulation environment where agents can be stress-tested, optimized, red-teamed, and improved using synthetic data, evaluation agents, and domain experts.

## Advanced Agent Examples

### Google Co-Scientist

Google Co-Scientist is described as a virtual research collaborator. It accepts a research goal, grounds itself in scientific knowledge sources, and uses a multi-agent workflow to generate, evaluate, and refine hypotheses.

It uses a supervisor-style architecture where specialized agents work over long-running loops and improve both the ideas and the evaluation process.

### AlphaEvolve

AlphaEvolve is described as an algorithm discovery and optimization system. It combines Gemini's code generation with automated evaluation and an evolutionary process.

It is useful for problems where checking a solution is easier than discovering one. Human experts remain important because they define metrics, guide exploration, and prevent the system from exploiting loopholes in the evaluation setup.

## Practical Takeaways

- Treat an agent as a production software system, not a prompt.
- Start by defining the mission, tools, policies, and evaluation criteria.
- Choose model capability based on task-specific metrics.
- Use model routing to control cost and latency.
- Design tool schemas carefully.
- Make orchestration observable from the beginning.
- Use golden datasets and LLM-as-judge evaluation.
- Convert real failures into regression tests.
- Give every agent a verifiable identity.
- Apply least privilege to agents, tools, data, and sub-agents.
- Use a central control plane before agent sprawl becomes unmanageable.
- Plan for model upgrades, policy changes, and long-term agent aging.

## Study Questions

1. What is the difference between a language model and an agent?
2. Which parts of my agent should be deterministic, and which parts should be model-driven?
3. What tools does the agent need, and what are their schemas?
4. What context should be included in each model call?
5. What should be stored in short-term memory versus long-term memory?
6. What is the smallest taxonomy level that solves the task?
7. How will I evaluate quality without relying on exact string matching?
8. What traces do I need to debug failures?
9. What actions require human approval?
10. What identity and permissions should the agent have?
11. How will the agent be governed when more agents are added?
12. How will the system learn from user feedback and changing policies?
