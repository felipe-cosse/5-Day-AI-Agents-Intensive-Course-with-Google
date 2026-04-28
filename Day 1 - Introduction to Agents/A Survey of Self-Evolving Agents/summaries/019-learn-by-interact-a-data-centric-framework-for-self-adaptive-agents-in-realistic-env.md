# Learn-by-interact: A Data-Centric Framework for Self-Adaptive Agents in Realistic Environments

Source label: Learn-by-interact: A Data-Centric Framework for Self-Adaptive Agents in Realistic Environments
Survey section: 3. What to Evolve? > 3.1 Models
Source URL: https://arxiv.org/abs/2501.10893
Local PDF: `pdfs/019-learn-by-interact-a-data-centric-framework-for-self-adaptive-agents-in-realistic-env.pdf`
Authors: Su, Hongjin, Sun, Ruoxi, Yoon, Jinsung, Yin, Pengcheng, Yu, Tao, Arık, Sercan Ö.

## Summary

This source is best read as an agent framework or system about A Data-Centric Framework for Self-Adaptive Agents in Realistic Environments. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.1 Models`, so its role is to support the survey thread around Agent architecture and planning, Tool use and action execution, and Prompt and instruction optimization.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, memory or knowledge store, and model or policy behavior, and the main improvement signal is environment feedback, retrieval/memory signal, and human or demonstration signal.

Core contribution cues from the PDF text:
- self-adaptive agents
- agents realistic
- optimized agents
- learn-by-interact data-centric
- data-centric self-adaptive

## Organized Topics

Survey taxonomy tags:
- Agents

Detected reading topics:
- Agent architecture and planning
- Tool use and action execution
- Prompt and instruction optimization
- Memory evolution
- Self-evolution and self-improvement
- Embodied, web, and mobile agents
- Software/code agents
- Workflow and orchestration

Key terms to track:
- self-adaptive agents
- agents realistic
- optimized agents
- learn-by-interact data-centric
- data-centric self-adaptive
- realistic environments
- backward construction
- autonomous agents
- agents language
- adapt agents
- agents any
- agents extensive

## Evolution Map

What appears to evolve:
- prompt or instruction set
- memory or knowledge store
- model or policy behavior
- workflow or agent graph
- world model or environment representation
- curriculum, tasks, or training data

Feedback or optimization signal:
- environment feedback
- retrieval/memory signal
- human or demonstration signal
- reward or preference signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.1 Models` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- SWE-bench
- SWE-Bench
- WebArena
- OSWorld

Section outline from the PDF:
- 1 Google, 2 The University of Hong Kong
- Introduction
- Experiments
- Evaluation
- Results
- Related work
- Conclusion
- Limitations

## Study Notes

- Problem framing: understand why `Learn-by-interact: A Data-Centric Framework for Self-Adaptive Agents in Realistic Environments` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, memory or knowledge store, and model or policy behavior.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
