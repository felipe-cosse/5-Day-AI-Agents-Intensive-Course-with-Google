# Retrieval Models Aren't Tool-Savvy: Benchmarking Tool Retrieval for Large Language Models

Source label: Retrieval Models Aren't Tool-Savvy: Benchmarking Tool Retrieval for Large Language Models
Survey section: 3. What to Evolve? > 3.3 Tools
Source URL: https://arxiv.org/abs/2503.01763
Local PDF: `pdfs/041-retrieval-models-aren-t-tool-savvy-benchmarking-tool-retrieval-for-large-language-mo.pdf`
Authors: Shi, Zhengliang, Wang, Yuhan, Yan, Lingyong, Ren, Pengjie, Wang, Shuaiqiang, Yin, Dawei, Ren, Zhaochun

## Summary

This source is best read as a benchmark/evaluation resource about Retrieval Models Aren't Tool-Savvy: Benchmarking Tool Retrieval for Large Language Models. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.3 Tools`, so its role is to support the survey thread around Tool use and action execution, Benchmarks and evaluation, and Memory evolution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, memory or knowledge store, and prompt or instruction set, and the main improvement signal is retrieval/memory signal, reward or preference signal, and human or demonstration signal.

Core contribution cues from the PDF text:
- tool retrieval
- tool learning
- aren tool-savvy
- tool-savvy benchmarking
- benchmarking tool

## Organized Topics

Survey taxonomy tags:
- Tool use
- Evaluation benchmark

Detected reading topics:
- Tool use and action execution
- Benchmarks and evaluation
- Memory evolution
- Curriculum and data generation
- Prompt and instruction optimization
- Agent architecture and planning
- Embodied, web, and mobile agents
- Workflow and orchestration

Key terms to track:
- tool retrieval
- tool learning
- aren tool-savvy
- tool-savvy benchmarking
- benchmarking tool
- information retrieval
- pass rate
- retrieval aren
- retrieval language
- diverse retrieval
- retrieval performance
- target tools

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- memory or knowledge store
- prompt or instruction set
- model or policy behavior
- curriculum, tasks, or training data
- reward model, verifier, or evaluator

Feedback or optimization signal:
- retrieval/memory signal
- reward or preference signal
- human or demonstration signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.3 Tools` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- HotPotQA
- ToolBench
- ROUGE
- ROUGE-L

Section outline from the PDF:
- Introduction
- Abstract
- Related work
- 7.1 Poor retrieval leads to poor tool-use agents
- Discussion
- Conclusion

## Study Notes

- Problem framing: understand why `Retrieval Models Aren't Tool-Savvy: Benchmarking Tool Retrieval for Large Language Models` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, memory or knowledge store, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
