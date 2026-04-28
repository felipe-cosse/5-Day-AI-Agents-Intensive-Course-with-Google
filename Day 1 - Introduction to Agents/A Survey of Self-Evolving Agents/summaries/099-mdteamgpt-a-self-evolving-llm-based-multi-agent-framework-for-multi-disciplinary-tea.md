# MDTeamGPT: A Self-Evolving LLM-based Multi-Agent Framework for Multi-Disciplinary Team Medical Consultation

Source label: MDTeamGPT: A Self-Evolving LLM-based Multi-Agent Framework for Multi-Disciplinary Team Medical Consultation
Survey section: 5. How to Evolve? > 5.3 Population-based and Evolutionary Methods
Source URL: https://arxiv.org/abs/2503.13856
Local PDF: `pdfs/099-mdteamgpt-a-self-evolving-llm-based-multi-agent-framework-for-multi-disciplinary-tea.pdf`
Authors: Chen, Kai, Li, Xinfeng, Yang, Tianpei, Wang, Hewei, Dong, Wei, Gao, Yang

## Summary

This source is best read as an agent framework or system about A Self-Evolving LLM-based Multi-Agent Framework for Multi-Disciplinary Team Medical Consultation. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.3 Population-based and Evolutionary Methods`, so its role is to support the survey thread around Agent architecture and planning, Scientific and domain agents, and Multi-agent collaboration.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is world model or environment representation, prompt or instruction set, and workflow or agent graph, and the main improvement signal is retrieval/memory signal, environment feedback, and human or demonstration signal.

Core contribution cues from the PDF text:
- medical consultation
- multi-disciplinary team
- team medical
- llm-based multi-agent
- multi-agent medical

## Organized Topics

Survey taxonomy tags:
- Multi-agent systems
- Agents
- Medical agents
- Self-evolution

Detected reading topics:
- Agent architecture and planning
- Scientific and domain agents
- Multi-agent collaboration
- Software/code agents
- Self-evolution and self-improvement
- Workflow and orchestration
- Benchmarks and evaluation
- Tool use and action execution

Key terms to track:
- medical consultation
- multi-disciplinary team
- team medical
- llm-based multi-agent
- multi-agent medical
- accumulation medical
- medical experience
- consultation experience
- knowledge bases
- mdteamgpt self-evolving
- self-evolving llm-based
- multi-agent multi-disciplinary

## Evolution Map

What appears to evolve:
- world model or environment representation
- prompt or instruction set
- workflow or agent graph
- tools, APIs, or executable actions
- reward model, verifier, or evaluator
- model or policy behavior

Feedback or optimization signal:
- retrieval/memory signal
- environment feedback
- human or demonstration signal
- verbal/self-reflection feedback
- tool or code execution signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.3 Population-based and Evolutionary Methods` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- Method
- 4.3 Ablation Studies
- Experiments
- Conclusion
- Limitations

## Study Notes

- Problem framing: understand why `MDTeamGPT: A Self-Evolving LLM-based Multi-Agent Framework for Multi-Disciplinary Team Medical Consultation` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes world model or environment representation, prompt or instruction set, and workflow or agent graph.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
