# MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engineering

Source label: MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engineering
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/abs/2410.07095
Local PDF: `pdfs/123-mle-bench-evaluating-machine-learning-agents-on-machine-learning-engineering.pdf`
Authors: Chan, Jun Shern, Chowdhury, Neil, Jaffe, Oliver, Aung, James, Sherburn, Dane, Mays, Evan, Starace, Giulio, Liu, Kevin, Maksin, Leon, Patwardhan, Tejal, Weng, Lilian, Mądry, Aleksander

## Summary

This source is best read as a benchmark/evaluation resource about Evaluating Machine Learning Agents on Machine Learning Engineering. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Benchmarks and evaluation, Agent architecture and planning, and Tool use and action execution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, model or policy behavior, and world model or environment representation, and the main improvement signal is reward or preference signal, human or demonstration signal, and tool or code execution signal.

Core contribution cues from the PDF text:
- machine learning
- learning engineering
- kaggle competitions
- mle-bench offline
- earning agents

## Organized Topics

Survey taxonomy tags:
- Agents
- Self-evolution

Detected reading topics:
- Benchmarks and evaluation
- Agent architecture and planning
- Tool use and action execution
- Curriculum and data generation
- Software/code agents
- Multi-agent collaboration
- Workflow and orchestration
- Self-play and evolutionary search

Key terms to track:
- machine learning
- learning engineering
- kaggle competitions
- mle-bench offline
- earning agents
- agents achine
- well agents
- agents perform
- capabilities agents
- engineering agents
- agents experiments
- achine earning

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- model or policy behavior
- world model or environment representation
- workflow or agent graph
- prompt or instruction set

Feedback or optimization signal:
- reward or preference signal
- human or demonstration signal
- tool or code execution signal
- retrieval/memory signal
- environment feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- MLE-bench
- MLAgentBench

Section outline from the PDF:
- Method

## Study Notes

- Problem framing: understand why `MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engineering` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, model or policy behavior, and world model or environment representation.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
