# AFlow: Automating Agentic Workflow Generation

Source label: AFlow: Automating Agentic Workflow Generation
Survey section: 3. What to Evolve? > 3.4 Architecture
Source URL: https://arxiv.org/abs/2410.10762.pdf
Local PDF: `pdfs/048-aflow-automating-agentic-workflow-generation.pdf`
Authors: Zhang, Jiayi, Xiang, Jinyu, Yu, Zhaoyang, Teng, Fengwei, Chen, Xionghui, Chen, Jiaqi, Zhuge, Mingchen, Cheng, Xin, Hong, Sirui, Wang, Jinlin, Zheng, Bingnan, Liu, Bang et al.

## Summary

This source is best read as an agent framework or system about Automating Agentic Workflow Generation. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.4 Architecture`, so its role is to support the survey thread around Workflow and orchestration, Prompt and instruction optimization, and Software/code agents.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is workflow or agent graph, tools, APIs, or executable actions, and prompt or instruction set, and the main improvement signal is human or demonstration signal, tool or code execution signal, and retrieval/memory signal.

Core contribution cues from the PDF text:
- agentic workflows
- workflow optimization
- automating agentic
- workflow generation
- agentic orkflow

## Organized Topics

Survey taxonomy tags:
- Agent workflows
- Agents

Detected reading topics:
- Workflow and orchestration
- Prompt and instruction optimization
- Software/code agents
- Agent architecture and planning
- Self-play and evolutionary search
- Tool use and action execution
- Benchmarks and evaluation
- Self-evolution and self-improvement

Key terms to track:
- agentic workflows
- workflow optimization
- automating agentic
- workflow generation
- agentic orkflow
- effective agentic
- agentic operations
- search space
- low automating
- automate generation
- published conference
- conference iclr

## Evolution Map

What appears to evolve:
- workflow or agent graph
- tools, APIs, or executable actions
- prompt or instruction set
- world model or environment representation
- model or policy behavior

Feedback or optimization signal:
- human or demonstration signal
- tool or code execution signal
- retrieval/memory signal
- verbal/self-reflection feedback
- environment feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.4 Architecture` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- HumanEval
- MBPP
- HotPotQA
- GSM8K
- MATH

Section outline from the PDF:
- Evaluation
- Method
- Methods

## Study Notes

- Problem framing: understand why `AFlow: Automating Agentic Workflow Generation` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes workflow or agent graph, tools, APIs, or executable actions, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
