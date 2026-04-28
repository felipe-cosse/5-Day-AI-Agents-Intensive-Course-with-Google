# AutoFlow: Automated Workflow Generation for Large Language Model Agents

Source label: AutoFlow: Automated Workflow Generation for Large Language Model Agents
Survey section: 3. What to Evolve? > 3.4 Architecture
Source URL: https://arxiv.org/abs/2407.12821.pdf
Local PDF: `pdfs/050-autoflow-automated-workflow-generation-for-large-language-model-agents.pdf`
Authors: Li, Zelong, Xu, Shuyuan, Mei, Kai, Hua, Wenyue, Rama, Balaji, Raheja, Om, Wang, Hao, Zhu, He, Zhang, Yongfeng

## Summary

This source is best read as an agent framework or system about Automated Workflow Generation for Large Language Model Agents. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.4 Architecture`, so its role is to support the survey thread around Workflow and orchestration, Agent architecture and planning, and Tool use and action execution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is workflow or agent graph, tools, APIs, or executable actions, and reward model, verifier, or evaluator, and the main improvement signal is tool or code execution signal, reward or preference signal, and human or demonstration signal.

Core contribution cues from the PDF text:
- workflow generation
- natural language
- workflows agents
- agents solve
- workflow optimization

## Organized Topics

Survey taxonomy tags:
- Agent workflows
- Agents

Detected reading topics:
- Workflow and orchestration
- Agent architecture and planning
- Tool use and action execution
- Software/code agents
- Reward, feedback, and verification
- Prompt and instruction optimization
- Self-play and evolutionary search
- Benchmarks and evaluation

Key terms to track:
- workflow generation
- natural language
- workflows agents
- agents solve
- workflow optimization
- llm-based agents
- automatic generation
- generation process
- rutgers university
- rutgers edu
- external tools
- workflows natural

## Evolution Map

What appears to evolve:
- workflow or agent graph
- tools, APIs, or executable actions
- reward model, verifier, or evaluator
- prompt or instruction set
- model or policy behavior
- memory or knowledge store

Feedback or optimization signal:
- tool or code execution signal
- reward or preference signal
- human or demonstration signal
- retrieval/memory signal
- environment feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.4 Architecture` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- Experiments

## Study Notes

- Problem framing: understand why `AutoFlow: Automated Workflow Generation for Large Language Model Agents` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes workflow or agent graph, tools, APIs, or executable actions, and reward model, verifier, or evaluator.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
