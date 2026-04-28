# Voyager: An Open-Ended Embodied Agent with Large Language Models

Source label: Voyager: An Open-Ended Embodied Agent with Large Language Models
Survey section: 3. What to Evolve? > 3.3 Tools
Source URL: https://arxiv.org/abs/2305.16291
Local PDF: `pdfs/034-voyager-an-open-ended-embodied-agent-with-large-language-models.pdf`
Authors: Wang, Guanzhi, Xie, Yuqi, Jiang, Yunfan, Mandlekar, Ajay, Xiao, Chaowei, Zhu, Yuke, Fan, Linxi, Anandkumar, Anima

## Summary

This source is best read as an agent framework or system about An Open-Ended Embodied Agent with Large Language Models. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.3 Tools`, so its role is to support the survey thread around Tool use and action execution, Software/code agents, and Memory evolution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is memory or knowledge store, tools, APIs, or executable actions, and prompt or instruction set, and the main improvement signal is environment feedback, verbal/self-reflection feedback, and tool or code execution signal.

Core contribution cues from the PDF text:
- automatic curriculum
- skill library
- learning agent
- iterative prompting
- prompting mechanism

## Organized Topics

Survey taxonomy tags:
- Tool use
- Agents

Detected reading topics:
- Tool use and action execution
- Software/code agents
- Memory evolution
- Embodied, web, and mobile agents
- Agent architecture and planning
- Self-evolution and self-improvement
- Reward, feedback, and verification
- Prompt and instruction optimization

Key terms to track:
- automatic curriculum
- skill library
- learning agent
- iterative prompting
- prompting mechanism
- voyager consists
- figure voyager
- lifelong learning
- crafting table
- voyager llm-powered
- llm-powered embodied
- embodied lifelong

## Evolution Map

What appears to evolve:
- memory or knowledge store
- tools, APIs, or executable actions
- prompt or instruction set
- curriculum, tasks, or training data
- world model or environment representation
- model or policy behavior

Feedback or optimization signal:
- environment feedback
- verbal/self-reflection feedback
- tool or code execution signal
- retrieval/memory signal
- human or demonstration signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.3 Tools` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned:
- MineDojo
- Minecraft

Section outline from the PDF:
- Abstract
- Introduction
- Method
- Experiments
- Related work
- Conclusion

## Study Notes

- Problem framing: understand why `Voyager: An Open-Ended Embodied Agent with Large Language Models` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes memory or knowledge store, tools, APIs, or executable actions, and prompt or instruction set.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
