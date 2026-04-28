# Artificial Analysis Guide - Summary

Source: https://artificialanalysis.ai/guide
Saved PDF: `artificial-analysis-guide-webpage.pdf`
Page title: Guide | Artificial Analysis
Captured: 2026-04-28

## Executive Summary

The Artificial Analysis guide explains how to use Artificial Analysis to choose an AI model and API provider for a specific use case. The core recommendation is to start with the application requirements, shortlist suitable models, and only then compare API providers for the chosen model.

The guide frames model selection as a tradeoff across quality, price, speed, latency, context window, provider support, and operational constraints.

## Main Workflow

| Step | Goal | Key Question |
| --- | --- | --- |
| 1. Start with the use case | Understand what matters most for the application. | Do we care most about quality, price, speed, latency, context, or another factor? |
| 2. Choose a model | Shortlist models that fit the use case. | Which model gives the best quality and feature fit for this task? |
| 3. Choose an API provider | Compare providers that serve the selected model. | Which provider gives the best combination of price, latency, throughput, limits, and compatibility? |

## Start With The Use Case

The guide recommends beginning with the actual product or workflow requirements.

Important dimensions:

- Model quality.
- Price.
- Output speed.
- Latency.
- Context window.
- Provider availability.
- Other use-case-specific constraints.

Example: a consumer website with low revenue per user may prioritize faster output, lower latency, and lower price so users stay engaged without making the product too expensive to operate.

## Choose A Model Before Choosing A Provider

The guide recommends selecting the model before selecting the API provider.

Why:

- Models differ more significantly in quality, features, and technical performance than providers often do.
- Artificial Analysis's intelligence index can help identify strong general-purpose models.
- A shortlist of candidate models should still be tested against the actual use case.
- Provider choice may be constrained by organizational policy or approved vendors.

The practical approach is:

1. Identify the task requirements.
2. Use Artificial Analysis model data to create a shortlist.
3. Run custom tests on the shortlisted models.
4. Select the model that fits best.

## Choose An API Provider

After choosing the model, compare API providers for that model.

Provider-level factors:

- Price.
- Throughput.
- Latency.
- Rate limits.
- Context window differences.
- OpenAI compatibility.
- Details of the provider's offering.

The guide suggests reviewing provider detail tables before signing up and using the model/provider combination in production.

## Relevance To The Agents Course

| Course Topic | Connection |
| --- | --- |
| Model selection | Agents need models that match the task's reasoning, tool-use, latency, and cost requirements. |
| Provider selection | The same model may behave differently across providers due to latency, throughput, limits, and deployment constraints. |
| AgentOps | Cost, speed, and reliability are operational metrics, not just model-quality metrics. |
| Evaluation | Use-case-specific testing is necessary before choosing a final model. |
| Production readiness | Provider compatibility, rate limits, and context windows affect real deployment. |

## Practical Takeaways

- Do not choose a model only because it is popular or highest ranked overall.
- Define the use case first.
- Compare models on the dimensions that matter for the workflow.
- Test a shortlist of models on real prompts and tasks.
- Choose the provider after choosing the model.
- Review provider-specific latency, throughput, price, compatibility, rate limits, and context window.
- For agents, include tool-calling reliability, multi-step reasoning, cost per task, and response latency in evaluation.

## Study Notes

Key terms:

- Intelligence index: Artificial Analysis's general indicator of model response quality.
- Throughput: how quickly a provider can generate output tokens.
- Latency: how long the user waits before receiving a response.
- Context window: how much input and output the model can handle.
- API provider: the company or platform serving access to a model.

Questions to review:

1. Why should model choice come before provider choice?
2. Which dimensions matter most for an agent that calls tools?
3. How would low latency vs. low price change the model/provider decision?
4. Why is use-case-specific testing necessary even when benchmark data is available?
5. What provider constraints could affect a production agent?

## One-Sentence Memory Hook

Artificial Analysis recommends choosing AI infrastructure by starting with the use case, shortlisting the right model, and then selecting the provider that offers the best price, speed, latency, compatibility, and operational fit.
