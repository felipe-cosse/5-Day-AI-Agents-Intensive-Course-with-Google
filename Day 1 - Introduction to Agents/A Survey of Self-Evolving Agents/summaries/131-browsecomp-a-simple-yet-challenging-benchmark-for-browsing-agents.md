# BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents

Source label: BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/abs/2504.12516.pdf
Local PDF: `pdfs/131-browsecomp-a-simple-yet-challenging-benchmark-for-browsing-agents.pdf`
Authors: Wei, Jason, Sun, Zhiqing, Papay, Spencer, McKinney, Scott, Han, Jeffrey, Fulford, Isa, Chung, Hyung Won, Passos, Alex Tachard, Fedus, William, Glaese, Amelia

## Summary

This source is best read as a benchmark/evaluation resource about A Simple Yet Challenging Benchmark for Browsing Agents. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Software/code agents, Benchmarks and evaluation, and Self-play and evolutionary search.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, tools, APIs, or executable actions, and model or policy behavior, and the main improvement signal is human or demonstration signal, retrieval/memory signal, and reward or preference signal.

Core contribution cues from the PDF text:
- browsing agents
- browsecomp simple
- simple yet
- yet challenging
- agents browsecomp

## Organized Topics

Survey taxonomy tags:
- Agents
- Evaluation benchmark
- Self-evolution

Detected reading topics:
- Software/code agents
- Benchmarks and evaluation
- Self-play and evolutionary search
- Agent architecture and planning
- Embodied, web, and mobile agents
- Curriculum and data generation
- Prompt and instruction optimization
- Tool use and action execution

Key terms to track:
- browsing agents
- browsecomp simple
- simple yet
- yet challenging
- agents browsecomp
- challenging browsing
- answers browsecomp
- browsecomp found
- ability agents
- agents seen
- coding agents
- agents test-time

## Evolution Map

What appears to evolve:
- prompt or instruction set
- tools, APIs, or executable actions
- model or policy behavior
- workflow or agent graph
- memory or knowledge store

Feedback or optimization signal:
- human or demonstration signal
- retrieval/memory signal
- reward or preference signal
- verbal/self-reflection feedback
- environment feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- AIME
- BrowseComp

Section outline from the PDF:
- Abstract
- Introduction

## Study Notes

- Problem framing: understand why `BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, tools, APIs, or executable actions, and model or policy behavior.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
