# ScoreFlow: Mastering LLM Agent Workflows via Score-based Preference Optimization

Source label: ScoreFlow: Mastering LLM Agent Workflows via Score-based Preference Optimization
Survey section: 3. What to Evolve? > 3.4 Architecture
Source URL: https://arxiv.org/abs/2502.04306.pdf
Local PDF: `pdfs/052-scoreflow-mastering-llm-agent-workflows-via-score-based-preference-optimization.pdf`
Authors: Wang, Yinjie, Yang, Ling, Li, Guohao, Wang, Mengdi, Aragam, Bryon

## Summary

This source is best read as an optimization method about Mastering LLM Agent Workflows via Score-based Preference Optimization. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.4 Architecture`, so its role is to support the survey thread around Workflow and orchestration, Prompt and instruction optimization, and Reward, feedback, and verification.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is workflow or agent graph, tools, APIs, or executable actions, and prompt or instruction set, and the main improvement signal is reward or preference signal, human or demonstration signal, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- preference optimization
- workflow optimization
- discrete optimization
- workflow generation
- workflows however

## Organized Topics

Survey taxonomy tags:
- Agent workflows
- Agents

Detected reading topics:
- Workflow and orchestration
- Prompt and instruction optimization
- Reward, feedback, and verification
- Benchmarks and evaluation
- Agent architecture and planning
- Self-evolution and self-improvement
- Software/code agents
- Curriculum and data generation

Key terms to track:
- preference optimization
- workflow optimization
- discrete optimization
- workflow generation
- workflows however
- optimization however
- challenges scoreflow
- scoreflow simple
- direct preference
- optimization process
- mastering agent
- agent workflows

## Evolution Map

What appears to evolve:
- workflow or agent graph
- tools, APIs, or executable actions
- prompt or instruction set
- model or policy behavior
- reward model, verifier, or evaluator
- curriculum, tasks, or training data

Feedback or optimization signal:
- reward or preference signal
- human or demonstration signal
- verbal/self-reflection feedback
- tool or code execution signal
- environment feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.4 Architecture` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: optimization method.

Benchmarks, datasets, or environments mentioned:
- GSM8K
- MATH

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- Experiments
- Method
- Conclusion

## Study Notes

- Problem framing: understand why `ScoreFlow: Mastering LLM Agent Workflows via Score-based Preference Optimization` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes workflow or agent graph, tools, APIs, or executable actions, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
