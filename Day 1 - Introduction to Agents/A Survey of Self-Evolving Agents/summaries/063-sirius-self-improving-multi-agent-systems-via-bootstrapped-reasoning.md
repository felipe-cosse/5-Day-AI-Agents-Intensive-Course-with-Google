# SiriuS: Self-improving Multi-agent Systems via Bootstrapped Reasoning

Source label: SiriuS: Self-improving Multi-agent Systems via Bootstrapped Reasoning
Survey section: 4. When to Evolve? > 4.2 Inter-test-Time Self-evolution
Source URL: https://arxiv.org/abs/2502.04780.pdf
Local PDF: `pdfs/063-sirius-self-improving-multi-agent-systems-via-bootstrapped-reasoning.pdf`
Authors: Zhao, Wanjia, Yuksekgonul, Mert, Wu, Shirley, Zou, James

## Summary

This source is best read as an agent framework or system about Self-improving Multi-agent Systems via Bootstrapped Reasoning. In the Self-Evolving Agents survey it sits under `4. When to Evolve? > 4.2 Inter-test-Time Self-evolution`, so its role is to support the survey thread around Agent architecture and planning, Reward, feedback, and verification, and Tool use and action execution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is reward model, verifier, or evaluator, model or policy behavior, and world model or environment representation, and the main improvement signal is environment feedback, reward or preference signal, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- optimizing multi-agent
- self-improving multi-agent
- multi-agent bootstrapped
- bootstrapped reasoning
- multi-agent language

## Organized Topics

Survey taxonomy tags:
- Multi-agent systems
- Agents
- Reasoning
- Self-improvement
- Self-evolution

Detected reading topics:
- Agent architecture and planning
- Reward, feedback, and verification
- Tool use and action execution
- Multi-agent collaboration
- Self-evolution and self-improvement
- Software/code agents
- Workflow and orchestration
- Prompt and instruction optimization

Key terms to track:
- optimizing multi-agent
- self-improving multi-agent
- multi-agent bootstrapped
- bootstrapped reasoning
- multi-agent language
- reasoning steps
- reasoning biomedical
- enhances multi-agent
- multi-agent performance
- sirius self-improving
- specialized agents
- multi-agent acquiring

## Evolution Map

What appears to evolve:
- reward model, verifier, or evaluator
- model or policy behavior
- world model or environment representation
- workflow or agent graph
- tools, APIs, or executable actions
- prompt or instruction set

Feedback or optimization signal:
- environment feedback
- reward or preference signal
- verbal/self-reflection feedback
- human or demonstration signal
- self-play or population signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `4. When to Evolve? > 4.2 Inter-test-Time Self-evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- MATH

Section outline from the PDF:
- Abstract
- 100 ZUPs
- Method
- method

## Study Notes

- Problem framing: understand why `SiriuS: Self-improving Multi-agent Systems via Bootstrapped Reasoning` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes reward model, verifier, or evaluator, model or policy behavior, and world model or environment representation.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
