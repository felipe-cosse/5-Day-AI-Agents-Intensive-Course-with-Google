# ScienceAgentBench: Toward Rigorous Assessment of Language Agents for Data-Driven Scientific Discovery

Source label: ScienceAgentBench: Toward Rigorous Assessment of Language Agents for Data-Driven Scientific Discovery
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/abs/2410.05080
Local PDF: `pdfs/120-scienceagentbench-toward-rigorous-assessment-of-language-agents-for-data-driven-scie.pdf`
Authors: Chen, Ziru, Chen, Shijie, Ning, Yuting, Zhang, Qianheng, Wang, Boshi, Yu, Botao, Li, Yifei, Liao, Zeyi, Wei, Chen, Lu, Zitong, Dey, Vishal, Xue, Mingyi et al.

## Summary

This source is best read as a benchmark/evaluation resource about Toward Rigorous Assessment of Language Agents for Data-Driven Scientific Discovery. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Benchmarks and evaluation, Agent architecture and planning, and Software/code agents.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is workflow or agent graph, prompt or instruction set, and tools, APIs, or executable actions, and the main improvement signal is human or demonstration signal, tool or code execution signal, and reward or preference signal.

Core contribution cues from the PDF text:
- language agents
- data-driven discovery
- agents data-driven
- scientific discovery
- subject matter

## Organized Topics

Survey taxonomy tags:
- Agents
- Self-evolution

Detected reading topics:
- Benchmarks and evaluation
- Agent architecture and planning
- Software/code agents
- Scientific and domain agents
- Curriculum and data generation
- Workflow and orchestration
- Prompt and instruction optimization
- Tool use and action execution

Key terms to track:
- language agents
- data-driven discovery
- agents data-driven
- scientific discovery
- subject matter
- matter experts
- agents riven
- github scienceagentbench
- agents automate
- end scienceagentbench
- scienceagentbench evaluating
- ssessment anguage agents

## Evolution Map

What appears to evolve:
- workflow or agent graph
- prompt or instruction set
- tools, APIs, or executable actions
- model or policy behavior

Feedback or optimization signal:
- human or demonstration signal
- tool or code execution signal
- reward or preference signal
- environment feedback
- verbal/self-reflection feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- ScienceAgentBench

Section outline from the PDF:
- 27 Publications
- 31 Publications
- 44 Publications

## Study Notes

- Problem framing: understand why `ScienceAgentBench: Toward Rigorous Assessment of Language Agents for Data-Driven Scientific Discovery` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes workflow or agent graph, prompt or instruction set, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
