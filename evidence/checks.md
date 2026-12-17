# Local test results

[Portfolio](../README.md) · [Pilot plan](pilot.md) · [Synthetic cases](examples.csv)

Environment: Windows, Python 3.11 and Node.js 24. Tests used source copies, synthetic users and local storage. External AI and Telegram calls were simulated. No existing automated test suites were found in the two projects. These checks do not measure real model quality.

## Python Mentor · b3b392d

FastAPI TestClient with a separate SQLite database and a random signing key. Mock HTTP calls simulated provider success and timeout.

| Action | Observation |
| --- | --- |
| Request course blocks while signed out | HTTP 403 |
| Register, repeat registration, sign in | 200, 400, 200 |
| Submit and retrieve onboarding answers, fetch blocks and first lesson | HTTP 200 |
| Upload a .txt file or a .py file with invalid UTF-8 | Both rejected with 400 |
| Submit .py without a key and during simulated timeout | Two fallback responses |
| Simulate a successful provider response | Returned the supplied text with the openrouter label |
| Inspect submissions table | Two fallback records and one labeled openrouter |

TypeScript passed a no-emit check. A local Next.js server returned 200 for /register, /login, /onboarding, /learn and /learn/1. The full browser journey from registration to feedback was not tested end to end.

**Demo takeaway.** A provider label cannot establish quality. Grade corrections independently in the pilot.

## AI Business Assistant · 477d78e

The standard install failed dependency resolution. python-telegram-bot 20.7 requires httpx~=0.25.2 while the project pins 0.27.0. Handler tests used HTTPX 0.25.2 in a separate directory. Incoming messages and outbound replies were simulated with polling disabled.

- /start opens the menu. Choosing a review prompts for a salon description.
- Short input triggers clarification. A 2,001-character message was rejected. An immediate repeat triggered rate limiting.
- A fictional profile with a city, average spend, booking volume and a problem passed validation. The mock analysis appeared in the reply, followed by suggested next steps.
- Without an API key the same complete description triggered a request for more facts. The bot should distinguish service failures from user input problems.

Deep audits, payments, live Telegram and real model responses were outside this run.
