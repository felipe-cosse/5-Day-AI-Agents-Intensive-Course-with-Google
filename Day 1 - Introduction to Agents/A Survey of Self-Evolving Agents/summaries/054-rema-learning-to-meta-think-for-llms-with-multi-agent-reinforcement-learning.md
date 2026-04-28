# ReMA: Learning to Meta-think for LLMs with Multi-Agent Reinforcement Learning

Source label: ReMA: Learning to Meta-think for LLMs with Multi-Agent Reinforcement Learning
Survey section: 3. What to Evolve? > 3.4 Architecture
Source URL: https://arxiv.org/abs/2503.09501.pdf
Local PDF: `pdfs/054-rema-learning-to-meta-think-for-llms-with-multi-agent-reinforcement-learning.pdf`
Authors: Wan, Ziyu, Li, Yunxiang, Wen, Xiaoyu, Song, Yan, Wang, Hanjing, Yang, Linyi, Schmidt, Mark, Wang, Jun, Zhang, Weinan, Hu, Shuyue, Wen, Ying

## Summary

This source is best read as an agent framework or system about Learning to Meta-think for LLMs with Multi-Agent Reinforcement Learning. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.4 Architecture`, so its role is to support the survey thread around Agent architecture and planning, Workflow and orchestration, and Reward, feedback, and verification.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, prompt or instruction set, and reward model, verifier, or evaluator, and the main improvement signal is reward or preference signal, environment feedback, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- reinforcement learning
- multi-agent reinforcement
- reasoning process
- meta-thinking reasoning
- agents rema

## Organized Topics

Survey taxonomy tags:
- Multi-agent systems
- Agents
- Reinforcement learning

Detected reading topics:
- Agent architecture and planning
- Workflow and orchestration
- Reward, feedback, and verification
- Software/code agents
- Prompt and instruction optimization
- Multi-agent collaboration
- Self-evolution and self-improvement
- Tool use and action execution

Key terms to track:
- reinforcement learning
- multi-agent reinforcement
- reasoning process
- meta-thinking reasoning
- agents rema
- leverages multi-agent
- meta-thinking agents
- rema novel
- learning marl
- complex reasoning
- extend rema
- reasoning steps

## Evolution Map

What appears to evolve:
- model or policy behavior
- prompt or instruction set
- reward model, verifier, or evaluator
- tools, APIs, or executable actions
- curriculum, tasks, or training data
- workflow or agent graph

Feedback or optimization signal:
- reward or preference signal
- environment feedback
- verbal/self-reflection feedback
- human or demonstration signal
- tool or code execution signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.4 Architecture` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- MATH

Section outline from the PDF:
- Abstract
- Introduction
- 1 X 1 X
- Method
- 1 X 1 X 1 X
- Experiments
- Conclusion
- Related work

## Study Notes

- Problem framing: understand why `ReMA: Learning to Meta-think for LLMs with Multi-Agent Reinforcement Learning` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, prompt or instruction set, and reward model, verifier, or evaluator.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
