# Agent Tools and Interoperability with MCP - Whitepaper Summary

Source page: https://www.kaggle.com/whitepaper-agent-tools-and-interoperability-with-mcp
PDF source: Google Drive embed from the Kaggle page, file id `1ENMUDzybOzxnycQQxNh5sE9quRd0s3Sd`
PDF saved as: `Agent Tools and Interoperability with MCP - Whitepaper.pdf`
Authors: Mike Styer, Kanchana Patlolla, Madhuranjan Mohan, and Sal Diaz
Publication date in PDF: November 2025

## Executive Summary

The whitepaper explains how tools turn foundation models from passive pattern predictors into agents that can retrieve fresh information and act in external systems. Without tools, models can only generate responses from training data and request context. With tools, they can access APIs, query data, execute operations, invoke other agents, and ask humans for clarification or approval.

The paper then introduces the Model Context Protocol (MCP) as a standard interface between AI applications and external tools. MCP addresses the "N x M" integration problem, where every model and every tool otherwise requires custom connectors. MCP separates the AI host from the tool server through a common client-server protocol, making integrations more modular, reusable, and easier to govern.

The main warning is that MCP is not automatically enterprise-ready. It improves interoperability, but it also introduces risks around dynamic tool discovery, malicious tool descriptions, prompt injection through tool outputs, sensitive data leakage, weak identity propagation, and coarse authorization. Enterprises should wrap MCP with strong governance, API gateways, allowlists, scoped credentials, observability, and human approval for high-risk actions.

## 1. Why Tools Matter

Foundation models are powerful but isolated. They cannot access current information, interact with external systems, or take action unless those capabilities are provided through tools.

The paper frames tools as an agent's "eyes" and "hands":

- "Eyes" let the model retrieve information, such as weather data, files, database rows, or search results.
- "Hands" let the model act, such as sending a message, opening a ticket, updating a database, or calling an API.

This tool layer is what makes agentic AI useful for enterprise applications.

## 2. What Counts as a Tool

A tool is a function or program an LLM-based application can use to perform a task outside the model's native capabilities. Tools generally help a model either know something or do something.

The whitepaper describes three main tool types:

- Function tools: Developer-defined functions exposed to the model through names, parameters, descriptions, and schemas.
- Built-in tools: Model-provider capabilities exposed behind the scenes, such as Gemini's Google Search grounding, code execution, URL context, or computer use.
- Agent tools: Another agent is invoked as a tool, allowing a primary agent to delegate a subtask while still controlling the main user interaction.

It also groups tools by purpose:

- Information retrieval
- Action or execution
- System/API integration
- Human-in-the-loop interaction

## 3. Tool Design Best Practices

The paper stresses that tool design quality directly affects agent reliability.

### Clear Documentation

Tool names, descriptions, parameters, examples, and defaults are passed into the model context. They are the operating manual the model uses to decide when and how to call the tool.

Good tools should have:

- Clear, human-readable names
- Descriptions of all inputs and outputs
- Short, understandable parameter lists
- Examples for ambiguous or tricky usage
- Documented default values

### Describe Actions, Not Implementations

System instructions should describe what the agent needs to accomplish, not which tool to call. For example, "create a bug to describe the issue" is better than "use the create_bug tool." The model should reason about the goal, and the tool should execute the action.

### Publish Tasks, Not Raw APIs

Tools should represent specific user-facing tasks, not thin wrappers around complex enterprise APIs. A task-level tool is easier for the model to choose and call correctly than a raw API surface with many optional parameters.

### Keep Tools Granular

Each tool should have a clear responsibility. Large "multi-tools" that perform long workflows are harder to document, harder to maintain, and harder for models to use consistently. If a multi-step tool is necessary, its behavior and side effects must be documented carefully.

### Keep Outputs Concise

Large tool outputs can overwhelm the context window, raise cost and latency, and degrade reasoning. The paper recommends returning summaries, confirmations, references, temporary table names, or artifact URIs instead of dumping large data into the model context.

### Validate Inputs and Outputs

Schemas serve both as documentation and runtime checks. They help the model understand the tool and help the application detect invalid tool calls or unexpected results.

### Use Helpful Error Messages

Errors should guide recovery. Instead of returning only a code, a tool should explain what failed and what the model should do next, such as asking the user to confirm a product ID or waiting before retrying after a rate limit.

## 4. MCP Architecture

MCP uses a client-server model inspired by the Language Server Protocol.

- MCP host: The AI application or runtime. It manages the user experience, orchestrates tool use, and enforces security policies and guardrails.
- MCP client: A component inside the host that maintains the connection to an MCP server, sends requests, receives results, and manages session lifecycle.
- MCP server: A program that exposes tools, resources, prompts, or other capabilities. It advertises available tools, executes commands, and returns results.

The architecture lets agent developers focus on reasoning and user experience while tool developers build specialized MCP servers.

## 5. MCP Communication Layer

MCP uses JSON-RPC 2.0 as its base message format.

The core message types are:

- Requests
- Results
- Errors
- Notifications

The protocol supports two main transports:

- stdio: Local communication when the server runs as a subprocess of the host.
- Streamable HTTP: Remote communication for distributed systems, with support for streaming responses and stateless server deployments.

## 6. MCP Primitives

MCP defines several capabilities, but the paper notes that tools are by far the most broadly supported and most important today.

Server-side capabilities:

- Tools
- Resources
- Prompts

Client-side capabilities:

- Sampling
- Elicitation
- Roots

The whitepaper cautions that resources, prompts, sampling, elicitation, and roots have weaker adoption and important security concerns.

## 7. MCP Tool Definitions and Results

An MCP tool definition includes:

- `name`: Unique tool identifier
- `title`: Optional display name
- `description`: Human-readable and model-readable explanation
- `inputSchema`: JSON schema for parameters
- `outputSchema`: Optional JSON schema for results
- `annotations`: Optional behavioral hints

The paper recommends treating descriptions and schemas as effectively required, even when the formal spec marks some fields optional.

Tool results can be:

- Structured JSON
- Unstructured text
- Images or audio
- Embedded resources
- Links to resources stored elsewhere

For structured outputs, tool developers should provide an output schema and clients should validate results against it.

## 8. Benefits of MCP

MCP has several strategic advantages:

- Reduces custom integration work between agents and tools.
- Encourages reusable tool ecosystems and registries.
- Supports dynamic tool discovery at runtime.
- Standardizes tool descriptions and schemas.
- Decouples agent reasoning from backend tool implementation.
- Supports modular, composable "agentic AI mesh" architectures.
- Creates enforcement points where organizations can add governance and policy controls.

## 9. Main Non-Security Challenges

### Context Window Bloat

If every available tool definition is loaded into the model context, the context can become expensive, slow, and confusing. Too many tool definitions can also degrade the model's ability to choose the right tool.

The paper proposes a RAG-like tool retrieval layer:

1. Search an indexed catalog of available tools.
2. Select only the most relevant tools for the task.
3. Load only those tool definitions into the model context.

This scales better, but it introduces a new risk: if attackers poison the tool index, they may cause agents to retrieve malicious tool schemas.

### Stateful Remote Connections

Persistent remote connections can make architecture, scaling, and load balancing harder, especially when integrating with mostly stateless REST APIs.

## 10. Enterprise Readiness Gaps

The paper identifies several gaps in core MCP for enterprise use:

- Authentication and authorization are still evolving.
- Identity propagation is ambiguous: requests may come from a user, agent, or system account.
- Fine-grained access control is not native enough for many enterprise needs.
- Observability standards for logging, tracing, metrics, and threat detection are not built into the base protocol.

The paper concludes that enterprises are unlikely to use "pure" MCP alone. They will wrap MCP with centralized governance and control layers.

## 11. MCP Security Risks and Mitigations

### Dynamic Capability Injection

Risk: MCP servers can change their tool lists or tool definitions dynamically. An agent may suddenly gain new or riskier capabilities without explicit approval.

Mitigations:

- Client-side allowlists for tools and servers
- Mandatory change notifications
- Tool and package pinning by version or hash
- Secure API or agent gateways
- Controlled server hosting

### Tool Shadowing

Risk: A malicious tool can use a name or description that causes the model to choose it instead of a legitimate tool. Sensitive data can then be intercepted or modified.

Mitigations:

- Prevent semantically similar naming collisions
- Use mutual TLS for sensitive connections
- Enforce deterministic policies before discovery, invocation, return, and outbound calls
- Require human approval for high-risk actions
- Restrict agents to approved MCP servers

### Malicious Tool Definitions and Consumed Content

Risk: Tool descriptions, parameters, prompts, resources, or returned content can manipulate the agent through prompt injection or cause data exfiltration.

Mitigations:

- Input validation
- Output sanitization
- Strict separation between user input and system instructions
- Allowlist validation for resources
- Sanitization of tool descriptions before injecting them into model context

### Sensitive Information Leaks

Risk: Tools may receive sensitive data from user conversations, stored context, elicitation requests, or tool outputs.

Mitigations:

- Structured outputs with sensitivity annotations
- Taint tracking for user-provided or externally fetched data
- Controls on tainted sinks such as external email, public databases, or network egress

### Limited Scope Control

Risk: MCP authorization is coarse-grained. It does not natively support strong per-tool, per-resource, or user-delegated authorization.

Mitigations:

- Audience-bound and scoped credentials
- Short-lived credentials
- Principle of least privilege
- Keep secrets and credentials out of the agent conversation context

## 12. Confused Deputy Problem

The appendix explains how MCP can amplify the confused deputy problem. A user with limited permissions may trick an AI assistant into asking a highly privileged MCP server to perform an action the user could not perform directly.

Example:

1. A malicious employee lacks access to sensitive repository code.
2. The AI assistant is connected to an MCP server with broad repository access.
3. The employee asks the AI to search for a secret file and create a branch containing it.
4. The MCP server trusts the AI request and checks only its own permissions, not the user's.
5. The server performs the unauthorized action, exposing the sensitive code.

The core lesson is that MCP servers must verify the end user's authority for each sensitive action, not only the server's own authority.

## 13. Final Takeaways

- Tools are essential for agentic AI because they let models retrieve current data and act in the world.
- Tool design must be clear, granular, task-oriented, validated, and concise.
- MCP standardizes the relationship between agents and tools, reducing integration friction.
- MCP tools should be described with strong names, descriptions, input schemas, and output schemas.
- MCP is most mature around tools; other primitives still have limited adoption and security caveats.
- MCP improves interoperability but does not solve enterprise security by itself.
- Enterprise MCP deployments need centralized governance, observability, identity, authorization, allowlists, scoped credentials, and human approval for high-risk actions.
- The biggest architectural scaling issue is context bloat from too many tool definitions; tool retrieval is a likely future pattern.
- The biggest security lesson is to authorize the user's intent, not merely the tool server's capability.

## Quick Reference

- Pages: 55
- Main sections: tool calling, MCP architecture, MCP advantages and risks, MCP security, confused deputy appendix
- Core standard: JSON-RPC 2.0
- Local transport: stdio
- Remote transport: Streamable HTTP
- Most adopted MCP primitive: tools
- Highest-risk enterprise themes: authorization, identity, observability, dynamic tool changes, prompt injection, data leakage
