# Personalization of Large Language Models: A Survey

Source label: Personalization of Large Language Models: A Survey
Survey section: 8. Future Directions > 8.1 Personalize AI Agents
Source URL: https://arxiv.org/abs/2411.00027
Local PDF: `pdfs/148-personalization-of-large-language-models-a-survey.pdf`
Authors: Zhang, Zhehao, Rossi, Ryan A., Kveton, Branislav, Shao, Yijia, Yang, Diyi, Zamani, Hamed, Dernoncourt, Franck, Barrow, Joe, Yu, Tong, Kim, Sungchul, Zhang, Ruiyi, Gu, Jiuxiang et al.

## Summary

This source is best read as a survey or roadmap about Personalization of Large Language Models: A Survey. In the Self-Evolving Agents survey it sits under `8. Future Directions > 8.1 Personalize AI Agents`, so its role is to support the survey thread around Benchmarks and evaluation, Self-play and evolutionary search, and Tool use and action execution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, prompt or instruction set, and memory or knowledge store, and the main improvement signal is reward or preference signal, retrieval/memory signal, and human or demonstration signal.

Core contribution cues from the PDF text:
- facets personalization
- personalization language
- notions personalization
- personalization defining
- personalization granularity

## Organized Topics

Survey taxonomy tags:
- Agents
- Personalization

Detected reading topics:
- Benchmarks and evaluation
- Self-play and evolutionary search
- Tool use and action execution
- Self-evolution and self-improvement
- Scientific and domain agents
- Reward, feedback, and verification
- Curriculum and data generation
- Prompt and instruction optimization

Key terms to track:
- facets personalization
- personalization language
- notions personalization
- personalization defining
- personalization granularity
- wide range
- text generation
- language survey
- language recently
- personalization usage
- granularity personalization
- personalization personalization

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- prompt or instruction set
- memory or knowledge store
- reward model, verifier, or evaluator
- model or policy behavior
- world model or environment representation

Feedback or optimization signal:
- reward or preference signal
- retrieval/memory signal
- human or demonstration signal
- environment feedback
- verbal/self-reflection feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `8. Future Directions > 8.1 Personalize AI Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: survey or roadmap.

Benchmarks, datasets, or environments mentioned:
- ROUGE

Section outline from the PDF:
- Abstract
- Introduction
- evaluation
- Discussion
- Conclusion

## Study Notes

- Problem framing: understand why `Personalization of Large Language Models: A Survey` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, prompt or instruction set, and memory or knowledge store.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
