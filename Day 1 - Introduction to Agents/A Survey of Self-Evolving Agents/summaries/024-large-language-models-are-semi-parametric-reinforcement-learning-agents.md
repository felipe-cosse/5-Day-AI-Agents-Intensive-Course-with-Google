# Large Language Models Are Semi-Parametric Reinforcement Learning Agents

Source label: Large Language Models Are Semi-Parametric Reinforcement Learning Agents
Survey section: 3. What to Evolve? > 3.2.1 Memory Evolution
Source URL: https://arxiv.org/abs/2306.07929
Local PDF: `pdfs/024-large-language-models-are-semi-parametric-reinforcement-learning-agents.pdf`
Authors: Zhang, Danyang, Chen, Lu, Zhang, Situo, Xu, Hongshen, Zhao, Zihan, Yu, Kai

## Summary

This source is best read as an agent framework or system about Large Language Models Are Semi-Parametric Reinforcement Learning Agents. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.2.1 Memory Evolution`, so its role is to support the survey thread around Memory evolution, Agent architecture and planning, and Tool use and action execution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is memory or knowledge store, model or policy behavior, and tools, APIs, or executable actions, and the main improvement signal is retrieval/memory signal, environment feedback, and reward or preference signal.

Core contribution cues from the PDF text:
- experience memory
- working memory
- reinforcement learning
- semi-parametric agent
- llm-based agent

## Organized Topics

Survey taxonomy tags:
- Memory
- Agents
- Reinforcement learning

Detected reading topics:
- Memory evolution
- Agent architecture and planning
- Tool use and action execution
- Reward, feedback, and verification
- Benchmarks and evaluation
- Workflow and orchestration
- Prompt and instruction optimization
- Self-evolution and self-improvement

Key terms to track:
- experience memory
- working memory
- reinforcement learning
- semi-parametric agent
- llm-based agent
- experiences past
- past episodes
- interaction experiences
- learning experience
- different goals
- learning agents
- language agent

## Evolution Map

What appears to evolve:
- memory or knowledge store
- model or policy behavior
- tools, APIs, or executable actions
- prompt or instruction set
- reward model, verifier, or evaluator
- world model or environment representation

Feedback or optimization signal:
- retrieval/memory signal
- environment feedback
- reward or preference signal
- human or demonstration signal
- verbal/self-reflection feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.2.1 Memory Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- WebShop

Section outline from the PDF:
- Abstract
- Introduction
- Related work
- Method
- Conclusion
- Limitations

## Study Notes

- Problem framing: understand why `Large Language Models Are Semi-Parametric Reinforcement Learning Agents` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes memory or knowledge store, model or policy behavior, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
