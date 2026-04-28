# ReAct - Paper Summary

Source page: https://arxiv.org/abs/2210.03629
Source PDF: https://arxiv.org/pdf/2210.03629
Original requested URL: `chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://arxiv.org/pdf/2210.03629`
Saved PDF: `react-reasoning-acting-paper.pdf`
Title: ReAct: Synergizing Reasoning and Acting in Language Models
Authors: Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, and Yuan Cao
Venue: ICLR 2023
arXiv: 2210.03629v3
Latest paper version read: March 10, 2023
Pages: 33
Project site: https://react-lm.github.io/

## Executive Summary

This paper introduces ReAct, a prompting framework that makes language models generate reasoning traces and task-specific actions in an interleaved loop.

The core idea is simple: instead of asking the model only to reason, or only to act, ReAct makes it alternate between thinking, taking an action, observing the result, and then thinking again. This lets the model use reasoning to plan better actions and use external observations to ground future reasoning.

ReAct is a central paper for agent design because it turns language-model prompting into an agent loop:

1. Think about the task.
2. Choose an action.
3. Observe the environment.
4. Update the plan.
5. Continue until done.

This pattern directly connects to tool use, retrieval, web navigation, embodied agents, and modern orchestration frameworks.

## Core Idea

ReAct combines two capabilities that were often studied separately:

| Capability | Typical method | Limitation |
| --- | --- | --- |
| Reasoning | Chain-of-thought prompting | Can hallucinate because it relies on internal knowledge only. |
| Acting | Action generation or tool use | Can fail because the model does not explicitly plan, track state, or recover from mistakes. |

ReAct interleaves both:

```text
Thought -> Action -> Observation -> Thought -> Action -> Observation -> ...
```

The model can produce:

- Thoughts: natural-language reasoning that does not directly change the environment.
- Actions: tool calls or environment actions.
- Observations: external feedback returned by the environment or tool.

## Why ReAct Matters

ReAct enables two complementary flows.

| Flow | Meaning |
| --- | --- |
| Reason to act | The model uses reasoning to decide what action to take next. |
| Act to reason | The model uses external observations to ground or update its reasoning. |

This is stronger than chain-of-thought alone because the model can look up missing information instead of inventing it. It is also stronger than acting alone because the model can explain, plan, track subgoals, and recover from failed actions.

## Formal Agent Framing

The paper describes an agent interacting with an environment over time.

- The agent receives an observation.
- It chooses an action.
- The action changes the environment or returns new information.
- The accumulated context contains observations, actions, and thoughts.

ReAct augments the action space with language. A thought is treated like an internal action: it updates the model's context, but does not directly affect the outside environment.

Useful thoughts can:

- Decompose a goal.
- Create a plan.
- Extract important details from observations.
- Track progress.
- Decide the next subgoal.
- Handle exceptions.
- Reformulate a search.
- Synthesize the final answer.

## Benchmarks

The paper evaluates ReAct on four main tasks.

| Category | Benchmark | What it tests |
| --- | --- | --- |
| Question answering | HotpotQA | Multi-hop reasoning over Wikipedia-style knowledge. |
| Fact verification | FEVER | Decide whether evidence supports, refutes, or cannot verify a claim. |
| Text-based household environment | ALFWorld | Long-horizon planning and action in a simulated household. |
| Web navigation / shopping | WebShop | Search, compare, and choose products from a realistic shopping environment. |

## Knowledge-Intensive Reasoning Tasks

For HotpotQA and FEVER, ReAct uses a simple Wikipedia API with three actions.

| Action | Purpose |
| --- | --- |
| `search[entity]` | Search for an entity page and return initial information or similar entities. |
| `lookup[string]` | Find the next sentence in the current page containing a string. |
| `finish[answer]` | Stop and return the final answer. |

The action space is intentionally simple. The point is not to use a state-of-the-art retriever, but to test whether the model can use reasoning to decide what to retrieve next.

## Prompting Methods Compared

The paper compares several approaches.

| Method | Description |
| --- | --- |
| Standard | Direct answer prompting without reasoning or actions. |
| CoT | Chain-of-thought reasoning without external actions. |
| CoT-SC | Chain-of-thought with self-consistency voting across multiple samples. |
| Act | Tool/action use without reasoning thoughts. |
| ReAct | Interleaved thoughts, actions, and observations. |
| ReAct + CoT-SC | Hybrid methods that fall back between grounded acting and internal reasoning. |

## HotpotQA And FEVER Results

With PaLM-540B prompting:

| Method | HotpotQA EM | FEVER Accuracy |
| --- | ---: | ---: |
| Standard | 28.7 | 57.1 |
| CoT | 29.4 | 56.3 |
| CoT-SC | 33.4 | 60.4 |
| Act | 25.7 | 58.9 |
| ReAct | 27.4 | 60.9 |
| CoT-SC -> ReAct | 34.2 | 64.6 |
| ReAct -> CoT-SC | 35.1 | 62.0 |

Main takeaways:

- ReAct consistently beats act-only prompting, showing that reasoning improves tool use.
- ReAct beats CoT on FEVER, where accurate retrieved evidence is especially important.
- CoT slightly beats ReAct on HotpotQA, where flexible internal reasoning can help.
- Hybrid ReAct and CoT-SC methods perform best overall.
- ReAct is more grounded than CoT because it can retrieve external information instead of relying only on internal memory.

## Hallucination And Failure Modes

The paper manually analyzes HotpotQA trajectories.

ReAct strengths:

- More factual and grounded.
- Lower hallucination in successful trajectories.
- Easier for humans to inspect.

CoT strengths:

- More flexible reasoning structure.
- Fewer failures from bad search results.

Important failure modes for ReAct:

- The model can repeat previous actions or thoughts.
- A poor search result can derail the reasoning path.
- The model may fail to recover from an uninformative observation.

Important failure mode for CoT:

- Hallucinated facts and reasoning traces are common because the model does not consult an external source.

## Fine-Tuning Result

The paper also explores fine-tuning smaller PaLM models on 3,000 correctly solved trajectories generated by ReAct and other methods.

The main finding is that ReAct becomes especially strong when fine-tuned. Prompting small models with ReAct is hard because they must learn both reasoning and acting from only a few examples. But after fine-tuning, ReAct performs better than standard, CoT, and act-only methods.

The authors argue this happens because ReAct teaches a more generalizable skill: how to reason and interact with an external source, instead of memorizing isolated facts.

## Interactive Decision-Making Tasks

The paper tests ReAct on two long-horizon environments.

### ALFWorld

ALFWorld is a text-based simulated household environment. The model must complete tasks such as finding, cleaning, heating, cooling, or placing objects.

ReAct thoughts help the model:

- Break a high-level instruction into subgoals.
- Track what has already been done.
- Infer likely object locations using commonsense.
- Decide what to try next.
- Recover when the environment does not respond as expected.

Results:

- Best act-only prompting: 45% success.
- Best ReAct prompting: 71% success.
- Best BUTLER imitation-learning baseline: 37% success.

The paper reports that ReAct outperforms imitation and reinforcement learning baselines by an absolute success-rate improvement of 34 percentage points on ALFWorld.

### WebShop

WebShop is an online shopping benchmark with real product text. The agent must choose a product satisfying a user instruction.

ReAct helps the model:

- Identify important product attributes.
- Compare noisy product descriptions.
- Decide which options matter.
- Know when it has enough information to buy.

Results:

| Method | Score | Success Rate |
| --- | ---: | ---: |
| Act | 62.3 | 30.1 |
| ReAct | 66.6 | 40.0 |
| Imitation learning | 59.9 | 29.1 |
| Imitation + reinforcement learning | 62.4 | 28.7 |
| Human expert | 82.1 | 59.6 |

ReAct improves success rate by about 10 percentage points over the previous best baseline, but still remains well below expert humans.

## ReAct vs Chain-of-Thought

| Dimension | Chain-of-Thought | ReAct |
| --- | --- | --- |
| Reasoning | Yes | Yes |
| External information | No, unless manually included in prompt | Yes, through actions and observations |
| Tool use | No | Yes |
| Grounding | Weaker | Stronger |
| Flexibility | High | Sometimes constrained by action loop |
| Debuggability | Better than direct answer | Better, because thoughts, actions, and observations are visible |
| Agent relevance | Useful for planning | Directly maps to agent orchestration |

The best practical conclusion is not that ReAct replaces CoT. The paper shows that combining internal reasoning with external retrieval can outperform either alone.

## Limitations

The paper identifies several limitations and risks.

- Complex tasks with large action spaces may need more demonstrations than fit in the context window.
- Prompt-only ReAct can be difficult for smaller models.
- ReAct can get stuck repeating thoughts or actions.
- Bad tool results can derail the trajectory.
- ReAct is still far below supervised state of the art on knowledge-intensive QA tasks.
- Connecting language models to real-world actions can create safety risks.
- Future work needs stronger training data, multi-task training, and possibly reinforcement learning.

## Relevance To The Agents Course

ReAct is one of the clearest bridges between prompting and agents.

| Agent concept | ReAct connection |
| --- | --- |
| Tool use | Actions are explicit tool calls or environment commands. |
| Orchestration | The agent loop alternates thought, action, and observation. |
| Planning | Thoughts decompose goals and choose next steps. |
| Memory / state | The trajectory acts as working memory. |
| Grounding | Observations inject external facts into the reasoning process. |
| Evaluation | The full trajectory can be inspected, not only the final answer. |
| Debugging | Failures can be traced to reasoning, action choice, tool output, or recovery logic. |
| Safety | External action spaces need limits and guardrails. |

## Practical Takeaways

- Use ReAct-style prompting when an agent must gather information or interact with an environment.
- Keep the action space simple, explicit, and safe.
- Include examples showing the full trajectory, not only the final answer.
- Use thoughts to plan, track progress, reformulate searches, and handle failed observations.
- Evaluate both the final answer and the trajectory.
- Combine ReAct with other methods such as self-consistency when internal reasoning and external evidence are both useful.
- Add guardrails before connecting ReAct-style agents to real APIs, websites, money movement, private data, or physical systems.

## Study Notes

Key terms:

- ReAct: reasoning and acting interleaved in one trajectory.
- Thought: a language reasoning step used to update the model's context.
- Action: an external command, tool call, or environment operation.
- Observation: feedback returned from the environment after an action.
- Act-only prompting: action generation without reasoning traces.
- CoT: chain-of-thought reasoning without external action.
- CoT-SC: chain-of-thought self-consistency, using multiple sampled reasoning paths and majority vote.

Questions to review:

1. Why does ReAct reduce hallucination compared with chain-of-thought alone?
2. Why does act-only prompting fail on long-horizon tasks?
3. What are the tradeoffs between CoT and ReAct on HotpotQA?
4. Why do hybrid ReAct and CoT-SC methods perform well?
5. How does ReAct map to a modern agent loop with tools?
6. What guardrails are needed before ReAct-style agents can operate in real production environments?

## One-Sentence Memory Hook

ReAct turns a language model into a simple agent loop by interleaving reasoning, action, and observation so the model can plan, use tools, and update its next step from external feedback.
