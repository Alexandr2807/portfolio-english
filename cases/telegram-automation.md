[Portfolio](../README.md) / MVP

# Telegram Bots & Automation

Contact details get lost in chat. The bot guides customers through a questionnaire, saves the lead and alerts a sales rep.

**My contribution.** I worked on automating Telegram lead intake.

## User need

As a customer, I want to submit my request once without repeating it to a rep.

**Hypothesis.** Questions tailored to the inquiry type could produce more actionable leads and reduce retyping.

## Core workflow and MVP scope

Start the bot → choose a request type → answer questions → enter contact details → hand off the lead.

Questions live in JSON. The finish_form handler creates an ID and local record before calling external services. Partial delivery is possible. Ordinary validation handles structured inputs.

## Architecture

Based on the public source. External services represent integration points.

Python, python-telegram-bot, JSON, Google Sheets

```mermaid
flowchart TD
  N0["Telegram"] --> N1["Questionnaire"] --> N2["Validate contact"] --> N3["Local storage"]
  N3["Local storage"] --> N4["Send to Sheets"]
  N3["Local storage"] --> N5["Notify sales rep"]
```

## How to test the workflow

In a test chat, correct an invalid contact and compare the ID in storage and the notification. Repeat with Sheets unavailable.

## How to evaluate value

Compare free text and guided intake on equivalent tasks. Ask reps to identify leads they can handle without clarification.

**Proposed pilot metrics.** Completion among starters, valid contacts, leads ready for follow-up and discrepancies between stores. No user outcomes have been measured here.

**Next iteration.** Test retries by ID and report unsynchronized leads.

[Repository](https://github.com/Alexandr2807/lead_capture_bot) · [Source file](https://github.com/Alexandr2807/lead_capture_bot/blob/HEAD/main.py)

[Metrics](../product-analytics/metrics-framework.md) · [Experiment design](../product-analytics/experiment-design.md)
