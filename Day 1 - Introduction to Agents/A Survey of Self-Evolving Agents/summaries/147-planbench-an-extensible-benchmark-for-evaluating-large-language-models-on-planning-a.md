# PlanBench: An Extensible Benchmark for Evaluating Large Language Models on Planning and Reasoning about Change

Source label: PlanBench: An Extensible Benchmark for Evaluating Large Language Models on Planning and Reasoning about Change
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/abs/2206.10498.pdf
Local PDF: `pdfs/147-planbench-an-extensible-benchmark-for-evaluating-large-language-models-on-planning-a.pdf`
Authors: Valmeekam, Karthik, Marquez, Matthew, Olmo, Alberto, Sreedharan, Sarath, Kambhampati, Subbarao

## Summary

This source is best read as a benchmark/evaluation resource about An Extensible Benchmark for Evaluating Large Language Models on Planning and Reasoning about Change. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Agent architecture and planning, Tool use and action execution, and Benchmarks and evaluation.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is world model or environment representation, prompt or instruction set, and tools, APIs, or executable actions, and the main improvement signal is environment feedback, tool or code execution signal, and human or demonstration signal.

Core contribution cues from the PDF text:
- planning reasoning
- reasoning about
- planning capabilities
- reasoning capabilities
- planbench extensible

## Organized Topics

Survey taxonomy tags:
- Agents
- Reasoning
- Evaluation benchmark
- Self-evolution

Detected reading topics:
- Agent architecture and planning
- Tool use and action execution
- Benchmarks and evaluation
- Prompt and instruction optimization
- Reward, feedback, and verification
- Curriculum and data generation
- Software/code agents
- Self-play and evolutionary search

Key terms to track:
- planning reasoning
- reasoning about
- planning capabilities
- reasoning capabilities
- planbench extensible
- about actions
- about change
- automated planning
- actions change
- state university
- evaluating planning
- capabilities language

## Evolution Map

What appears to evolve:
- world model or environment representation
- prompt or instruction set
- tools, APIs, or executable actions
- reward model, verifier, or evaluator
- model or policy behavior
- curriculum, tasks, or training data

Feedback or optimization signal:
- environment feedback
- tool or code execution signal
- human or demonstration signal
- verbal/self-reflection feedback
- reward or preference signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- GSM8K

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- 4 Assessment Architecture
- 9 Acknowledgements

## Study Notes

- Problem framing: understand why `PlanBench: An Extensible Benchmark for Evaluating Large Language Models on Planning and Reasoning about Change` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes world model or environment representation, prompt or instruction set, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
