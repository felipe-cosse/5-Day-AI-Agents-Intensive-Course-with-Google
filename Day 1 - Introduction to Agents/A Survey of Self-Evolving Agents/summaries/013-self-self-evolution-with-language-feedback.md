# SELF: Self-Evolution with Language Feedback

Source label: SELF: Self-Evolution with Language Feedback
Survey section: 3. What to Evolve? > 3.1 Models
Source URL: https://arxiv.org/abs/2310.00533.pdf
Local PDF: `pdfs/013-self-self-evolution-with-language-feedback.pdf`
Authors: Lu, Jianqiao, Zhong, Wanjun, Huang, Wenyong, Wang, Yufei, Zhu, Qi, Mi, Fei, Wang, Baojun, Wang, Weichao, Zeng, Xingshan, Shang, Lifeng, Jiang, Xin, Liu, Qun

## Summary

This source is best read as a research method or empirical study about Self-Evolution with Language Feedback. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.1 Models`, so its role is to support the survey thread around Self-evolution and self-improvement, Reward, feedback, and verification, and Workflow and orchestration.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, reward model, verifier, or evaluator, and prompt or instruction set, and the main improvement signal is verbal/self-reflection feedback, reward or preference signal, and human or demonstration signal.

Core contribution cues from the PDF text:
- language feedback
- self-evolution language
- self-evolution training
- autonomous evolution
- preprint progress

## Organized Topics

Survey taxonomy tags:
- Self-evolution

Detected reading topics:
- Self-evolution and self-improvement
- Reward, feedback, and verification
- Workflow and orchestration
- Benchmarks and evaluation
- Prompt and instruction optimization
- Curriculum and data generation
- Embodied, web, and mobile agents
- Software/code agents

Key terms to track:
- language feedback
- self-evolution language
- self-evolution training
- autonomous evolution
- preprint progress
- self-driven learning
- learning process
- meta-skill learning
- response quality
- mathematical general
- human intervention
- not only

## Evolution Map

What appears to evolve:
- model or policy behavior
- reward model, verifier, or evaluator
- prompt or instruction set
- curriculum, tasks, or training data

Feedback or optimization signal:
- verbal/self-reflection feedback
- reward or preference signal
- human or demonstration signal
- self-play or population signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.1 Models` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- GSM8K
- MATH

Section outline from the PDF:
- Method

## Study Notes

- Problem framing: understand why `SELF: Self-Evolution with Language Feedback` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, reward model, verifier, or evaluator, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
