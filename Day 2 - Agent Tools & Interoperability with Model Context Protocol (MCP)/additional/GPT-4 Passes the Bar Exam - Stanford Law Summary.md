# GPT-4 Passes the Bar Exam - Stanford Law Summary

Source: https://law.stanford.edu/2023/04/19/gpt-4-passes-the-bar-exam-what-that-means-for-artificial-intelligence-tools-in-the-legal-industry/
Publication: Stanford Law School, Legal Aggregate
Date: April 19, 2023
Author/interviewee: Pablo Arredondo, with Q&A by Sharon Driscoll and Monica Schreiber
Saved for: Day 2 - Agent Tools & Interoperability with MCP, additional reading

## Executive Summary

The article discusses GPT-4 passing the Uniform Bar Exam and what that milestone means for legal AI tools. Stanford CodeX and Casetext collaborators found that GPT-4 passed the multiple-choice and written portions of the exam, outperforming prior large language models and scoring near the 90th percentile of human test takers. Pablo Arredondo frames the result as a major breakthrough, but not as evidence that AI can replace lawyers. His core point is that GPT-4 is powerful enough to support professional-grade legal AI products when paired with attorney oversight, workflow design, and responsible controls.

The article is useful for Day 2 because it shows why tools matter. GPT-4's raw language ability is impressive, but the legal profession needs systems that can safely apply that capability to real workflows: research, document review, deposition preparation, contract analysis, strategy, and evidence review. That is the same transition Day 2 emphasizes: moving from a model that reasons over text to an agentic system that can use tools, retrieve information, execute tasks, and remain governed by human and institutional safeguards.

## Main Points

### GPT-4's Bar Exam Result Was a Step Change

The article describes GPT-4's Uniform Bar Exam result as a "watershed moment." GPT-4 passed both the multiple-choice and written components of the UBE and performed far better than earlier LLMs. Arredondo contrasts this with GPT-3.5, which failed the bar and scored roughly in the bottom 10th percentile, while GPT-4 approached the 90th percentile.

The result matters because law is a language-heavy and domain-specific field. Passing the bar exam suggests that advanced LLMs can handle complex legal language and reasoning better than earlier systems, though the article does not claim the model is ready to practice law by itself.

### Scale Drove the Improvement More Than Legal Fine-Tuning

Arredondo says the gains appear to come mainly from the scale and capability of the underlying general model, not from special legal fine-tuning. In his view, GPT-4 outperformed smaller models fine-tuned on legal data.

He also highlights a security and confidentiality point: a general model used by attorneys should not retain or learn from attorney activity or client information. That concern is central for legal AI because professional use depends on confidentiality, privilege, and trust.

### GPT-4 Enables Legal Tools, Not Robot Lawyers

The article repeatedly frames GPT-4 as a tool for lawyers rather than a lawyer replacement. Arredondo argues that GPT-4 alone is not sufficient for professional legal use, but it is the first LLM smart enough to power professional-grade legal AI products.

Casetext's CoCounsel is given as an example of a GPT-4-powered legal tool. The article says it assists attorneys with tasks such as:

- Document review
- Legal research memos
- Deposition preparation
- Contract analysis

The key distinction is that AI can expand a lawyer's capacity, but attorney supervision remains necessary.

### Agentic AI Is a Major Next Step

Arredondo identifies agentic AI as one of the most exciting areas of progress. In this pattern, an LLM can break down a goal, plan steps, execute parts of the plan, and evaluate progress along the way.

The article gives a general example of an agent arranging conference transportation by checking flights and renting a car. It then maps the same idea to law: an agent could gather supporting testimony from depositions, search discovery responses for additional support, and organize evidence for a legal task.

This connects directly to Day 2's topic: tools and protocols such as MCP are what allow an agent to move from planning to real action.

### Multimodal AI Will Expand Legal Use Cases

The article also points to multimodal AI as an important future direction. Combining text with vision or other modalities could let legal AI systems understand patent figures, compare written testimony with video evidence, or analyze non-textual legal materials.

For legal work, this matters because cases often involve images, diagrams, recordings, videos, physical evidence, exhibits, and scanned documents, not just clean text.

### AI May Level and Elevate Legal Practice

Arredondo argues that this technology can level the legal playing field while also elevating the profession. Larger firms may adopt AI to preserve advantages, but smaller firms and solo practitioners may also gain access to capabilities that previously required large teams.

The article connects this to access to justice. If AI makes attorneys more efficient, lawyers may be able to serve more clients and reduce the cost of legal help. Arredondo specifically links this to the goal of making legal matters more just, speedy, and inexpensive.

### Responsible Use Requires Attorney Oversight

The article rejects the "robot lawyer" framing. Arredondo says the near-term focus should be responsible use of current technology, not speculative debates about artificial general intelligence.

The concerns he highlights are practical:

- How much control should AI systems have?
- Who gets access to these tools?
- How should firms train junior lawyers when AI can perform work traditionally assigned to associates?
- How should the profession preserve judgment, accountability, and supervision?

The article's position is that legal AI can be transformative, but it must remain under attorney oversight and professional responsibility constraints.

## Connection to Day 2: Tools and MCP

This article is a concrete example of why agent tools matter:

- A language model can reason about legal text, but legal work requires access to documents, evidence, filings, transcripts, contracts, and case law.
- Agentic legal workflows require tools for search, retrieval, document comparison, drafting, review, and workflow execution.
- Legal AI systems need strong security boundaries because attorney work involves confidential and privileged information.
- Human-in-the-loop review is not optional in high-stakes legal tasks.
- Tool outputs must be traceable and verifiable so lawyers can review the source and reasoning behind an AI-assisted result.

In MCP terms, legal AI is a domain where tool interoperability is valuable, but governance is essential. A legal agent connected to document stores, research databases, email, calendars, or court-filing systems would need careful authorization, audit logs, scoped credentials, and explicit approval for sensitive actions.

## Practical Takeaways

- Passing the bar exam is a signal of capability, not professional autonomy.
- GPT-4-style models can power legal AI tools, but they should augment lawyers rather than replace them.
- Scale and general model capability may matter more than narrow legal fine-tuning for some legal reasoning tasks.
- Confidentiality is a core design requirement for legal AI.
- Agentic AI and multimodal AI are likely to expand the range of legal tasks AI can support.
- AI could improve access to justice by making attorneys more efficient and lowering service costs.
- Legal AI systems need attorney oversight, human approval, source verification, and governance.
- Day 2 concepts such as tool design, human-in-the-loop controls, scoped access, and auditability are especially important in legal workflows.
