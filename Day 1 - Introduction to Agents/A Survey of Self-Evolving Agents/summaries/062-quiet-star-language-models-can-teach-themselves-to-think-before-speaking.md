# Quiet-STaR: Language Models Can Teach Themselves to Think Before Speaking

Source label: Quiet-STaR: Language Models Can Teach Themselves to Think Before Speaking
Survey section: 4. When to Evolve? > 4.2 Inter-test-Time Self-evolution
Source URL: https://arxiv.org/abs/2403.09629.pdf
Local PDF: `pdfs/062-quiet-star-language-models-can-teach-themselves-to-think-before-speaking.pdf`
Authors: Zelikman, Eric, Harik, Georges, Shao, Yijia, Jayasiri, Varuna, Haber, Nick, Goodman, Noah D.

## Summary

This source is best read as a research method or empirical study about Language Models Can Teach Themselves to Think Before Speaking. In the Self-Evolving Agents survey it sits under `4. When to Evolve? > 4.2 Inter-test-Time Self-evolution`, so its role is to support the survey thread around Agent architecture and planning, Software/code agents, and Self-evolution and self-improvement.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, world model or environment representation, and prompt or instruction set, and the main improvement signal is environment feedback, reward or preference signal, and human or demonstration signal.

Core contribution cues from the PDF text:
- text quiet-star
- future text
- think before
- fine-tuning quiet-star
- language modeling

## Organized Topics

Survey taxonomy tags:
- Self-evolution

Detected reading topics:
- Agent architecture and planning
- Software/code agents
- Self-evolution and self-improvement
- Curriculum and data generation
- Benchmarks and evaluation
- Prompt and instruction optimization
- Embodied, web, and mobile agents
- Reward, feedback, and verification

Key terms to track:
- text quiet-star
- future text
- think before
- fine-tuning quiet-star
- language modeling
- think although reasoning-focused
- reasoning implicit
- thought start
- start end
- stanford university
- quiet-star language
- language teach

## Evolution Map

What appears to evolve:
- model or policy behavior
- world model or environment representation
- prompt or instruction set
- reward model, verifier, or evaluator
- curriculum, tasks, or training data
- tools, APIs, or executable actions

Feedback or optimization signal:
- environment feedback
- reward or preference signal
- human or demonstration signal
- self-play or population signal
- retrieval/memory signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `4. When to Evolve? > 4.2 Inter-test-Time Self-evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- GSM8K

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- Limitations
- Conclusion

## Study Notes

- Problem framing: understand why `Quiet-STaR: Language Models Can Teach Themselves to Think Before Speaking` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, world model or environment representation, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
