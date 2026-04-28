# Self-Refine: Iterative Refinement with Self-Feedback

Source label: Self-Refine: Iterative Refinement with Self-Feedback
Survey section: 3. What to Evolve? > 3.1 Models
Source URL: https://arxiv.org/abs/2303.17651.pdf
Local PDF: `pdfs/018-self-refine-iterative-refinement-with-self-feedback.pdf`
Authors: Madaan, Aman, Tandon, Niket, Gupta, Prakhar, Hallinan, Skyler, Gao, Luyu, Wiegreffe, Sarah, Alon, Uri, Dziri, Nouha, Prabhumoye, Shrimai, Yang, Yiming, Gupta, Shashank, Majumder, Bodhisattwa Prasad et al.

## Summary

This source is best read as a research method or empirical study about Iterative Refinement with Self-Feedback. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.1 Models`, so its role is to support the survey thread around Self-evolution and self-improvement, Reward, feedback, and verification, and Prompt and instruction optimization.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, model or policy behavior, and world model or environment representation, and the main improvement signal is verbal/self-reflection feedback, human or demonstration signal, and reward or preference signal.

Core contribution cues from the PDF text:
- elf efine
- feedback refinement
- iterative refinement
- initial output
- iterative self-refinement

## Organized Topics

Survey taxonomy tags:
- Self-evolving agents

Detected reading topics:
- Self-evolution and self-improvement
- Reward, feedback, and verification
- Prompt and instruction optimization
- Software/code agents
- Benchmarks and evaluation
- Agent architecture and planning
- Tool use and action execution
- Curriculum and data generation

Key terms to track:
- elf efine
- feedback refinement
- iterative refinement
- initial output
- iterative self-refinement
- initial generation
- refinement self-feedback
- iterative feedback
- provides feedback
- feedback output
- get feedback
- additional training

## Evolution Map

What appears to evolve:
- prompt or instruction set
- model or policy behavior
- world model or environment representation
- tools, APIs, or executable actions
- reward model, verifier, or evaluator

Feedback or optimization signal:
- verbal/self-reflection feedback
- human or demonstration signal
- reward or preference signal
- environment feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.1 Models` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- MATH

Section outline from the PDF:
- Abstract
- Introduction
- Evaluation
- Results
- Related work
- Conclusion
- Method
- Experiments

## Study Notes

- Problem framing: understand why `Self-Refine: Iterative Refinement with Self-Feedback` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, model or policy behavior, and world model or environment representation.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
