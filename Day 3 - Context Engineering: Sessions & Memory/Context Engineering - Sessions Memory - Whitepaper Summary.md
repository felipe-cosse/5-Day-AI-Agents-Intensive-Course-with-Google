# Context Engineering: Sessions, Memory - Whitepaper Summary

Source page: https://www.kaggle.com/whitepaper-context-engineering-sessions-and-memory
Local PDF: `Context Engineering - Sessions Memory.pdf`
Authors: Kimberly Milam and Antonio Gulli
Publication date: November 2025
Pages: 72

## Executive Summary

This whitepaper explains how to make LLM agents stateful, personal, and persistent through context engineering. The core argument is that LLMs are stateless by default: every model call only knows what the application supplies in that request. To build useful agents, developers must dynamically assemble the right operating instructions, tools, evidence, conversation state, and memories for every turn.

The paper centers on two connected systems:

- Sessions: the low-latency container for the current conversation, including chronological events and short-term working state.
- Memory: the long-term persistence layer that extracts, consolidates, stores, and retrieves important knowledge across sessions.

Sessions govern the "now"; memory governs continuity over time. A production agent needs both, plus careful boundaries for privacy, latency, storage, and evaluation.

## Core Concepts

### Context Engineering

Context engineering is the runtime discipline of constructing the full payload sent to the model. It goes beyond prompt engineering, which mostly focuses on static instructions. Context engineering selects and prepares all relevant inputs for the current task.

The context payload can include:

- System instructions that define behavior, persona, and constraints.
- Tool definitions and schemas.
- Few-shot examples.
- Long-term memories.
- RAG documents and external knowledge.
- Tool and sub-agent outputs.
- Artifacts such as files or images.
- Conversation history.
- Scratchpad or temporary state.
- The user's latest prompt.

The main risk is context rot: as the prompt becomes larger and noisier, model attention and reasoning quality degrade. The paper recommends summarization, pruning, truncation, and compaction to preserve signal while controlling token count, cost, latency, and quality.

## Context Lifecycle

The agent loop has four context-management stages:

1. Fetch context: retrieve memories, documents, recent events, and other needed data.
2. Prepare context: assemble the final prompt on the hot path before the model call.
3. Invoke LLM and tools: run the model and any tools needed for the turn.
4. Upload context: persist newly learned information, usually as a background process.

The key design point is that preparation blocks the user-facing response, while memory upload and consolidation should usually run asynchronously.

## Sessions

A session is the container for one continuous conversation with one user. It usually stores:

- Events: user inputs, agent responses, tool calls, and tool outputs.
- State: structured working memory such as a shopping cart, booking flow state, or temporary task variables.

Agent runtimes are often stateless, so production systems need persistent session storage. In-memory session storage is acceptable for development, but production systems should use durable databases or managed services.

Frameworks model sessions differently. Google ADK uses explicit session, event, and state objects. LangGraph treats mutable state as the session itself, which makes it easier to modify or compact long histories in place.

## Multi-Agent Sessions

The paper describes two session-history patterns for multi-agent systems:

- Shared unified history: all agents read and write to one central log. This supports tight collaboration but can become noisy and hard to attribute.
- Separate individual histories: each agent keeps its own private log and communicates through explicit messages, agent-as-tool calls, or A2A-style protocols. This improves isolation but loses rich shared context.

Because different frameworks persist sessions in incompatible schemas, a framework-agnostic memory layer can act as a common knowledge layer across agents.

## Session Production Concerns

Production session systems need:

- Strict user isolation and authenticated access control.
- PII redaction before data is persisted.
- Data retention and TTL policies.
- Deterministic event ordering.
- Low-latency reads and writes.
- Compaction before sending large histories to the model.

Long conversations should be compacted because they increase context-window risk, model cost, latency, and answer quality problems.

Compaction strategies include:

- Keep the last N turns.
- Token-based truncation.
- Recursive summarization of older conversation sections.

Expensive compaction should run in the background and persist results so the same work is not repeated.

## Memory

Memory is extracted, meaningful information preserved for future use. It is not the raw dialogue log. The paper treats memory as an active system, not a passive vector database.

Memory enables:

- Personalization across sessions.
- Context-window management through compact summaries or extracted facts.
- Privacy-preserving aggregate insight mining.
- Agent adaptation through procedural memories.

The paper distinguishes memory from RAG:

- RAG retrieves static, shared, factual knowledge from documents or databases.
- Memory captures dynamic, user-specific knowledge from interactions.

A strong agent typically needs both. RAG helps the agent know the world; memory helps it know the user.

## Memory Types And Organization

A memory has content and metadata. Content can be structured, such as JSON profile fields, or unstructured, such as a natural-language fact or summary. Metadata can include identifiers, ownership, labels, source, and provenance.

The paper separates:

- Declarative memory: facts, preferences, events, and user information.
- Procedural memory: workflows, strategies, and "how to do this" knowledge.

Common organization patterns include:

- Collections: many individual memories for a user or topic.
- Structured user profile: stable facts about a user.
- Rolling summary: one evolving natural-language summary of a relationship or session.

Storage choices include vector databases for semantic retrieval, knowledge graphs for relational reasoning, and hybrid approaches that combine both.

## Memory Scope

Memory scope controls who or what a memory describes:

- User-level memory: persists across a user's sessions and supports personalization.
- Session-level memory: compact insights from one session, separate from the raw session log.
- Application-level memory: global context available to all users, often procedural. It must be sanitized to avoid leaking one user's data to another.

For multimodal inputs, the common pattern is to store textual insights derived from images, audio, or video. Direct multimodal memory storage is possible but requires more specialized infrastructure.

## Memory Generation

The memory lifecycle is an LLM-driven ETL pipeline:

1. Ingestion: receive raw source data, usually session history.
2. Extraction and filtering: identify meaningful information based on configured topics.
3. Consolidation: merge, update, create, delete, or invalidate memories.
4. Storage: persist the resulting memory to durable storage.

Extraction is not generic summarization. It should be domain-specific. A support agent, wellness coach, and travel assistant should remember different things.

Consolidation is where the memory system becomes curated rather than noisy. It handles duplication, conflicts, evolution of facts, and relevance decay. Without consolidation, memory quickly becomes stale and contradictory.

## Provenance And Trust

The paper emphasizes provenance because memory quality determines agent trustworthiness. Each memory should track where it came from, how old it is, and whether it was user-stated, inferred, bootstrapped from internal systems, or derived from tool output.

Trust differs by source:

- Bootstrapped internal data can be high trust.
- Explicit user input is usually high trust.
- Inferred conversational memory is useful but less certain.
- Tool-output-derived memories can become brittle and stale, so they are often better as short-term cache than long-term memory.

Confidence should evolve. Corroborated memories can become stronger. Old, weak, contradicted, or irrelevant memories should decay, be archived, or be deleted.

## Memory As A Tool

Instead of always generating or retrieving memory on fixed triggers, memory can be exposed as tools such as `create_memory` or `load_memory`. This lets the agent decide when a fact should be saved or when user context is needed.

This approach gives the agent more autonomy, but it shifts more responsibility to the developer to define good tool descriptions, meaningful-memory criteria, and guardrails.

## Retrieval And Inference

Memory retrieval should optimize usefulness under a latency budget. For memory collections, the paper recommends scoring memories across:

- Relevance: semantic similarity to the current task.
- Recency: how recently the memory was created or used.
- Importance: significance assigned at generation time.

Query rewriting, reranking, and specialized retrievers can improve accuracy, but they add latency. The paper notes that better memory generation is often the best way to improve retrieval quality.

Retrieval can be:

- Proactive: load memories at the start of every turn. This is simple but can add unnecessary latency and noise.
- Reactive: let the agent call memory retrieval only when needed. This can be more efficient but requires the model to know when memory may help.

After retrieval, memories can be inserted into system instructions or conversation history. System instructions give memories more authority and keep dialogue clean, but can over-bias the model. Conversation injection is more flexible but can confuse the model about what was said in the current conversation.

## Procedural Memory

Most commercial memory systems focus on declarative memory. Procedural memory is different: it stores reusable strategies, tool sequences, and workflows.

The paper treats procedural memory as reasoning augmentation rather than simple information retrieval. It requires its own extraction, consolidation, and retrieval lifecycle. Unlike fine-tuning, procedural memory can adapt behavior online by injecting a playbook into context without changing model weights.

## Testing And Evaluation

Memory-enabled agents need multi-layer evaluation:

- Generation quality: precision, recall, and F1 against a golden set of expected memories.
- Retrieval performance: Recall@K and latency.
- End-to-end task success: whether memory improves downstream task outcomes.

The paper calls out retrieval latency as hot-path work, with a strict budget such as under 200ms. Generation and consolidation can be asynchronous, but they still need enough throughput to keep up with user demand.

Evaluation should be continuous. Teams should baseline performance, analyze failures, tune prompts and retrieval algorithms, and re-evaluate.

## Production Architecture

Production memory systems should decouple memory processing from user-facing agent execution:

1. The agent pushes session data or relevant events to a memory manager.
2. The memory manager acknowledges quickly and processes generation in the background.
3. Memories are persisted in durable storage.
4. The agent retrieves memories when needed for later turns.

The memory system also needs concurrency control, failure handling, retries with exponential backoff, dead-letter handling, multi-region availability, and transactionally consistent consolidation.

## Privacy And Security

Memory is sensitive because it is derived from user data. The paper's strongest controls are:

- Strict user or tenant isolation.
- Programmatic opt-out and deletion.
- PII redaction before long-term persistence.
- Validation and sanitization before committing memories.
- Defenses against memory poisoning through prompt injection.
- Anonymization before any procedural or application-level memory is shared across users.

The summary recommendation is to treat memory like a secure archive: preserve valuable knowledge, but never mix user data across boundaries.

## Practical Takeaways

- Treat context as a first-class runtime system, not a static prompt.
- Keep sessions fast, isolated, and compact.
- Do not persist raw sensitive data when extracted, sanitized memory will do.
- Use asynchronous background processing for compaction and memory generation.
- Separate RAG from memory: shared facts and user-specific continuity have different lifecycles.
- Build provenance, confidence, and deletion semantics into memory from the start.
- Use blended retrieval scoring rather than vector similarity alone.
- Evaluate generation, retrieval, latency, and task success continuously.
