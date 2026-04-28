# QuantAgent: Seeking Holy Grail in Trading by Self-Improving Large Language Model

Source label: QuantAgent: Seeking Holy Grail in Trading by Self-Improving Large Language Model
Survey section: 6.2 Specialized Domain Evolution
Source URL: https://arxiv.org/abs/2402.03755
Local PDF: `pdfs/112-quantagent-seeking-holy-grail-in-trading-by-self-improving-large-language-model.pdf`
Authors: Wang, Saizhuo, Yuan, Hang, Ni, Lionel M., Guo, Jian

## Summary

This source is best read as an agent framework or system about Seeking Holy Grail in Trading by Self-Improving Large Language Model. In the Self-Evolving Agents survey it sits under `6.2 Specialized Domain Evolution`, so its role is to support the survey thread around Agent architecture and planning, Self-evolution and self-improvement, and Reward, feedback, and verification.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is memory or knowledge store, prompt or instruction set, and tools, APIs, or executable actions, and the main improvement signal is verbal/self-reflection feedback, retrieval/memory signal, and reward or preference signal.

Core contribution cues from the PDF text:
- knowledge base
- quantagent seeking
- seeking holy
- holy grail
- grail trading

## Organized Topics

Survey taxonomy tags:
- Agents
- Self-improvement

Detected reading topics:
- Agent architecture and planning
- Self-evolution and self-improvement
- Reward, feedback, and verification
- Tool use and action execution
- Workflow and orchestration
- Software/code agents
- Memory evolution
- Benchmarks and evaluation

Key terms to track:
- knowledge base
- quantagent seeking
- seeking holy
- holy grail
- grail trading
- trading self-improving
- self-improving language
- autonomous agents
- loop agent
- agents domain-specific
- domain knowledge
- specialized domains

## Evolution Map

What appears to evolve:
- memory or knowledge store
- prompt or instruction set
- tools, APIs, or executable actions
- reward model, verifier, or evaluator
- model or policy behavior
- workflow or agent graph

Feedback or optimization signal:
- verbal/self-reflection feedback
- retrieval/memory signal
- reward or preference signal
- human or demonstration signal
- environment feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `6.2 Specialized Domain Evolution` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: agent framework or system.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Abstract

## Study Notes

- Problem framing: understand why `QuantAgent: Seeking Holy Grail in Trading by Self-Improving Large Language Model` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes memory or knowledge store, prompt or instruction set, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
