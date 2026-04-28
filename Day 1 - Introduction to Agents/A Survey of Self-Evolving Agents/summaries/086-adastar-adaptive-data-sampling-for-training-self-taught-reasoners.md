# AdaSTaR: Adaptive Data Sampling for Training Self-Taught Reasoners

Source label: AdaSTaR: Adaptive Data Sampling for Training Self-Taught Reasoners
Survey section: 5. How to Evolve? > 5.2 Imitation and Demonstration Learning
Source URL: https://arxiv.org/abs/2505.16322.pdf
Local PDF: `pdfs/086-adastar-adaptive-data-sampling-for-training-self-taught-reasoners.pdf`
Authors: Koh, Woosung, Oh, Wonbeen, Jang, Jaein, Lee, MinHyung, Kim, Hyeongjin, Kim, Ah Yeon, Kim, Joonkee, Lee, Junghyun, Kim, Taehyeon, Yun, Se-Young

## Summary

This source is best read as a research method or empirical study about Adaptive Data Sampling for Training Self-Taught Reasoners. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.2 Imitation and Demonstration Learning`, so its role is to support the survey thread around Curriculum and data generation, Self-evolution and self-improvement, and Reward, feedback, and verification.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is curriculum, tasks, or training data, model or policy behavior, and reward model, verifier, or evaluator, and the main improvement signal is environment feedback, reward or preference signal, and human or demonstration signal.

Core contribution cues from the PDF text:
- adaptive sampling
- sampling curriculum
- self-taught reasoners
- reasoners star
- part training

## Organized Topics

Survey taxonomy tags:
- Reasoning

Detected reading topics:
- Curriculum and data generation
- Self-evolution and self-improvement
- Reward, feedback, and verification
- Benchmarks and evaluation
- Agent architecture and planning
- Software/code agents
- Workflow and orchestration
- Prompt and instruction optimization

Key terms to track:
- adaptive sampling
- sampling curriculum
- self-taught reasoners
- reasoners star
- part training
- training pipeline
- adaptive star
- star adastar
- adastar novel
- sampling diversity
- evolving six adastar
- test accuracy

## Evolution Map

What appears to evolve:
- curriculum, tasks, or training data
- model or policy behavior
- reward model, verifier, or evaluator
- workflow or agent graph
- tools, APIs, or executable actions
- prompt or instruction set

Feedback or optimization signal:
- environment feedback
- reward or preference signal
- human or demonstration signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.2 Imitation and Demonstration Learning` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- GSM8K

Section outline from the PDF:
- Abstract
- Introduction
- Method
- 0 ARC-C
- Experiments
- Evaluation
- Results

## Study Notes

- Problem framing: understand why `AdaSTaR: Adaptive Data Sampling for Training Self-Taught Reasoners` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes curriculum, tasks, or training data, model or policy behavior, and reward model, verifier, or evaluator.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
