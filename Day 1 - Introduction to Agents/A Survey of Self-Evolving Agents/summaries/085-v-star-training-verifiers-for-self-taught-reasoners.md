# V-STaR: Training Verifiers for Self-Taught Reasoners

Source label: V-STaR: Training Verifiers for Self-Taught Reasoners
Survey section: 5. How to Evolve? > 5.2 Imitation and Demonstration Learning
Source URL: https://arxiv.org/abs/2402.06457.pdf
Local PDF: `pdfs/085-v-star-training-verifiers-for-self-taught-reasoners.pdf`
Authors: Hosseini, Arian, Yuan, Xingdi, Malkin, Nikolay, Courville, Aaron, Sordoni, Alessandro, Agarwal, Rishabh

## Summary

This source is best read as a research method or empirical study about Training Verifiers for Self-Taught Reasoners. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.2 Imitation and Demonstration Learning`, so its role is to support the survey thread around Reward, feedback, and verification, Self-evolution and self-improvement, and Software/code agents.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is reward model, verifier, or evaluator, model or policy behavior, and tools, APIs, or executable actions, and the main improvement signal is reward or preference signal, human or demonstration signal, and tool or code execution signal.

Core contribution cues from the PDF text:
- incorrect solutions
- correct incorrect
- code generation
- training verifiers
- self-taught reasoners

## Organized Topics

Survey taxonomy tags:
- Reasoning

Detected reading topics:
- Reward, feedback, and verification
- Self-evolution and self-improvement
- Software/code agents
- Curriculum and data generation
- Benchmarks and evaluation
- Agent architecture and planning
- Workflow and orchestration
- Prompt and instruction optimization

Key terms to track:
- incorrect solutions
- correct incorrect
- code generation
- training verifiers
- self-taught reasoners
- math reasoning
- solutions generated
- orrect enerated
- improve reasoning
- generated during
- candidate solutions
- generator verifier

## Evolution Map

What appears to evolve:
- reward model, verifier, or evaluator
- model or policy behavior
- tools, APIs, or executable actions
- prompt or instruction set
- curriculum, tasks, or training data

Feedback or optimization signal:
- reward or preference signal
- human or demonstration signal
- tool or code execution signal
- verbal/self-reflection feedback
- environment feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.2 Imitation and Demonstration Learning` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- HumanEval
- MBPP
- GSM8K
- MATH

Section outline from the PDF:
- Abstract
- Introduction
- 2 This subset includes a total 150 problems of Level 1 difficulty in MATH with question types of
- Related work
- Conclusion

## Study Notes

- Problem framing: understand why `V-STaR: Training Verifiers for Self-Taught Reasoners` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes reward model, verifier, or evaluator, model or policy behavior, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
