# SWE-Dev: Evaluating and Training Autonomous Feature-Driven Software Development

Source label: SWE-Dev: Evaluating and Training Autonomous Feature-Driven Software Development
Survey section: 5. How to Evolve? > 5.1 Reward-based Self-Evolution
Source URL: https://arxiv.org/abs/2505.16975.pdf
Local PDF: `pdfs/076-swe-dev-evaluating-and-training-autonomous-feature-driven-software-development.pdf`
Authors: Du, Yaxin, Cai, Yuzhu, Zhou, Yifan, Wang, Cheng, Qian, Yu, Pang, Xianghe, Liu, Qian, Hu, Yue, Chen, Siheng

## Summary

This source is best read as a benchmark/evaluation resource about Evaluating and Training Autonomous Feature-Driven Software Development. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.1 Reward-based Self-Evolution`, so its role is to support the survey thread around Software/code agents, Benchmarks and evaluation, and Tool use and action execution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, tools, APIs, or executable actions, and reward model, verifier, or evaluator, and the main improvement signal is tool or code execution signal, verbal/self-reflection feedback, and reward or preference signal.

Core contribution cues from the PDF text:
- software development
- feature-driven software
- end-to-end feature-driven
- feature development
- swe-dev evaluating

## Organized Topics

Survey taxonomy tags:
- Reward/self-training
- Coding agents
- Self-evolution

Detected reading topics:
- Software/code agents
- Benchmarks and evaluation
- Tool use and action execution
- Agent architecture and planning
- Reward, feedback, and verification
- Curriculum and data generation
- Multi-agent collaboration
- Workflow and orchestration

Key terms to track:
- software development
- feature-driven software
- end-to-end feature-driven
- feature development
- swe-dev evaluating
- evaluating training
- training autonomous
- tool-augmented agents
- hard split
- autonomous end-to-end
- development yaxin
- feature-driven development

## Evolution Map

What appears to evolve:
- model or policy behavior
- tools, APIs, or executable actions
- reward model, verifier, or evaluator
- prompt or instruction set
- workflow or agent graph
- curriculum, tasks, or training data

Feedback or optimization signal:
- tool or code execution signal
- verbal/self-reflection feedback
- reward or preference signal
- human or demonstration signal
- environment feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.1 Reward-based Self-Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- HumanEval
- SWE-bench
- SWE-Bench
- MBPP
- CodeContests

Section outline from the PDF:
- 1 Shanghai Jiao Tong University, 2 Beijing University of Aeronautics and Astronautics, 3
- 35 T)
- Abstract
- 17 Chatbot LLMs
- Evaluation
- 10 Reasoning LLMs
- 10 Multi-Agent Systems
- 8 LLM Agents
- Method
- 41 Packages
- 500 Samples
- 1033 Packages

## Study Notes

- Problem framing: understand why `SWE-Dev: Evaluating and Training Autonomous Feature-Driven Software Development` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, tools, APIs, or executable actions, and reward model, verifier, or evaluator.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
