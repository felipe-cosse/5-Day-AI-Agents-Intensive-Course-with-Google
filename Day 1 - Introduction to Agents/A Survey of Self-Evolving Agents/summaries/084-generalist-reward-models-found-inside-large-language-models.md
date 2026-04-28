# Generalist Reward Models: Found Inside Large Language Models

Source label: Generalist Reward Models: Found Inside Large Language Models
Survey section: 5. How to Evolve? > 5.1 Reward-based Self-Evolution
Source URL: https://arxiv.org/abs/2506.23235
Local PDF: `pdfs/084-generalist-reward-models-found-inside-large-language-models.pdf`
Authors: Li, Yi-Chen, Xu, Tian, Yu, Yang, Zhang, Xuqin, Chen, Xiong-Hui, Ling, Zhongxiang, Chao, Ningjing, Yuan, Lei, Zhou, Zhi-Hua

## Summary

This source is best read as a research method or empirical study about Found Inside Large Language Models. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.1 Reward-based Self-Evolution`, so its role is to support the survey thread around Reward, feedback, and verification, Prompt and instruction optimization, and Benchmarks and evaluation.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is reward model, verifier, or evaluator, model or policy behavior, and tools, APIs, or executable actions, and the main improvement signal is reward or preference signal, human or demonstration signal, and environment feedback.

Core contribution cues from the PDF text:
- generalist reward
- endogenous reward
- reinforcement learning
- reward function
- next-token prediction

## Organized Topics

Survey taxonomy tags:
- Reward/self-training
- Self-evolution

Detected reading topics:
- Reward, feedback, and verification
- Prompt and instruction optimization
- Benchmarks and evaluation
- Curriculum and data generation
- Tool use and action execution
- Agent architecture and planning
- Workflow and orchestration
- Safety, trust, and privacy

Key terms to track:
- generalist reward
- endogenous reward
- reinforcement learning
- reward function
- next-token prediction
- reward found
- reward trained
- reward not
- found inside
- inside language
- reward signal
- reward leads

## Evolution Map

What appears to evolve:
- reward model, verifier, or evaluator
- model or policy behavior
- tools, APIs, or executable actions
- world model or environment representation
- prompt or instruction set
- workflow or agent graph

Feedback or optimization signal:
- reward or preference signal
- human or demonstration signal
- environment feedback
- verbal/self-reflection feedback
- self-play or population signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.1 Reward-based Self-Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Introduction
- Experiments
- Related Work
- Discussion
- Conclusion

## Study Notes

- Problem framing: understand why `Generalist Reward Models: Found Inside Large Language Models` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes reward model, verifier, or evaluator, model or policy behavior, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
