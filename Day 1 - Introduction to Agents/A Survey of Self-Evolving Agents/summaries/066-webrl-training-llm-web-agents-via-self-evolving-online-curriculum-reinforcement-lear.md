# WebRL: Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning

Source label: WebRL: Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning
Survey section: 4. When to Evolve? > 4.2 Inter-test-Time Self-evolution
Source URL: https://arxiv.org/abs/2411.02337.pdf
Local PDF: `pdfs/066-webrl-training-llm-web-agents-via-self-evolving-online-curriculum-reinforcement-lear.pdf`
Authors: Qi, Zehan, Liu, Xiao, Iong, Iat Long, Lai, Hanyu, Sun, Xueqiao, Zhao, Wenyi, Yang, Yu, Yang, Xinyue, Sun, Jiadai, Yao, Shuntian, Zhang, Tianjie, Xu, Wei et al.

## Summary

This source is best read as an agent framework or system about Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning. In the Self-Evolving Agents survey it sits under `4. When to Evolve? > 4.2 Inter-test-Time Self-evolution`, so its role is to support the survey thread around Embodied, web, and mobile agents, Agent architecture and planning, and Reward, feedback, and verification.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, reward model, verifier, or evaluator, and prompt or instruction set, and the main improvement signal is environment feedback, reward or preference signal, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- web agents
- reinforcement learning
- online curriculum
- self-evolving online
- curriculum reinforcement

## Organized Topics

Survey taxonomy tags:
- Agents
- Curriculum learning
- Web/mobile agents
- Reinforcement learning
- Self-evolution

Detected reading topics:
- Embodied, web, and mobile agents
- Agent architecture and planning
- Reward, feedback, and verification
- Self-evolution and self-improvement
- Tool use and action execution
- Prompt and instruction optimization
- Curriculum and data generation
- Benchmarks and evaluation

Key terms to track:
- web agents
- reinforcement learning
- online curriculum
- self-evolving online
- curriculum reinforcement
- agents open
- proficient web
- raining agents
- agents elf
- autonomous agents
- agents trained
- agent training

## Evolution Map

What appears to evolve:
- model or policy behavior
- reward model, verifier, or evaluator
- prompt or instruction set
- curriculum, tasks, or training data
- world model or environment representation
- tools, APIs, or executable actions

Feedback or optimization signal:
- environment feedback
- reward or preference signal
- verbal/self-reflection feedback
- retrieval/memory signal
- human or demonstration signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `4. When to Evolve? > 4.2 Inter-test-Time Self-evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- WebShop
- WebArena

Section outline from the PDF:
- 40 MSE
- Method

## Study Notes

- Problem framing: understand why `WebRL: Training LLM Web Agents via Self-Evolving Online Curriculum Reinforcement Learning` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, reward model, verifier, or evaluator, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
