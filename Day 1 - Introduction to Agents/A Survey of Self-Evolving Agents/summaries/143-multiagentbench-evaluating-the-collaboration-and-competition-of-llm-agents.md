# MultiAgentBench: Evaluating the Collaboration and Competition of LLM agents

Source label: MultiAgentBench: Evaluating the Collaboration and Competition of LLM agents
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/abs/2503.01935.pdf
Local PDF: `pdfs/143-multiagentbench-evaluating-the-collaboration-and-competition-of-llm-agents.pdf`
Authors: Zhu, Kunlun, Du, Hongyi, Hong, Zhaochen, Yang, Xiaocheng, Guo, Shuyi, Wang, Zhe, Wang, Zhenhailong, Qian, Cheng, Tang, Xiangru, Ji, Heng, You, Jiaxuan

## Summary

This source is best read as a benchmark/evaluation resource about Evaluating the Collaboration and Competition of LLM agents. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Agent architecture and planning, Multi-agent collaboration, and Benchmarks and evaluation.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is workflow or agent graph, tools, APIs, or executable actions, and prompt or instruction set, and the main improvement signal is environment feedback, retrieval/memory signal, and human or demonstration signal.

Core contribution cues from the PDF text:
- multi-agent coordination
- autonomous agents
- multiagentbench comprehensive
- collaboration competition
- coordination competition

## Organized Topics

Survey taxonomy tags:
- Agents
- Self-evolution

Detected reading topics:
- Agent architecture and planning
- Multi-agent collaboration
- Benchmarks and evaluation
- Tool use and action execution
- Workflow and orchestration
- Self-evolution and self-improvement
- Software/code agents
- Self-play and evolutionary search

Key terms to track:
- multi-agent coordination
- autonomous agents
- multiagentbench comprehensive
- collaboration competition
- coordination competition
- agent graph
- cognitive planning
- multiagentbench evaluating
- competition agents
- agents yet
- competition multiagentbench
- com multiagentbench

## Evolution Map

What appears to evolve:
- workflow or agent graph
- tools, APIs, or executable actions
- prompt or instruction set
- memory or knowledge store
- world model or environment representation

Feedback or optimization signal:
- environment feedback
- retrieval/memory signal
- human or demonstration signal
- reward or preference signal
- tool or code execution signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- HumanEval
- GAIA
- AgentBench
- ToolBench
- Minecraft
- MultiAgentBench

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- 3.1.1 Coordination Engine
- Discussion
- 3.3 Evaluation Metrics
- Conclusion
- Limitations

## Study Notes

- Problem framing: understand why `MultiAgentBench: Evaluating the Collaboration and Competition of LLM agents` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes workflow or agent graph, tools, APIs, or executable actions, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
