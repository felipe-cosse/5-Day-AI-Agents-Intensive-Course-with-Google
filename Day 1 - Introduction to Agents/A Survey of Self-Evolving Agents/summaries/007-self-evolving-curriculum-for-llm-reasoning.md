# Self-Evolving Curriculum for LLM Reasoning

Source label: Self-Evolving Curriculum for LLM Reasoning
Survey section: 2. Definitions and Foundations
Source URL: https://arxiv.org/abs/2505.14970
Local PDF: `pdfs/007-self-evolving-curriculum-for-llm-reasoning.pdf`
Authors: Chen, Xiaoyin, Lu, Jiarui, Kim, Minsu, Zhang, Dinghuai, Tang, Jian, Piché, Alexandre, Gontier, Nicolas, Bengio, Yoshua, Kamalloo, Ehsan

## Summary

This source is best read as a research method or empirical study about Self-Evolving Curriculum for LLM Reasoning. In the Self-Evolving Agents survey it sits under `2. Definitions and Foundations`, so its role is to support the survey thread around Curriculum and data generation, Agent architecture and planning, and Reward, feedback, and verification.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, curriculum, tasks, or training data, and reward model, verifier, or evaluator, and the main improvement signal is reward or preference signal, human or demonstration signal, and environment feedback.

Core contribution cues from the PDF text:
- curriculum policy
- curriculum sec
- curriculum learning
- random curriculum
- self-evolving curriculum

## Organized Topics

Survey taxonomy tags:
- Reasoning
- Curriculum learning
- Self-evolution

Detected reading topics:
- Curriculum and data generation
- Agent architecture and planning
- Reward, feedback, and verification
- Benchmarks and evaluation
- Self-evolution and self-improvement
- Workflow and orchestration
- Self-play and evolutionary search
- Software/code agents

Key terms to track:
- curriculum policy
- curriculum sec
- curriculum learning
- random curriculum
- self-evolving curriculum
- training curriculum
- step curriculum
- automatic curriculum
- reasoning domains
- reasoning capabilities
- reverse curriculum
- learns curriculum

## Evolution Map

What appears to evolve:
- model or policy behavior
- curriculum, tasks, or training data
- reward model, verifier, or evaluator
- tools, APIs, or executable actions
- prompt or instruction set
- world model or environment representation

Feedback or optimization signal:
- reward or preference signal
- human or demonstration signal
- environment feedback
- tool or code execution signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `2. Definitions and Foundations` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- MATH

Section outline from the PDF:
- 1 PTj b
- Method

## Study Notes

- Problem framing: understand why `Self-Evolving Curriculum for LLM Reasoning` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, curriculum, tasks, or training data, and reward model, verifier, or evaluator.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
