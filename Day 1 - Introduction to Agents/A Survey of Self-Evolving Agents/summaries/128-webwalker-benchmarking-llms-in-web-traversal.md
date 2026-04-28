# WebWalker: Benchmarking LLMs in Web Traversal

Source label: WebWalker: Benchmarking LLMs in Web Traversal
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/abs/2501.07572.pdf
Local PDF: `pdfs/128-webwalker-benchmarking-llms-in-web-traversal.pdf`
Authors: Wu, Jialong, Yin, Wenbiao, Jiang, Yong, Wang, Zhenglin, Xi, Zekun, Fang, Runnan, Zhang, Linhai, He, Yulan, Zhou, Deyu, Xie, Pengjun, Huang, Fei

## Summary

This source is best read as a benchmark/evaluation resource about Benchmarking LLMs in Web Traversal. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Embodied, web, and mobile agents, Agent architecture and planning, and Benchmarks and evaluation.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is reward model, verifier, or evaluator, prompt or instruction set, and memory or knowledge store, and the main improvement signal is human or demonstration signal, environment feedback, and retrieval/memory signal.

Core contribution cues from the PDF text:
- web pages
- web traversal
- web navigation
- webwalker multi-agent
- web agents

## Organized Topics

Survey taxonomy tags:
- Agents
- Evaluation benchmark
- Web/mobile agents
- Self-evolution

Detected reading topics:
- Embodied, web, and mobile agents
- Agent architecture and planning
- Benchmarks and evaluation
- Tool use and action execution
- Software/code agents
- Reward, feedback, and verification
- Prompt and instruction optimization
- Workflow and orchestration

Key terms to track:
- web pages
- web traversal
- web navigation
- webwalker multi-agent
- web agents
- human-like web
- webwalker horizontal
- webwalker benchmarking
- benchmarking web
- explorer agent
- search engines
- real-world scenarios

## Evolution Map

What appears to evolve:
- reward model, verifier, or evaluator
- prompt or instruction set
- memory or knowledge store
- tools, APIs, or executable actions
- workflow or agent graph
- model or policy behavior

Feedback or optimization signal:
- human or demonstration signal
- environment feedback
- retrieval/memory signal
- tool or code execution signal
- verbal/self-reflection feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- GAIA
- WebArena
- WebWalker

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- Method
- Discussion
- Conclusion

## Study Notes

- Problem framing: understand why `WebWalker: Benchmarking LLMs in Web Traversal` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes reward model, verifier, or evaluator, prompt or instruction set, and memory or knowledge store.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
