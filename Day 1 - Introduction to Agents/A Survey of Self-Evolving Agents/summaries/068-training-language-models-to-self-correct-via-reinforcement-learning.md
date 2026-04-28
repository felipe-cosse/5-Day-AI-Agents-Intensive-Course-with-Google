# Training Language Models to Self-Correct via Reinforcement Learning

Source label: Training Language Models to Self-Correct via Reinforcement Learning
Survey section: 5. How to Evolve? > 5.1 Reward-based Self-Evolution
Source URL: https://arxiv.org/abs/2409.12917.pdf
Local PDF: `pdfs/068-training-language-models-to-self-correct-via-reinforcement-learning.pdf`
Authors: Kumar, Aviral, Zhuang, Vincent, Agarwal, Rishabh, Su, Yi, Co-Reyes, John D, Singh, Avi, Baumli, Kate, Iqbal, Shariq, Bishop, Colton, Roelofs, Rebecca, Zhang, Lei M, McKinney, Kay et al.

## Summary

This source is best read as a research method or empirical study about Training Language Models to Self-Correct via Reinforcement Learning. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.1 Reward-based Self-Evolution`, so its role is to support the survey thread around Reward, feedback, and verification, Prompt and instruction optimization, and Software/code agents.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, prompt or instruction set, and reward model, verifier, or evaluator, and the main improvement signal is reward or preference signal, human or demonstration signal, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- reinforcement learning
- training language
- language self-correct
- self-correct reinforcement
- intrinsic self-correction

## Organized Topics

Survey taxonomy tags:
- Reward/self-training
- Reinforcement learning
- Self-evolution

Detected reading topics:
- Reward, feedback, and verification
- Prompt and instruction optimization
- Software/code agents
- Self-evolution and self-improvement
- Agent architecture and planning
- Tool use and action execution
- Curriculum and data generation
- Workflow and orchestration

Key terms to track:
- reinforcement learning
- training language
- language self-correct
- self-correct reinforcement
- intrinsic self-correction
- behavior collapse
- learning aviral
- learning score
- collapse learning
- final response
- external input
- language useful tool

## Evolution Map

What appears to evolve:
- model or policy behavior
- prompt or instruction set
- reward model, verifier, or evaluator
- tools, APIs, or executable actions
- world model or environment representation
- workflow or agent graph

Feedback or optimization signal:
- reward or preference signal
- human or demonstration signal
- verbal/self-reflection feedback
- environment feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.1 Reward-based Self-Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- HumanEval
- MATH

Section outline from the PDF:
- Method

## Study Notes

- Problem framing: understand why `Training Language Models to Self-Correct via Reinforcement Learning` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, prompt or instruction set, and reward model, verifier, or evaluator.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
