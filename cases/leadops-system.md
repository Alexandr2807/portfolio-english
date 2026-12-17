[Portfolio](../README.md) / Prototype

# LeadOps System

Visitors need a quick way to get in touch. The form sends inquiries to a configured endpoint or opens Telegram if none is configured.

**My contribution.** I designed the form, lead data, notification flow and sales workflow.

## User need

As a sales rep, I want to know which page prompted an inquiry so I can start the conversation in context.

**Hypothesis.** Saving the source page could reduce follow-up questions and let the business compare channels.

## Core workflow and MVP scope

Browse the catalog → enter details → submit → see a status message.

The payload includes the page URL. With no-cors the browser cannot read the server response. Telegram requires another user action. The repository does not include server-side Sheets writes, CRM stages or AI suggestions.

## Architecture

Based on the public source. External services represent integration points.

HTML, CSS, JavaScript, Apps Script

```mermaid
flowchart TD
  N0["Form"] --> N1["JavaScript"] --> N2["Endpoint check"]
  N2["Endpoint check"] --> N3["Apps Script"]
  N2["Endpoint check"] --> N4["Open Telegram"]
```

## How to test the workflow

Use a test handler in a local copy. Reconcile requests with logs, remove the endpoint and check the Telegram path. Never submit test leads on the public site.

## How to evaluate value

Compare a shorter form with the current one. First connect views to server-side lead IDs, replies and sales. Monitor unreachable contacts.

**Proposed pilot metrics.** Confirmed conversion, first response time, missed inquiries, sales and manual handling minutes. No user outcomes have been measured here.

**Next iteration.** Confirm persistence and deduplicate requests before integrating CRM stages.

[Repository](https://github.com/Alexandr2807/leadops-studio) · [Source file](https://github.com/Alexandr2807/leadops-studio/blob/HEAD/assets/js/form.js) · [Live site](https://alexandr2807.github.io/leadops-studio/)

[Metrics](../product-analytics/metrics-framework.md) · [Experiment design](../product-analytics/experiment-design.md)
