# Agents Companion - Whitepaper Summary

Source: https://www.kaggle.com/whitepaper-agent-companion
Saved PDF: `agent-companion-whitepaper.pdf`
Title: Agents Companion
Authors: Antonio Gulli, Lavi Nigam, Julia Wiesinger, Vladimir Vuskovic, Irina Sigler, Ivan Nardini, Nicolas Stroppa, Sokratis Kartakis, Narek Saribekyan, Anant Nawalgaria, and Alan Bount
Date: February 2025
Pages: 76

## Executive Summary

`Agents Companion` is a "102" guide that builds on Google's earlier `Agents` whitepaper. It moves from basic agent architecture into production concerns: AgentOps, evaluation, multi-agent systems, Agentic RAG, enterprise deployment, agent management, contract-style task definitions, and real-world multi-agent patterns.

The core message is that getting from an agent proof of concept to production requires disciplined operations. Developers need business metrics, automated evaluation, human feedback, traces, tool and agent registries, security controls, and strong patterns for multi-agent coordination.

## Relationship To The Original Agents Whitepaper

The paper starts from the same foundation:

- An agent is an application that pursues objectives by perceiving its environment and acting with tools.
- The core architecture is model, tools, and orchestration layer.
- Tools include extensions, functions, and data stores.
- Orchestration manages memory, state, reasoning, planning, and the action loop.

The companion paper goes deeper into what happens after the first prototype: evaluation, reliability, deployment, enterprise UX, governance, and complex multi-agent systems.

## AgentOps

AgentOps is presented as a subcategory of GenAIOps focused on operationalizing agents.

AgentOps adds agent-specific concerns on top of DevOps, MLOps, FMOps, PromptOps, and RAGOps:

- Internal and external tool management.
- Agent prompts, goals, profiles, and instructions.
- Orchestration logic.
- Memory.
- Task decomposition.
- Tool and agent evaluation.
- Observability through metrics and traces.

The paper emphasizes that existing software practices still matter. Agents still need API design, authentication, secret management, exception handling, throttling, quotas, scalability, security, and privacy.

## Agent Success Metrics

The paper recommends starting with business-level KPIs instead of only technical metrics.

Important metrics:

- Revenue or business impact.
- User engagement.
- Goal completion rate.
- Critical task success rate.
- Critical interaction success rate.
- Latency.
- Error rates.
- Human feedback.
- Tool-use and orchestration traces.

The main idea is to evaluate whether the agent produces business value and whether it reliably completes the goals it was designed for.

## Agent Evaluation

Agent evaluation requires more than checking the final answer. The paper separates evaluation into three layers.

### 1. Assessing Agent Capabilities

Public benchmarks can help estimate model and agent capabilities before building a custom eval suite.

Examples mentioned:

- Tool-calling benchmarks.
- Planning benchmarks.
- Holistic agent benchmarks.
- Specialized use-case benchmarks.

These are useful for understanding general capability and common failure modes, but they do not replace use-case-specific evaluation.

### 2. Evaluating Trajectory And Tool Use

The trajectory is the path of actions the agent takes before producing the final response. This includes tool calls, intermediate decisions, retrieved data, and steps taken by the agent.

Trajectory evaluation methods:

- Exact match: predicted action sequence must match the reference exactly.
- In-order match: required actions must appear in the right order, extra actions allowed.
- Any-order match: required actions must appear, order does not matter.
- Precision: how many predicted tool calls are relevant.
- Recall: how many required tool calls were captured.
- Single-tool use: whether a specific expected tool appears in the run.

Trajectory evaluation is especially useful for debugging because it shows where the agent went wrong, not just whether the final answer was wrong.

### 3. Evaluating The Final Response

The final answer is evaluated against task-specific success criteria.

The paper recommends using autoraters, often LLMs acting as judges, when exact ground truth is not available. These judges need clear rubrics and precise criteria.

Final-response evaluation can measure:

- Correctness.
- Relevance.
- Completeness.
- Tone.
- Style.
- Factual grounding.
- Instruction following.

## Human-In-The-Loop Evaluation

Automated evaluation is necessary but not sufficient.

Human evaluation is important for:

- Subjective quality.
- Creativity.
- Common sense.
- Contextual judgment.
- Fairness and bias review.
- Calibrating LLM-as-judge systems.
- Validating domain-specific correctness.

The paper recommends direct expert assessment, comparative evaluation, and user studies.

## Multi-Agent Systems

A multi-agent system uses several specialized agents instead of one monolithic agent. Each agent has a role, context, tools, and possibly a different model.

Benefits:

- Higher accuracy through cross-checking.
- Parallel execution.
- Better handling of complex tasks.
- Scalability through specialization.
- Fault tolerance.
- Reduced hallucination and bias through multiple perspectives.

Agent categories:

- Planner agents: break goals into subtasks.
- Retriever agents: fetch relevant data.
- Execution agents: perform computations, generate outputs, or interact with APIs.
- Evaluator agents: validate results and alignment with objectives.

## Multi-Agent Design Patterns

The paper lists several common multi-agent patterns.

| Pattern | Description | Best Fit |
| --- | --- | --- |
| Sequential | Agents pass outputs down a pipeline. | Linear workflows. |
| Hierarchical | Manager agent delegates to worker agents. | Structured delegation and control. |
| Collaborative | Agents share information and contribute jointly. | Complex tasks needing multiple perspectives. |
| Competitive | Agents compete or optimize independently. | Search, strategy, ranking, or game-like problems. |

The right pattern depends on the workflow, latency requirements, reliability needs, and desired level of coordination.

## Important Multi-Agent Components

The paper identifies several architectural components needed as systems grow:

- Interaction wrapper: interface between the agent and environment.
- Memory management: short-term context, sessions, long-term memory, examples, skills, and reference data.
- Cognitive functionality: reasoning, planning, self-correction, and intent refinement.
- Tool integration: registries, dynamic tool discovery, and tool selection.
- Flow and routing: delegation, handoff, and agent-as-tool patterns.
- Feedback loops: use outcomes and metrics to improve decisions.
- Agent communication: structured communication between agents.
- Remote agent communication: durable async tasks, notifications, and sessions.
- Agent and tool registry: discovery, ownership, descriptions, capabilities, requirements, and performance metrics.

## Challenges In Multi-Agent Systems

Main challenges:

- Communicating tasks as structured async work rather than only messages.
- Allocating tasks efficiently.
- Coordinating reasoning across agents.
- Managing shared context.
- Keeping latency and cost under control.
- Handling system complexity as agent count grows.

The paper compares this to microservices: each individual component can become simpler, while the whole system becomes more complex.

## Multi-Agent Evaluation

Multi-agent evaluation extends single-agent evaluation.

You still measure:

- Business metrics.
- Goal success.
- Critical task success.
- Latency.
- Errors.
- Human feedback.
- Final response quality.
- Trajectories.

Additional multi-agent questions:

- Did the agents cooperate correctly?
- Was the right plan created?
- Did child agents stay aligned with the plan?
- Was the right agent selected?
- Was a task delegated, transferred, or handled as a tool call appropriately?
- Does adding agents improve quality, latency, or efficiency?

## Agentic RAG

Agentic RAG extends traditional RAG by using agents to actively manage retrieval.

Traditional RAG often performs a static retrieve-and-generate flow. Agentic RAG adds:

- Context-aware query expansion.
- Multi-step retrieval.
- Adaptive source selection.
- Validation and correction of retrieved information.
- Evaluator agents that check for contradictions and hallucinations.

This is valuable for domains with complex or changing knowledge, such as legal research, healthcare, finance, scientific discovery, and business intelligence.

## Better Search Before Better RAG

The paper argues that improving search quality is usually the best first optimization before adding more complex Agentic RAG behavior.

Recommended search improvements:

- Parse and chunk source documents well.
- Preserve document structure such as headings, tables, and images.
- Add metadata to chunks.
- Fine-tune embedding models or adapt embedding space.
- Use a faster vector database when speed/accuracy tradeoffs matter.
- Re-rank candidate results.
- Check grounding so generated claims can be tied back to retrieved chunks.

## Agents In The Enterprise

The paper predicts two major enterprise agent types:

- Assistants: user-facing agents that take a task and return results.
- Automation agents: background agents that monitor events, make decisions, and act on systems.

Knowledge workers increasingly become managers of agents. Instead of doing all work directly, they assign work to agents, monitor progress, approve risky actions, combine outputs, and start new tasks from agent results.

## Google Agentspace

Google Agentspace is presented as an enterprise environment for search, assistance, workflow automation, and agent management.

Capabilities described:

- Connect to enterprise data sources.
- Provide secure, access-controlled search.
- Generate grounded and personalized answers.
- Support enterprise agents and workflows.
- Manage agent access and administration.
- Provide a UI for managing multiple agents.

Security controls mentioned include SSO, RBAC, VPC Service Controls, IAM integration, permissions models, and user-level access controls.

## NotebookLM Enterprise

NotebookLM is described as a research and learning assistant for understanding complex source material.

Enterprise capabilities include:

- Upload and synthesize documents.
- Ask questions over source material.
- Generate summaries.
- Identify patterns and relationships.
- Generate audio summaries.
- Apply enterprise-grade privacy and security controls.

## From Agents To Contractors

The paper argues that common agent definitions, such as goal, instructions, tools, and examples, are too underspecified for high-stakes production work.

It proposes "contract adhering agents," where tasks are defined through more formal contracts.

Contract fields can include:

- Task or project description.
- Deliverables and acceptance specifications.
- Scope and out-of-scope items.
- Expected cost.
- Expected duration.
- Input sources.
- Reporting and feedback process.

Contracts also support negotiation and feedback:

- Clarify underspecified requirements.
- Negotiate cost.
- Surface risks.
- Request additional input.
- Report progress.
- Generate subcontracts for decomposed tasks.

The idea is to make agent work more explicit, measurable, and verifiable.

## Co-Scientist Case Study

The paper uses Google's AI co-scientist as a multi-agent example for scientific research.

The system uses specialized agents to:

- Process data.
- Generate hypotheses.
- Validate results.
- Coordinate collaboration.
- Refine hypotheses over time.

The key design pattern is "generate, debate, and evolve," mirroring scientific inquiry.

## Automotive AI Case Study

The paper gives an automotive conversational AI example to show practical multi-agent architecture.

Specialized agents:

- Conversational Navigation Agent: routes, restaurants, places, maps.
- Conversational Media Search Agent: music, podcasts, audiobooks, streaming services.
- Message Composition Agent: drafts and sends messages while driving.
- Car Manual Agent: answers vehicle-specific questions using RAG over manuals.
- General Knowledge Agent: answers factual questions about the world.

## Automotive Coordination Patterns

The paper shows several ways these agents can be combined.

### Hierarchical Pattern

A central orchestrator routes user requests to the correct specialized agent.

### Diamond Pattern

A specialized agent creates a factual response, then a moderation or rephrasing agent adapts it for tone, style, urgency, or driving context.

### Peer-To-Peer Pattern

Agents can hand off requests when they detect a routing mistake or a request outside their domain.

### Collaborative Pattern

Several agents contribute complementary information, and a Response Mixer Agent combines their best outputs.

### Adaptive Loop Pattern

An agent iteratively refines its search when the first result set is not good enough.

## Benefits Of Multi-Agent Automotive AI

The automotive example highlights why specialization matters:

- Better domain-specific quality.
- Faster responses for critical vehicle functions.
- Lower computational cost by matching resources to task complexity.
- On-device agents for safety-critical features.
- Cloud agents for knowledge-heavy or less urgent tasks.
- Resilience when connectivity drops.

## Agent Builder And Vertex AI

The paper closes with Google developer tooling:

- Vertex AI Agent Engine: managed runtime, autoscaling, sessions, examples, traces, and evals.
- Vertex AI Eval Service: evaluation tooling for LLMs, RAG, and agents.
- Vertex AI Search and RAG Engine: retrieval and RAG support.
- Gen AI Toolbox for Databases: database retrieval.
- Application integrations and Apigee Hub: tools and API integration.
- Vertex AI Model Garden and Gemini models: model access.

## Main Takeaways

- AgentOps is essential for moving from prototype to production.
- Business metrics should guide agent development.
- Evaluation must cover capabilities, trajectory, tool use, and final response.
- Human evaluation remains necessary for domain judgment and calibration.
- Multi-agent systems help with complex, scalable, fault-tolerant workflows.
- Agentic RAG improves retrieval through reasoning, query refinement, source selection, and validation.
- Search quality is foundational for good RAG.
- Agent and tool registries become important as systems scale.
- Enterprise deployment requires security, permissions, monitoring, and governance.
- Contract-style task definitions can make high-stakes agent work clearer and more reliable.

## Study Questions

1. What business KPI is this agent supposed to improve?
2. What is the agent's goal completion rate?
3. Which critical tasks should be instrumented separately?
4. What trajectory should the agent ideally follow?
5. Which evaluation metrics matter for tool use?
6. Where is human evaluation required?
7. Would this task benefit from multiple agents?
8. Which multi-agent pattern fits the workflow?
9. Does the system need Agentic RAG, or does search quality need improvement first?
10. What belongs in an agent/tool registry?
11. What contract fields would make the agent task unambiguous?
12. Which parts must run on-device, synchronously, or with low latency?
