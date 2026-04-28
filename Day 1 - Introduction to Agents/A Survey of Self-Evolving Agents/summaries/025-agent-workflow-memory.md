# Agent Workflow Memory

Source label: Agent Workflow Memory
Survey section: 3. What to Evolve? > 3.2.1 Memory Evolution
Source URL: https://arxiv.org/abs/2409.07429
Local PDF: `pdfs/025-agent-workflow-memory.pdf`
Authors: Wang, Zora Zhiruo, Mao, Jiayuan, Fried, Daniel, Neubig, Graham

## Summary

This source is best read as an agent framework or system about Agent Workflow Memory. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.2.1 Memory Evolution`, so its role is to support the survey thread around Workflow and orchestration, Embodied, web, and mobile agents, and Agent architecture and planning.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is workflow or agent graph, memory or knowledge store, and prompt or instruction set, and the main improvement signal is retrieval/memory signal, environment feedback, and human or demonstration signal.

Core contribution cues from the PDF text:
- workflows agent
- agent memory
- agent workflow
- workflow memory
- memory awm

## Organized Topics

Survey taxonomy tags:
- Memory
- Agent workflows
- Agents

Detected reading topics:
- Workflow and orchestration
- Embodied, web, and mobile agents
- Agent architecture and planning
- Tool use and action execution
- Memory evolution
- Prompt and instruction optimization
- Benchmarks and evaluation
- Self-evolution and self-improvement

Key terms to track:
- workflows agent
- agent memory
- agent workflow
- workflow memory
- memory awm
- web navigation
- reusable workflows
- process agent
- agent guide
- agent orkflow
- workflow representation
- agent observation

## Evolution Map

What appears to evolve:
- workflow or agent graph
- memory or knowledge store
- prompt or instruction set
- tools, APIs, or executable actions
- world model or environment representation
- model or policy behavior

Feedback or optimization signal:
- retrieval/memory signal
- environment feedback
- human or demonstration signal
- reward or preference signal
- tool or code execution signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.2.1 Memory Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- WebArena

Section outline from the PDF:
- Method
- results

## Study Notes

- Problem framing: understand why `Agent Workflow Memory` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes workflow or agent graph, memory or knowledge store, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
