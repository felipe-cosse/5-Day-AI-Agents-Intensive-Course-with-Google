# First SFT, Second RL, Third UPT: Continual Improving Multi-Modal LLM Reasoning via Unsupervised Post-Training

Source label: Unsupervised Post-Training for Multi-Modal LLM Reasoning via GRPO
Survey section: 5. How to Evolve? > 5.1 Reward-based Self-Evolution
Source URL: https://arxiv.org/abs/2505.22453.pdf
Local PDF: `pdfs/074-unsupervised-post-training-for-multi-modal-llm-reasoning-via-grpo.pdf`
Authors: Wei, Lai, Li, Yuting, Wang, Chen, Wang, Yue, Kong, Linghe, Huang, Weiran, Sun, Lichao

## Summary

This source is best read as a research method or empirical study about First SFT, Second RL, Third UPT: Continual Improving Multi-Modal LLM Reasoning via Unsupervised Post-Training. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.1 Reward-based Self-Evolution`, so its role is to support the survey thread around Self-evolution and self-improvement, Reward, feedback, and verification, and Agent architecture and planning.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, reward model, verifier, or evaluator, and curriculum, tasks, or training data, and the main improvement signal is reward or preference signal, human or demonstration signal, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- unsupervised post-training
- multi-modal reasoning
- majority voting
- improving multi-modal
- third stage

## Organized Topics

Survey taxonomy tags:
- Reasoning
- Reward/self-training
- Self-evolution

Detected reading topics:
- Self-evolution and self-improvement
- Reward, feedback, and verification
- Agent architecture and planning
- Curriculum and data generation
- Software/code agents
- Workflow and orchestration
- Benchmarks and evaluation
- Prompt and instruction optimization

Key terms to track:
- unsupervised post-training
- multi-modal reasoning
- majority voting
- improving multi-modal
- third stage
- enabling continual
- continual self-improvement
- unsupervised training
- reinforcement learning
- external supervision
- multi-modal language
- post-training stage

## Evolution Map

What appears to evolve:
- model or policy behavior
- reward model, verifier, or evaluator
- curriculum, tasks, or training data
- workflow or agent graph
- prompt or instruction set
- tools, APIs, or executable actions

Feedback or optimization signal:
- reward or preference signal
- human or demonstration signal
- verbal/self-reflection feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.1 Reward-based Self-Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- MATH

Section outline from the PDF:
- Abstract
- Introduction
- 1 X 1 X
- Experiments
- Conclusion

## Study Notes

- Problem framing: understand why `First SFT, Second RL, Third UPT: Continual Improving Multi-Modal LLM Reasoning via Unsupervised Post-Training` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, reward model, verifier, or evaluator, and curriculum, tasks, or training data.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
