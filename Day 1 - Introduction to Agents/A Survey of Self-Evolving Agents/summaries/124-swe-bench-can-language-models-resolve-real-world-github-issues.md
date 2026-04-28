# SWE-bench: Can Language Models Resolve Real-World GitHub Issues?

Source label: SWE-bench: Can Language Models Resolve Real-World GitHub Issues?
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/abs/2310.06770.pdf
Local PDF: `pdfs/124-swe-bench-can-language-models-resolve-real-world-github-issues.pdf`
Authors: Jimenez, Carlos E., Yang, John, Wettig, Alexander, Yao, Shunyu, Pei, Kexin, Press, Ofir, Narasimhan, Karthik

## Summary

This source is best read as a benchmark/evaluation resource about Can Language Models Resolve Real-World GitHub Issues?. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Software/code agents, Benchmarks and evaluation, and Memory evolution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, model or policy behavior, and memory or knowledge store, and the main improvement signal is retrieval/memory signal, tool or code execution signal, and environment feedback.

Core contribution cues from the PDF text:
- github issues
- pull requests
- software engineering
- simplest issues
- resolve issues

## Organized Topics

Survey taxonomy tags:
- Agents
- Self-evolution

Detected reading topics:
- Software/code agents
- Benchmarks and evaluation
- Memory evolution
- Tool use and action execution
- Curriculum and data generation
- Workflow and orchestration
- Prompt and instruction optimization
- Embodied, web, and mobile agents

Key terms to track:
- github issues
- pull requests
- software engineering
- simplest issues
- resolve issues
- python repositories
- language outpaced
- find real-world
- real-world software
- generation language
- language end
- end swe-bench

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- model or policy behavior
- memory or knowledge store
- prompt or instruction set
- world model or environment representation
- workflow or agent graph

Feedback or optimization signal:
- retrieval/memory signal
- tool or code execution signal
- environment feedback
- human or demonstration signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- HumanEval
- SWE-bench
- SWE-Bench

Section outline from the PDF:
- 3 Evaluation
- 4 Results
- 1 Input
- 2 Generates
- Results

## Study Notes

- Problem framing: understand why `SWE-bench: Can Language Models Resolve Real-World GitHub Issues?` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, model or policy behavior, and memory or knowledge store.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
