# Recursive Introspection: Teaching Language Model Agents How to Self-Improve

Source label: Recursive Introspection: Teaching Language Model Agents How to Self-Improve
Survey section: 5. How to Evolve? > 5.2 Imitation and Demonstration Learning
Source URL: https://arxiv.org/abs/2407.18219.pdf
Local PDF: `pdfs/090-recursive-introspection-teaching-language-model-agents-how-to-self-improve.pdf`
Authors: Qu, Yuxiao, Zhang, Tianjun, Garg, Naman, Kumar, Aviral

## Summary

This source is best read as an agent framework or system about Teaching Language Model Agents How to Self-Improve. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.2 Imitation and Demonstration Learning`, so its role is to support the survey thread around Self-evolution and self-improvement, Prompt and instruction optimization, and Agent architecture and planning.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, model or policy behavior, and world model or environment representation, and the main improvement signal is environment feedback, verbal/self-reflection feedback, and reward or preference signal.

Core contribution cues from the PDF text:
- recursive introspection
- language agents
- agents self-improve
- introspection teaching
- teaching language

## Organized Topics

Survey taxonomy tags:
- Agents
- Self-improvement

Detected reading topics:
- Self-evolution and self-improvement
- Prompt and instruction optimization
- Agent architecture and planning
- Reward, feedback, and verification
- Tool use and action execution
- Software/code agents
- Curriculum and data generation
- Benchmarks and evaluation

Key terms to track:
- recursive introspection
- language agents
- agents self-improve
- introspection teaching
- teaching language
- rise recursive
- proprietary language
- language not
- introspection fine-tuning
- improving responses
- explicitly told
- online imitation

## Evolution Map

What appears to evolve:
- prompt or instruction set
- model or policy behavior
- world model or environment representation
- reward model, verifier, or evaluator
- tools, APIs, or executable actions
- curriculum, tasks, or training data

Feedback or optimization signal:
- environment feedback
- verbal/self-reflection feedback
- reward or preference signal
- human or demonstration signal
- tool or code execution signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.2 Imitation and Demonstration Learning` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- GSM8K
- MATH

Section outline from the PDF:
- 1 Carnegie Mellon University, 2 UC Berkeley, 3 MultiOn

## Study Notes

- Problem framing: understand why `Recursive Introspection: Teaching Language Model Agents How to Self-Improve` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, model or policy behavior, and world model or environment representation.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
