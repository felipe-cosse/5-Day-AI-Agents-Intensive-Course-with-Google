# Mind2Web 2: Evaluating Agentic Search with Agent-as-a-Judge

Source label: Mind2Web 2: Evaluating Agentic Search with Agent-as-a-Judge
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/abs/2506.21506.pdf
Local PDF: `pdfs/117-mind2web-2-evaluating-agentic-search-with-agent-as-a-judge.pdf`
Authors: Gou, Boyu, Huang, Zanming, Ning, Yuting, Gu, Yu, Lin, Michael, Qi, Weijian, Kopanev, Andrei, Yu, Botao, Gutiérrez, Bernal Jiménez, Shu, Yiheng, Song, Chan Hee, Wu, Jiaman et al.

## Summary

This source is best read as a benchmark/evaluation resource about Evaluating Agentic Search with Agent-as-a-Judge. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Self-play and evolutionary search, Agent architecture and planning, and Benchmarks and evaluation.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, reward model, verifier, or evaluator, and world model or environment representation, and the main improvement signal is human or demonstration signal, environment feedback, and reward or preference signal.

Core contribution cues from the PDF text:
- agentic search
- novel agent-as-a-judge
- web search
- evaluating agentic
- search agent-as-a-judge

## Organized Topics

Survey taxonomy tags:
- Agents
- Web/mobile agents
- Self-evolution

Detected reading topics:
- Self-play and evolutionary search
- Agent architecture and planning
- Benchmarks and evaluation
- Embodied, web, and mobile agents
- Software/code agents
- Tool use and action execution
- Reward, feedback, and verification
- Self-evolution and self-improvement

Key terms to track:
- agentic search
- novel agent-as-a-judge
- web search
- evaluating agentic
- search agent-as-a-judge
- deep research
- mind2web evaluating
- open-endedness agentic
- agent-as-a-judge constructs
- frontier agentic
- generation agentic
- agent-as-a-judge equal

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- reward model, verifier, or evaluator
- world model or environment representation
- model or policy behavior
- workflow or agent graph
- memory or knowledge store

Feedback or optimization signal:
- human or demonstration signal
- environment feedback
- reward or preference signal
- retrieval/memory signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- BrowseComp

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- Evaluation
- Experiments
- Limitations

## Study Notes

- Problem framing: understand why `Mind2Web 2: Evaluating Agentic Search with Agent-as-a-Judge` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, reward model, verifier, or evaluator, and world model or environment representation.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
