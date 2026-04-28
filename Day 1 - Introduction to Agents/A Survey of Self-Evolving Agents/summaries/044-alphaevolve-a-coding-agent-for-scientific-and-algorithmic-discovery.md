# AlphaEvolve: A coding agent for scientific and algorithmic discovery

Source label: AlphaEvolve: A coding agent for scientific and algorithmic discovery
Survey section: 3. What to Evolve? > 3.4 Architecture
Source URL: https://arxiv.org/abs/2506.13131.pdf
Local PDF: `pdfs/044-alphaevolve-a-coding-agent-for-scientific-and-algorithmic-discovery.pdf`
Authors: Novikov, Alexander, Vũ, Ngân, Eisenberger, Marvin, Dupont, Emilien, Huang, Po-Sen, Wagner, Adam Zsolt, Shirobokov, Sergey, Kozlovskii, Borislav, Ruiz, Francisco J. R., Mehrabian, Abbas, Kumar, M. Pawan, See, Abigail et al.

## Summary

This source is best read as an agent framework or system about A coding agent for scientific and algorithmic discovery. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.4 Architecture`, so its role is to support the survey thread around Software/code agents, Prompt and instruction optimization, and Benchmarks and evaluation.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, tools, APIs, or executable actions, and workflow or agent graph, and the main improvement signal is self-play or population signal, reward or preference signal, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- alphaevolve coding
- coding agent
- agent scientific
- scientific algorithmic
- algorithmic discovery

## Organized Topics

Survey taxonomy tags:
- Agents

Detected reading topics:
- Software/code agents
- Prompt and instruction optimization
- Benchmarks and evaluation
- Self-play and evolutionary search
- Self-evolution and self-improvement
- Scientific and domain agents
- Agent architecture and planning
- Workflow and orchestration

Key terms to track:
- alphaevolve coding
- coding agent
- agent scientific
- scientific algorithmic
- algorithmic discovery
- evolutionary coding
- google alphaevolve
- alphaevolve developed
- alphaevolve leverages
- discovery alexander
- scientific practical
- code evolves

## Evolution Map

What appears to evolve:
- prompt or instruction set
- tools, APIs, or executable actions
- workflow or agent graph
- world model or environment representation
- reward model, verifier, or evaluator
- model or policy behavior

Feedback or optimization signal:
- self-play or population signal
- reward or preference signal
- verbal/self-reflection feedback
- human or demonstration signal
- environment feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.4 Architecture` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- No clean section headings were detected from the PDF text extraction.

## Study Notes

- Problem framing: understand why `AlphaEvolve: A coding agent for scientific and algorithmic discovery` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, tools, APIs, or executable actions, and workflow or agent graph.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
