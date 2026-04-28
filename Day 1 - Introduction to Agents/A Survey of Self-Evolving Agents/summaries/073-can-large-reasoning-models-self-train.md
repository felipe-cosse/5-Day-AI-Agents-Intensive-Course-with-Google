# Can Large Reasoning Models Self-Train?

Source label: Can Large Reasoning Models Self-Train?
Survey section: 5. How to Evolve? > 5.1 Reward-based Self-Evolution
Source URL: https://arxiv.org/abs/2505.21444.pdf
Local PDF: `pdfs/073-can-large-reasoning-models-self-train.pdf`
Authors: Shafayat, Sheikh, Tajwar, Fahim, Salakhutdinov, Ruslan, Schneider, Jeff, Zanette, Andrea

## Summary

This source is best read as a research method or empirical study about Can Large Reasoning Models Self-Train?. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.1 Reward-based Self-Evolution`, so its role is to support the survey thread around Reward, feedback, and verification, Self-evolution and self-improvement, and Curriculum and data generation.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, reward model, verifier, or evaluator, and prompt or instruction set, and the main improvement signal is reward or preference signal, verbal/self-reflection feedback, and human or demonstration signal.

Core contribution cues from the PDF text:
- training reasoning
- majority voting
- reasoning motivate
- real reasoning
- reasoning find

## Organized Topics

Survey taxonomy tags:
- Reasoning
- Reward/self-training
- Self-evolution

Detected reading topics:
- Reward, feedback, and verification
- Self-evolution and self-improvement
- Curriculum and data generation
- Agent architecture and planning
- Software/code agents
- Prompt and instruction optimization
- Benchmarks and evaluation
- Self-play and evolutionary search

Key terms to track:
- training reasoning
- majority voting
- reasoning motivate
- real reasoning
- reasoning find
- only reasoning
- reasoning performance
- feedback design
- policy gradient
- reinforcement learning
- study question
- comprehensive set

## Evolution Map

What appears to evolve:
- model or policy behavior
- reward model, verifier, or evaluator
- prompt or instruction set
- tools, APIs, or executable actions
- curriculum, tasks, or training data

Feedback or optimization signal:
- reward or preference signal
- verbal/self-reflection feedback
- human or demonstration signal
- tool or code execution signal
- environment feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.1 Reward-based Self-Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- MATH

Section outline from the PDF:
- 1 X 1 X
- Method
- 0.8 Performance on Different Heldout Datasets

## Study Notes

- Problem framing: understand why `Can Large Reasoning Models Self-Train?` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, reward model, verifier, or evaluator, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
