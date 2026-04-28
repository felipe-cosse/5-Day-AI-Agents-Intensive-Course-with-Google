# Learning to Be A Doctor: Searching for Effective Medical Agent Architectures

Source label: Learning to Be A Doctor: Searching for Effective Medical Agent Architectures
Survey section: 6.2 Specialized Domain Evolution
Source URL: https://arxiv.org/abs/2504.11301
Local PDF: `pdfs/113-learning-to-be-a-doctor-searching-for-effective-medical-agent-architectures.pdf`
Authors: Zhuang, Yangyang, Jiang, Wenjia, Zhang, Jiayu, Yang, Ze, Zhou, Joey Tianyi, Zhang, Chi

## Summary

This source is best read as an agent framework or system about Searching for Effective Medical Agent Architectures. In the Self-Evolving Agents survey it sits under `6.2 Specialized Domain Evolution`, so its role is to support the survey thread around Agent architecture and planning, Workflow and orchestration, and Scientific and domain agents.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is workflow or agent graph, tools, APIs, or executable actions, and prompt or instruction set, and the main improvement signal is tool or code execution signal, verbal/self-reflection feedback, and human or demonstration signal.

Core contribution cues from the PDF text:
- medical agent
- agent architectures
- design medical
- workflow evolution
- machine learning

## Organized Topics

Survey taxonomy tags:
- Agents
- Medical agents

Detected reading topics:
- Agent architecture and planning
- Workflow and orchestration
- Scientific and domain agents
- Self-evolution and self-improvement
- Tool use and action execution
- Self-play and evolutionary search
- Multi-agent collaboration
- Prompt and instruction optimization

Key terms to track:
- medical agent
- agent architectures
- design medical
- workflow evolution
- machine learning
- learning automl
- agent often
- expressive agent
- agent search
- agent architecture design
- agents graph-based architectures
- intelligent agents

## Evolution Map

What appears to evolve:
- workflow or agent graph
- tools, APIs, or executable actions
- prompt or instruction set
- model or policy behavior

Feedback or optimization signal:
- tool or code execution signal
- verbal/self-reflection feedback
- human or demonstration signal
- retrieval/memory signal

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
- Experiments
- Results
- Method
- Conclusion

## Study Notes

- Problem framing: understand why `Learning to Be A Doctor: Searching for Effective Medical Agent Architectures` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes workflow or agent graph, tools, APIs, or executable actions, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
