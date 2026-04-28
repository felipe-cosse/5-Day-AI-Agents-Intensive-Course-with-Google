# Continual Lifelong Learning with Neural Networks: A Review

Source label: Continual lifelong learning with neural networks: A review
Survey section: 2. Definitions and Foundations
Source URL: https://arxiv.org/abs/1802.07569
Local PDF: `pdfs/008-continual-lifelong-learning-with-neural-networks-a-review.pdf`
Authors: Parisi, German I., Kemker, Ronald, Part, Jose L., Kanan, Christopher, Wermter, Stefan

## Summary

This source is best read as a survey or roadmap about Continual Lifelong Learning with Neural Networks: A Review. In the Self-Evolving Agents survey it sits under `2. Definitions and Foundations`, so its role is to support the survey thread around Self-evolution and self-improvement, Memory evolution, and Agent architecture and planning.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is memory or knowledge store, model or policy behavior, and reward model, verifier, or evaluator, and the main improvement signal is retrieval/memory signal, human or demonstration signal, and environment feedback.

Core contribution cues from the PDF text:
- lifelong learning
- neural network
- learning neural
- catastrophic forgetting
- machine learning

## Organized Topics

Survey taxonomy tags:
- Self-evolving agents

Detected reading topics:
- Self-evolution and self-improvement
- Memory evolution
- Agent architecture and planning
- Tool use and action execution
- Self-play and evolutionary search
- Curriculum and data generation
- Workflow and orchestration
- Reward, feedback, and verification

Key terms to track:
- lifelong learning
- neural network
- learning neural
- catastrophic forgetting
- machine learning
- autonomous agents
- continual lifelong
- deep neural
- learning autonomous
- aspects lifelong
- curriculum transfer learning
- memory consolidation

## Evolution Map

What appears to evolve:
- memory or knowledge store
- model or policy behavior
- reward model, verifier, or evaluator
- tools, APIs, or executable actions
- curriculum, tasks, or training data
- world model or environment representation

Feedback or optimization signal:
- retrieval/memory signal
- human or demonstration signal
- environment feedback
- self-play or population signal
- verbal/self-reflection feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `2. Definitions and Foundations` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: survey or roadmap.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Introduction
- Conclusion

## Study Notes

- Problem framing: understand why `Continual Lifelong Learning with Neural Networks: A Review` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes memory or knowledge store, model or policy behavior, and reward model, verifier, or evaluator.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
