[Portfolio](../README.md) / Cost model

# What does a useful answer cost?

All rates and quantities are illustrative. No provider pricing is assumed. Amounts are in Russian rubles (RUB).

Call cost = (input tokens × input rate + output tokens × output rate) / 1,000,000 for rates per million tokens.

| Workflow | Input at RUB 100 | Output at RUB 400 | Cost |
| --- | ---: | ---: | ---: |
| Code review | 2,000 | 500 | RUB 0.40 |
| Business audit | 5,000 | 1,500 | RUB 1.10 |
| Vacancy comparison | 3,000 | 500 | RUB 0.50 |

If 100 delivered reviews require 110 billed calls at RUB 0.40 each, a delivered review costs RUB 0.44. Include failed attempts. Cost per useful audit equals total audit generation spend divided by the number confirmed useful. Interpret it alongside rating coverage.

## Monthly subscription

With RUB 300 in revenue, 20 audits at RUB 1.10 and RUB 78 in other variable costs, one subscriber contributes RUB 200 before fixed expenses. At RUB 600 CAC, simple payback takes three paid months at constant contribution. Validate retention and allocate free-user costs before scaling.

Estimate LTV by summing monthly expected contribution weighted by subscription survival. Check heavy users with long histories separately. Evaluate [quality](ai-quality-evaluation.md) before limiting context or response length.
