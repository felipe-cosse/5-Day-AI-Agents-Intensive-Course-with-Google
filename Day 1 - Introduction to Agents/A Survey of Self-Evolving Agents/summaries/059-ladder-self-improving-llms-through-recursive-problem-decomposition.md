# LADDER: Self-Improving LLMs Through Recursive Problem Decomposition

Source label: LADDER: Self-Improving LLMs Through Recursive Problem Decomposition
Survey section: 4. When to Evolve? > 4.1 Intra-test-Time Self-Evolution
Source URL: https://arxiv.org/abs/2503.00735.pdf
Local PDF: `pdfs/059-ladder-self-improving-llms-through-recursive-problem-decomposition.pdf`
Authors: Simonds, Toby, Yoshiyama, Akira

## Summary

This source is best read as a research method or empirical study about Self-Improving LLMs Through Recursive Problem Decomposition. In the Self-Evolving Agents survey it sits under `4. When to Evolve? > 4.1 Intra-test-Time Self-Evolution`, so its role is to support the survey thread around Self-evolution and self-improvement, Reward, feedback, and verification, and Benchmarks and evaluation.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, prompt or instruction set, and tools, APIs, or executable actions, and the main improvement signal is reward or preference signal, human or demonstration signal, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- reinforcement learning
- mit integration
- integration bee
- feedback ladder
- problem decomposition

## Organized Topics

Survey taxonomy tags:
- Self-improvement
- Self-evolution

Detected reading topics:
- Self-evolution and self-improvement
- Reward, feedback, and verification
- Benchmarks and evaluation
- Curriculum and data generation
- Agent architecture and planning
- Workflow and orchestration
- Prompt and instruction optimization
- Embodied, web, and mobile agents

Key terms to track:
- reinforcement learning
- mit integration
- integration bee
- feedback ladder
- problem decomposition
- ladder leverages
- demonstrate ladder
- ladder effectiveness
- inference time
- human feedback
- problem-solving capabilities
- self-guided learning

## Evolution Map

What appears to evolve:
- model or policy behavior
- prompt or instruction set
- tools, APIs, or executable actions
- reward model, verifier, or evaluator
- curriculum, tasks, or training data
- world model or environment representation

Feedback or optimization signal:
- reward or preference signal
- human or demonstration signal
- verbal/self-reflection feedback
- environment feedback
- tool or code execution signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `4. When to Evolve? > 4.1 Intra-test-Time Self-Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Introduction
- Related Work
- Experiments
- Results
- Discussion
- Conclusion

## Study Notes

- Problem framing: understand why `LADDER: Self-Improving LLMs Through Recursive Problem Decomposition` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, prompt or instruction set, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
