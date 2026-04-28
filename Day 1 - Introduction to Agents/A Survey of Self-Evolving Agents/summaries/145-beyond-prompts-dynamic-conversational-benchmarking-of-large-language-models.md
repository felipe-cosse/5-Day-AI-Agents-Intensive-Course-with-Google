# Beyond Prompts: Dynamic Conversational Benchmarking of Large Language Models

Source label: Beyond Prompts: Dynamic Conversational Benchmarking of Large Language Models
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/html/2409.20222v2.pdf
Local PDF: `pdfs/145-beyond-prompts-dynamic-conversational-benchmarking-of-large-language-models.pdf`
Authors: Castillo-Bolado, David, Davidson, Joseph, Gray, Finlay, Rosa, Marek

## Summary

This source is best read as a benchmark/evaluation resource about Dynamic Conversational Benchmarking of Large Language Models. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Agent architecture and planning, Benchmarks and evaluation, and Memory evolution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is memory or knowledge store, prompt or instruction set, and tools, APIs, or executable actions, and the main improvement signal is retrieval/memory signal, environment feedback, and reward or preference signal.

Core contribution cues from the PDF text:
- conversational agents
- user agent
- long-term memory
- memory span
- information integration

## Organized Topics

Survey taxonomy tags:
- Prompt optimization
- Agents
- Evaluation benchmark
- Self-evolution

Detected reading topics:
- Agent architecture and planning
- Benchmarks and evaluation
- Memory evolution
- Tool use and action execution
- Curriculum and data generation
- Workflow and orchestration
- Software/code agents
- Prompt and instruction optimization

Key terms to track:
- conversational agents
- user agent
- long-term memory
- memory span
- information integration
- conversational benchmarking
- benchmarking language
- dynamic benchmarking
- benchmarking conversational
- memory continual
- agent noted
- perform well

## Evolution Map

What appears to evolve:
- memory or knowledge store
- prompt or instruction set
- tools, APIs, or executable actions
- world model or environment representation
- curriculum, tasks, or training data

Feedback or optimization signal:
- retrieval/memory signal
- environment feedback
- reward or preference signal
- tool or code execution signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Abstract
- Introduction
- Results
- 1.5 Pro is mostly incapable of solving ToM tasks, but it also exhibits better-than-average spatial
- Evaluation

## Study Notes

- Problem framing: understand why `Beyond Prompts: Dynamic Conversational Benchmarking of Large Language Models` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes memory or knowledge store, prompt or instruction set, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
