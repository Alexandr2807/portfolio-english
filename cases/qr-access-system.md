[Portfolio](../README.md) / Academic MVP

# QR Access System

University entrance staff need a clear access decision. Our team worked through QR pass issuance and verification.

**My contribution.** I designed the workflow, assigned tasks, discussed implementation and helped bring the project to MVP stage.

## User need

As a gate attendant, I want a quick and unambiguous entry decision.

**Hypothesis.** Scanning a pass and showing its status could shorten queues without increasing incorrect admissions.

## Core workflow and MVP scope

Submit a request → receive a QR code → present it → view the decision → record the status.

The design includes roles and administrative actions. A QR code can be copied. Replay protection is unverified. Explicit rules are sufficient for this decision.

## Architecture

Design based on the team project description. Implementation details cannot be verified from public code.

Web, database, QR

```mermaid
flowchart TD
  N0["Request"] --> N1["Issue QR code"] --> N2["Scan"] --> N3["Check access"] --> N4["Record status"]
```

## How to test the workflow

Use training passes to test known and unknown codes, then simulate repeated presentation and connectivity loss.

## How to evaluate value

Compare manual and scanned checks on equivalent queues, alternating the order. Reconcile decisions against predefined permissions.

**Proposed pilot metrics.** Median and p95 verification times, false admissions, false rejections and the share requiring manual checks. No user outcomes have been measured here.

**Next iteration.** Define revocation, re-entry and safe outage procedures.

Team project. Code and demo are private.

[Metrics](../product-analytics/metrics-framework.md) · [Experiment design](../product-analytics/experiment-design.md)
