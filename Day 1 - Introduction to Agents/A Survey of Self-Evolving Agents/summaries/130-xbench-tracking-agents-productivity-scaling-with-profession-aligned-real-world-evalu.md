# xbench: Tracking Agents Productivity Scaling with Profession-Aligned Real-World Evaluations

Source label: xbench: Tracking Agents Productivity Scaling with Profession-Aligned Real-World Evaluations
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://www.arxiv.org/abs/2506.13651.pdf
Local PDF: `pdfs/130-xbench-tracking-agents-productivity-scaling-with-profession-aligned-real-world-evalu.pdf`
Authors: Chen, Kaiyuan, Ren, Yixin, Liu, Yang, Hu, Xiaobo, Tian, Haotong, Xie, Tianbao, Liu, Fangfu, Zhang, Haoye, Liu, Hongzhang, Gong, Yuan, Sun, Chen, Hou, Han et al.

## Summary

This source is best read as a benchmark/evaluation resource about Tracking Agents Productivity Scaling with Profession-Aligned Real-World Evaluations. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Benchmarks and evaluation, Agent architecture and planning, and Tool use and action execution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, reward model, verifier, or evaluator, and memory or knowledge store, and the main improvement signal is human or demonstration signal, reward or preference signal, and environment feedback.

Core contribution cues from the PDF text:
- domain-specific agents
- technological maturity
- domain agents
- agent product
- listed alphabetically

## Organized Topics

Survey taxonomy tags:
- Agents
- Self-evolution

Detected reading topics:
- Benchmarks and evaluation
- Agent architecture and planning
- Tool use and action execution
- Reward, feedback, and verification
- Embodied, web, and mobile agents
- Scientific and domain agents
- Workflow and orchestration
- Software/code agents

Key terms to track:
- domain-specific agents
- technological maturity
- domain agents
- agent product
- listed alphabetically
- university chinese
- university xbench
- productivity value
- productivity commercial
- profession-aligned define
- real-world demands
- domain-specific evaluations

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- reward model, verifier, or evaluator
- memory or knowledge store
- world model or environment representation
- workflow or agent graph
- model or policy behavior

Feedback or optimization signal:
- human or demonstration signal
- reward or preference signal
- environment feedback
- verbal/self-reflection feedback
- retrieval/memory signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- No clean section headings were detected from the PDF text extraction.

## Study Notes

- Problem framing: understand why `xbench: Tracking Agents Productivity Scaling with Profession-Aligned Real-World Evaluations` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, reward model, verifier, or evaluator, and memory or knowledge store.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
