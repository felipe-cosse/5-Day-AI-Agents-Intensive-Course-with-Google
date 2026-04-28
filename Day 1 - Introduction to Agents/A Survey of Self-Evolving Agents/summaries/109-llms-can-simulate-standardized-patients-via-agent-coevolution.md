# LLMs Can Simulate Standardized Patients via Agent Coevolution

Source label: LLMs Can Simulate Standardized Patients via Agent Coevolution
Survey section: 6.2 Specialized Domain Evolution
Source URL: https://arxiv.org/abs/2412.11716
Local PDF: `pdfs/109-llms-can-simulate-standardized-patients-via-agent-coevolution.pdf`
Authors: Du, Zhuoyun, Zheng, Lujie, Hu, Renjun, Xu, Yuyang, Li, Xiawei, Sun, Ying, Chen, Wei, Wu, Jian, Cai, Haolei, Ying, Haohao

## Summary

This source is best read as an agent framework or system about LLMs Can Simulate Standardized Patients via Agent Coevolution. In the Self-Evolving Agents survey it sits under `6.2 Specialized Domain Evolution`, so its role is to support the survey thread around Agent architecture and planning, Workflow and orchestration, and Scientific and domain agents.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, memory or knowledge store, and workflow or agent graph, and the main improvement signal is human or demonstration signal, retrieval/memory signal, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- patient agent
- doctor agents
- standardized patients
- agent doctor
- zhejiang university

## Organized Topics

Survey taxonomy tags:
- Agents

Detected reading topics:
- Agent architecture and planning
- Workflow and orchestration
- Scientific and domain agents
- Software/code agents
- Self-evolution and self-improvement
- Reward, feedback, and verification
- Memory evolution
- Self-play and evolutionary search

Key terms to track:
- patient agent
- doctor agents
- standardized patients
- agent doctor
- zhejiang university
- patients agent
- agent coevolution
- agents simulate
- agents learn standardized
- diagnostic process
- simulate standardized
- personnel standardized

## Evolution Map

What appears to evolve:
- model or policy behavior
- memory or knowledge store
- workflow or agent graph
- prompt or instruction set
- reward model, verifier, or evaluator
- world model or environment representation

Feedback or optimization signal:
- human or demonstration signal
- retrieval/memory signal
- verbal/self-reflection feedback
- reward or preference signal
- environment feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `6.2 Specialized Domain Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- Conclusion
- Evaluation
- Method
- Limitations
- 2019 CHI conference on human factors in computing

## Study Notes

- Problem framing: understand why `LLMs Can Simulate Standardized Patients via Agent Coevolution` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, memory or knowledge store, and workflow or agent graph.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
