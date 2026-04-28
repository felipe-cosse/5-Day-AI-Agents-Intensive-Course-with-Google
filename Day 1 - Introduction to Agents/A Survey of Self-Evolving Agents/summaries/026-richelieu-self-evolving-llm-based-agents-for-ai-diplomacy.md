# Richelieu: Self-Evolving LLM-Based Agents for AI Diplomacy

Source label: Richelieu: Self-Evolving LLM-Based Agents for AI Diplomacy
Survey section: 3. What to Evolve? > 3.2.1 Memory Evolution
Source URL: https://arxiv.org/abs/2407.06813
Local PDF: `pdfs/026-richelieu-self-evolving-llm-based-agents-for-ai-diplomacy.pdf`
Authors: Guan, Zhenyu, Kong, Xiangyu, Zhong, Fangwei, Wang, Yizhou

## Summary

This source is best read as an agent framework or system about Self-Evolving LLM-Based Agents for AI Diplomacy. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.2.1 Memory Evolution`, so its role is to support the survey thread around Agent architecture and planning, Self-evolution and self-improvement, and Memory evolution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is memory or knowledge store, world model or environment representation, and tools, APIs, or executable actions, and the main improvement signal is retrieval/memory signal, human or demonstration signal, and environment feedback.

Core contribution cues from the PDF text:
- llm-based agents
- social reasoning
- self-evolving llm-based
- agents language
- reasoning negotiation

## Organized Topics

Survey taxonomy tags:
- Memory
- Agents
- Self-evolution

Detected reading topics:
- Agent architecture and planning
- Self-evolution and self-improvement
- Memory evolution
- Tool use and action execution
- Self-play and evolutionary search
- Multi-agent collaboration
- Workflow and orchestration
- Embodied, web, and mobile agents

Key terms to track:
- llm-based agents
- social reasoning
- self-evolving llm-based
- agents language
- reasoning negotiation
- however diplomacy
- press diplomacy
- strategic planning
- beijing china
- richelieu self-evolving
- agents diplomacy
- previous agents

## Evolution Map

What appears to evolve:
- memory or knowledge store
- world model or environment representation
- tools, APIs, or executable actions
- model or policy behavior
- reward model, verifier, or evaluator
- prompt or instruction set

Feedback or optimization signal:
- retrieval/memory signal
- human or demonstration signal
- environment feedback
- verbal/self-reflection feedback
- self-play or population signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.2.1 Memory Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Abstract
- Introduction
- 2019 DipNet
- 2022 Cicero
- 2024 Richelieu
- Related work
- Results
- Conclusion

## Study Notes

- Problem framing: understand why `Richelieu: Self-Evolving LLM-Based Agents for AI Diplomacy` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes memory or knowledge store, world model or environment representation, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
