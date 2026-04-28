# Feedback Friction: LLMs Struggle to Fully Incorporate External Feedback

Source label: Feedback Friction: LLMs Struggle to Fully Incorporate External Feedback
Survey section: 5. How to Evolve? > 5.1 Reward-based Self-Evolution
Source URL: https://arxiv.org/abs/2506.11930.pdf
Local PDF: `pdfs/078-feedback-friction-llms-struggle-to-fully-incorporate-external-feedback.pdf`
Authors: Jiang, Dongwei, Zhang, Alvin, Wang, Andrew, Andrews, Nicholas, Khashabi, Daniel

## Summary

This source is best read as a research method or empirical study about LLMs Struggle to Fully Incorporate External Feedback. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.1 Reward-based Self-Evolution`, so its role is to support the survey thread around Reward, feedback, and verification, Software/code agents, and Self-evolution and self-improvement.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, world model or environment representation, and reward model, verifier, or evaluator, and the main improvement signal is verbal/self-reflection feedback, human or demonstration signal, and environment feedback.

Core contribution cues from the PDF text:
- external feedback
- feedback resistance
- feedback quality
- feedback generator
- feedback solver

## Organized Topics

Survey taxonomy tags:
- Reward/self-training
- Self-evolution

Detected reading topics:
- Reward, feedback, and verification
- Software/code agents
- Self-evolution and self-improvement
- Benchmarks and evaluation
- Prompt and instruction optimization
- Agent architecture and planning
- Curriculum and data generation
- Workflow and orchestration

Key terms to track:
- external feedback
- feedback resistance
- feedback quality
- feedback generator
- feedback solver
- resistance feedback
- golf balls
- incorporate feedback
- feedback details
- high-quality feedback
- reflective feedback
- eedback riction

## Evolution Map

What appears to evolve:
- prompt or instruction set
- world model or environment representation
- reward model, verifier, or evaluator
- curriculum, tasks, or training data
- workflow or agent graph
- tools, APIs, or executable actions

Feedback or optimization signal:
- verbal/self-reflection feedback
- human or demonstration signal
- environment feedback
- reward or preference signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.1 Reward-based Self-Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- MMLU
- GPQA
- MATH
- AIME

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- Limitations
- Conclusion

## Study Notes

- Problem framing: understand why `Feedback Friction: LLMs Struggle to Fully Incorporate External Feedback` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, world model or environment representation, and reward model, verifier, or evaluator.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
