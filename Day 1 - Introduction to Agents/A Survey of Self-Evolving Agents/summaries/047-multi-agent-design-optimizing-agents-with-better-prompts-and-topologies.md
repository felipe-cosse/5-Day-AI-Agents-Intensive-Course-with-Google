# Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies

Source label: Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies
Survey section: 3. What to Evolve? > 3.4 Architecture
Source URL: https://arxiv.org/abs/2502.02533.pdf
Local PDF: `pdfs/047-multi-agent-design-optimizing-agents-with-better-prompts-and-topologies.pdf`
Authors: Zhou, Han, Wan, Xingchen, Sun, Ruoxi, Palangi, Hamid, Iqbal, Shariq, Vulić, Ivan, Korhonen, Anna, Arık, Sercan Ö.

## Summary

This source is best read as an optimization method about Optimizing Agents with Better Prompts and Topologies. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.4 Architecture`, so its role is to support the survey thread around Prompt and instruction optimization, Agent architecture and planning, and Multi-agent collaboration.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, workflow or agent graph, and tools, APIs, or executable actions, and the main improvement signal is human or demonstration signal, environment feedback, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- multi-agent design
- mas design
- design space
- optimizing agents
- agents better

## Organized Topics

Survey taxonomy tags:
- Prompt optimization
- Multi-agent systems
- Agents

Detected reading topics:
- Prompt and instruction optimization
- Agent architecture and planning
- Multi-agent collaboration
- Self-play and evolutionary search
- Workflow and orchestration
- Self-evolution and self-improvement
- Benchmarks and evaluation
- Tool use and action execution

Key terms to track:
- multi-agent design
- mas design
- design space
- optimizing agents
- agents better
- multi-agent search
- better topologies
- multiple agents
- multi-agent mas
- effective multi-agent
- design optimizing
- prompt optimization

## Evolution Map

What appears to evolve:
- prompt or instruction set
- workflow or agent graph
- tools, APIs, or executable actions
- reward model, verifier, or evaluator
- world model or environment representation
- memory or knowledge store

Feedback or optimization signal:
- human or demonstration signal
- environment feedback
- verbal/self-reflection feedback
- reward or preference signal
- retrieval/memory signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.4 Architecture` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: optimization method.

Benchmarks, datasets, or environments mentioned:
- MATH

Section outline from the PDF:
- 1 Google, 2 University of Cambridge
- 2 Workflow Topology Optimization
- 3 Workflow-level Prompt Optimization
- 66 Base
- Method
- 74 CoT
- 42 Solutions : the solutions to the question from other agents
- 21 Correctness : True / False indicating if answer is correct given the observations and
- 47 Solutions : the solutions to the question from other agents
- 28 Correctness : True / False indicating if answer is correct given the observations and
- 39 Solutions : the solutions to the question from other agents
- 30 Solutions : the solutions to the question from other agents

## Study Notes

- Problem framing: understand why `Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, workflow or agent graph, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
