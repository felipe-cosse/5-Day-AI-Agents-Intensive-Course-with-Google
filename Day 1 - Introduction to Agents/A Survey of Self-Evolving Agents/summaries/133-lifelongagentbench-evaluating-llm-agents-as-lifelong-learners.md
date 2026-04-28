# LifelongAgentBench: Evaluating LLM Agents as Lifelong Learners

Source label: LifelongAgentBench: Evaluating LLM Agents as Lifelong Learners
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/abs/2505.11942.pdf
Local PDF: `pdfs/133-lifelongagentbench-evaluating-llm-agents-as-lifelong-learners.pdf`
Authors: Zheng, Junhao, Cai, Xidi, Li, Qiuke, Zhang, Duzhen, Li, ZhongZhi, Zhang, Yingying, Song, Le, Ma, Qianli

## Summary

This source is best read as a benchmark/evaluation resource about Evaluating LLM Agents as Lifelong Learners. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Agent architecture and planning, Self-evolution and self-improvement, and Tool use and action execution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is world model or environment representation, tools, APIs, or executable actions, and reward model, verifier, or evaluator, and the main improvement signal is environment feedback, retrieval/memory signal, and human or demonstration signal.

Core contribution cues from the PDF text:
- lifelong learning
- llm-based agents
- lifelongagentbench unified
- evaluate lifelong
- label verification

## Organized Topics

Survey taxonomy tags:
- Agents
- Self-evolution

Detected reading topics:
- Agent architecture and planning
- Self-evolution and self-improvement
- Tool use and action execution
- Benchmarks and evaluation
- Reward, feedback, and verification
- Curriculum and data generation
- Workflow and orchestration
- Memory evolution

Key terms to track:
- lifelong learning
- llm-based agents
- lifelongagentbench unified
- evaluate lifelong
- label verification
- automatic label
- experience replay
- group self-consistency
- lifelongagentbench evaluating
- evaluating agents
- agents lifelong
- intelligent agents

## Evolution Map

What appears to evolve:
- world model or environment representation
- tools, APIs, or executable actions
- reward model, verifier, or evaluator
- workflow or agent graph
- memory or knowledge store
- curriculum, tasks, or training data

Feedback or optimization signal:
- environment feedback
- retrieval/memory signal
- human or demonstration signal
- tool or code execution signal
- reward or preference signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- WebArena
- AgentBench
- LifelongAgentBench

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- 29 Bash command skills, including file manipulation (cp, mv, rm), user management (useradd,
- 6.5 Scaling Experience with Group

## Study Notes

- Problem framing: understand why `LifelongAgentBench: Evaluating LLM Agents as Lifelong Learners` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes world model or environment representation, tools, APIs, or executable actions, and reward model, verifier, or evaluator.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
