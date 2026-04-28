# A Survey on Self-Evolution of Large Language Models

Source label: A survey on self-evolution of large language models
Survey section: 1. Introduction
Source URL: https://arxiv.org/abs/2404.14387.pdf
Local PDF: `pdfs/004-a-survey-on-self-evolution-of-large-language-models.pdf`
Authors: Tao, Zhengwei, Lin, Ting-En, Chen, Xiancai, Li, Hangyu, Wu, Yuchuan, Li, Yongbin, Jin, Zhi, Huang, Fei, Tao, Dacheng, Zhou, Jingren

## Summary

This source is best read as a survey or roadmap about A Survey on Self-Evolution of Large Language Models. In the Self-Evolving Agents survey it sits under `1. Introduction`, so its role is to support the survey thread around Self-evolution and self-improvement, Agent architecture and planning, and Self-play and evolutionary search.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, model or policy behavior, and prompt or instruction set, and the main improvement signal is retrieval/memory signal, human or demonstration signal, and self-play or population signal.

Core contribution cues from the PDF text:
- survey self-evolution
- self-evolution conceptual
- conceptual self-evolution
- experience acquisition
- experience refinement

## Organized Topics

Survey taxonomy tags:
- Self-evolution

Detected reading topics:
- Self-evolution and self-improvement
- Agent architecture and planning
- Self-play and evolutionary search
- Tool use and action execution
- Software/code agents
- Workflow and orchestration
- Benchmarks and evaluation
- Reward, feedback, and verification

Key terms to track:
- survey self-evolution
- self-evolution conceptual
- conceptual self-evolution
- experience acquisition
- experience refinement
- acquisition experience
- refinement updating
- self-evolution language
- issue self-evolution
- self-evolution enable
- self-evolution outline
- concept self-evolution

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- model or policy behavior
- prompt or instruction set
- reward model, verifier, or evaluator
- memory or knowledge store

Feedback or optimization signal:
- retrieval/memory signal
- human or demonstration signal
- self-play or population signal
- verbal/self-reflection feedback
- reward or preference signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `1. Introduction` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: survey or roadmap.

Benchmarks, datasets, or environments mentioned:
- MATH

Section outline from the PDF:
- Abstract
- 1 Introduction
- 2018 BERT
- 2019 T5
- 2022 InstructGPT
- 2 Overview
- 2.1 Background
- 2.2 Conceptual Framework
- Evaluation
- 3 Evolution Objectives
- 3.1 Evolving Abilities
- 3.1.1 LLMs

## Study Notes

- Problem framing: understand why `A Survey on Self-Evolution of Large Language Models` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, model or policy behavior, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
