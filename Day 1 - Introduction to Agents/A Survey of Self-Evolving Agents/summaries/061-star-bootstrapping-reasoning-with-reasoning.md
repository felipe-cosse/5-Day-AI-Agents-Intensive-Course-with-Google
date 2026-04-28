# STaR: Bootstrapping Reasoning With Reasoning

Source label: STaR: Bootstrapping Reasoning With Reasoning
Survey section: 4. When to Evolve? > 4.2 Inter-test-Time Self-evolution
Source URL: https://arxiv.org/abs/2203.14465.pdf
Local PDF: `pdfs/061-star-bootstrapping-reasoning-with-reasoning.pdf`
Authors: Zelikman, Eric, Wu, Yuhuai, Mu, Jesse, Goodman, Noah D.

## Summary

This source is best read as a research method or empirical study about Bootstrapping Reasoning With Reasoning. In the Self-Evolving Agents survey it sits under `4. When to Evolve? > 4.2 Inter-test-Time Self-evolution`, so its role is to support the survey thread around Software/code agents, Benchmarks and evaluation, and Curriculum and data generation.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, prompt or instruction set, and tools, APIs, or executable actions, and the main improvement signal is human or demonstration signal, reward or preference signal, and environment feedback.

Core contribution cues from the PDF text:
- rationale generation
- complex reasoning
- commonsense reasoning
- reasoner star
- rationale examples

## Organized Topics

Survey taxonomy tags:
- Reasoning
- Self-evolution

Detected reading topics:
- Software/code agents
- Benchmarks and evaluation
- Curriculum and data generation
- Prompt and instruction optimization
- Self-evolution and self-improvement
- Agent architecture and planning
- Workflow and orchestration
- Reward, feedback, and verification

Key terms to track:
- rationale generation
- complex reasoning
- commonsense reasoning
- reasoner star
- rationale examples
- correct answer
- in-context learning
- bootstrapping reasoning
- reasoning reasoning
- reasoning like
- reasoning technique
- generated reasoning

## Evolution Map

What appears to evolve:
- model or policy behavior
- prompt or instruction set
- tools, APIs, or executable actions
- world model or environment representation
- reward model, verifier, or evaluator
- curriculum, tasks, or training data

Feedback or optimization signal:
- human or demonstration signal
- reward or preference signal
- environment feedback
- verbal/self-reflection feedback
- self-play or population signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `4. When to Evolve? > 4.2 Inter-test-Time Self-evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- GSM8K
- MATH

Section outline from the PDF:
- Abstract
- Introduction
- Method
- Experiments
- 4.2 Datasets
- Conclusion

## Study Notes

- Problem framing: understand why `STaR: Bootstrapping Reasoning With Reasoning` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, prompt or instruction set, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
