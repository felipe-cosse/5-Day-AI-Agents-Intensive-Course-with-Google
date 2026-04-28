# Confidence Matters: Revisiting Intrinsic Self-Correction Capabilities of Large Language Models

Source label: Confidence Matters: Revisiting Intrinsic Self-Correction Capabilities of Large Language Models
Survey section: 5. How to Evolve? > 5.2 Imitation and Demonstration Learning
Source URL: https://arxiv.org/abs/2402.12563.pdf
Local PDF: `pdfs/091-confidence-matters-revisiting-intrinsic-self-correction-capabilities-of-large-langua.pdf`
Authors: Li, Loka, Chen, Zhenhao, Chen, Guangyi, Zhang, Yixuan, Su, Yusheng, Xing, Eric, Zhang, Kun

## Summary

This source is best read as a research method or empirical study about Revisiting Intrinsic Self-Correction Capabilities of Large Language Models. In the Self-Evolving Agents survey it sits under `5. How to Evolve? > 5.2 Imitation and Demonstration Learning`, so its role is to support the survey thread around Prompt and instruction optimization, Software/code agents, and Reward, feedback, and verification.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, reward model, verifier, or evaluator, and tools, APIs, or executable actions, and the main improvement signal is environment feedback, human or demonstration signal, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- intrinsic self-correction
- your answer
- confidence levels
- self-correction capabilities
- ioe-based prompt

## Organized Topics

Survey taxonomy tags:
- Self-evolving agents

Detected reading topics:
- Prompt and instruction optimization
- Software/code agents
- Reward, feedback, and verification
- Self-evolution and self-improvement
- Benchmarks and evaluation
- Workflow and orchestration
- Embodied, web, and mobile agents
- Agent architecture and planning

Key terms to track:
- intrinsic self-correction
- your answer
- confidence levels
- self-correction capabilities
- ioe-based prompt
- critical prompt
- own confidence
- ioe prompting
- prompt huang
- playlists last
- your reasoning
- own responses

## Evolution Map

What appears to evolve:
- prompt or instruction set
- reward model, verifier, or evaluator
- tools, APIs, or executable actions
- model or policy behavior

Feedback or optimization signal:
- environment feedback
- human or demonstration signal
- verbal/self-reflection feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `5. How to Evolve? > 5.2 Imitation and Demonstration Learning` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- GSM8K

Section outline from the PDF:
- Abstract
- Introduction
- 3 Method
- Experiments
- 5.2.3 Impact of Tone and Politeness
- Conclusion
- Related Work

## Study Notes

- Problem framing: understand why `Confidence Matters: Revisiting Intrinsic Self-Correction Capabilities of Large Language Models` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, reward model, verifier, or evaluator, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
