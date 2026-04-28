# Confidence Improves Self-Consistency in LLMs

Source label: Confidence Improves Self-Consistency in LLMs
Survey section: 5. How to Evolve? > 5.1 Reward-based Self-Evolution
Source URL: https://arxiv.org/abs/2502.06233.pdf
Local PDF: `pdfs/070-confidence-improves-self-consistency-in-llms.pdf`
Authors: Taubenfeld, Amir, Sheffer, Tom, Ofek, Eran, Feder, Amir, Goldstein, Ariel, Gekhman, Zorik, Yona, Gal

## Summary

This source is best read as a research method or empirical study about Confidence Improves Self-Consistency in LLMs. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.1 Reward-based Self-Evolution`, so its role is to support the survey thread around Software/code agents, Benchmarks and evaluation, and Agent architecture and planning.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, curriculum, tasks, or training data, and tools, APIs, or executable actions, and the main improvement signal is reward or preference signal, verbal/self-reflection feedback, and human or demonstration signal.

Core contribution cues from the PDF text:
- reasoning paths
- self-consistency cisc
- confidence scores
- rate confidence
- confidence scale

## Organized Topics

Survey taxonomy tags:
- Reward/self-training
- Self-evolution

Detected reading topics:
- Software/code agents
- Benchmarks and evaluation
- Agent architecture and planning
- Curriculum and data generation
- Prompt and instruction optimization
- Tool use and action execution
- Self-evolution and self-improvement
- Self-play and evolutionary search

Key terms to track:
- reasoning paths
- self-consistency cisc
- confidence scores
- rate confidence
- confidence scale
- scale confidence
- final answer
- correct answer
- weighted majority
- majority vote
- improves reasoning
- frequent answer

## Evolution Map

What appears to evolve:
- prompt or instruction set
- curriculum, tasks, or training data
- tools, APIs, or executable actions
- model or policy behavior

Feedback or optimization signal:
- reward or preference signal
- verbal/self-reflection feedback
- human or demonstration signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.1 Reward-based Self-Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- MMLU
- GSM8K
- MATH

Section outline from the PDF:
- Abstract
- Introduction
- Method
- 1 X X
- Related Work
- Discussion
- Limitations
- 20 Response
- 25 Probability

## Study Notes

- Problem framing: understand why `Confidence Improves Self-Consistency in LLMs` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, curriculum, tasks, or training data, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
