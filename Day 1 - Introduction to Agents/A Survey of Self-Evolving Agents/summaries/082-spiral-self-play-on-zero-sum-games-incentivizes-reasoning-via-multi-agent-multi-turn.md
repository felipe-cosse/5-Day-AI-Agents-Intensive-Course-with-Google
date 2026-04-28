# SPIRAL: Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn Reinforcement Learning

Source label: SPIRAL: Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn Reinforcement Learning
Survey section: 5. How to Evolve? > 5.1 Reward-based Self-Evolution
Source URL: https://arxiv.org/abs/2506.24119.pdf
Local PDF: `pdfs/082-spiral-self-play-on-zero-sum-games-incentivizes-reasoning-via-multi-agent-multi-turn.pdf`
Authors: Liu, Bo, Guertler, Leon, Yu, Simon, Liu, Zichen, Qi, Penghui, Balcells, Daniel, Liu, Mickel, Tan, Cheston, Shi, Weiyan, Lin, Min, Lee, Wee Sun, Jaques, Natasha

## Summary

This source is best read as an agent framework or system about Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn Reinforcement Learning. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.1 Reward-based Self-Evolution`, so its role is to support the survey thread around Agent architecture and planning, Reward, feedback, and verification, and Self-play and evolutionary search.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, reward model, verifier, or evaluator, and world model or environment representation, and the main improvement signal is reward or preference signal, self-play or population signal, and human or demonstration signal.

Core contribution cues from the PDF text:
- reinforcement learning
- reasoning capabilities
- zero-sum games
- multi-turn multi-agent
- spiral self-play

## Organized Topics

Survey taxonomy tags:
- Multi-agent systems
- Agents
- Reasoning
- Reward/self-training
- Reinforcement learning
- Self-evolution

Detected reading topics:
- Agent architecture and planning
- Reward, feedback, and verification
- Self-play and evolutionary search
- Self-evolution and self-improvement
- Multi-agent collaboration
- Benchmarks and evaluation
- Curriculum and data generation
- Software/code agents

Key terms to track:
- reinforcement learning
- reasoning capabilities
- zero-sum games
- multi-turn multi-agent
- spiral self-play
- incentivizes reasoning
- reasoning multi-agent
- multi-agent multi-turn
- multi-agent reinforcement
- produces reasoning
- language reasoning
- reasoning spiral

## Evolution Map

What appears to evolve:
- model or policy behavior
- reward model, verifier, or evaluator
- world model or environment representation
- prompt or instruction set
- curriculum, tasks, or training data
- tools, APIs, or executable actions

Feedback or optimization signal:
- reward or preference signal
- self-play or population signal
- human or demonstration signal
- environment feedback
- verbal/self-reflection feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.1 Reward-based Self-Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- MATH

Section outline from the PDF:
- 5 Resources (Train)
- 8 Resources (OOD)

## Study Notes

- Problem framing: understand why `SPIRAL: Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn Reinforcement Learning` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, reward model, verifier, or evaluator, and world model or environment representation.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
