# DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines

Source label: DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines
Survey section: 3. What to Evolve? > 3.2.2 Prompt Optimization
Source URL: https://arxiv.org/abs/2310.03714
Local PDF: `pdfs/033-dspy-compiling-declarative-language-model-calls-into-self-improving-pipelines.pdf`
Authors: Khattab, Omar, Singhvi, Arnav, Maheshwari, Paridhi, Zhang, Zhiyuan, Santhanam, Keshav, Vardhamanan, Sri, Haq, Saiful, Sharma, Ashutosh, Joshi, Thomas T., Moazam, Hanna, Miller, Heather, Zaharia, Matei et al.

## Summary

This source is best read as a research method or empirical study about Compiling Declarative Language Model Calls into Self-Improving Pipelines. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.2.2 Prompt Optimization`, so its role is to support the survey thread around Prompt and instruction optimization, Software/code agents, and Workflow and orchestration.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, workflow or agent graph, and tools, APIs, or executable actions, and the main improvement signal is human or demonstration signal, tool or code execution signal, and retrieval/memory signal.

Core contribution cues from the PDF text:
- dspy modules
- declarative modules
- dspy programming
- dspy programs
- existing pipelines

## Organized Topics

Survey taxonomy tags:
- Prompt optimization
- Self-improvement

Detected reading topics:
- Prompt and instruction optimization
- Software/code agents
- Workflow and orchestration
- Tool use and action execution
- Self-evolution and self-improvement
- Agent architecture and planning
- Memory evolution
- Benchmarks and evaluation

Key terms to track:
- dspy modules
- declarative modules
- dspy programming
- dspy programs
- existing pipelines
- pipelines dspy
- any dspy
- minutes compiling
- com dspy
- text transformation
- prompting techniques
- chain thought

## Evolution Map

What appears to evolve:
- prompt or instruction set
- workflow or agent graph
- tools, APIs, or executable actions
- model or policy behavior
- memory or knowledge store
- world model or environment representation

Feedback or optimization signal:
- human or demonstration signal
- tool or code execution signal
- retrieval/memory signal
- verbal/self-reflection feedback
- environment feedback

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.2.2 Prompt Optimization` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned:
- HotPotQA
- MATH

Section outline from the PDF:
- No clean section headings were detected from the PDF text extraction.

## Study Notes

- Problem framing: understand why `DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, workflow or agent graph, and tools, APIs, or executable actions.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
