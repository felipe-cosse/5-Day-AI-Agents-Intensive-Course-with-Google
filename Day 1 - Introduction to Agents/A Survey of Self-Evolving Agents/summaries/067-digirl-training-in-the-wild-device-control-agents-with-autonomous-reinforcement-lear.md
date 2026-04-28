# DigiRL: Training In-The-Wild Device-Control Agents with Autonomous Reinforcement Learning

Source label: DigiRL: Training In-The-Wild Device-Control Agents with Autonomous Reinforcement Learning
Survey section: 4. When to Evolve? > 4.2 Inter-test-Time Self-evolution
Source URL: https://arxiv.org/abs/2406.11896.pdf
Local PDF: `pdfs/067-digirl-training-in-the-wild-device-control-agents-with-autonomous-reinforcement-lear.pdf`
Authors: Bai, Hao, Zhou, Yifei, Cemri, Mert, Pan, Jiayi, Suhr, Alane, Levine, Sergey, Kumar, Aviral

## Summary

This source is best read as an agent framework or system about Training In-The-Wild Device-Control Agents with Autonomous Reinforcement Learning. In the Self-Evolving Agents survey it sits under `4. When to Evolve? > 4.2 Inter-test-Time Self-evolution`, so its role is to support the survey thread around Agent architecture and planning, Tool use and action execution, and Embodied, web, and mobile agents.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, world model or environment representation, and prompt or instruction set, and the main improvement signal is human or demonstration signal, environment feedback, and reward or preference signal.

Core contribution cues from the PDF text:
- in-the-wild device
- control agents
- digital agents
- digirl training
- training in-the-wild

## Organized Topics

Survey taxonomy tags:
- Agents
- Reinforcement learning
- Self-evolution

Detected reading topics:
- Agent architecture and planning
- Tool use and action execution
- Embodied, web, and mobile agents
- Self-evolution and self-improvement
- Prompt and instruction optimization
- Benchmarks and evaluation
- Self-play and evolutionary search
- Curriculum and data generation

Key terms to track:
- in-the-wild device
- control agents
- digital agents
- digirl training
- training in-the-wild
- device control
- novel autonomous
- android learning
- learning environment
- agents autonomous
- agents fine-tuning
- best agents

## Evolution Map

What appears to evolve:
- model or policy behavior
- world model or environment representation
- prompt or instruction set
- tools, APIs, or executable actions
- workflow or agent graph
- curriculum, tasks, or training data

Feedback or optimization signal:
- human or demonstration signal
- environment feedback
- reward or preference signal
- retrieval/memory signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `4. When to Evolve? > 4.2 Inter-test-Time Self-evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- WebShop
- MiniWoB

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- 4.1 Backbone of Our Approach: Off-Policy RL via Advantage-Weighted Regression
- 4.2 Obtaining Reliable Advantage Estimates from Doubly-Robust Estimators
- 4.3 Automatic Curriculum using an Instruction-Level Value Function
- 5.1 Main Results
- Method

## Study Notes

- Problem framing: understand why `DigiRL: Training In-The-Wild Device-Control Agents with Autonomous Reinforcement Learning` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, world model or environment representation, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
