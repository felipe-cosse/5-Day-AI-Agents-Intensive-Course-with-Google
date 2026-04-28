# Self-ensemble: Mitigating Confidence Mis-calibration for Large Language Models

Source label: Self-ensemble: Mitigating Confidence Distortion for Large Language Models
Survey section: 5. How to Evolve? > 5.1 Reward-based Self-Evolution
Source URL: https://arxiv.org/abs/2506.01951.pdf
Local PDF: `pdfs/071-self-ensemble-mitigating-confidence-distortion-for-large-language-models.pdf`
Authors: Xu, Zicheng, Wang, Guanchu, Zheng, Guangyao, Chuang, Yu-Neng, Szalay, Alexander, Hu, Xia, Braverman, Vladimir

## Summary

This source is best read as a research method or empirical study about Mitigating Confidence Mis-calibration for Large Language Models. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.1 Reward-based Self-Evolution`, so its role is to support the survey thread around Software/code agents, Benchmarks and evaluation, and Curriculum and data generation.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, reward model, verifier, or evaluator, and prompt or instruction set, and the main improvement signal is human or demonstration signal, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- confidence mis-calibration
- confidence miscalibration
- mis-calibration problem
- demonstrate self-ensemble
- self-ensemble comprehensively

## Organized Topics

Survey taxonomy tags:
- Reward/self-training
- Self-evolution

Detected reading topics:
- Software/code agents
- Benchmarks and evaluation
- Curriculum and data generation
- Workflow and orchestration
- Agent architecture and planning
- Self-evolution and self-improvement
- Tool use and action execution
- Self-play and evolutionary search

Key terms to track:
- confidence mis-calibration
- confidence miscalibration
- mis-calibration problem
- demonstrate self-ensemble
- self-ensemble comprehensively
- self-ensemble self-ensemble
- answer choices
- self-ensemble mitigating
- mitigating confidence
- mis-calibration language
- although language
- language perform

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- reward model, verifier, or evaluator
- prompt or instruction set

Feedback or optimization signal:
- human or demonstration signal
- verbal/self-reflection feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.1 Reward-based Self-Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- MMLU

Section outline from the PDF:
- Abstract
- Introduction
- Method
- Related Work
- Conclusion
- Evaluation

## Study Notes

- Problem framing: understand why `Self-ensemble: Mitigating Confidence Mis-calibration for Large Language Models` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, reward model, verifier, or evaluator, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
