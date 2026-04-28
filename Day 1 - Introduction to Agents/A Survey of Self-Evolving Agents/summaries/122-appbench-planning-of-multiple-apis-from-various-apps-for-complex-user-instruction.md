# AppBench: Planning of Multiple APIs from Various APPs for Complex User Instruction

Source label: AppBench: Planning of Multiple APIs from Various APPs for Complex User Instruction
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://aclanthology.org/2024.emnlp-main.856.pdf
Local PDF: `pdfs/122-appbench-planning-of-multiple-apis-from-various-apps-for-complex-user-instruction.pdf`

## Summary

This source is best read as a benchmark/evaluation resource about Planning of Multiple APIs from Various APPs for Complex User Instruction. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Tool use and action execution, Prompt and instruction optimization, and Benchmarks and evaluation.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, prompt or instruction set, and workflow or agent graph, and the main improvement signal is tool or code execution signal, human or demonstration signal, and environment feedback.

Core contribution cues from the PDF text:
- multiple apis
- user instruction
- complex user
- different apps
- apis various

## Organized Topics

Survey taxonomy tags:
- Agents
- Self-evolution

Detected reading topics:
- Tool use and action execution
- Prompt and instruction optimization
- Benchmarks and evaluation
- Agent architecture and planning
- Workflow and orchestration
- Self-play and evolutionary search
- Embodied, web, and mobile agents
- Curriculum and data generation

Key terms to track:
- multiple apis
- user instruction
- complex user
- different apps
- apis various
- various sources
- various apps
- apis limited
- complex dependency
- different apis
- utilize multiple
- instructions appbench

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- prompt or instruction set
- workflow or agent graph
- world model or environment representation

Feedback or optimization signal:
- tool or code execution signal
- human or demonstration signal
- environment feedback
- reward or preference signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- WebShop
- ToolBench
- API-Bank

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- 3.1 Task Definition
- 3.3 Data Collection
- 3.4 Data Statistic
- Experiments
- 4.1 Setup
- 5.1 The Effects of Dependency Structures
- 5.3 Error Analysis
- Conclusion
- Limitations

## Study Notes

- Problem framing: understand why `AppBench: Planning of Multiple APIs from Various APPs for Complex User Instruction` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, prompt or instruction set, and workflow or agent graph.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
