# Position: Agent Should Invoke External Tools ONLY When Epistemically Necessary

Source label: Toward a Theory of Agents as Tool-Use Decision-Makers
Survey section: 1. Introduction
Source URL: https://arxiv.org/abs/2506.00886.pdf
Local PDF: `pdfs/003-toward-a-theory-of-agents-as-tool-use-decision-makers.pdf`
Authors: Wang, Hongru, Qian, Cheng, Li, Manling, Qiu, Jiahao, Xue, Boyang, Wang, Mengdi, Ji, Heng, Storkey, Amos, Wong, Kam-Fai

## Summary

This source is best read as an agent framework or system about Agent Should Invoke External Tools ONLY When Epistemically Necessary. In the Self-Evolving Agents survey it sits under `1. Introduction`, so its role is to support the survey thread around Agent architecture and planning, Tool use and action execution, and Workflow and orchestration.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, model or policy behavior, and memory or knowledge store, and the main improvement signal is environment feedback, tool or code execution signal, and reward or preference signal.

Core contribution cues from the PDF text:
- external tools
- internal reasoning
- tools only
- epistemically necessary
- external interaction

## Organized Topics

Survey taxonomy tags:
- Tool use
- Agents

Detected reading topics:
- Agent architecture and planning
- Tool use and action execution
- Workflow and orchestration
- Self-play and evolutionary search
- Reward, feedback, and verification
- Prompt and instruction optimization
- Memory evolution
- Benchmarks and evaluation

Key terms to track:
- external tools
- internal reasoning
- tools only
- epistemically necessary
- external interaction
- reasoning acting
- only epistemically
- should invoke
- invoke external
- reasoning capability
- position agent
- agent should

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- model or policy behavior
- memory or knowledge store
- world model or environment representation
- workflow or agent graph
- reward model, verifier, or evaluator

Feedback or optimization signal:
- environment feedback
- tool or code execution signal
- reward or preference signal
- self-play or population signal
- retrieval/memory signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `1. Introduction` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Abstract

## Study Notes

- Problem framing: understand why `Position: Agent Should Invoke External Tools ONLY When Epistemically Necessary` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, model or policy behavior, and memory or knowledge store.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
