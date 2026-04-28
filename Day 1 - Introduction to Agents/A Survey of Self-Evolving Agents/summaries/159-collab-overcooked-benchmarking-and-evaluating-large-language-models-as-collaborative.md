# Collab-Overcooked: Benchmarking and Evaluating Large Language Models as Collaborative Agents

Source label: Collab-Overcooked: Benchmarking and Evaluating Large Language Models as Collaborative Agents
Survey section: 8. Future Directions > 8.4 Ecosystems of Multi-Agents
Source URL: https://arxiv.org/abs/2502.20073
Local PDF: `pdfs/159-collab-overcooked-benchmarking-and-evaluating-large-language-models-as-collaborative.pdf`
Authors: Sun, Haochen, Zhang, Shuwen, Niu, Lujie, Ren, Lei, Xu, Hao, Fu, Hao, Zhao, Fangkun, Yuan, Caixia, Wang, Xiaojie

## Summary

This source is best read as a benchmark/evaluation resource about Benchmarking and Evaluating Large Language Models as Collaborative Agents. In the Self-Evolving Agents survey it sits under `8. Future Directions > 8.4 Ecosystems of Multi-Agents`, so its role is to support the survey thread around Multi-agent collaboration, Agent architecture and planning, and Benchmarks and evaluation.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is reward model, verifier, or evaluator, world model or environment representation, and tools, APIs, or executable actions, and the main improvement signal is environment feedback, human or demonstration signal, and reward or preference signal.

Core contribution cues from the PDF text:
- e2e e2e
- collaborative agents
- evaluating llm-mas
- collaboration capabilities
- multi-agent llm-mas

## Organized Topics

Survey taxonomy tags:
- Multi-agent systems
- Agents
- Evaluation benchmark

Detected reading topics:
- Multi-agent collaboration
- Agent architecture and planning
- Benchmarks and evaluation
- Tool use and action execution
- Workflow and orchestration
- Self-evolution and self-improvement
- Reward, feedback, and verification
- Self-play and evolutionary search

Key terms to track:
- e2e e2e
- collaborative agents
- evaluating llm-mas
- collaboration capabilities
- multi-agent llm-mas
- llm-mas collab-overcooked
- collab-overcooked benchmarking
- benchmarking evaluating
- language agent
- different agents
- agents dimension
- collaboration capability

## Evolution Map

What appears to evolve:
- reward model, verifier, or evaluator
- world model or environment representation
- tools, APIs, or executable actions
- workflow or agent graph
- prompt or instruction set
- memory or knowledge store

Feedback or optimization signal:
- environment feedback
- human or demonstration signal
- reward or preference signal
- retrieval/memory signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `8. Future Directions > 8.4 Ecosystems of Multi-Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- Collab-Overcooked
- ROUGE
- ROUGE-L

Section outline from the PDF:
- Abstract
- Introduction
- Evaluation
- Related Work
- Conclusion
- Limitations

## Study Notes

- Problem framing: understand why `Collab-Overcooked: Benchmarking and Evaluating Large Language Models as Collaborative Agents` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes reward model, verifier, or evaluator, world model or environment representation, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
