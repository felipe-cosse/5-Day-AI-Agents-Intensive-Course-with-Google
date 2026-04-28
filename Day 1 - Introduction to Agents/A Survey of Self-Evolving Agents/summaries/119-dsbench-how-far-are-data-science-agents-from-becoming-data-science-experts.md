# DSBench: How Far Are Data Science Agents from Becoming Data Science Experts?

Source label: DSBENCH: HOW FAR ARE DATA SCIENCE AGENTS FROM BECOMING DATA SCIENCE EXPERTS?
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/pdf/2409.07703
Local PDF: `pdfs/119-dsbench-how-far-are-data-science-agents-from-becoming-data-science-experts.pdf`
Authors: Jing, Liqiang, Huang, Zhehui, Wang, Xiaoyang, Yao, Wenlin, Yu, Wenhao, Ma, Kaixin, Zhang, Hongming, Du, Xinya, Yu, Dong

## Summary

This source is best read as a benchmark/evaluation resource about How Far Are Data Science Agents from Becoming Data Science Experts?. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Benchmarks and evaluation, Scientific and domain agents, and Agent architecture and planning.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, model or policy behavior, and world model or environment representation, and the main improvement signal is human or demonstration signal, environment feedback, and reward or preference signal.

Core contribution cues from the PDF text:
- science agents
- performance science
- real-world science
- district code
- science still

## Organized Topics

Survey taxonomy tags:
- Agents
- Self-evolution

Detected reading topics:
- Benchmarks and evaluation
- Scientific and domain agents
- Agent architecture and planning
- Software/code agents
- Tool use and action execution
- Embodied, web, and mobile agents
- Curriculum and data generation
- Workflow and orchestration

Key terms to track:
- science agents
- performance science
- real-world science
- district code
- science still
- building agents
- agents targeted
- agents realistic
- state-of-the-art agents
- agents struggle
- many science
- science investigate

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- model or policy behavior
- world model or environment representation
- prompt or instruction set
- workflow or agent graph
- reward model, verifier, or evaluator

Feedback or optimization signal:
- human or demonstration signal
- environment feedback
- reward or preference signal
- tool or code execution signal
- retrieval/memory signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- SWE-bench
- SWE-Bench
- WebArena
- OSWorld
- MLAgentBench
- DSBench
- MATH

Section outline from the PDF:
- Evaluation
- 61 GB
- 487 GB
- 11 KB
- Introduction
- 1 June 2017
- 15 December 2019
- 5 April 2021
- 25 October 2023
- 6 May 2025
- 26 June 2026
- 15 June 2017

## Study Notes

- Problem framing: understand why `DSBench: How Far Are Data Science Agents from Becoming Data Science Experts?` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, model or policy behavior, and world model or environment representation.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
