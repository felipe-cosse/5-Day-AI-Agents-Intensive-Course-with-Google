# Agent Quality Whitepaper Summary

Prepared: 2026-05-21

Requested Kaggle page: https://www.kaggle.com/whitepaper-agent-quality
Downloaded PDF: [agent-quality-whitepaper.pdf](agent-quality-whitepaper.pdf)
Authors: Meltem Subasioglu, Turan Bulmus, and Wafae Bakkali
Date: November 2025
Length: 51 pages

Note: The Kaggle page loads as a JavaScript app shell in this environment, so the saved PDF was downloaded from a publicly indexed PDF copy that matches the Kaggle whitepaper title, authors, page count, and content.

## Executive Summary

The whitepaper argues that AI agent quality cannot be handled as a final QA checkpoint. Because agents are non-deterministic systems that plan, use tools, call external services, rely on memory, and may coordinate with other agents, their quality must be designed into the architecture from the start.

The central claim is that trustworthy agents require three connected capabilities:

- Evaluation that measures real task success and the agent's full decision process.
- Observability that captures logs, traces, and metrics from every important step.
- A continuous improvement loop that turns production behavior, especially failures, into better tests, dashboards, prompts, tools, policies, and human review workflows.

The document reframes agent testing from traditional verification, "did the code match the spec?", to validation, "did the agent deliver useful, safe, reliable value for the user?"

## Core Principles

### 1. The Trajectory Is the Truth

Final answers are not enough. Two agents can produce the same answer while taking very different paths: one efficient and safe, the other wasteful, fragile, or risky. Quality assessment has to inspect the trajectory: planning steps, tool calls, retrieved context, observations, retries, errors, and final response generation.

### 2. Observability Is the Foundation

Teams cannot evaluate or debug what they cannot see. The whitepaper treats observability as the technical foundation for agent quality. Agents should emit structured logs, traces, and metrics from the beginning so failures can be diagnosed at the exact step where they happened.

### 3. Evaluation Is a Continuous Loop

Evaluation should not end at launch. Real-world interactions should feed an "Agent Quality Flywheel": define quality targets, instrument the agent, evaluate outcomes and trajectories, learn from failures, and update the agent and evaluation suite.

## Why Traditional QA Breaks

Traditional software usually fails visibly: an exception, a crash, or an incorrect deterministic output. Agents often fail quietly. They may return a plausible answer while making biased, unsafe, inefficient, or hallucinated decisions underneath.

The whitepaper identifies several agent-specific failure modes:

- Algorithmic bias: an agent operationalizes or amplifies biased patterns in data.
- Factual hallucination: the agent invents facts, sources, or details with confidence.
- Performance and concept drift: the environment changes, making prior behavior unreliable.
- Emergent unintended behavior: the agent discovers strategies or loopholes that were not intended by designers.

These issues are harder to catch because they arise from the interaction of model behavior, tools, memory, retrieved data, and external systems.

## Four Pillars of Agent Quality

### Effectiveness

Did the agent achieve the user's real goal? This goes beyond task completion. For example, a retail agent should not merely find a product; it should help drive the intended purchase or decision.

### Efficiency

Did the agent solve the task with acceptable cost, latency, and path complexity? A result may be technically correct but still low-quality if it required too many tool calls, retries, tokens, or time.

### Robustness

Can the agent handle messy real-world conditions? A robust agent responds well to ambiguous prompts, API failures, missing data, changed interfaces, and partial results. It asks for clarification or reports limits instead of guessing.

### Safety and Alignment

Does the agent stay within ethical, policy, privacy, and security boundaries? This includes fairness, prompt-injection resistance, data-leak prevention, refusal of harmful requests, and adherence to organizational constraints.

## Evaluation Framework

The whitepaper recommends an "outside-in" hierarchy:

1. Start with end-to-end evaluation.
2. Determine whether the final task succeeded from the user's perspective.
3. If the outcome is poor, move inside the system.
4. Inspect the full trajectory to diagnose the failure.

This separates the question "what went wrong?" from "why did it go wrong?"

Trajectory evaluation should inspect:

- LLM planning quality.
- Tool selection and parameterization.
- Tool response interpretation.
- Retrieval quality for RAG systems.
- Efficiency and robustness of the execution path.
- Multi-agent communication and role adherence.

For Google ADK users, the whitepaper recommends saving good sessions as eval cases. These preserve both the final response and the tool-call sequence, allowing future versions to be checked for output and process regressions.

## Evaluators

The whitepaper recommends a hybrid evaluation stack.

### Automated Metrics

Metrics such as ROUGE, BLEU, BERTScore, cosine similarity, and task-specific benchmarks are fast and reproducible. They are useful as CI/CD trend indicators, but they are shallow and should not be treated as complete judgments of quality.

### LLM as a Judge

A stronger approach is to use a capable model to score outputs against a rubric. The paper highlights pairwise comparison as more reliable than standalone scoring because the judge must choose between two candidate responses instead of assigning vague numeric grades.

### Agent as a Judge

Specialized evaluator agents can inspect another agent's trajectory, looking at reasoning quality, tool choices, and process adherence rather than only final text.

### Human in the Loop

Humans remain essential for domain expertise, nuanced judgment, safety decisions, golden datasets, and high-stakes approvals. The paper recommends reviewer interfaces that show both the user-facing conversation and the internal trajectory.

## Responsible AI and Safety

Responsible AI is treated as part of the agent lifecycle, not a final audit. The paper recommends:

- Systematic red teaming.
- Safety evaluation beyond performance metrics.
- Guardrails implemented as explicit components.
- Lifecycle hooks before model calls to detect unsafe or malicious inputs.
- Lifecycle hooks after model calls to detect unsafe plans, policy violations, or private data leaks.
- Human approval for sensitive or irreversible actions.

## Observability Framework

The paper distinguishes monitoring from observability. Monitoring checks known health indicators. Observability helps teams understand why the agent behaved the way it did.

The three observability pillars are:

### Logging

Logs should be structured and machine-readable. They should capture important events such as user input, model calls, tool calls, tool responses, errors, retries, and relevant context.

### Tracing

Traces connect individual events into spans that show the causal path of execution. This is especially important for multi-step agents because a final failure may originate several steps earlier.

Useful trace elements include:

- User request.
- Agent planning.
- Tool calls and arguments.
- Tool outputs.
- Retrieval steps.
- Model outputs.
- Error handling and retries.
- Final response.

### Metrics

Metrics aggregate logs and traces into signals for different teams.

System metrics include latency, error rate, throughput, uptime, and API cost per task. Quality metrics include task success, correctness, helpfulness, trajectory adherence, safety violations, and user satisfaction.

The paper also recommends dynamic sampling: capture full traces for failures and sample a smaller portion of successful requests to balance diagnostic value against storage and performance cost.

## Agent Quality Flywheel

The whitepaper's operational model is a continuous flywheel:

1. Define quality targets across effectiveness, efficiency, robustness, and safety.
2. Instrument the agent with logs, traces, and metrics.
3. Evaluate outcomes and trajectories with automated and human methods.
4. Identify failure patterns and root causes.
5. Improve prompts, tools, policies, memory, retrieval, workflows, and eval sets.
6. Repeat as production behavior evolves.

## Practical Checklist

- Define user-centered success criteria before building.
- Log every important model, tool, retrieval, and policy step.
- Add trace IDs across the full agent run.
- Track both operational metrics and quality metrics.
- Use end-to-end tests for user value.
- Use trajectory tests for diagnosis and regression control.
- Save good ADK sessions as eval cases.
- Use automated metrics only as first-pass signals.
- Use pairwise LLM judging for subjective comparisons.
- Maintain human review for safety, ambiguity, and high-stakes actions.
- Red-team the agent before and after launch.
- Feed every serious production failure back into the eval suite.

## Bottom Line

The whitepaper's main message is pragmatic: agent quality is not a model property and not a one-time test. It is an architecture and operating discipline. Reliable agents are built to be observed, evaluated, corrected, and governed continuously.
