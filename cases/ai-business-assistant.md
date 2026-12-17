[Portfolio](../README.md) / MVP

# AI Business Assistant

A salon owner sees gaps in the appointment calendar. The bot gathers context and suggests what to investigate.

**My contribution.** I initiated the project and designed the conversation, pricing flows, prompts and service structure.

## User need

As a salon owner without an analyst, I want to choose one action for the week.

**Hypothesis.** A short initial review could encourage owners to provide details for a deeper audit and help test demand for follow-up consultations.

## Core workflow and MVP scope

Open Salon Review → describe utilization and booking channels → read suggestions → ask a follow-up question using the saved profile.

The code supports quick and detailed reviews, consultations, weekly analysis and quotas. The bot requests more detail when input is sparse. In local testing it also did this when the API key was missing. A purchase menu alone provides no evidence of payment.

## Architecture

Based on the public source. External services represent integration points.

Python, Telegram Bot API, httpx, LLM

```mermaid
flowchart TD
  N0["Telegram"] --> N1["Router"] --> N2["Input and quota checks"] --> N3["Analyzer"] --> N4["LLM API"]
  N1["Router"] --> N5["Profile and history"]
```

## How to test the workflow

Compare “too few customers” with a detailed fictional profile. Check incomplete inputs and exhausted quotas on a test account.

## How to evaluate value

Show owners two response formats with identical inputs. Ask which action they would take and check back after a week. Reject answers that invent expenses.

**Proposed pilot metrics.** First audit conversion, repeat use, usefulness, cost and confirmed subscriptions. No user outcomes have been measured here.

**Next iteration.** Label assumptions separately and ask whether the suggested action was completed.

[Repository](https://github.com/Alexandr2807/AI_Business_Bot) · [Source file](https://github.com/Alexandr2807/AI_Business_Bot/blob/HEAD/core/bot_router.py)

[Metrics](../product-analytics/metrics-framework.md) · [Experiment design](../product-analytics/experiment-design.md)
