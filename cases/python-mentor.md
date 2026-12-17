[Portfolio](../README.md) / MVP

# Python Mentor

Beginners often struggle to locate their first Python bug. Students can upload a solution from a lesson and revisit the saved review.

**My contribution.** I designed the learner journey, backend and LLM review workflow.

## User need

As a learner, I want to fix my first mistake while I still remember how I approached the task.

**Hypothesis.** A hint tied to the assignment could help more students fix their own code and reduce routine questions for instructors.

## Core workflow and MVP scope

Register → complete onboarding → open Variables and Conditions → upload a file → read feedback → retry.

The handler checks the extension and UTF-8 encoding. Missing credentials or provider failures trigger local text heuristics. The reviewed status records delivery of feedback. This path does not run correctness tests.

## Architecture

Based on the public source. External services represent integration points.

Next.js, FastAPI, SQLite, OpenRouter

```mermaid
flowchart TD
  N0["Next.js"] --> N1["FastAPI"] --> N2["Review client"] --> N3["OpenRouter"]
  N2["Review client"] --> N4["Local heuristics"]
  N1["FastAPI"] --> N5["SQLite"]
```

## How to test the workflow

Upload a file with the wrong extension, then a valid .py file containing a logic error. Compare feedback with and without a configured provider.

## How to evaluate value

Compare generic and targeted hints on equivalent tasks. Ask an instructor who cannot see the variant to grade corrections. Flag hints that reveal the full answer.

**Proposed pilot metrics.** Independent corrections, time to success, false approvals and review cost. No user outcomes have been measured here.

**Next iteration.** Run reference tests in isolation and separate the verdict from the explanation.

[Repository](https://github.com/Alexandr2807/python-mentor) · [Source file](https://github.com/Alexandr2807/python-mentor/blob/HEAD/backend/app/routes/learning.py)

[Metrics](../product-analytics/metrics-framework.md) · [Experiment design](../product-analytics/experiment-design.md)
