# A Survey on Curriculum Learning

Source label: A Survey on Curriculum Learning
Survey section: 2. Definitions and Foundations
Source URL: https://arxiv.org/abs/2010.13166
Local PDF: `pdfs/006-a-survey-on-curriculum-learning.pdf`
Authors: Wang, Xin, Chen, Yudong, Zhu, Wenwu

## Summary

This source is best read as a survey or roadmap about A Survey on Curriculum Learning. In the Self-Evolving Agents survey it sits under `2. Definitions and Foundations`, so its role is to support the survey thread around Curriculum and data generation, Self-play and evolutionary search, and Workflow and orchestration.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is model or policy behavior, curriculum, tasks, or training data, and tools, APIs, or executable actions, and the main improvement signal is human or demonstration signal, reward or preference signal, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- machine learning
- curriculum learning
- trainer curriculum
- curriculum design
- self-paced learning

## Organized Topics

Survey taxonomy tags:
- Curriculum learning

Detected reading topics:
- Curriculum and data generation
- Self-play and evolutionary search
- Workflow and orchestration
- Benchmarks and evaluation
- Self-evolution and self-improvement
- Tool use and action execution
- Embodied, web, and mobile agents
- Scientific and domain agents

Key terms to track:
- machine learning
- curriculum learning
- trainer curriculum
- curriculum design
- self-paced learning
- difficulty measurer
- training scheduler
- training strategy
- learning training
- learning easier
- learning transfer
- learning concepts

## Evolution Map

What appears to evolve:
- model or policy behavior
- curriculum, tasks, or training data
- tools, APIs, or executable actions
- workflow or agent graph

Feedback or optimization signal:
- human or demonstration signal
- reward or preference signal
- verbal/self-reflection feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `2. Definitions and Foundations` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: survey or roadmap.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- 3 A NALYSIS ON E FFECTIVENESS OF CL AND
- 4.2.1 Common Types of Predefined Difficulty Measurer
- 4.2.2 Common Types of Predefined Training Scheduler
- 4.3.3 RL Teacher
- 4.3.4 Other Automatic CL

## Study Notes

- Problem framing: understand why `A Survey on Curriculum Learning` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes model or policy behavior, curriculum, tasks, or training data, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
