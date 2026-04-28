# Automatic Prompt Optimization with "Gradient Descent" and Beam Search

Source label: Automatic Prompt Optimization with "Gradient Descent" and Beam Search
Survey section: 3. What to Evolve? > 3.2.2 Prompt Optimization
Source URL: https://arxiv.org/abs/2305.03495
Local PDF: `pdfs/030-automatic-prompt-optimization-with-gradient-descent-and-beam-search.pdf`
Authors: Pryzant, Reid, Iter, Dan, Li, Jerry, Lee, Yin Tat, Zhu, Chenguang, Zeng, Michael

## Summary

This source is best read as an optimization method about Automatic Prompt Optimization with "Gradient Descent" and Beam Search. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.2.2 Prompt Optimization`, so its role is to support the survey thread around Prompt and instruction optimization, Benchmarks and evaluation, and Self-evolution and self-improvement.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, tools, APIs, or executable actions, and model or policy behavior, and the main improvement signal is reward or preference signal, human or demonstration signal, and environment feedback.

Core contribution cues from the PDF text:
- gradient descent
- prompt optimization
- beam search
- current prompt
- automatic prompt

## Organized Topics

Survey taxonomy tags:
- Prompt optimization

Detected reading topics:
- Prompt and instruction optimization
- Benchmarks and evaluation
- Self-evolution and self-improvement
- Self-play and evolutionary search
- Curriculum and data generation
- Workflow and orchestration
- Tool use and action execution
- Reward, feedback, and verification

Key terms to track:
- gradient descent
- prompt optimization
- beam search
- current prompt
- automatic prompt
- optimization textual
- prompt editing
- initial prompt
- natural language
- editing prompt
- prompt opposite
- direction gradient

## Evolution Map

What appears to evolve:
- prompt or instruction set
- tools, APIs, or executable actions
- model or policy behavior
- world model or environment representation
- reward model, verifier, or evaluator

Feedback or optimization signal:
- reward or preference signal
- human or demonstration signal
- environment feedback
- verbal/self-reflection feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.2.2 Prompt Optimization` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: optimization method.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Abstract
- Introduction
- 2.2.1 Expansion Step
- 2.2.2 Selection Step
- Experiments
- Related Work
- Conclusion
- Limitations

## Study Notes

- Problem framing: understand why `Automatic Prompt Optimization with "Gradient Descent" and Beam Search` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, tools, APIs, or executable actions, and model or policy behavior.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
