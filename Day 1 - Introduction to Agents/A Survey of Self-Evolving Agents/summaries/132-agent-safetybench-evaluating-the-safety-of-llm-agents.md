# Agent-SafetyBench: Evaluating the Safety of LLM Agents

Source label: Agent-SafetyBench: Evaluating the Safety of LLM Agents
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/abs/2412.14470.pdf
Local PDF: `pdfs/132-agent-safetybench-evaluating-the-safety-of-llm-agents.pdf`
Authors: Zhang, Zhexin, Cui, Shiyao, Lu, Yida, Zhou, Jingzhuo, Yang, Junxiao, Wang, Hongning, Huang, Minlie

## Summary

This source is best read as a benchmark/evaluation resource about Evaluating the Safety of LLM Agents. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Safety, trust, and privacy, Tool use and action execution, and Agent architecture and planning.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, prompt or instruction set, and model or policy behavior, and the main improvement signal is tool or code execution signal, environment feedback, and reward or preference signal.

Core contribution cues from the PDF text:
- agent-s afety
- agent safety
- afety ench
- safety agents
- agents agent-s

## Organized Topics

Survey taxonomy tags:
- Agents
- Safety
- Self-evolution

Detected reading topics:
- Safety, trust, and privacy
- Tool use and action execution
- Agent architecture and planning
- Benchmarks and evaluation
- Self-evolution and self-improvement
- Prompt and instruction optimization
- Self-play and evolutionary search
- Curriculum and data generation

Key terms to track:
- agent-s afety
- agent safety
- afety ench
- safety agents
- agents agent-s
- safety challenges
- safety risks
- current agents
- failure modes
- fundamental safety
- safety defects
- test cases

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- prompt or instruction set
- model or policy behavior

Feedback or optimization signal:
- tool or code execution signal
- environment feedback
- reward or preference signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- Experiments
- Conclusion
- Limitations

## Study Notes

- Problem framing: understand why `Agent-SafetyBench: Evaluating the Safety of LLM Agents` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, prompt or instruction set, and model or policy behavior.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
