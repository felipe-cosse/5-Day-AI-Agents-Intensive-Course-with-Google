# Multi-Agent Collaboration via Evolving Orchestration

Source label: Multi-Agent Collaboration via Evolving Orchestration
Survey section: 5. How to Evolve? > 5.3 Population-based and Evolutionary Methods
Source URL: https://arxiv.org/abs/2505.19591
Local PDF: `pdfs/098-multi-agent-collaboration-via-evolving-orchestration.pdf`
Authors: Dang, Yufan, Qian, Chen, Luo, Xueheng, Fan, Jingru, Xie, Zihao, Shi, Ruijie, Chen, Weize, Yang, Cheng, Che, Xiaoyin, Tian, Ye, Xiong, Xuantang, Han, Lei et al.

## Summary

This source is best read as an agent framework or system about Multi-Agent Collaboration via Evolving Orchestration. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.3 Population-based and Evolutionary Methods`, so its role is to support the survey thread around Agent architecture and planning, Multi-agent collaboration, and Workflow and orchestration.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is workflow or agent graph, model or policy behavior, and world model or environment representation, and the main improvement signal is environment feedback, reward or preference signal, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- multi-agent collaboration
- evolving states
- multi-agent reasoning
- puppeteer dynamically
- collaboration evolving

## Organized Topics

Survey taxonomy tags:
- Multi-agent systems
- Agents

Detected reading topics:
- Agent architecture and planning
- Multi-agent collaboration
- Workflow and orchestration
- Self-evolution and self-improvement
- Benchmarks and evaluation
- Reward, feedback, and verification
- Software/code agents
- Tool use and action execution

Key terms to track:
- multi-agent collaboration
- evolving states
- multi-agent reasoning
- puppeteer dynamically
- collaboration evolving
- evolving orchestration
- explores multi-agent
- llm-based multi-agent
- response evolving
- overview multi-agent
- step evolving
- evolving state progresses

## Evolution Map

What appears to evolve:
- workflow or agent graph
- model or policy behavior
- world model or environment representation
- tools, APIs, or executable actions
- reward model, verifier, or evaluator
- prompt or instruction set

Feedback or optimization signal:
- environment feedback
- reward or preference signal
- verbal/self-reflection feedback
- tool or code execution signal
- human or demonstration signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.3 Population-based and Evolutionary Methods` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- MMLU

Section outline from the PDF:
- Abstract
- Introduction
- Method
- 1 X X
- Experiments
- Related Work
- Conclusion
- 2025 Conference of the Nations of the Americas Chapter of the Association for Computational
- Limitations

## Study Notes

- Problem framing: understand why `Multi-Agent Collaboration via Evolving Orchestration` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes workflow or agent graph, model or policy behavior, and world model or environment representation.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
