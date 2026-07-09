# Prototype to Production - Whitepaper Summary

Source: https://www.kaggle.com/whitepaper-prototype-to-production
PDF: prototype-to-production-whitepaper.pdf
Authors: Sokratis Kartakis, Gabriela Hernandez Larios, Ran Li, Elia Secchi, Huang Xia, and Anant Nawalgaria
Updated: May 2026
Length: 41 pages

## Executive Summary

The whitepaper explains how to move AI agents from fast prototypes into trustworthy production systems. Its core message is that building a working demo is easy, but trusting it in production is hard. The "last mile" requires infrastructure, security, validation, deployment discipline, monitoring, and organizational ownership.

The paper frames this discipline as AgentOps: the operational lifecycle for autonomous, stateful, tool-using AI agents. AgentOps extends DevOps and MLOps because agents introduce dynamic execution paths, tool orchestration, persistent state, unpredictable latency, variable cost, and new security risks.

The production foundation has three pillars: automated evaluation, automated deployment through CI/CD, and comprehensive observability. Together, these create a repeatable path from local development to production, while keeping quality, safety, and rollback under control.

## Main Ideas

### 1. Production agents need people, process, and technology

The paper starts with operating model design. Production agents require coordination across cloud platform, data engineering, data science, MLOps, governance, prompt engineering, AI engineering, and application development. Prompt engineers define behavior and safety expectations. AI engineers make those instructions production-ready through backend systems, guardrails, RAG/tool integration, and evaluation.

### 2. Evaluation must be a deployment gate

Agent evaluation is not limited to the final answer. It must evaluate the full trajectory: reasoning, tool choice, tool execution, response quality, safety, and guardrail compliance. The paper recommends using golden datasets and either manual pre-PR evaluation reports or automated in-pipeline gates. In mature teams, failing quality or safety metrics should block deployment automatically.

### 3. CI/CD should work as a progressive funnel

The recommended pipeline has three stages:

- Pre-merge CI: fast checks such as unit tests, linting, dependency scanning, and core agent evaluation.
- Post-merge staging: deployment to a production-like environment with load testing, integration tests, and internal dogfooding.
- Gated production deployment: final approval, then promotion of the exact artifact already validated in staging.

Infrastructure as Code, secure secret management, and automated testing frameworks support this funnel.

### 4. Rollouts must be gradual and reversible

Even strong pre-production testing cannot catch every production issue. The paper recommends canary releases, blue-green deployment, A/B testing, and feature flags. These patterns depend on rigorous versioning of code, prompts, model endpoints, tool schemas, memory structures, and evaluation datasets so teams can roll back to a known-good state quickly.

### 5. Security has to be designed in from the start

Agents can reason, use tools, and maintain memory, which creates risks beyond standard software. The paper highlights prompt injection, rogue actions, data leakage, and memory poisoning. It recommends a layered defense model:

- Policy definition and system instructions as the agent's operating constitution.
- Guardrails, input filtering, output filtering, agent gateways, safety filters, and human-in-the-loop escalation.
- Continuous assurance through evaluation, responsible AI testing, simulations, and red teaming.

### 6. Production operations follow Observe, Act, Evolve

Once live, the operational loop becomes:

- Observe: use logs, traces, and metrics to understand agent behavior.
- Act: use operational controls to manage performance, cost, scale, and risk.
- Evolve: feed production insights back into development, testing, and deployment.

The paper stresses that observability is not useful by itself. It must lead to action and long-term improvements.

### 7. State, scale, latency, reliability, and cost need explicit design

Agents should separate logic from state so execution can scale horizontally. Long-running tasks should use asynchronous processing. Memory and sessions should be externalized. Reliability requires retries with exponential backoff, but only when tools are idempotent. Cost control comes from prompt optimization, cheaper models for simpler tasks, batching, caching, and careful model/tool selection.

### 8. Security incidents need a response playbook

When a production threat is detected, the paper recommends a clear response sequence:

- Contain the harm immediately, often with a circuit breaker or feature flag.
- Triage suspicious requests through human review.
- Resolve permanently by updating prompts, filters, code, policies, or evaluation tests, then redeploy through CI/CD.

Each incident should become a new evaluation case so the same failure is caught earlier next time.

### 9. A2A and MCP solve different interoperability problems

The paper distinguishes Model Context Protocol (MCP) from Agent2Agent (A2A):

- MCP is for agent-to-tool or agent-to-resource access with structured inputs and outputs.
- A2A is for stateful, goal-oriented collaboration between intelligent agents.

MCP lets an agent say, "Do this specific thing." A2A lets an agent say, "Achieve this complex goal." Strong agentic systems may use both: A2A for high-level delegation and MCP for lower-level tool use.

### 10. Registries become important at scale

Small teams can manually manage tools and agents. Large organizations need discovery and governance. The paper describes tool registries for MCP-accessible tools and agent registries for A2A-compatible agents using AgentCards. Registries help teams discover reusable capabilities, reduce duplicated work, audit access, and manage agent ecosystems.

## Practical Implementation Takeaways

1. Build a golden evaluation dataset before serious production rollout.
2. Add automated evaluation to CI/CD so bad agent behavior blocks deployment.
3. Version every behavior-changing artifact: prompts, code, tools, model endpoints, memory schemas, and evaluation datasets.
4. Use staging, canaries, feature flags, A/B testing, and rollback controls.
5. Instrument logs, traces, and metrics across model calls, tool calls, and agent decisions.
6. Externalize memory and session state to support scale and reliability.
7. Require human approval for high-risk or ambiguous actions.
8. Convert production failures and security incidents into permanent regression tests.
9. Use MCP for tool integration and A2A for agent-to-agent collaboration.
10. Introduce registries only when scale makes discovery and governance difficult.

## Bottom Line

The whitepaper argues that successful production agents are not just smarter prompts or better models. They are governed, tested, observable, secure, versioned, and continuously improved systems. Mature AgentOps turns the production gap from a risky manual process into a repeatable lifecycle for shipping safer agent improvements faster.

