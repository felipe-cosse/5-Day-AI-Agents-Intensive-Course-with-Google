# AI Achieves Silver-Medal Standard Solving IMO Problems - Summary

Source: https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level/
Published by: Google DeepMind
Date: July 25, 2024
Authors: AlphaProof and AlphaGeometry teams
Note from source: Google DeepMind later published AlphaProof methodology in Nature on November 12, 2025.
Saved for: Day 2 - Agent Tools & Interoperability with MCP, additional reading

## Executive Summary

Google DeepMind reports that two AI systems, AlphaProof and AlphaGeometry 2, solved four of the six problems from the 2024 International Mathematical Olympiad (IMO), reaching silver-medal-level performance. The combined system scored 28 out of 42 points, one point below the gold-medal threshold of 29 points.

The result matters because IMO problems require advanced mathematical reasoning, not just pattern matching or short factual recall. The systems solved problems in algebra, number theory, and geometry, including the hardest problem in the competition. The two combinatorics problems remained unsolved.

The work also shows a useful direction for AI agents: combining language models with formal tools, symbolic systems, search, and verification. This is not a pure chatbot result. It is an example of model-plus-tools architecture for high-stakes reasoning.

## Why This Matters for Day 2

Day 2 focuses on tools and interoperability. This DeepMind result is a strong example of why tools matter for agents.

AlphaProof uses Lean, a formal proof language, to verify mathematical reasoning. AlphaGeometry 2 combines a neural language model with a symbolic geometry engine. In both cases, the model is part of a larger system that can search, test, verify, and refine solutions.

The lesson for MCP-style systems is direct: when correctness matters, agents should not rely only on fluent natural-language reasoning. They need access to reliable external tools, structured environments, verifiers, domain engines, and evaluation loops.

## Main Result

The combined AlphaProof and AlphaGeometry 2 system:

- Solved 4 of 6 IMO 2024 problems.
- Scored 28 out of 42 total points.
- Received full credit on every problem it solved.
- Matched the top end of the silver-medal category.
- Finished one point below the gold-medal threshold.
- Solved problems in algebra, number theory, and geometry.
- Did not solve the two combinatorics problems.

The solutions were evaluated under IMO scoring rules by prominent mathematicians, including Prof. Sir Timothy Gowers and Dr. Joseph Myers.

## AlphaProof

AlphaProof is a reinforcement-learning system for formal mathematical reasoning.

Core features:

- It works in Lean, a formal proof language.
- It combines a pretrained language model with AlphaZero-style reinforcement learning.
- It searches for proof steps that can be formally verified.
- Verified proofs are used to improve the system over time.
- A Gemini-based model helps translate natural-language math problems into formal statements.

DeepMind trained AlphaProof by proving or disproving millions of formal math problems across different topics and difficulty levels. During the competition work, the training loop was also applied to self-generated variations of the contest problems.

AlphaProof solved:

- Two algebra problems.
- One number theory problem.
- The hardest problem in the 2024 IMO, which only five contestants solved.

## AlphaGeometry 2

AlphaGeometry 2 is an improved geometry-solving system.

Core features:

- It is a neuro-symbolic hybrid system.
- Its language model is based on Gemini.
- It was trained on much more synthetic data than the original AlphaGeometry.
- Its symbolic engine is about two orders of magnitude faster than the previous version.
- It uses a knowledge-sharing mechanism across search trees.

Before the 2024 IMO evaluation, AlphaGeometry 2 could solve 83% of historical IMO geometry problems from the previous 25 years, compared with 53% for the earlier AlphaGeometry system.

For IMO 2024, AlphaGeometry 2 solved the geometry problem after formalization, with DeepMind reporting a 19-second solve time.

## Important Caveats

The result is impressive, but it has constraints:

- The IMO problems were manually translated into formal mathematical language before the systems worked on them.
- Human competitors have two 4.5-hour exam sessions, while the systems solved one problem in minutes and took up to three days for others.
- The systems did not solve the combinatorics problems.
- The result depends on specialized architectures, not a general conversational model acting alone.
- The systems are closer to advanced reasoning pipelines than general-purpose autonomous mathematicians.

These caveats do not weaken the achievement, but they clarify what was demonstrated: strong progress in tool-assisted formal reasoning, not full replacement of human mathematical problem solving.

## Key Technical Insight

The most important technical pattern is verification-driven reasoning.

Natural-language models can produce plausible but incorrect reasoning. Formal systems such as Lean make it possible to check whether a proof is actually valid. AlphaProof uses this verification signal as part of a reinforcement-learning loop, so the system can improve by searching for and learning from formally correct proofs.

This is a central pattern for agent design:

- Generate candidate actions or solutions.
- Check them against a reliable environment or tool.
- Use the result as feedback.
- Iterate until a verified solution is found.

## Practical Takeaways

- Advanced reasoning improves when language models are paired with external tools.
- Formal verification can reduce hallucination in domains where correctness can be checked.
- Symbolic systems remain valuable when combined with neural models.
- Synthetic data can be powerful for specialized reasoning tasks.
- Benchmarks like the IMO are useful because they test deep reasoning under strict scoring.
- The best agent architectures may be hybrid systems rather than standalone LLM prompts.

## Connection to MCP and Agent Tools

This article maps well to the MCP theme because it shows why standardized tool access matters.

In an MCP-style architecture, a math agent might use tools for:

- Formalization into Lean.
- Proof search.
- Symbolic geometry reasoning.
- Verification of proof steps.
- Retrieval of prior theorems and lemmas.
- Benchmark scoring and evaluation.
- Human review of final answers.

The broader lesson is that agent interoperability is not just about convenience. It enables systems to connect models with specialized capabilities that make hard tasks more reliable, measurable, and correct.
