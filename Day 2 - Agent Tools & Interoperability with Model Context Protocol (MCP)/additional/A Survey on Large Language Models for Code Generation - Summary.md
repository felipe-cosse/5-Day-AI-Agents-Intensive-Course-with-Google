# A Survey on Large Language Models for Code Generation - Summary

Source: https://arxiv.org/pdf/2406.00515
ArXiv ID: `2406.00515`
Title: A Survey on Large Language Models for Code Generation
Authors: Juyong Jiang, Fan Wang, Jiasi Shen, Sungju Kim, and Sunghun Kim
PDF saved as: `A Survey on Large Language Models for Code Generation.pdf`
Version inspected: arXiv v2, dated November 10, 2024
Pages: 70
Saved for: Day 2 - Agent Tools & Interoperability with MCP, additional reading

## Executive Summary

This survey reviews the state of large language models for code generation, especially natural-language-to-code tasks. It explains how Code LLMs evolved from early rule-based and grammar-based systems into Transformer-based models that can generate, complete, translate, repair, summarize, and test code. The paper organizes the field around the full lifecycle of a Code LLM: data curation, data synthesis, pre-training, instruction tuning, reinforcement learning from feedback, prompt engineering, repository-level generation, retrieval-augmented generation, autonomous coding agents, evaluation, alignment, and applications.

The paper's central message is that Code LLMs have made rapid progress, but practical software development remains harder than benchmark-style function generation. HumanEval performance is nearly saturated, while more realistic settings such as repository-level tasks, dependency-heavy problems, GitHub issue resolution, and BigCodeBench still expose major limitations. The paper argues that future progress depends on better data, better evaluation, repository-scale context handling, retrieval, agent workflows, safety, and alignment with developer expectations.

## Why This Matters for Day 2

Day 2 focuses on tools and interoperability. This paper shows a concrete domain where tools are not optional: code-generation agents need access to repositories, documentation, tests, package APIs, terminals, search, execution environments, and version-control systems.

The paper's discussion of retrieval-augmented code generation and autonomous coding agents maps directly to MCP-style thinking:

- Retrieval gives code models access to external, current, task-specific context.
- Agents use tools, memory, planning, and action loops to solve multi-step software tasks.
- Evaluation needs to include execution, tests, and repository-level behavior, not only generated text.
- Security and governance matter because generated code can introduce vulnerabilities, leak data, or execute harmful operations.

## Scope of the Survey

The survey focuses primarily on code generation, defined as generating source code from natural-language descriptions. It also touches adjacent tasks such as:

- Code completion
- Code translation
- Code repair
- Test generation
- Code summarization
- Code search
- Bug detection
- Repository-level code generation

The paper aims to bridge the gap between natural language processing research and software engineering practice.

## Taxonomy

The paper proposes a taxonomy for Code LLM research across the full model lifecycle:

- Data curation and processing
- Data synthesis
- Pre-training
- Instruction tuning
- Reinforcement learning with feedback
- Prompt engineering
- Repository-level and long-context generation
- Retrieval-augmented generation
- Autonomous coding agents
- Evaluation
- Code LLM alignment
- Applications

This taxonomy is useful because code generation is not just a model problem. It depends on training data, feedback, retrieval, execution, evaluation, tool use, and developer workflows.

## Key Technical Themes

### Data Curation and Synthesis

Code LLM performance depends heavily on large, diverse, high-quality code datasets. The paper discusses pre-training corpora, instruction-tuning data, and benchmarks such as HumanEval, MBPP, APPS, CodeContests, DS-1000, SWE-bench, and BigCodeBench.

Synthetic data is important because high-quality instruction data for code can be scarce. Methods such as self-instruct, evol-instruct, and model-generated coding exercises help expand training sets, but their quality must be filtered carefully.

### Pre-Training and Instruction Tuning

Most modern Code LLMs use Transformer architectures. Some are general-purpose models that perform well on code, while others are code-specialized models such as StarCoder, Code Llama, DeepSeek-Coder, CodeQwen, CodeGemma, and WizardCoder.

Instruction tuning is consistently important. The paper reports that instruction-tuned models usually outperform their base pretrained versions because they better follow developer instructions and task formats.

### Reinforcement Learning with Feedback

Reinforcement learning can use feedback from humans, compilers, interpreters, tests, or execution results. In code generation, execution feedback is especially useful because generated code can be run and checked.

The paper treats this as a path toward higher-quality and more aligned code, though it also notes the cost and complexity of reinforcement learning workflows.

### Prompt Engineering

Prompting remains a practical way to improve code output without retraining models. The survey covers techniques such as self-debugging, reflection, self-evolution, test-based prompting, and iterative repair.

For developers, this means that agent behavior can often be improved by designing better task instructions, examples, feedback loops, and execution checks.

### Repository-Level and Long-Context Generation

Real software tasks often require understanding multiple files, dependencies, APIs, project conventions, and prior design decisions. Function-level code generation is much easier than repository-level software engineering.

The paper identifies repository-scale code generation as a key challenge because models must reason across larger context, internal dependencies, external packages, and project-specific patterns.

### Retrieval-Augmented Code Generation

Retrieval-augmented code generation uses external code snippets, documentation, repository files, web search, execution feedback, or other knowledge sources to improve generated code.

The paper highlights retrieval as a way to address:

- Hallucination
- Outdated package/API knowledge
- Missing repository context
- Lack of traceable reasoning

However, retrieval introduces tradeoffs:

- Poor retrieved context can harm output quality.
- Retrieved code must be integrated correctly with the query.
- Too much retrieved context increases context-window pressure.
- Over-reliance on retrieved material can miss the user's real intent.

### Autonomous Coding Agents

The survey describes autonomous coding agents as LLM-based systems with planning, memory, tool use, and action execution. These agents can decompose goals, call APIs or tools, run code, inspect errors, revise outputs, and coordinate multiple roles.

Examples discussed include:

- AgentCoder
- MetaGPT
- CodeAct
- AutoCodeRover
- Devin
- OpenDevin
- SWE-agent
- L2MAC

This section is especially relevant to agent tool design. Coding agents need structured access to tools such as calendars, calculators, code interpreters, shell commands, search, file systems, test runners, and repositories. The paper notes that prompt design, context length, number of agents, and toolsets still need refinement as task complexity increases.

## Evaluation

The paper divides evaluation into three broad categories:

- Metrics-based evaluation
- Human evaluation
- LLM-as-a-judge evaluation

### Metrics

Early metrics such as Exact Match, BLEU, ROUGE, and METEOR are fast but weak for code because they do not fully capture functional correctness. CodeBLEU improves on this by including syntax and data-flow information, but execution-based metrics are more meaningful.

Common execution-based metrics include:

- `pass@k`
- `n@k`
- Test case average
- Execution accuracy
- `pass@t`

The paper notes that these metrics depend heavily on test quality and often miss maintainability, readability, vulnerability, efficiency, style, and execution stability.

### Human Evaluation

Human evaluation is still important for judging style, maintainability, repository-level quality, and developer usefulness. It is more flexible than automatic metrics but expensive, slower, harder to reproduce, and affected by evaluator bias.

### LLM-as-a-Judge

Using another LLM as an evaluator can scale evaluation and provide explanations, but it introduces risks such as position bias, verbosity bias, self-enhancement bias, and limited reasoning reliability.

## Empirical Findings

The paper compares models on HumanEval, MBPP, and BigCodeBench.

Main findings:

- The gap between open-source and closed-source Code LLMs is narrowing.
- Model size generally helps, but smaller instruction-tuned code models can outperform larger models.
- Instruction tuning provides large gains over base models.
- HumanEval is nearly saturated and no longer sufficient as a primary measure of progress.
- MBPP and BigCodeBench expose more practical and challenging coding capability gaps.

The paper highlights models such as Claude-3.5-Sonnet, GPT-4o, DeepSeek-Coder-V2-Instruct, Qwen2.5-Coder-Instruct, Codestral, Code Llama, StarCoder, and CodeGemma.

## Alignment and Risk

The paper argues that aligning Code LLMs is even more critical than ordinary text generation because users may execute generated code. Bad or malicious code can cause direct harm.

Risks include:

- Malware infection
- Data loss
- Unauthorized access
- Resource abuse
- Privacy breaches
- System damage
- Network spread
- Financial loss
- Legal consequences

The authors organize Code LLM alignment around five principles, called GREST:

- Green: Reduce energy use, carbon footprint, and resource waste.
- Responsibility: Address fairness, accountability, legal compliance, misuse prevention, and user education.
- Efficiency: Improve training, inference, latency, and computational cost.
- Safety: Prevent vulnerable, harmful, or privacy-leaking code.
- Trustworthiness: Improve reliability, transparency, testing, documentation, and user confidence.

## Real-World Applications

The paper surveys coding assistants already integrated into developer workflows, including:

- GitHub Copilot
- CodeGeeX
- Amazon CodeWhisperer
- Codeium
- Huawei CodeArts Snap
- Tabnine
- Replit

These tools support code completion, generation, explanation, translation, bug fixing, refactoring, documentation, unit-test generation, codebase search, and IDE-based chat.

## Challenges and Opportunities

The paper identifies several major open problems:

- Improve complex code generation at repository and software scale.
- Build architectures better tuned to programming language structure.
- Curate higher-quality code datasets for pre-training and fine-tuning.
- Create realistic benchmarks and richer metrics beyond HumanEval.
- Support low-resource, low-level, and domain-specific programming languages.
- Keep models current as libraries, frameworks, APIs, and best practices evolve.
- Ensure generated code is safe and aligned with human preferences.

The largest gap is between academic benchmarks and practical development. Real-world coding involves messy repositories, dependencies, evolving APIs, style constraints, tests, build systems, and security requirements.

## Practical Takeaways

- Code generation is one of the clearest examples of LLMs becoming useful through tools.
- Benchmark success does not automatically translate to real software engineering ability.
- Retrieval is essential for current APIs, documentation, repository context, and traceability.
- Autonomous coding agents require planning, memory, tool use, execution feedback, and iterative repair.
- Evaluation should include tests, execution, repository-level tasks, security, readability, maintainability, and human usefulness.
- Instruction tuning and high-quality data strongly affect model performance.
- Generated code must be treated as untrusted until reviewed, tested, and scanned.
- MCP-style tool governance matters because coding agents can interact with files, terminals, repositories, package managers, and deployment systems.

## Connection to MCP and Agent Tools

A coding agent is a strong use case for MCP-style interoperability. It may need standardized access to:

- Repository files
- Search and documentation
- Test runners
- Code interpreters
- Build tools
- Package metadata
- Issue trackers
- Pull requests
- Security scanners
- Human approval gates

The paper's discussion of autonomous coding agents reinforces the need for clear tool contracts, scoped access, concise tool outputs, execution feedback, and auditability. In production, coding agents should not have broad unrestricted access to terminals, repositories, secrets, or deployment systems. Their tools should be explicitly permissioned, logged, and reviewed.
