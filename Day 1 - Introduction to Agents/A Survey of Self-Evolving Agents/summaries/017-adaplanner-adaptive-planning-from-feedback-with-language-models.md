# AdaPlanner: Adaptive Planning from Feedback with Language Models

Source label: AdaPlanner: Adaptive Planning from Feedback with Language Models
Survey section: 3. What to Evolve? > 3.1 Models
Source URL: https://arxiv.org/abs/2305.16653.pdf
Local PDF: `pdfs/017-adaplanner-adaptive-planning-from-feedback-with-language-models.pdf`
Authors: Sun, Haotian, Zhuang, Yuchen, Kong, Lingkai, Dai, Bo, Zhang, Chao

## Summary

This source is best read as a research method or empirical study about Adaptive Planning from Feedback with Language Models. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.1 Models`, so its role is to support the survey thread around Agent architecture and planning, Tool use and action execution, and Self-evolution and self-improvement.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, model or policy behavior, and world model or environment representation, and the main improvement signal is verbal/self-reflection feedback, environment feedback, and retrieval/memory signal.

Core contribution cues from the PDF text:
- language language
- environmental feedback
- environment feedback
- prompting prompting
- plan feedback

## Organized Topics

Survey taxonomy tags:
- Self-evolving agents

Detected reading topics:
- Agent architecture and planning
- Tool use and action execution
- Self-evolution and self-improvement
- Reward, feedback, and verification
- Prompt and instruction optimization
- Software/code agents
- Workflow and orchestration
- Memory evolution

Key terms to track:
- language language
- environmental feedback
- environment feedback
- prompting prompting
- plan feedback
- feedback in-plan
- taking action
- action taking
- adaplanner adaptive
- language recently
- autonomous agents
- planning feedback

## Evolution Map

What appears to evolve:
- prompt or instruction set
- model or policy behavior
- world model or environment representation
- tools, APIs, or executable actions
- memory or knowledge store

Feedback or optimization signal:
- verbal/self-reflection feedback
- environment feedback
- retrieval/memory signal
- human or demonstration signal
- tool or code execution signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.1 Models` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- ALFWorld
- MiniWoB

Section outline from the PDF:
- Abstract
- Introduction
- Methods
- Evaluation
- Method
- 100 AdaPlanner
- 80 Reflexion
- Related Work

## Study Notes

- Problem framing: understand why `AdaPlanner: Adaptive Planning from Feedback with Language Models` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, model or policy behavior, and world model or environment representation.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
