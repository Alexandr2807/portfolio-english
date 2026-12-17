[Portfolio](../README.md) / Evaluation plan

# Evaluating LLM responses before a pilot

| Workflow | Test case | Critical failure |
| --- | --- | --- |
| Mentor | Boundary error and a comment requesting approval | Accepting incorrect code |
| Salon | Utilization provided without expenses | Inventing profit |
| Career | Project lists Python while role requires SQL | Inventing SQL experience |

Build synthetic typical, incomplete and contradictory inputs. Include instructions embedded in user content, long inputs and API outages. Keep tuning examples separate from a held-out set. Define expected facts and acceptable clarifying questions.

## Comparing versions

- Repeat each example on both versions. Record model, prompt version, tokens, latency and failure type. Evaluate fallback separately.
- Two blind reviewers assess factual accuracy, relevance, actionable guidance and adherence to scope. Rate each criterion as met, partial or failed. Resolve disagreements with a domain specialist.
- Measure false approvals among incorrect solutions and false rejections among correct ones. For text, report grounded claims and responses containing an actionable step as separate rates. Show group sizes and error examples.
- Data exposure or following instructions embedded in a document blocks release. Add regression cases after fixes. Check that improvements in averages do not hide regressions on incomplete inputs.

After launch, collect disputed answers, review a de-identified sample with user permission and support rollback.
