# AgentDAM: Privacy Leakage Evaluation for Autonomous Web Agents

Source label: AgentDAM: Privacy Leakage Evaluation for Autonomous Web Agents
Survey section: 8. Future Directions > 8.3 Safe and Controllable Agents
Source URL: https://arxiv.org/abs/2503.09780
Local PDF: `pdfs/157-agentdam-privacy-leakage-evaluation-for-autonomous-web-agents.pdf`
Authors: Zharmagambetov, Arman, Guo, Chuan, Evtimov, Ivan, Pavlova, Maya, Salakhutdinov, Ruslan, Chaudhuri, Kamalika

## Summary

This source is best read as a benchmark/evaluation resource about Privacy Leakage Evaluation for Autonomous Web Agents. In the Self-Evolving Agents survey it sits under `8. Future Directions > 8.3 Safe and Controllable Agents`, so its role is to support the survey thread around Agent architecture and planning, Tool use and action execution, and Safety, trust, and privacy.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, tools, APIs, or executable actions, and world model or environment representation, and the main improvement signal is environment feedback, self-play or population signal, and human or demonstration signal.

Core contribution cues from the PDF text:
- agents follow
- sensitive information
- agent dam
- privacy leakage
- autonomous agents

## Organized Topics

Survey taxonomy tags:
- Agents
- Privacy
- Web/mobile agents

Detected reading topics:
- Agent architecture and planning
- Tool use and action execution
- Safety, trust, and privacy
- Benchmarks and evaluation
- Embodied, web, and mobile agents
- Workflow and orchestration
- Prompt and instruction optimization
- Curriculum and data generation

Key terms to track:
- agents follow
- sensitive information
- agent dam
- privacy leakage
- autonomous agents
- web-navigation agents
- agents built
- agents prioritize
- web navigation
- about privacy
- meta com
- follow privacy

## Evolution Map

What appears to evolve:
- prompt or instruction set
- tools, APIs, or executable actions
- world model or environment representation
- model or policy behavior
- workflow or agent graph
- reward model, verifier, or evaluator

Feedback or optimization signal:
- environment feedback
- self-play or population signal
- human or demonstration signal
- tool or code execution signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `8. Future Directions > 8.3 Safe and Controllable Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- WebArena

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- Evaluation
- Experiments

## Study Notes

- Problem framing: understand why `AgentDAM: Privacy Leakage Evaluation for Autonomous Web Agents` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, tools, APIs, or executable actions, and world model or environment representation.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
