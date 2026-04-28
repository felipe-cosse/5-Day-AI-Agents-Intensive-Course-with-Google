# PromptAgent: Strategic Planning with Language Models Enables Expert-level Prompt Optimization

Source label: PromptAgent: Strategic Planning with Language Models Enables Expert-level Prompt Optimization
Survey section: 3. What to Evolve? > 3.2.2 Prompt Optimization
Source URL: https://arxiv.org/abs/2310.16427
Local PDF: `pdfs/031-promptagent-strategic-planning-with-language-models-enables-expert-level-prompt-opti.pdf`
Authors: Wang, Xinyuan, Li, Chenxi, Wang, Zhen, Bai, Fan, Luo, Haotian, Zhang, Jiayou, Jojic, Nebojsa, Xing, Eric P., Hu, Zhiting

## Summary

This source is best read as an optimization method about Strategic Planning with Language Models Enables Expert-level Prompt Optimization. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.2.2 Prompt Optimization`, so its role is to support the survey thread around Prompt and instruction optimization, Agent architecture and planning, and Self-play and evolutionary search.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, world model or environment representation, and curriculum, tasks, or training data, and the main improvement signal is human or demonstration signal, verbal/self-reflection feedback, and environment feedback.

Core contribution cues from the PDF text:
- prompt optimization
- expert-level prompt
- strategic planning
- prompt space
- prompt engineering

## Organized Topics

Survey taxonomy tags:
- Prompt optimization
- Agents

Detected reading topics:
- Prompt and instruction optimization
- Agent architecture and planning
- Self-play and evolutionary search
- Reward, feedback, and verification
- Self-evolution and self-improvement
- Tool use and action execution
- Curriculum and data generation
- Workflow and orchestration

Key terms to track:
- prompt optimization
- expert-level prompt
- strategic planning
- prompt space
- prompt engineering
- domain knowledge
- principled planning
- recent prompt
- automatic prompt
- space expert-level
- optimization strategic
- planning problem

## Evolution Map

What appears to evolve:
- prompt or instruction set
- world model or environment representation
- curriculum, tasks, or training data
- tools, APIs, or executable actions
- reward model, verifier, or evaluator
- model or policy behavior

Feedback or optimization signal:
- human or demonstration signal
- verbal/self-reflection feedback
- environment feedback
- reward or preference signal
- self-play or population signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.2.2 Prompt Optimization` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: optimization method.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Method

## Study Notes

- Problem framing: understand why `PromptAgent: Strategic Planning with Language Models Enables Expert-level Prompt Optimization` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, world model or environment representation, and curriculum, tasks, or training data.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
