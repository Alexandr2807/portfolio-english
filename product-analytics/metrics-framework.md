[Portfolio](../README.md) / Measurement plan

# From interface actions to outcomes

These are proposed events and observation windows. No pilot data is available. Include only cohorts with a complete observation window for each rate.

## Python Mentor

Independent solvers = registrations × activation rate × share of activated students who solve a task independently in week one.

- Activation rate — registered learners who view their first review within 24 hours / all registrations. Segment by provider.
- Lesson completion — learners who solve all required tasks within a week / lesson starters. Requires independent verification.
- Time to first successful task — median time from registration to the first correct solution among successful learners. Report the share with no success alongside it.
- D1/D7 retention — share of the registration cohort with a learning action on the next or seventh calendar day, using one time zone.
- Guardrails — false approvals, fallback rate and cost per review.

Events — registered → lesson_started → submission_uploaded → review_viewed → solution_verified. Join on lesson_id and submission_id. The final event requires independent grading.

## AI Business Assistant

Post-audit subscriptions = new users × share receiving an audit within a day × share of recipients who pay within a month.

Events — bot_started → audit_requested → audit_delivered → usefulness_rated → payment_confirmed. Require payment provider confirmation. Separate one-time purchases from subscriptions.

Repeat use is a second request within a week among review recipients. Week-four retention is the share of the same cohort submitting a request on days 22–28. Report positive ratings among respondents alongside response rate. Track cost per delivered audit by mode.

## LeadOps

Sales = unique visitors × share submitting a confirmed inquiry × share of those people buying within a month. Count people in this formula and track individual inquiries separately.

Events — page_view → form_started → submit_attempted → lead_saved → first_reply → deal_won. Reconcile by request_id. The server must confirm lead_saved.

- Speed — median and p90 from storage to the first human reply.
- Missed inquiries — valid leads without a reply by the agreed deadline / valid leads. Track attempts without a stored record separately.
- Lead-to-sale conversion — unique won leads / valid leads in the cohort.
- Time saved — difference in average active handling minutes before and after automation × comparable inquiries. Include corrections.

## Collection rules

Record event_id, UTC timestamp, pseudonymous user ID, workflow version and test variant. Deduplicate by event_id and exclude test accounts. Keep code, resumes, contact details and conversations out of analytics.

[Experiments](experiment-design.md) · [Quality](ai-quality-evaluation.md) · [Cost](unit-economics.md)
