# AgentCoder: Multi-Agent-based Code Generation with Iterative Testing and Optimisation

Source label: AgentCoder: Multi-Agent-based Code Generation with Iterative Testing and Optimisation
Survey section: 6.2 Specialized Domain Evolution
Source URL: https://arxiv.org/abs/2312.13010
Local PDF: `pdfs/111-agentcoder-multi-agent-based-code-generation-with-iterative-testing-and-optimisation.pdf`
Authors: Huang, Dong, Zhang, Jie M., Luck, Michael, Bu, Qingwen, Qing, Yuhao, Cui, Heming

## Summary

This source is best read as an agent framework or system about Multi-Agent-based Code Generation with Iterative Testing and Optimisation. In the Self-Evolving Agents survey it sits under `6.2 Specialized Domain Evolution`, so its role is to support the survey thread around Software/code agents, Agent architecture and planning, and Multi-agent collaboration.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is world model or environment representation, tools, APIs, or executable actions, and prompt or instruction set, and the main improvement signal is tool or code execution signal, verbal/self-reflection feedback, and human or demonstration signal.

Core contribution cues from the PDF text:
- code generation
- programmer agent
- executor agent
- designer agent
- test designer

## Organized Topics

Survey taxonomy tags:
- Multi-agent systems
- Agents
- Coding agents

Detected reading topics:
- Software/code agents
- Agent architecture and planning
- Multi-agent collaboration
- Workflow and orchestration
- Reward, feedback, and verification
- Tool use and action execution
- Self-evolution and self-improvement
- Prompt and instruction optimization

Key terms to track:
- code generation
- programmer agent
- executor agent
- designer agent
- test designer
- code test
- test cases
- test executor
- agent test
- generation effective
- test generation
- agentcoder multi-agent

## Evolution Map

What appears to evolve:
- world model or environment representation
- tools, APIs, or executable actions
- prompt or instruction set
- workflow or agent graph
- reward model, verifier, or evaluator
- model or policy behavior

Feedback or optimization signal:
- tool or code execution signal
- verbal/self-reflection feedback
- human or demonstration signal
- environment feedback
- retrieval/memory signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `6.2 Specialized Domain Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- HumanEval
- MBPP

Section outline from the PDF:
- Abstract
- Introduction
- Related Work
- Evaluation
- Conclusion

## Study Notes

- Problem framing: understand why `AgentCoder: Multi-Agent-based Code Generation with Iterative Testing and Optimisation` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes world model or environment representation, tools, APIs, or executable actions, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
