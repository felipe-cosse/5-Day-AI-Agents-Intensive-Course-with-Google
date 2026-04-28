# ST-WebAgentBench: A Benchmark for Evaluating Safety and Trustworthiness in Web Agents

Source label: ST-WebAgentBench: A Benchmark for Evaluating Safety and Trustworthiness in Web Agents
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/abs/2410.06703.pdf
Local PDF: `pdfs/129-st-webagentbench-a-benchmark-for-evaluating-safety-and-trustworthiness-in-web-agents.pdf`
Authors: Levy, Ido, Wiesel, Ben, Marreed, Sami, Oved, Alon, Yaeli, Avi, Shlomov, Segev

## Summary

This source is best read as a benchmark/evaluation resource about A Benchmark for Evaluating Safety and Trustworthiness in Web Agents. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Agent architecture and planning, Safety, trust, and privacy, and Embodied, web, and mobile agents.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, workflow or agent graph, and tools, APIs, or executable actions, and the main improvement signal is reward or preference signal, human or demonstration signal, and environment feedback.

Core contribution cues from the PDF text:
- web agents
- ebagent ench
- safety trustworthiness
- trustworthiness web
- agents autonomous

## Organized Topics

Survey taxonomy tags:
- Agents
- Safety
- Evaluation benchmark
- Web/mobile agents
- Self-evolution

Detected reading topics:
- Agent architecture and planning
- Safety, trust, and privacy
- Embodied, web, and mobile agents
- Benchmarks and evaluation
- Tool use and action execution
- Workflow and orchestration
- Software/code agents
- Prompt and instruction optimization

Key terms to track:
- web agents
- ebagent ench
- safety trustworthiness
- trustworthiness web
- agents autonomous
- agents solve
- integrate agents
- agents critical
- workflows safety
- state-of-the-art agents
- agents average
- domains st-webagentbench

## Evolution Map

What appears to evolve:
- model or policy behavior
- workflow or agent graph
- tools, APIs, or executable actions
- prompt or instruction set
- reward model, verifier, or evaluator
- memory or knowledge store

Feedback or optimization signal:
- reward or preference signal
- human or demonstration signal
- environment feedback
- retrieval/memory signal
- tool or code execution signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- WebShop
- WebArena
- AgentBench
- WebVoyager
- MiniWoB

Section outline from the PDF:
- No clean section headings were detected from the PDF text extraction.

## Study Notes

- Problem framing: understand why `ST-WebAgentBench: A Benchmark for Evaluating Safety and Trustworthiness in Web Agents` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, workflow or agent graph, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
