# DYSTIL: Dynamic Strategy Induction with Large Language Models for Reinforcement Learning

Source label: DYSTIL: Dynamic Strategy Induction with Large Language Models for Reinforcement Learning
Survey section: 3. What to Evolve? > 3.1 Models
Source URL: https://arxiv.org/abs/2505.03209.pdf
Local PDF: `pdfs/020-dystil-dynamic-strategy-induction-with-large-language-models-for-reinforcement-learn.pdf`
Authors: Wang, Borui, McKeown, Kathleen, Ying, Rex

## Summary

This source is best read as a research method or empirical study about Dynamic Strategy Induction with Large Language Models for Reinforcement Learning. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.1 Models`, so its role is to support the survey thread around Agent architecture and planning, Tool use and action execution, and Reward, feedback, and verification.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, world model or environment representation, and prompt or instruction set, and the main improvement signal is human or demonstration signal, environment feedback, and reward or preference signal.

Core contribution cues from the PDF text:
- reinforcement learning
- expert demonstrations
- strategy induction
- learning expert
- dynamic obstacles

## Organized Topics

Survey taxonomy tags:
- Reinforcement learning

Detected reading topics:
- Agent architecture and planning
- Tool use and action execution
- Reward, feedback, and verification
- Prompt and instruction optimization
- Workflow and orchestration
- Self-evolution and self-improvement
- Self-play and evolutionary search
- Scientific and domain agents

Key terms to track:
- reinforcement learning
- expert demonstrations
- strategy induction
- learning expert
- dynamic obstacles
- sample efficiency
- agent policy
- dystil dynamic
- dynamic strategy
- strategy-based reinforcement
- learning integrated
- nduction reinforcement

## Evolution Map

What appears to evolve:
- model or policy behavior
- world model or environment representation
- prompt or instruction set
- reward model, verifier, or evaluator
- tools, APIs, or executable actions
- memory or knowledge store

Feedback or optimization signal:
- human or demonstration signal
- environment feedback
- reward or preference signal
- retrieval/memory signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.1 Models` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- BabyAI

Section outline from the PDF:
- Abstract
- Introduction
- Experiments
- Methods
- Related Work
- Conclusion

## Study Notes

- Problem framing: understand why `DYSTIL: Dynamic Strategy Induction with Large Language Models for Reinforcement Learning` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, world model or environment representation, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
