# Learning Like Humans: Advancing LLM Reasoning Capabilities via Adaptive Difficulty Curriculum Learning and Expert-Guided Self-Reformulation

Source label: Learning Like Humans: Advancing LLM Reasoning Capabilities via Adaptive Difficulty Curriculum Learning and Expert-Guided Self-Reformulation
Survey section: 4. When to Evolve? > 4.2 Inter-test-Time Self-evolution
Source URL: https://arxiv.org/abs/2505.08364.pdf
Local PDF: `pdfs/065-learning-like-humans-advancing-llm-reasoning-capabilities-via-adaptive-difficulty-cu.pdf`
Authors: Zhang, Enci, Yan, Xingang, Lin, Wei, Zhang, Tianxiang, Lu, Qianchun

## Summary

This source is best read as a research method or empirical study about Advancing LLM Reasoning Capabilities via Adaptive Difficulty Curriculum Learning and Expert-Guided Self-Reformulation. In the Self-Evolving Agents survey it sits under `4. When to Evolve? > 4.2 Inter-test-Time Self-evolution`, so its role is to support the survey thread around Curriculum and data generation, Embodied, web, and mobile agents, and Agent architecture and planning.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, curriculum, tasks, or training data, and reward model, verifier, or evaluator, and the main improvement signal is human or demonstration signal, reward or preference signal, and environment feedback.

Core contribution cues from the PDF text:
- curriculum learning
- difficulty curriculum
- mathematical reasoning
- reinforcement learning
- reasoning capabilities

## Organized Topics

Survey taxonomy tags:
- Reasoning
- Curriculum learning
- Self-evolution

Detected reading topics:
- Curriculum and data generation
- Embodied, web, and mobile agents
- Agent architecture and planning
- Self-evolution and self-improvement
- Reward, feedback, and verification
- Benchmarks and evaluation
- Workflow and orchestration
- Multi-agent collaboration

Key terms to track:
- curriculum learning
- difficulty curriculum
- mathematical reasoning
- reinforcement learning
- reasoning capabilities
- evolving capabilities
- adaptive difficulty
- human learning
- reasoning language
- learning strategy
- difficulty shift
- difficulty upcoming

## Evolution Map

What appears to evolve:
- model or policy behavior
- curriculum, tasks, or training data
- reward model, verifier, or evaluator
- world model or environment representation
- tools, APIs, or executable actions

Feedback or optimization signal:
- human or demonstration signal
- reward or preference signal
- environment feedback
- verbal/self-reflection feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `4. When to Evolve? > 4.2 Inter-test-Time Self-evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- Method
- 1 X 1 X
- Experiments
- Conclusion
- Limitations

## Study Notes

- Problem framing: understand why `Learning Like Humans: Advancing LLM Reasoning Capabilities via Adaptive Difficulty Curriculum Learning and Expert-Guided Self-Reformulation` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, curriculum, tasks, or training data, and reward model, verifier, or evaluator.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
