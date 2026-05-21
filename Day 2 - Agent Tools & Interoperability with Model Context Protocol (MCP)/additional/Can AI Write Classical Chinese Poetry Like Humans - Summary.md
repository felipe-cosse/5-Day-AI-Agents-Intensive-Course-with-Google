# Can AI Write Classical Chinese Poetry Like Humans - Summary

Source: https://arxiv.org/pdf/2401.04952
ArXiv ID: `2401.04952`
Title: Can AI Write Classical Chinese Poetry like Humans? An Empirical Study Inspired by Turing Test
Authors: Zekun Deng, Hao Yang, and Jun Wang
PDF saved as: `Can AI Write Classical Chinese Poetry Like Humans.pdf`
Version inspected: arXiv v1, dated January 10, 2024
Pages: 8
Saved for: Day 2 - Agent Tools & Interoperability with MCP, additional reading

## Executive Summary

This paper asks whether AI can write classical Chinese poetry at a level that humans cannot reliably distinguish from human-authored poetry. Instead of trying to define what makes a poem "good," the authors focus on distinguishability: if human judges cannot reliably tell AI poems apart from real human poems, then the AI has achieved a meaningful level of human-like poetic generation.

The authors propose ProFTAP, short for Probabilistic Feigenbaum Test for AI-generated Poetry. It is inspired by the Turing test and Feigenbaum test, but instead of asking judges for a binary human-or-machine answer, it asks them to assign a probability that each poem was written by a real human. The authors apply ProFTAP to several proprietary and open-source LLMs and find that a fine-tuned open-source model, Qwen-72B-Poet, generated classical Chinese poems nearly indistinguishable from ancient human poems in their experiment.

## Why This Matters for Day 2

Day 2 focuses on tools and agent interoperability, but this paper is useful background because it shows what foundation models can do without external tools: they can generate sophisticated creative text. That makes the contrast clearer. Models may be impressive at generation, but agentic systems need tools when they must retrieve data, verify claims, act in the world, or connect to external systems.

The paper is also relevant to evaluation. It shows that judging AI capability often requires task-specific evaluation design. For creative work, simple automatic metrics such as BLEU or perplexity are not enough. The authors build a human-centered evaluation protocol that measures whether generated outputs are distinguishable from expert human outputs.

## Research Question

The paper centers on one question:

- Can AI compose classical Chinese poetry as well as humans?

The authors argue that this is hard to answer directly because poetry quality is subjective and historically disputed. Instead of measuring "goodness," they measure whether AI-generated poems are distinguishable from human-authored poems.

## ProFTAP Evaluation Framework

ProFTAP evaluates AI-generated poetry through a probabilistic human-judgment process.

The procedure:

1. Collect real human-authored poems and their titles.
2. Ask each AI model to generate poems using the same titles.
3. Post-process model outputs and remove or regenerate plagiarized poems.
4. Mix human and AI poems together.
5. Ask human judges to assign each poem a probability from 0.0 to 1.0 indicating how likely it is human-authored.
6. Calculate ROC/AUC for each model against human poems.
7. Use Wilcoxon signed-rank tests to evaluate whether AI and human scores differ significantly.

The key metric is AUC:

- AUC near 0.5 means human judges cannot reliably distinguish AI poems from human poems.
- Higher AUC means the model's poems are easier to distinguish from human poems.

## Why ProFTAP Is Different

The authors argue ProFTAP improves on prior poetry evaluation methods in three ways:

- It is more objective than asking judges to rate subjective dimensions such as poeticness, aesthetics, or coherence.
- It requires less human effort because judges provide one probability score instead of multiple separate ratings.
- It is more interpretable than automatic metrics such as BLEU, perplexity, embedding similarity, or diversity scores.

Compared with earlier Feigenbaum-test-style poetry evaluation, ProFTAP uses probability estimates rather than yes/no labels, enabling more detailed statistical analysis.

## Experimental Setup

The authors evaluate classical Chinese poetry generation.

Key setup details:

- 13 human judges participated.
- Most judges had higher education backgrounds relevant to classical Chinese poetics.
- 110 poem titles were randomly selected from Souyun, a large public classical Chinese poetry database.
- The authors tested 10 AI systems.
- Models were prompted to write classical poems under the given titles.
- Generated poems were checked against the Souyun database for plagiarism.

Models evaluated include:

- GPT-3.5
- GPT-4
- Ernie-Bot-4.0
- Qwen-72B-Chat
- Qwen-14B-Chat
- Yi-34B-Chat
- ChatGLM3-6B
- Xunzi-7B-Chat
- Jiuge
- Qwen-72B-Poet

Qwen-72B-Poet was fine-tuned from Qwen-72B-Chat-Int4 on Tang dynasty poetry data using QLoRA.

## Main Results

The strongest result was Qwen-72B-Poet:

- AUC: 0.541
- Wilcoxon p-value: 0.058

Because its AUC is close to 0.5 and the p-value is not statistically significant under conventional thresholds, the authors conclude that judges could not reliably distinguish Qwen-72B-Poet poems from human-authored poems in this setup.

Other notable results:

- Jiuge, a specialized non-LLM poetry system, outperformed most tested LLMs.
- Xunzi-7B-Chat performed well, suggesting continual pre-training on ancient Chinese corpora helps.
- GPT-4 outperformed GPT-3.5 substantially.
- Ernie-Bot-4.0 underperformed GPT-4.
- Larger scale did not guarantee better poetry generation. For example, Yi-34B-Chat underperformed Qwen-14B-Chat.
- A fine-tuned open-source model outperformed GPT-4 on this specific task.

## Discussion Findings

The authors further analyze visible poetic features that might help humans identify AI poems.

They focus on:

- Line length
- Character repetition
- Whether poems follow common 5-character or 7-character line patterns

Findings:

- Removing AI poems with unusual line lengths generally made AI poems harder to distinguish from human poems.
- Character repetition mattered less.
- Some models tended to generate more 7-character poems than 5-character poems.
- Better prompting might improve some models, but the paper leaves that for future work.

## Limitations

The paper is narrow by design.

Important limitations:

- It focuses on classical Chinese poetry, not poetry in general.
- It tests distinguishability, not absolute artistic value.
- Results depend on the judge pool, poem sample, prompt, post-processing, and model versions.
- The authors acknowledge that stronger prompting methods may improve weaker models.
- Qwen-72B-Poet sometimes recited training-set poems when the title and form appeared in training data, which the authors identify as an issue for future work.

## Practical Takeaways

- Creative generation can be evaluated by distinguishability when quality is subjective.
- Human-centered evaluation remains important for creative and cultural tasks.
- Fine-tuning on domain-specific data can outperform general-purpose frontier models in narrow domains.
- Open-source models can be highly competitive when adapted to the task.
- Model size alone is not a reliable predictor of quality.
- Prompt design, training data, post-processing, and anti-plagiarism checks materially affect results.
- Evaluation frameworks should match the task rather than relying only on generic automatic metrics.

## Connection to Agent Tools and MCP

This paper mainly evaluates pure generation, not tool use. That makes it a useful contrast with Day 2:

- For creative text generation, the model itself may be enough.
- For grounded, verifiable, or action-oriented work, agents need tools.
- Evaluation must be task-specific, whether the task is poetry generation, code generation, or tool-using agent behavior.
- Anti-plagiarism checks in the paper are an example of an external validation step that could be exposed as a tool in a broader agent workflow.
- Human judgment in ProFTAP is a human-in-the-loop evaluation pattern, similar in spirit to high-stakes agent approval workflows.

In an MCP-style system, a poetry-generation agent might use tools for corpus retrieval, style checking, plagiarism detection, meter/rhyme validation, translation, and human review. The paper shows that even creative AI benefits from external evaluation and validation around the model.
