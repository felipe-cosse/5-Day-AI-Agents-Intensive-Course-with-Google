# Google's Approach For Secure AI Agents - Summary

Source PDF: https://storage.googleapis.com/gweb-research2023-media/pubtools/1018686.pdf
Original requested URL: `chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://storage.googleapis.com/gweb-research2023-media/pubtools/1018686.pdf`
Saved PDF: `google-secure-ai-agents-introduction.pdf`
Title: Google's Approach for Secure AI Agents: An Introduction
Authors: Santiago Diaz, Christoph Kern, and Kara Olive
Published: May 2025
Pages: 18
Related framework: https://saif.google

## Executive Summary

This paper introduces Google's approach to securing AI agents. Its central claim is that agents need a specialized security discipline because they do more than generate content: they can perceive context, reason, plan, use tools, retain memory, and take actions on behalf of users.

The paper identifies two primary agent security risks:

- Rogue actions: unintended, harmful, or policy-violating actions.
- Sensitive data disclosure: unauthorized exposure of private or confidential information.

Google argues that neither traditional deterministic security controls nor model-based reasoning defenses are enough by themselves. The recommended approach is a hybrid defense-in-depth strategy that combines runtime policy enforcement, reasoning-based defenses, and continuous assurance.

## Why Agents Need New Security Thinking

Agents are riskier than standard LLM chat systems because agents can act.

Important risk drivers:

- Model behavior can be non-deterministic.
- Complex behavior can emerge without being explicitly programmed.
- More autonomy increases the possible impact of errors.
- Agents must interpret ambiguous user intent.
- Agents often process untrusted external content.
- Agents need identity, permissions, memory, and tool access.

The paper frames a core tradeoff: more agent utility usually requires more autonomy and capability, but more autonomy and capability also increase security risk.

## Agent Architecture Security Touchpoints

The paper uses a conceptual agent architecture to explain where security problems can occur.

| Component | Role | Security Concern |
| --- | --- | --- |
| Input / perception | Receives user instructions and contextual data. | Must distinguish trusted user commands from untrusted external content. |
| System instructions | Define the agent's purpose, capabilities, and boundaries. | Must remain separated from user data, memory, and retrieved content. |
| Reasoning and planning | Builds a plan to satisfy the user goal. | Can misinterpret goals or be hijacked by prompt injection. |
| Orchestration / tool use | Calls APIs, tools, files, browsers, or other systems. | Rogue plans become real-world impact here. |
| Agent memory | Stores context, preferences, or facts over time. | Can preserve prompt injections or leak data across users or contexts. |
| Response rendering | Displays the final output in an application. | Unsafe rendering can cause XSS or data exfiltration. |

## Key Risks

### Risk 1: Rogue Actions

Rogue actions are harmful or policy-violating behaviors by the agent.

Causes:

- Prompt injection hidden in external content such as emails, files, webpages, or documents.
- Misinterpretation of ambiguous user instructions.
- Misalignment between user intent and model interpretation.
- Incorrect reasoning about tools or environment state.
- Excessive permissions or overly powerful tools.

Possible impacts:

- Financial loss.
- Data breaches.
- System disruption.
- Reputational damage.
- Physical safety risk when agents control real-world systems.

### Risk 2: Sensitive Data Disclosure

Sensitive data disclosure happens when an agent reveals information it should not.

Common paths:

- Prompt injection causes the agent to retrieve and leak private data.
- Sensitive data is hidden in generated URLs, image tags, or tool side effects.
- The model includes secrets directly in generated text.
- Insecure rendering exposes sensitive output through browser behavior or XSS.
- Memory contamination leaks information across users or contexts.

The paper treats disclosure as especially severe because privacy breaches, intellectual property loss, compliance violations, and account compromise can be difficult or impossible to reverse.

## Why Traditional Security Alone Is Insufficient

Traditional software controls are still necessary, but not sufficient.

Limitations:

- Static rules may lack enough context for flexible agents.
- Overly restrictive controls reduce agent usefulness.
- Agent behavior changes based on prompts, memory, retrieved content, and tools.
- New tools and external content introduce dynamic attack surfaces.

Likewise, model reasoning alone is insufficient.

Limitations:

- LLMs can be manipulated by prompt injection.
- LLMs do not provide hard safety guarantees.
- Non-deterministic model behavior can fail unpredictably.
- Pure model judgment is unsafe for critical or irreversible actions.

## Core Principles For Agent Security

The paper proposes three principles.

| Principle | Summary | Control Focus | Infrastructure Needs |
| --- | --- | --- | --- |
| Human controllers | Agents must have clear human owners/controllers and user oversight. | Agent user controls. | Distinct agent identities, consent, secure inputs. |
| Limited powers | Agent permissions must be constrained and aligned with task, user intent, and risk. | Agent permissions. | AAA for agents, scoped credentials, sandboxing. |
| Observable actions | Agent inputs, reasoning, actions, outputs, and tool calls must be auditable. | Agent observability. | Secure logs, action metadata, transparent UX. |

## Principle 1: Agents Must Have Well-Defined Human Controllers

Agents often act as proxies for users. Because they inherit authority, they need clear accountability.

Important requirements:

- Identify the controlling human user or users.
- Distinguish authorized user commands from untrusted contextual data.
- Require explicit confirmation for critical or irreversible actions.
- Define authorization models for shared agents.
- Keep identities and memory isolated across users.
- Make shared agent configurations transparent.

Practical examples:

- Ask for confirmation before deleting data.
- Ask for confirmation before large financial transactions.
- Prevent one user's instructions from affecting another user's data.

## Principle 2: Agent Powers Must Have Limitations

Agents should not have broad, static, unnecessary permissions.

The paper extends least privilege for agents:

- Permissions should be limited by intended purpose.
- Permissions should also be dynamically aligned with the current task.
- Agents must not be able to escalate their own privileges.
- Users must be able to inspect and revoke delegated authority.
- Credentials should be scoped and constrained.

Example: a research agent should not have permission to modify financial accounts. A creative-writing task should not activate file deletion tools.

## Principle 3: Agent Actions And Planning Must Be Observable

Security depends on being able to inspect what the agent did and why.

Observability should include:

- Inputs received.
- Tools invoked.
- Parameters passed to tools.
- Outputs generated.
- Intermediate reasoning steps where feasible.
- Action properties such as read-only vs. state-changing.
- Whether an action handles sensitive data.

Logs must be secure because logs themselves may contain sensitive data.

Transparent user interfaces should help users understand:

- What data the agent used.
- What actions it intends to take.
- What tools it called.
- Why a high-risk operation needs confirmation.

## Google's Hybrid Defense-In-Depth Approach

Google recommends combining deterministic controls and reasoning-based defenses.

The goal is to build robust boundaries around the agent environment so that harm is constrained even if the model's reasoning is compromised.

| Layer | Purpose | Examples |
| --- | --- | --- |
| Runtime policy enforcement | Hard, deterministic constraints before actions execute. | Allow, block, or require user confirmation for tool calls. |
| Reasoning-based defenses | Context-aware model-based security checks. | Prompt-injection detection, guard models, plan risk analysis. |
| Assurance | Ongoing validation that controls work. | Regression tests, variant analysis, red teaming, audits, user feedback. |

## Layer 1: Runtime Policy Enforcement

Policy engines operate outside the model and act as security chokepoints.

They evaluate proposed actions before execution using factors such as:

- Action type.
- Action risk.
- Current context.
- Recent action history.
- Whether untrusted data was recently processed.
- User approval status.

Possible outcomes:

- Allow the action.
- Block the action.
- Require explicit user confirmation.

Examples:

- Block purchases over a defined threshold.
- Require approval for purchases in a mid-risk range.
- Prevent external email if the agent just processed suspicious untrusted content.

Strengths:

- Predictable.
- Testable.
- Auditable.
- Provides hard limits.
- Reduces worst-case impact.

Limitations:

- Hard to write comprehensive policies for large tool ecosystems.
- Static rules may lack context.
- A rule may block legitimate work or miss context-specific harm.

## Layer 2: Reasoning-Based Defenses

Reasoning-based defenses use AI models to assess inputs, outputs, or proposed plans for risk.

Techniques:

- Adversarial training against prompt injection examples.
- Structural prompt conventions such as role tagging and delimiters.
- Guard models that classify inputs or outputs for signs of attack.
- Model-based analysis of proposed plans.
- Risk prediction for action sequences.

Strengths:

- Better at context-aware judgment than static rules.
- Can recognize nuanced or evolving attack patterns.
- Raises the cost for attackers.

Limitations:

- Non-deterministic.
- Can still be fooled.
- Failure modes may be unpredictable.
- Not enough for critical actions without deterministic controls.

## Assurance And Validation

The paper emphasizes that agent security needs continuous validation.

Assurance methods:

- Regression testing.
- Variant analysis of known attacks.
- Red-team exercises.
- Human security reviews.
- User feedback.
- External security research and vulnerability reporting.

This reinforces the idea that agent security is not a one-time checklist. It is an ongoing discipline.

## Relevance To The Agents Course

| Course Topic | Connection |
| --- | --- |
| Agents | Agents act through tools, so security must cover planning, permissions, tool use, and memory. |
| Tool use | Every tool grants power and must be governed by authentication, authorization, and policy. |
| RAG | Retrieved content can be untrusted and can carry prompt injections. |
| Memory | Stored malicious input can create persistent attacks or cross-user leakage. |
| AgentOps | Observability, auditing, red teaming, and regression tests are operational requirements. |
| Evaluation | Agent testing must include security cases, not only task success. |
| Human-in-the-loop | High-risk actions should require confirmation and revocable consent. |

## Practical Takeaways

- Treat external content as untrusted, even when it appears inside normal documents, emails, webpages, or RAG results.
- Separate trusted system instructions from user data and retrieved content.
- Do not rely on the model alone to decide whether an action is safe.
- Put policy enforcement in front of tool execution.
- Scope agent credentials and permissions tightly.
- Require confirmation for critical, irreversible, or high-risk actions.
- Isolate memory between users and contexts.
- Sanitize and validate agent-rendered output.
- Log agent inputs, decisions, tool calls, parameters, and outputs securely.
- Continuously test with prompt injection, data exfiltration, and rogue-action scenarios.

## Study Notes

Key terms:

- Agent security: security discipline focused on risks from autonomous, tool-using AI systems.
- Rogue action: unintended, harmful, or policy-violating agent behavior.
- Sensitive data disclosure: unauthorized exposure of private or confidential data.
- Prompt injection: malicious instructions hidden in user data or external content.
- Runtime policy enforcement: deterministic controls that intercept and evaluate tool actions before execution.
- Reasoning-based defense: AI-based security checks that evaluate context, inputs, outputs, or plans.
- Agent observability: secure logging and transparency into agent inputs, reasoning, actions, and outputs.
- Scoped credentials: credentials limited to a specific purpose or permission range.

Questions to review:

1. Why are agents riskier than standard chat-based LLM systems?
2. What is the difference between rogue actions and sensitive data disclosure?
3. Why is prompt injection especially dangerous for agents with tools?
4. Why are deterministic controls and reasoning-based defenses both needed?
5. What does "least privilege" mean for an agent whose task changes dynamically?
6. What should be logged for agent observability, and how can logs themselves become sensitive?

## One-Sentence Memory Hook

Google's secure-agent approach says that powerful AI agents need well-defined human control, limited powers, observable actions, and a hybrid defense-in-depth system that combines hard runtime policy enforcement with contextual reasoning-based defenses.
