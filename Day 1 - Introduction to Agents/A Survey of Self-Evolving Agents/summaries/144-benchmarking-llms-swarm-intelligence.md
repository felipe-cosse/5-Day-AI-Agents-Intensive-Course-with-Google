# Benchmarking LLMs' Swarm intelligence

Source label: Benchmarking LLMs' Swarm intelligence
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/abs/2505.04364.pdf
Local PDF: `pdfs/144-benchmarking-llms-swarm-intelligence.pdf`
Authors: Ruan, Kai, Huang, Mowen, Wen, Ji-Rong, Sun, Hao

## Summary

This source is best read as a benchmark/evaluation resource about Benchmarking LLMs' Swarm intelligence. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Agent architecture and planning, Benchmarks and evaluation, and Tool use and action execution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, tools, APIs, or executable actions, and reward model, verifier, or evaluator, and the main improvement signal is reward or preference signal, environment feedback, and human or demonstration signal.

Core contribution cues from the PDF text:
- local perception
- decentralized coordination
- swarm decentralized agents
- agents rely
- perception communication

## Organized Topics

Survey taxonomy tags:
- Agents
- Evaluation benchmark
- Self-evolution

Detected reading topics:
- Agent architecture and planning
- Benchmarks and evaluation
- Tool use and action execution
- Multi-agent collaboration
- Self-play and evolutionary search
- Prompt and instruction optimization
- Embodied, web, and mobile agents
- Curriculum and data generation

Key terms to track:
- local perception
- decentralized coordination
- swarm decentralized agents
- agents rely
- perception communication
- mas coordination
- local communication
- evaluate swarm
- swarm constraints
- emergent coordination
- limited local
- existing often

## Evolution Map

What appears to evolve:
- prompt or instruction set
- tools, APIs, or executable actions
- reward model, verifier, or evaluator
- workflow or agent graph
- memory or knowledge store
- curriculum, tasks, or training data

Feedback or optimization signal:
- reward or preference signal
- environment feedback
- human or demonstration signal
- retrieval/memory signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- 1 Steps Before:
- 2 Steps Before:
- 3 Steps Before:
- 4 Steps Before:
- 0 W W W W W
- 4 W W W W W
- Method

## Study Notes

- Problem framing: understand why `Benchmarking LLMs' Swarm intelligence` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, tools, APIs, or executable actions, and reward model, verifier, or evaluator.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
