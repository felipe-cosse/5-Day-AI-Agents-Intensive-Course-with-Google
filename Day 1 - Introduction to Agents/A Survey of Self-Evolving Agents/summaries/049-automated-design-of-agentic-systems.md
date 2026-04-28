# Automated Design of Agentic Systems

Source label: Automated Design of Agentic Systems
Survey section: 3. What to Evolve? > 3.4 Architecture
Source URL: https://arxiv.org/abs/2408.08435.pdf
Local PDF: `pdfs/049-automated-design-of-agentic-systems.pdf`
Authors: Hu, Shengran, Lu, Cong, Clune, Jeff

## Summary

This source is best read as an agent framework or system about Automated Design of Agentic Systems. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.4 Architecture`, so its role is to support the survey thread around Agent architecture and planning, Self-play and evolutionary search, and Software/code agents.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, workflow or agent graph, and prompt or instruction set, and the main improvement signal is verbal/self-reflection feedback, human or demonstration signal, and reward or preference signal.

Core contribution cues from the PDF text:
- meta agent
- design agentic
- powerful agentic
- agent search
- building blocks

## Organized Topics

Survey taxonomy tags:
- Agents

Detected reading topics:
- Agent architecture and planning
- Self-play and evolutionary search
- Software/code agents
- Workflow and orchestration
- Tool use and action execution
- Benchmarks and evaluation
- Prompt and instruction optimization
- Self-evolution and self-improvement

Key terms to track:
- meta agent
- design agentic
- powerful agentic
- agent search
- building blocks
- agentic chain-of-thought
- agentic adas
- possible agentic
- agentic including
- automated design
- agent iteratively
- discovered agents

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- workflow or agent graph
- prompt or instruction set
- world model or environment representation
- reward model, verifier, or evaluator
- model or policy behavior

Feedback or optimization signal:
- verbal/self-reflection feedback
- human or demonstration signal
- reward or preference signal
- environment feedback
- tool or code execution signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.4 Architecture` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- GSM8K
- MATH

Section outline from the PDF:
- 5 COTs
- 5 Answers

## Study Notes

- Problem framing: understand why `Automated Design of Agentic Systems` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, workflow or agent graph, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
