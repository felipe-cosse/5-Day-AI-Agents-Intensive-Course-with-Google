# Chain-of-Thought Prompting - Paper Summary

Source page: https://arxiv.org/abs/2201.11903
Source PDF: https://arxiv.org/pdf/2201.11903
Original requested URL: `chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://arxiv.org/pdf/2201.11903`
Saved PDF: `chain-of-thought-prompting-paper.pdf`
Title: Chain-of-Thought Prompting Elicits Reasoning in Large Language Models
Authors: Jason Wei, Xuezhi Wang, Dale Schuurmans, Maarten Bosma, Brian Ichter, Fei Xia, Ed H. Chi, Quoc V. Le, and Denny Zhou
Venue: NeurIPS 2022
arXiv: 2201.11903v6
Latest paper version read: January 10, 2023
Pages: 43

## Executive Summary

This paper introduces chain-of-thought prompting: a prompting technique where few-shot examples include intermediate natural-language reasoning steps before the final answer.

The key result is that large language models can solve substantially more reasoning problems when prompted to produce step-by-step reasoning. The effect is strongest for sufficiently large models and for tasks that require multiple reasoning steps, such as grade-school math word problems, commonsense reasoning, symbolic manipulation, and simple state tracking.

The paper is important for agent development because many agent loops depend on the same idea: break a goal into intermediate steps, reason about the next action, act, observe the result, and continue. Chain-of-thought prompting is one of the foundations behind later agent patterns such as ReAct, planning prompts, tool-use trajectories, and reasoning-and-action loops.

## Core Idea

Standard few-shot prompting gives the model examples of input and final output.

Chain-of-thought prompting gives the model examples of:

| Part | Meaning |
| --- | --- |
| Input | The problem or user request. |
| Chain of thought | Intermediate reasoning steps. |
| Output | The final answer. |

The model is then expected to produce both the intermediate reasoning path and the final answer for a new problem.

## Why It Helps

The paper gives four main reasons chain-of-thought prompting is useful.

- It decomposes multi-step problems into smaller intermediate steps.
- It allows the model to spend more generated tokens on harder problems.
- It creates an interpretable trace that can help humans inspect where reasoning failed.
- It works through prompting alone, without finetuning a new model checkpoint.

The paper is careful not to claim that the visible reasoning trace fully explains the model's internal computation. It is useful as a behavioral trace, but not guaranteed to be a faithful explanation of every internal model decision.

## Experimental Areas

The authors test chain-of-thought prompting on three broad categories.

| Category | Benchmarks / tasks | What it tests |
| --- | --- | --- |
| Arithmetic reasoning | GSM8K, SVAMP, ASDiv, AQuA, MAWPS | Multi-step math word problems. |
| Commonsense reasoning | CommonsenseQA, StrategyQA, Date Understanding, Sports Understanding, SayCan | Background knowledge, multi-hop reasoning, temporal reasoning, plausibility, and robot action planning. |
| Symbolic reasoning | Last-letter concatenation, coin flip state tracking | Manipulating symbols and tracking state across steps. |

## Models Evaluated

The paper evaluates several language-model families and sizes:

- GPT-3 / InstructGPT-style models.
- LaMDA.
- PaLM.
- UL2.
- Codex.

The most important pattern is scale. Chain-of-thought prompting does not reliably help small models. The benefit appears mainly at large scales, around the 100B-parameter range and above in the experiments.

## Arithmetic Reasoning Results

Arithmetic reasoning is the strongest part of the paper.

Important findings:

- On GSM8K, chain-of-thought prompting dramatically improves large-model performance.
- PaLM 540B improves from 17.9% with standard prompting to 56.9% with chain-of-thought prompting on GSM8K.
- GPT-3 175B improves from 15.6% to 46.9% on GSM8K.
- Codex improves from 19.7% to 63.1% on GSM8K.
- Gains are larger on harder multi-step problems than on simple one-step problems.
- Adding an external calculator to evaluate arithmetic expressions further improves some results.

The paper argues that natural-language reasoning steps help because the model often cannot translate a complex word problem directly into one equation. The intermediate language gives the model a way to preserve semantic details before doing the math.

## Commonsense Reasoning Results

The paper also shows improvements on several commonsense tasks.

For PaLM 540B:

| Task | Standard prompting | Chain-of-thought prompting | Notes |
| --- | ---: | ---: | --- |
| CommonsenseQA | 78.1% | 79.9% | Small gain. |
| StrategyQA | 68.6% | 77.8% | Clear multi-hop reasoning gain. |
| Date Understanding | 49.0% | 65.3% | Better temporal reasoning. |
| Sports Understanding | 80.5% | 95.4% | Strong plausibility improvement. |
| SayCan | 80.8% | 91.7% | Better mapping from instruction to robot actions. |

The takeaway is that chain-of-thought prompting is not only for math. It can help whenever the task benefits from intermediate language-based reasoning.

## Symbolic Reasoning Results

The symbolic tasks are simple but useful because they isolate step-by-step manipulation.

Tasks:

- Last-letter concatenation: take the last letters of names and concatenate them.
- Coin flip state tracking: track whether a coin is heads up after a series of flips and non-flips.

For PaLM 540B:

- Last-letter concatenation with two-word names improves from 7.6% to 99.4%.
- Three-word out-of-domain concatenation improves from 0.2% to 94.8%.
- Four-word out-of-domain concatenation improves from 0.0% to 63.0%.
- Coin flip state tracking improves strongly for longer out-of-domain sequences.

The important point is length generalization. When the model sees short examples with reasoning steps, larger models can sometimes apply the same procedure to longer examples.

## Ablations And Robustness

The authors test whether the gains come from something simpler than natural-language reasoning.

### Equation-Only Prompting

Prompting the model to output only equations helps on simple problems, but does not explain the gains on harder GSM8K-style problems. Natural-language intermediate reasoning is needed for interpreting the question.

### Variable Compute Only

The authors test whether simply giving the model more output tokens explains the gains. It does not. Extra token budget alone performs close to the standard prompting baseline.

### Reasoning After The Answer

Putting the reasoning after the answer also performs close to the baseline. This suggests that the model benefits from generating intermediate steps before deciding the final answer.

### Prompt Variation

Different annotators, different exemplar wording, and different exemplar sets still outperform standard prompting. There is variance, but the benefit does not depend on one exact prompt style.

## Limitations

The paper names several important limitations.

- Chain-of-thought prompting does not prove the model is reasoning in the same way humans reason.
- Generated reasoning can still be wrong, incomplete, or accidentally lead to a correct answer.
- The visible reasoning path is not guaranteed to be a faithful explanation of the model's internal process.
- The technique works best on very large models, which can be expensive to serve.
- Manually writing reasoning examples is cheap for few-shot prompting, but could become costly for finetuning datasets.
- Correctness still needs evaluation, especially when the reasoning trace contains factual or arithmetic errors.

## Relevance To The Agents Course

This paper connects directly to agent design.

| Agent concept | Connection to chain-of-thought prompting |
| --- | --- |
| Planning | Breaks a goal into intermediate reasoning steps. |
| Tool use | Helps the model decide what step or tool should come next. |
| ReAct-style loops | Reasoning traces can be interleaved with actions and observations. |
| Debugging | Intermediate steps make failures easier to inspect. |
| Evaluation | Trajectories can be judged, not only final answers. |
| Multi-agent systems | Planner, executor, and evaluator agents often exchange intermediate reasoning or task traces. |

Important production note: reasoning traces are useful for development and evaluation, but production systems still need guardrails, tool validation, final-answer checks, and metrics. A chain of thought is not a substitute for correctness.

## Practical Takeaways

- Use chain-of-thought-style examples for tasks that require multi-step reasoning.
- Expect the technique to help more on harder tasks than on direct lookup or one-step tasks.
- Do not assume it will help small models.
- Evaluate both final answers and intermediate trajectories.
- Add tools such as calculators, search, or retrieval when the task requires exact computation or factual grounding.
- Treat generated reasoning as a useful trace, not guaranteed truth.
- For agents, combine reasoning prompts with tool-use protocols, state management, and stopping conditions.

## Study Notes

Key terms:

- Chain of thought: intermediate natural-language reasoning steps leading to an answer.
- Few-shot prompting: giving examples in the prompt instead of finetuning.
- Emergent ability: a capability that appears mainly after model scale crosses a threshold.
- Standard prompting: examples include input and answer only.
- Trajectory: the sequence of reasoning, tool calls, observations, and responses in an agent run.

Questions to review:

1. Why does chain-of-thought prompting help more on multi-step problems than one-step problems?
2. Why is scale important for chain-of-thought prompting?
3. What is the difference between a useful reasoning trace and a faithful explanation?
4. How does chain-of-thought prompting connect to ReAct and agent orchestration?
5. Why should production agents still use tools and evaluation even when reasoning traces look convincing?

## One-Sentence Memory Hook

Chain-of-thought prompting shows that large language models can perform better on reasoning-heavy tasks when the prompt teaches them to work through intermediate steps before giving the final answer.
