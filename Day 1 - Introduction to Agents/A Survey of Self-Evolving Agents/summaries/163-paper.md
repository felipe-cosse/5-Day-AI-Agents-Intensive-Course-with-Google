# A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to Artificial Super Intelligence

Source label: paper
Survey section: Others
Source URL: https://arxiv.org/abs/2507.21046
Local PDF: `pdfs/163-paper.pdf`
Authors: Gao, Huan-ang, Geng, Jiayi, Hua, Wenyue, Hu, Mengkang, Juan, Xinzhe, Liu, Hongzhang, Liu, Shilong, Qiu, Jiahao, Qi, Xuan, Wu, Yiran, Wang, Hongru, Xiao, Han et al.

## Summary

This source is best read as a survey or roadmap about A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to Artificial Super Intelligence. In the Self-Evolving Agents survey it sits under `Others`, so its role is to support the survey thread around Agent architecture and planning, Self-evolution and self-improvement, and Tool use and action execution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is reward model, verifier, or evaluator, tools, APIs, or executable actions, and memory or knowledge store, and the main improvement signal is reward or preference signal, retrieval/memory signal, and self-play or population signal.

Core contribution cues from the PDF text:
- self-evolving agents
- agents evolve
- evolve evolve
- foundation agents
- developing self-evolving

## Organized Topics

Survey taxonomy tags:
- Agents
- Self-evolution

Detected reading topics:
- Agent architecture and planning
- Self-evolution and self-improvement
- Tool use and action execution
- Self-play and evolutionary search
- Reward, feedback, and verification
- Benchmarks and evaluation
- Embodied, web, and mobile agents
- Prompt and instruction optimization

Key terms to track:
- self-evolving agents
- agents evolve
- evolve evolve
- foundation agents
- developing self-evolving
- asi agents
- agents self-evolving
- super asi
- path super
- novel evolving
- survey self-evolving
- evolve path

## Evolution Map

What appears to evolve:
- reward model, verifier, or evaluator
- tools, APIs, or executable actions
- memory or knowledge store
- prompt or instruction set
- workflow or agent graph
- model or policy behavior

Feedback or optimization signal:
- reward or preference signal
- retrieval/memory signal
- self-play or population signal
- environment feedback
- human or demonstration signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `Others` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: survey or roadmap.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Abstract
- Introduction
- Methods
- Evaluation
- Method
- 1 Xh
- Limitations
- Conclusion

## Study Notes

- Problem framing: understand why `A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve on the Path to Artificial Super Intelligence` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes reward model, verifier, or evaluator, tools, APIs, or executable actions, and memory or knowledge store.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
