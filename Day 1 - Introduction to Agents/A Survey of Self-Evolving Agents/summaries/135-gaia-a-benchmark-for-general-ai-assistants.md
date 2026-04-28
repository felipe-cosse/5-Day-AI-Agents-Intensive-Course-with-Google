# GAIA: a benchmark for General AI Assistants

Source label: GAIA: a benchmark for General AI Assistants
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/abs/2311.12983.pdf
Local PDF: `pdfs/135-gaia-a-benchmark-for-general-ai-assistants.pdf`
Authors: Mialon, Grégoire, Fourrier, Clémentine, Swift, Craig, Wolf, Thomas, LeCun, Yann, Scialom, Thomas

## Summary

This source is best read as a benchmark/evaluation resource about a benchmark for General AI Assistants. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Benchmarks and evaluation, Software/code agents, and Tool use and action execution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, prompt or instruction set, and model or policy behavior, and the main improvement signal is human or demonstration signal, reward or preference signal, and environment feedback.

Core contribution cues from the PDF text:
- gaia general
- general assistants
- gaia questions
- difficult humans
- tool-use proficiency gaia

## Organized Topics

Survey taxonomy tags:
- Agents
- Evaluation benchmark
- Self-evolution

Detected reading topics:
- Benchmarks and evaluation
- Software/code agents
- Tool use and action execution
- Agent architecture and planning
- Embodied, web, and mobile agents
- Safety, trust, and privacy
- Scientific and domain agents
- Curriculum and data generation

Key terms to track:
- gaia general
- general assistants
- gaia questions
- difficult humans
- tool-use proficiency gaia
- abilities reasoning
- reasoning trace
- conceptually simple
- assistants solved
- research gaia
- gaia real-world
- chemistry gaia

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- prompt or instruction set
- model or policy behavior
- world model or environment representation

Feedback or optimization signal:
- human or demonstration signal
- reward or preference signal
- environment feedback
- tool or code execution signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- GAIA
- MMLU
- GSM8K
- AgentBench
- MATH
- API-Bank

Section outline from the PDF:
- Introduction
- Related work
- Evaluation
- Discussion
- Limitations

## Study Notes

- Problem framing: understand why `GAIA: a benchmark for General AI Assistants` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, prompt or instruction set, and model or policy behavior.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
