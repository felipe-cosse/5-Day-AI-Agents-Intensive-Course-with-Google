# Position: Scaling LLM Agents Requires Asymptotic Analysis with LLM Primitives

Source label: Position: Scaling LLM Agents Requires Asymptotic Analysis with LLM Primitives
Survey section: 8. Future Directions > 8.2 Generalization
Source URL: https://arxiv.org/abs/2502.04358
Local PDF: `pdfs/154-position-scaling-llm-agents-requires-asymptotic-analysis-with-llm-primitives.pdf`
Authors: Meyerson, Elliot, Qiu, Xin

## Summary

This source is best read as an agent framework or system about Scaling LLM Agents Requires Asymptotic Analysis with LLM Primitives. In the Self-Evolving Agents survey it sits under `8. Future Directions > 8.2 Generalization`, so its role is to support the survey thread around Agent architecture and planning, Tool use and action execution, and Reward, feedback, and verification.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, reward model, verifier, or evaluator, and model or policy behavior, and the main improvement signal is tool or code execution signal, human or demonstration signal, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- asymptotic analysis
- analysis primitives
- scaling agents
- agents requires
- requires asymptotic

## Organized Topics

Survey taxonomy tags:
- Agents

Detected reading topics:
- Agent architecture and planning
- Tool use and action execution
- Reward, feedback, and verification
- Software/code agents
- Self-evolution and self-improvement
- Self-play and evolutionary search
- Workflow and orchestration
- Prompt and instruction optimization

Key terms to track:
- asymptotic analysis
- analysis primitives
- scaling agents
- agents requires
- requires asymptotic
- descend agents
- agents usually
- promise agents
- agents not
- many agents
- agents own
- llm-based agents

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- reward model, verifier, or evaluator
- model or policy behavior
- memory or knowledge store

Feedback or optimization signal:
- tool or code execution signal
- human or demonstration signal
- verbal/self-reflection feedback
- retrieval/memory signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `8. Future Directions > 8.2 Generalization` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- MATH

Section outline from the PDF:
- Abstract
- I. Improving factuality and reasoning in language models

## Study Notes

- Problem framing: understand why `Position: Scaling LLM Agents Requires Asymptotic Analysis with LLM Primitives` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, reward model, verifier, or evaluator, and model or policy behavior.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
