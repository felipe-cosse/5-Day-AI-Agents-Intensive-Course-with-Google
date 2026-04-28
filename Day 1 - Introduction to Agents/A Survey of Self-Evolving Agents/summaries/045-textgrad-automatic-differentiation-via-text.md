# TextGrad: Automatic "Differentiation" via Text

Source label: TextGrad: Automatic "Differentiation" via Text
Survey section: 3. What to Evolve? > 3.4 Architecture
Source URL: https://arxiv.org/abs/2406.07496.pdf
Local PDF: `pdfs/045-textgrad-automatic-differentiation-via-text.pdf`
Authors: Yuksekgonul, Mert, Bianchi, Federico, Boen, Joseph, Liu, Sheng, Huang, Zhi, Guestrin, Carlos, Zou, James

## Summary

This source is best read as a research method or empirical study about Automatic "Differentiation" via Text. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.4 Architecture`, so its role is to support the survey thread around Prompt and instruction optimization, Software/code agents, and Reward, feedback, and verification.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, tools, APIs, or executable actions, and workflow or agent graph, and the main improvement signal is verbal/self-reflection feedback, environment feedback, and reward or preference signal.

Core contribution cues from the PDF text:
- automatic differentiation
- ext rad
- differentiation text
- stanford edu
- question answering

## Organized Topics

Survey taxonomy tags:
- Self-evolving agents

Detected reading topics:
- Prompt and instruction optimization
- Software/code agents
- Reward, feedback, and verification
- Self-evolution and self-improvement
- Benchmarks and evaluation
- Tool use and action execution
- Workflow and orchestration
- Agent architecture and planning

Key terms to track:
- automatic differentiation
- ext rad
- differentiation text
- stanford edu
- question answering
- natural language
- text feedback
- textual feedback
- neural networks
- section optimize
- count get
- get balance

## Evolution Map

What appears to evolve:
- prompt or instruction set
- tools, APIs, or executable actions
- workflow or agent graph
- world model or environment representation
- reward model, verifier, or evaluator

Feedback or optimization signal:
- verbal/self-reflection feedback
- environment feedback
- reward or preference signal
- human or demonstration signal
- tool or code execution signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.4 Architecture` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- MATH
- LeetCode

Section outline from the PDF:
- 1 D EPARTMENT OF C OMPUTER S CIENCE , S TANFORD U NIVERSITY
- 2 D EPARTMENT OF B IOMEDICAL D ATA S CIENCE , S TANFORD U NIVERSITY
- 3 C HAN Z UCKERBERG B IOHUB
- Abstract
- Introduction
- Results
- Method
- Related work
- Discussion

## Study Notes

- Problem framing: understand why `TextGrad: Automatic "Differentiation" via Text` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, tools, APIs, or executable actions, and workflow or agent graph.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
