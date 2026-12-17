[Portfolio](../README.md) / Concept

# AlphaForge Autopilot

A trading agent needs an auditable reason for every action. Our hackathon team designed independent risk checks.

**My contribution.** I helped design the agent, risk module and AI layer and organize team development.

## User need

As an operator, I want to reconstruct a rejection from the decision log.

**Hypothesis.** Applying the same rules to each proposal should make rejections reproducible even when the model is unavailable.

## Core workflow and MVP scope

Receive market data → propose an action → check portfolio limits → log the decision.

The model proposes actions and rules can veto them. This can block useful proposals too. Live trades and returns are outside the scope of this case.

## Architecture

Design based on the team project description. Implementation details cannot be verified from public code.

Python, API, LLM, SQLite/JSONL

```mermaid
flowchart TD
  N0["Market data"] --> N1["Agent proposal"] --> N2["Risk checks"] --> N3["Log"]
  N4["Without LLM"] --> N2["Risk checks"]
```

## How to test the workflow

Walk through an allowed action, a breached limit and an LLM outage with synthetic inputs. Trace both paths through the checks.

## How to evaluate value

Replay the same scenarios with and without the model. Revisit the design if any prohibited action passes.

**Proposed pilot metrics.** Missed violations, false blocks on valid actions and the share of decisions with complete explanations. No user outcomes have been measured here.

**Next iteration.** Check stale data and conflicting rules.

Team project. Code and demo are private.

[Metrics](../product-analytics/metrics-framework.md) · [Experiment design](../product-analytics/experiment-design.md)
