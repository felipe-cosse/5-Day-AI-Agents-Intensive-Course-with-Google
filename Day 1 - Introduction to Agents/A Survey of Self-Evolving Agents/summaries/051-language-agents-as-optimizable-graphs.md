# Language Agents as Optimizable Graphs

Source label: Language Agents as Optimizable Graphs
Survey section: 3. What to Evolve? > 3.4 Architecture
Source URL: https://arxiv.org/abs/2402.16823.pdf
Local PDF: `pdfs/051-language-agents-as-optimizable-graphs.pdf`
Authors: Zhuge, Mingchen, Wang, Wenyi, Kirsch, Louis, Faccio, Francesco, Khizbullin, Dmitrii, Schmidhuber, Jürgen

## Summary

This source is best read as an agent framework or system about Language Agents as Optimizable Graphs. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.4 Architecture`, so its role is to support the survey thread around Workflow and orchestration, Agent architecture and planning, and Prompt and instruction optimization.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is workflow or agent graph, prompt or instruction set, and tools, APIs, or executable actions, and the main improvement signal is tool or code execution signal, human or demonstration signal, and self-play or population signal.

Core contribution cues from the PDF text:
- language agents
- agents optimizable
- optimizable graphs
- various agents
- composite graph

## Organized Topics

Survey taxonomy tags:
- Agents

Detected reading topics:
- Workflow and orchestration
- Agent architecture and planning
- Prompt and instruction optimization
- Self-evolution and self-improvement
- Tool use and action execution
- Software/code agents
- Multi-agent collaboration
- Self-play and evolutionary search

Key terms to track:
- language agents
- agents optimizable
- optimizable graphs
- various agents
- composite graph
- natural language
- computational graphs
- agent graph
- single agents
- agents exploiting
- agents unfortunately
- workflow agents

## Evolution Map

What appears to evolve:
- workflow or agent graph
- prompt or instruction set
- tools, APIs, or executable actions
- curriculum, tasks, or training data
- model or policy behavior

Feedback or optimization signal:
- tool or code execution signal
- human or demonstration signal
- self-play or population signal
- reward or preference signal
- verbal/self-reflection feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.4 Architecture` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- HumanEval
- GAIA
- MMLU

Section outline from the PDF:
- Abstract
- 0.125 Parameter-Valued
- Method
- Methods

## Study Notes

- Problem framing: understand why `Language Agents as Optimizable Graphs` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes workflow or agent graph, prompt or instruction set, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
