# Reflexion: Language Agents with Verbal Reinforcement Learning

Source label: Reflexion: Language Agents with Verbal Reinforcement Learning
Survey section: 3. What to Evolve? > 3.1 Models
Source URL: https://arxiv.org/abs/2303.11366.pdf
Local PDF: `pdfs/016-reflexion-language-agents-with-verbal-reinforcement-learning.pdf`
Authors: Shinn, Noah, Cassano, Federico, Berman, Edward, Gopinath, Ashwin, Narasimhan, Karthik, Yao, Shunyu

## Summary

This source is best read as an agent framework or system about Language Agents with Verbal Reinforcement Learning. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.1 Models`, so its role is to support the survey thread around Agent architecture and planning, Reward, feedback, and verification, and Self-evolution and self-improvement.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is memory or knowledge store, reward model, verifier, or evaluator, and model or policy behavior, and the main improvement signal is verbal/self-reflection feedback, retrieval/memory signal, and reward or preference signal.

Core contribution cues from the PDF text:
- language agents
- reflexion agents
- reinforcement learning
- feedback signals
- verbal reinforcement

## Organized Topics

Survey taxonomy tags:
- Agents
- Reinforcement learning

Detected reading topics:
- Agent architecture and planning
- Reward, feedback, and verification
- Self-evolution and self-improvement
- Software/code agents
- Tool use and action execution
- Memory evolution
- Benchmarks and evaluation
- Prompt and instruction optimization

Key terms to track:
- language agents
- reflexion agents
- reinforcement learning
- feedback signals
- verbal reinforcement
- concretely reflexion
- reflexion achieves
- agents verbal
- goal-driven agents
- agents however
- agents quickly
- agents not

## Evolution Map

What appears to evolve:
- memory or knowledge store
- reward model, verifier, or evaluator
- model or policy behavior
- tools, APIs, or executable actions
- world model or environment representation
- prompt or instruction set

Feedback or optimization signal:
- verbal/self-reflection feedback
- retrieval/memory signal
- reward or preference signal
- tool or code execution signal
- environment feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.1 Models` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- HumanEval
- MBPP
- ALFWorld
- HotPotQA
- LeetCode

Section outline from the PDF:
- Abstract
- Introduction
- Related work
- Experiments
- Limitations
- Conclusion

## Study Notes

- Problem framing: understand why `Reflexion: Language Agents with Verbal Reinforcement Learning` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes memory or knowledge store, reward model, verifier, or evaluator, and model or policy behavior.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
