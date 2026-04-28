# A Survey of Personalization: From RAG to Agent

Source label: A Survey of Personalization: From RAG to Agent
Survey section: 8. Future Directions > 8.1 Personalize AI Agents
Source URL: https://arxiv.org/abs/2504.10147
Local PDF: `pdfs/151-a-survey-of-personalization-from-rag-to-agent.pdf`
Authors: Li, Xiaopeng, Jia, Pengyue, Xu, Derong, Wen, Yi, Zhang, Yingyi, Zhang, Wenlin, Wang, Wanyu, Wang, Yichao, Du, Zhaocheng, Li, Xiangyang, Liu, Yong, Guo, Huifeng et al.

## Summary

This source is best read as a survey or roadmap about From RAG to Agent. In the Self-Evolving Agents survey it sits under `8. Future Directions > 8.1 Personalize AI Agents`, so its role is to support the survey thread around Agent architecture and planning, Memory evolution, and Workflow and orchestration.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is memory or knowledge store, workflow or agent graph, and tools, APIs, or executable actions, and the main improvement signal is retrieval/memory signal, reward or preference signal, and environment feedback.

Core contribution cues from the PDF text:
- hong kong
- rag agent
- personalization rag
- city university
- university hong

## Organized Topics

Survey taxonomy tags:
- Agents
- Personalization

Detected reading topics:
- Agent architecture and planning
- Memory evolution
- Workflow and orchestration
- Tool use and action execution
- Self-play and evolutionary search
- Prompt and instruction optimization
- Self-evolution and self-improvement
- Reward, feedback, and verification

Key terms to track:
- hong kong
- rag agent
- personalization rag
- city university
- university hong
- kong hong
- agent workflows
- noah ark
- ark lab
- lab huawei
- huawei china
- survey personalization

## Evolution Map

What appears to evolve:
- memory or knowledge store
- workflow or agent graph
- tools, APIs, or executable actions
- prompt or instruction set
- reward model, verifier, or evaluator
- model or policy behavior

Feedback or optimization signal:
- retrieval/memory signal
- reward or preference signal
- environment feedback
- tool or code execution signal
- human or demonstration signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `8. Future Directions > 8.1 Personalize AI Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: survey or roadmap.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- INTRODUCTION
- Methods
- CONCLUSION

## Study Notes

- Problem framing: understand why `A Survey of Personalization: From RAG to Agent` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes memory or knowledge store, workflow or agent graph, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
