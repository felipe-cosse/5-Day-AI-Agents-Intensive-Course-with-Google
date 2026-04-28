# Bleu: a Method for Automatic Evaluation of Machine Translation

Source label: Bleu: a Method for Automatic Evaluation of Machine Translation
Survey section: 8. Future Directions > 8.1 Personalize AI Agents
Source URL: https://aclanthology.org/P02-1040/
Local PDF: `pdfs/153-bleu-a-method-for-automatic-evaluation-of-machine-translation.pdf`

## Summary

This source is best read as a benchmark/evaluation resource about a Method for Automatic Evaluation of Machine Translation. In the Self-Evolving Agents survey it sits under `8. Future Directions > 8.1 Personalize AI Agents`, so its role is to support the survey thread around Benchmarks and evaluation, Embodied, web, and mobile agents, and Tool use and action execution.

For course notes, focus on how the work represents improvement in agents: the likely evolving object is tools, APIs, or executable actions, model or policy behavior, and reward model, verifier, or evaluator, and the main improvement signal is human or demonstration signal, and reward or preference signal.

Core contribution cues from the PDF text:
- machine translation
- automatic machine
- candidate translation
- modified n-gram
- n-gram precision

## Organized Topics

Survey taxonomy tags:
- Agents
- Personalization

Detected reading topics:
- Benchmarks and evaluation
- Embodied, web, and mobile agents
- Tool use and action execution
- Software/code agents
- Self-play and evolutionary search
- Reward, feedback, and verification

Key terms to track:
- machine translation
- automatic machine
- candidate translation
- modified n-gram
- n-gram precision
- human evaluations
- reference translations
- unigram precision
- evaluations machine
- modified unigram
- candidate achieves
- achieves modified

## Evolution Map

What appears to evolve:
- tools, APIs, or executable actions
- model or policy behavior
- reward model, verifier, or evaluator

Feedback or optimization signal:
- human or demonstration signal
- reward or preference signal

Reading angle for this course:
- Connect the paper to the survey question: what part of an agent changes over time, and what evidence shows the change is useful?
- Compare this source against neighboring papers in `8. Future Directions > 8.1 Personalize AI Agents` to see whether it evolves model behavior, memory, prompts, tools, workflows, or evaluation.

## Methods, Artifacts, And Evaluation

Contribution type: benchmark/evaluation resource.

Benchmarks, datasets, or environments mentioned: not clearly detected from the extracted text.

Section outline from the PDF:
- Abstract
- 1 Introduction
- 1 So we call our method the bilingual evaluation understudy,
- 2 The Baseline BLEU Metric
- 3 As a guide to the eye, we have underlined the important
- 4 B LEU only needs to match human judgment when averaged
- 6 Using the geometric average also yields slightly stronger
- 2.2.2 Sentence brevity penalty
- 3 The BLEU Evaluation
- 4 The Human Evaluation
- 5 BLEU vs The Human Evaluation
- 6 Conclusion

## Study Notes

- Problem framing: understand why `Bleu: a Method for Automatic Evaluation of Machine Translation` matters for agents that learn, adapt, or evaluate themselves over repeated interactions.
- Mechanism to inspect: trace where feedback enters the system and whether it changes tools, APIs, or executable actions, model or policy behavior, and reward model, verifier, or evaluator.
- Evidence to inspect in the PDF: look for experiment tables, ablations, benchmark definitions, or qualitative trajectories that prove improvement is not just a single lucky sample.
- Production concern: check whether the method depends on fragile self-evaluation, expensive rollouts, hidden human labels, web/tool access, or benchmark-specific assumptions.

## Questions For Review

- What exactly changes after each iteration, episode, or training round?
- Is the feedback external, self-generated, human-provided, reward-based, or tool-execution based?
- Does the work improve a real agent loop, or only an isolated model/prompt/evaluation component?
- What metric would fail first if this method were used in a production agent?
- How does this paper refine the Self-Evolving Agents survey taxonomy?
