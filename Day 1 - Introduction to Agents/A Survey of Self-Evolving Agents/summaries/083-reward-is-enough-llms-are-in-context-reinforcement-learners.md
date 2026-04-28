# Reward Is Enough: LLMs Are In-Context Reinforcement Learners

Source label: Reward Is Enough: LLMs Are In-Context Reinforcement Learners
Survey section: 5. How to Evolve? > 5.1 Reward-based Self-Evolution
Source URL: https://arxiv.org/abs/2506.06303.pdf
Local PDF: `pdfs/083-reward-is-enough-llms-are-in-context-reinforcement-learners.pdf`
Authors: Song, Kefan, Moeini, Amir, Wang, Peng, Gong, Lei, Chandra, Rohan, Zhang, Shangtong, Qi, Yanjun

## Summary

This source is best read as a research method or empirical study about LLMs Are In-Context Reinforcement Learners. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.1 Reward-based Self-Evolution`, so its role is to support the survey thread around Reward, feedback, and verification, Prompt and instruction optimization, and Self-evolution and self-improvement.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is reward model, verifier, or evaluator, prompt or instruction set, and model or policy behavior, and the main improvement signal is reward or preference signal, environment feedback, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- reinforcement learning
- icrl prompting
- scalar reward
- during inference
- reward signals

## Organized Topics

Survey taxonomy tags:
- Reward/self-training
- Reinforcement learning
- Self-evolution

Detected reading topics:
- Reward, feedback, and verification
- Prompt and instruction optimization
- Self-evolution and self-improvement
- Tool use and action execution
- Agent architecture and planning
- Benchmarks and evaluation
- Workflow and orchestration
- Software/code agents

Key terms to track:
- reinforcement learning
- icrl prompting
- scalar reward
- during inference
- reward signals
- inference time
- university virginia
- in-context reinforcement
- perform reinforcement
- creative writing
- test-time scaling
- reward enough

## Evolution Map

What appears to evolve:
- reward model, verifier, or evaluator
- prompt or instruction set
- model or policy behavior
- world model or environment representation
- tools, APIs, or executable actions
- memory or knowledge store

Feedback or optimization signal:
- reward or preference signal
- environment feedback
- verbal/self-reflection feedback
- retrieval/memory signal
- human or demonstration signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.1 Reward-based Self-Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- MATH
- AIME

Section outline from the PDF:
- Method

## Study Notes

- Problem framing: understand why `Reward Is Enough: LLMs Are In-Context Reinforcement Learners` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes reward model, verifier, or evaluator, prompt or instruction set, and model or policy behavior.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
