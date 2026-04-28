# AgentBench: Evaluating LLMs as Agents

Source label: AgentBench: Evaluating LLMs as Agents
Survey section: 7. Evaluation of Self-evolving Agents
Source URL: https://arxiv.org/abs/2308.03688.pdf
Local PDF: `pdfs/134-agentbench-evaluating-llms-as-agents.pdf`
Authors: Liu, Xiao, Yu, Hao, Zhang, Hanchen, Xu, Yifan, Lei, Xuanyu, Lai, Hanyu, Gu, Yu, Ding, Hangliang, Men, Kaiwen, Yang, Kejuan, Zhang, Shudan, Deng, Xiang et al.

## Summary

This source is best read as a benchmark/evaluation resource about Evaluating LLMs as Agents. In the Self-Evolving Agents survey it sits under `7. Evaluation of Self-evolving Agents`, so its role is to support the survey thread around Agent architecture and planning, Tool use and action execution, and Benchmarks and evaluation.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, prompt or instruction set, and model or policy behavior, and the main improvement signal is environment feedback, reward or preference signal, and human or demonstration signal.

Core contribution cues from the PDF text:
- agent ench
- agents agent
- valuating agents
- agents xiao
- distinct environments

## Organized Topics

Survey taxonomy tags:
- Agents
- Self-evolution

Detected reading topics:
- Agent architecture and planning
- Tool use and action execution
- Benchmarks and evaluation
- Software/code agents
- Prompt and instruction optimization
- Embodied, web, and mobile agents
- Self-evolution and self-improvement
- Workflow and orchestration

Key terms to track:
- agent ench
- agents agent
- valuating agents
- agents xiao
- distinct environments
- published conference
- conference iclr
- interactive environments
- web browsing
- web shopping
- knowledge graph
- digital card

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- prompt or instruction set
- model or policy behavior
- world model or environment representation
- workflow or agent graph
- reward model, verifier, or evaluator

Feedback or optimization signal:
- environment feedback
- reward or preference signal
- human or demonstration signal
- verbal/self-reflection feedback
- tool or code execution signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `7. Evaluation of Self-evolving Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned:
- AgentBench

Section outline from the PDF:
- 29 API-based and open-sourced (OSS) LLMs shows that, while top commercial
- 2.44 API-based
- 2.32 Commercial
- 8 Distinct Environments

## Study Notes

- Problem framing: understand why `AgentBench: Evaluating LLMs as Agents` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, prompt or instruction set, and model or policy behavior.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
