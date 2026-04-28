# SEW: Self-Evolving Agentic Workflows for Automated Code Generation

Source label: SEW: Self-Evolving Agentic Workflows for Automated Code Generation
Survey section: 6.2 Specialized Domain Evolution
Source URL: https://arxiv.org/abs/2505.18646
Local PDF: `pdfs/110-sew-self-evolving-agentic-workflows-for-automated-code-generation.pdf`
Authors: Liu, Siwei, Fang, Jinyuan, Zhou, Han, Wang, Yingxu, Meng, Zaiqiao

## Summary

This source is best read as an agent framework or system about Self-Evolving Agentic Workflows for Automated Code Generation. In the Self-Evolving Agents survey it sits under `6.2 Specialized Domain Evolution`, so its role is to support the survey thread around Agent architecture and planning, Workflow and orchestration, and Prompt and instruction optimization.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is workflow or agent graph, prompt or instruction set, and tools, APIs, or executable actions, and the main improvement signal is self-play or population signal, tool or code execution signal, and human or demonstration signal.

Core contribution cues from the PDF text:
- agentic workflows
- code generation
- workflow sew
- sew self-evolving
- self-evolving workflow

## Organized Topics

Survey taxonomy tags:
- Agent workflows
- Agents
- Coding agents
- Self-evolution

Detected reading topics:
- Agent architecture and planning
- Workflow and orchestration
- Prompt and instruction optimization
- Software/code agents
- Self-play and evolutionary search
- Self-evolution and self-improvement
- Multi-agent collaboration
- Benchmarks and evaluation

Key terms to track:
- agentic workflows
- code generation
- workflow sew
- sew self-evolving
- self-evolving workflow
- generation agent
- agent code
- evolution code
- representation schemes
- sew novel
- agents workflow
- improve workflow

## Evolution Map

What appears to evolve:
- workflow or agent graph
- prompt or instruction set
- tools, APIs, or executable actions
- model or policy behavior

Feedback or optimization signal:
- self-play or population signal
- tool or code execution signal
- human or demonstration signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `6.2 Specialized Domain Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- HumanEval
- MBPP
- LiveCodeBench

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- 1 Function SEW(Tdes , Ttemp , Tmut , Thmut , Tthink ):
- Experiments
- Method
- Conclusion
- Limitations

## Study Notes

- Problem framing: understand why `SEW: Self-Evolving Agentic Workflows for Automated Code Generation` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes workflow or agent graph, prompt or instruction set, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
