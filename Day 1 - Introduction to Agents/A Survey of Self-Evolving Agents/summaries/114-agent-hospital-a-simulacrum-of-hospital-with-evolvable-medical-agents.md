# Agent Hospital: A Simulacrum of Hospital with Evolvable Medical Agents

Source label: Agent Hospital: A Simulacrum of Hospital with Evolvable Medical Agents
Survey section: 6.2 Specialized Domain Evolution
Source URL: https://arxiv.org/abs/2405.02957
Local PDF: `pdfs/114-agent-hospital-a-simulacrum-of-hospital-with-evolvable-medical-agents.pdf`
Authors: Li, Junkai, Lai, Yunghwei, Li, Weitao, Ren, Jingyi, Zhang, Meng, Kang, Xinhui, Wang, Siyu, Li, Peng, Zhang, Ya-Qin, Ma, Weizhi, Liu, Yang

## Summary

This source is best read as an agent framework or system about A Simulacrum of Hospital with Evolvable Medical Agents. In the Self-Evolving Agents survey it sits under `6.2 Specialized Domain Evolution`, so its role is to support the survey thread around Agent architecture and planning, Scientific and domain agents, and Tool use and action execution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, model or policy behavior, and world model or environment representation, and the main improvement signal is human or demonstration signal, verbal/self-reflection feedback, and retrieval/memory signal.

Core contribution cues from the PDF text:
- doctor agents
- agent hospital
- patient agents
- autonomous agents
- simulacrum hospital

## Organized Topics

Survey taxonomy tags:
- Agents
- Medical agents

Detected reading topics:
- Agent architecture and planning
- Scientific and domain agents
- Tool use and action execution
- Workflow and orchestration
- Curriculum and data generation
- Benchmarks and evaluation
- Software/code agents
- Self-evolution and self-improvement

Key terms to track:
- doctor agents
- agent hospital
- patient agents
- autonomous agents
- simulacrum hospital
- medical expertise
- agents simulacrum
- agents able
- construction agent
- agent evolution
- simulacrum construction
- medical knowledge

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- model or policy behavior
- world model or environment representation
- workflow or agent graph
- prompt or instruction set
- reward model, verifier, or evaluator

Feedback or optimization signal:
- human or demonstration signal
- verbal/self-reflection feedback
- retrieval/memory signal
- environment feedback
- self-play or population signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `6.2 Specialized Domain Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- 1 Institute for AI Industry Research (AIR), Tsinghua University, China
- 2 Department of Computer Science and Technology, Tsinghua University, China
- ABSTRACT
- Introduction
- Related Work
- Discussion
- Methods

## Study Notes

- Problem framing: understand why `Agent Hospital: A Simulacrum of Hospital with Evolvable Medical Agents` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, model or policy behavior, and world model or environment representation.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
