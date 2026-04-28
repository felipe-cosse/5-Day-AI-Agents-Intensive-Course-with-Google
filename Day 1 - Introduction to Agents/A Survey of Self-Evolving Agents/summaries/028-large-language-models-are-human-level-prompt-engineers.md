# Large Language Models Are Human-Level Prompt Engineers

Source label: Large Language Models Are Human-Level Prompt Engineers
Survey section: 3. What to Evolve? > 3.2.2 Prompt Optimization
Source URL: https://arxiv.org/abs/2211.01910
Local PDF: `pdfs/028-large-language-models-are-human-level-prompt-engineers.pdf`
Authors: Zhou, Yongchao, Muresanu, Andrei Ioan, Han, Ziwen, Paster, Keiran, Pitis, Silviu, Chan, Harris, Ba, Jimmy

## Summary

This source is best read as a research method or empirical study about Large Language Models Are Human-Level Prompt Engineers. In the Self-Evolving Agents survey it sits under `3. What to Evolve? > 3.2.2 Prompt Optimization`, so its role is to support the survey thread around Prompt and instruction optimization, Software/code agents, and Self-play and evolutionary search.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is prompt or instruction set, tools, APIs, or executable actions, and model or policy behavior, and the main improvement signal is human or demonstration signal, reward or preference signal, and tool or code execution signal.

Core contribution cues from the PDF text:
- natural language
- automatic prompt
- prompt engineer
- instruction candidates
- antonym word

## Organized Topics

Survey taxonomy tags:
- Prompt optimization

Detected reading topics:
- Prompt and instruction optimization
- Software/code agents
- Self-play and evolutionary search
- Benchmarks and evaluation
- Curriculum and data generation
- Workflow and orchestration
- Tool use and action execution
- Self-evolution and self-improvement

Key terms to track:
- natural language
- automatic prompt
- prompt engineer
- instruction candidates
- antonym word
- language instructions
- human prompt
- language prompt
- language program
- published conference
- conference iclr
- program synthesis

## Evolution Map

What appears to evolve:
- prompt or instruction set
- tools, APIs, or executable actions
- model or policy behavior
- workflow or agent graph
- curriculum, tasks, or training data

Feedback or optimization signal:
- human or demonstration signal
- reward or preference signal
- tool or code execution signal
- self-play or population signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `3. What to Evolve? > 3.2.2 Prompt Optimization` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: research method or empirical study.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- No clean section headings were detected from the PDF text extraction.

## Study Notes

- Problem framing: understand why `Large Language Models Are Human-Level Prompt Engineers` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes prompt or instruction set, tools, APIs, or executable actions, and model or policy behavior.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
