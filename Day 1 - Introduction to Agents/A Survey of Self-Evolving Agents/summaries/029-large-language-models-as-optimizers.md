# Large Language Models as Optimizers

Source label: Large Language Models as Optimizers
Survey section: 3. What to Evolve? > 3.2.2 Prompt Optimization
Source URL: https://arxiv.org/abs/2309.03409
Local PDF: `pdfs/029-large-language-models-as-optimizers.pdf`
Authors: Yang, Chengrun, Wang, Xuezhi, Lu, Yifeng, Liu, Hanxiao, Le, Quoc V., Zhou, Denny, Chen, Xinyun

## Summary

This source is best read as an optimization method about Large Language Models as Optimizers. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.2.2 Prompt Optimization`, so its role is to support the survey thread around Prompt and instruction optimization, Benchmarks and evaluation, and Agent architecture and planning.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, tools, APIs, or executable actions, and model or policy behavior, and the main improvement signal is reward or preference signal, environment feedback, and human or demonstration signal.

Core contribution cues from the PDF text:
- natural language
- language optimizers
- prompt optimization
- optimization step
- optimizers optimization

## Organized Topics

Survey taxonomy tags:
- Prompt optimization

Detected reading topics:
- Prompt and instruction optimization
- Benchmarks and evaluation
- Agent architecture and planning
- Self-evolution and self-improvement
- Workflow and orchestration
- Software/code agents
- Scientific and domain agents
- Self-play and evolutionary search

Key terms to track:
- natural language
- language optimizers
- prompt optimization
- optimization step
- optimizers optimization
- previously generated
- movie recommendation
- leverage language
- language optimization
- optimization prompting
- prompting opro
- opro simple

## Evolution Map

What appears to evolve:
- prompt or instruction set
- tools, APIs, or executable actions
- model or policy behavior
- reward model, verifier, or evaluator
- curriculum, tasks, or training data

Feedback or optimization signal:
- reward or preference signal
- environment feedback
- human or demonstration signal
- verbal/self-reflection feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.2.2 Prompt Optimization` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: optimization method.

Benchmarks, datasets, or environments mentioned:
- GSM8K

Section outline from the PDF:
- No clean section headings were detected from the PDF text extraction.

## Study Notes

- Problem framing: understand why `Large Language Models as Optimizers` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, tools, APIs, or executable actions, and model or policy behavior.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
