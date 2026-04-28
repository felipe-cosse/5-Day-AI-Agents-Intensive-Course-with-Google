# Curriculum Learning for Cooperation in Multi-Agent Reinforcement Learning

Source label: Curriculum Learning for Cooperation in Multi-Agent Reinforcement Learning
Survey section: 2. Definitions and Foundations
Source URL: https://arxiv.org/abs/2312.11768.pdf
Local PDF: `pdfs/005-curriculum-learning-for-cooperation-in-multi-agent-reinforcement-learning.pdf`
Authors: Bhati, Rupali, Gottipati, Sai Krishna, Mars, Clodéric, Taylor, Matthew E.

## Summary

This source is best read as an agent framework or system about Curriculum Learning for Cooperation in Multi-Agent Reinforcement Learning. In the Self-Evolving Agents survey it sits under `2. Definitions and Foundations`, so its role is to support the survey thread around Agent architecture and planning, Multi-agent collaboration, and Reward, feedback, and verification.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is curriculum, tasks, or training data, reward model, verifier, or evaluator, and model or policy behavior, and the main improvement signal is reward or preference signal, self-play or population signal, and environment feedback.

Core contribution cues from the PDF text:
- learning agent
- curriculum learning
- curriculum teammates
- multi-agent setting
- reinforcement learning

## Organized Topics

Survey taxonomy tags:
- Multi-agent systems
- Agents
- Curriculum learning
- Reinforcement learning

Detected reading topics:
- Agent architecture and planning
- Multi-agent collaboration
- Reward, feedback, and verification
- Curriculum and data generation
- Tool use and action execution
- Self-play and evolutionary search
- Workflow and orchestration
- Software/code agents

Key terms to track:
- learning agent
- curriculum learning
- curriculum teammates
- multi-agent setting
- reinforcement learning
- other agents
- curriculum increasingly
- novice learning
- agent trained
- team reward
- student agent
- cooperation multi-agent

## Evolution Map

What appears to evolve:
- curriculum, tasks, or training data
- reward model, verifier, or evaluator
- model or policy behavior
- tools, APIs, or executable actions
- world model or environment representation
- workflow or agent graph

Feedback or optimization signal:
- reward or preference signal
- self-play or population signal
- environment feedback
- human or demonstration signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `2. Definitions and Foundations` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- Methods

## Study Notes

- Problem framing: understand why `Curriculum Learning for Cooperation in Multi-Agent Reinforcement Learning` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes curriculum, tasks, or training data, reward model, verifier, or evaluator, and model or policy behavior.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
