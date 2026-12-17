[Portfolio](../README.md) / Concept · HR tech

# Should I apply?

An independent concept for a career platform. No implementation or pilot results yet.

A student may skip a suitable internship because they are unsure how to relate coursework to a long list of requirements. This is a hypothesis for interviews. The platform benefits from relevant completed applications and employers need evidence of skills.

## Start with one job opening

1. Students select a field, schedule and work arrangement. Standard filters produce a shortlist and explain matches.
2. On the job page, students paste a de-identified resume excerpt or project description. They see what information will be processed before sending it.
3. The assistant pairs requirements with quotes. If a job requires SQL and a student wrote “I built a website in Python,” it flags “SQL is not mentioned” and asks about database queries. Missing evidence does not establish a missing skill.
4. Students review the wording, edit it and submit the application themselves. The regular form remains available during model outages.

A comparison on the job page tests value without building a complex recommender. Full document parsing, automated mass applications and candidate ranking are outside the MVP. A later interview practice flow could ask about a gap, evaluate the response against a rubric and invite a retry.

## Proposed architecture

```mermaid
flowchart TD
  A[Job page] --> B[Select excerpt and remove contact details]
  B --> C[Comparison API]
  C --> D[Structured LLM response]
  D --> E[Validate fields and quotes]
  E --> F[Student edits]
  A --> G[Application form]
  F --> G
  G --> H[Application service]
  H --> I[CRM adapter]
```

Separate instructions from document content and reject unsupported quotes. Keep the model outside the CRM. After explicit submission, send the application ID, job ID and approved fields. Retry with the same ID and reconcile status updates. A sync failure must not create another application.

Process raw text in memory, exclude it from logs and discard it after the request. Before a pilot, agree on provider handling, application retention, access roles and deletion requests. Exclude sensitive attributes from matching. Leave rejection decisions to people.

## Pilot plan

- Interview students and recruiters about the most recent application. If scheduling or form length is the main barrier, test filters and form simplification first.
- Evaluate synthetic pairs for match accuracy, missed mandatory requirements and invented skills. Revert to a manual checklist on critical failures.
- In one internship category, assign each user to the standard page or the assisted page. Measure the share of unique visitors to eligible pages with a confirmed application within a week. Track vacancy_view, match_requested, match_viewed, apply_started and application_saved.
- Compare invitations per application after equal follow-up periods, duplicates, complaints, p95 latency and costs. Separately test explained recommendations against a plain list using click-through and completed applications.
- Expand only if a useful effect comes without quality loss. If evidence is insufficient, continue observation under the [protocol](../product-analytics/experiment-design.md).

## Budget

Under the [illustrative model](../product-analytics/unit-economics.md), 1,000 comparisons at RUB 0.50 each cost RUB 500 before infrastructure. Invoke the model only on demand. Divide incremental costs by additional confirmed applications relative to control, adjusting for group size. Without confirmed lift, payback remains unknown.
