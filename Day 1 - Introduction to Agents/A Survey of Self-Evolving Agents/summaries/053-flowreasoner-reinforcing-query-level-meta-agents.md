# FlowReasoner: Reinforcing Query-Level Meta-Agents

Source label: FlowReasoner: Reinforcing Query-Level Meta-Agents
Survey section: 3. What to Evolve? > 3.4 Architecture
Source URL: https://arxiv.org/abs/2504.15257.pdf
Local PDF: `pdfs/053-flowreasoner-reinforcing-query-level-meta-agents.pdf`
Authors: Gao, Hongcheng, Liu, Yue, He, Yufei, Dou, Longxu, Du, Chao, Deng, Zhijie, Hooi, Bryan, Lin, Min, Pang, Tianyu

## Summary

This source is best read as an agent framework or system about Reinforcing Query-Level Meta-Agents. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.4 Architecture`, so its role is to support the survey thread around Agent architecture and planning, Multi-agent collaboration, and Workflow and orchestration.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is workflow or agent graph, tools, APIs, or executable actions, and model or policy behavior, and the main improvement signal is reward or preference signal, verbal/self-reflection feedback, and tool or code execution signal.

Core contribution cues from the PDF text:
- query-level meta-agent
- low easoner
- user query
- query-level multi-agent
- task-level meta-agents

## Organized Topics

Survey taxonomy tags:
- Agents
- Reasoning

Detected reading topics:
- Agent architecture and planning
- Multi-agent collaboration
- Workflow and orchestration
- Reward, feedback, and verification
- Self-play and evolutionary search
- Tool use and action execution
- Software/code agents
- Prompt and instruction optimization

Key terms to track:
- query-level meta-agent
- low easoner
- user query
- query-level multi-agent
- task-level meta-agents
- execution feedback
- query-specific multi-agent
- external execution
- multi-agent user
- design query-level
- multi-purpose reward
- task-specific multi-agent

## Evolution Map

What appears to evolve:
- workflow or agent graph
- tools, APIs, or executable actions
- model or policy behavior
- reward model, verifier, or evaluator
- prompt or instruction set
- memory or knowledge store

Feedback or optimization signal:
- reward or preference signal
- verbal/self-reflection feedback
- tool or code execution signal
- human or demonstration signal
- retrieval/memory signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.4 Architecture` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- MATH

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- 1 Xn
- Experiments
- Method
- Conclusion

## Study Notes

- Problem framing: understand why `FlowReasoner: Reinforcing Query-Level Meta-Agents` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes workflow or agent graph, tools, APIs, or executable actions, and model or policy behavior.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
