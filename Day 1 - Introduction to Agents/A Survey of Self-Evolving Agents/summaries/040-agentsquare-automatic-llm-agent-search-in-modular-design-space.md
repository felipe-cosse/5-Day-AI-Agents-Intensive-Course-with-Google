# AgentSquare: Automatic LLM Agent Search in Modular Design Space

Source label: AgentSquare: Automatic LLM Agent Search in Modular Design Space
Survey section: 3. What to Evolve? > 3.3 Tools
Source URL: https://arxiv.org/abs/2410.06153.pdf
Local PDF: `pdfs/040-agentsquare-automatic-llm-agent-search-in-modular-design-space.pdf`
Authors: Shang, Yu, Li, Yu, Zhao, Keyu, Ma, Likai, Liu, Jiahe, Xu, Fengli, Li, Yong

## Summary

This source is best read as an agent framework or system about Automatic LLM Agent Search in Modular Design Space. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.3 Tools`, so its role is to support the survey thread around Agent architecture and planning, Self-play and evolutionary search, and Tool use and action execution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, memory or knowledge store, and prompt or instruction set, and the main improvement signal is retrieval/memory signal, human or demonstration signal, and verbal/self-reflection feedback.

Core contribution cues from the PDF text:
- design space
- modular design
- agent search
- agent designs
- modularized agent

## Organized Topics

Survey taxonomy tags:
- Tool use
- Agents

Detected reading topics:
- Agent architecture and planning
- Self-play and evolutionary search
- Tool use and action execution
- Prompt and instruction optimization
- Workflow and orchestration
- Memory evolution
- Benchmarks and evaluation
- Reward, feedback, and verification

Key terms to track:
- design space
- modular design
- agent search
- agent designs
- modularized agent
- novel agent
- called agentsquare
- module evolution
- search molas
- planning reasoning
- reasoning tool
- space novel

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- memory or knowledge store
- prompt or instruction set
- workflow or agent graph
- reward model, verifier, or evaluator
- world model or environment representation

Feedback or optimization signal:
- retrieval/memory signal
- human or demonstration signal
- verbal/self-reflection feedback
- environment feedback
- self-play or population signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.3 Tools` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- WebShop
- ALFWorld
- ToolBench
- Minecraft

Section outline from the PDF:
- Evaluation
- Abstract
- Method
- 0.60 Memory: Voyager
- 0.35 Voyager Step Back CoT CoT-SC
- 0.4 AgentSquare
- 0.6 CoT-SC
- 0.05 HuggingGPT
- 0.22 Replace the tooluse module with
- 0.3 Replace

## Study Notes

- Problem framing: understand why `AgentSquare: Automatic LLM Agent Search in Modular Design Space` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, memory or knowledge store, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
