# Python Mentor · First pilot protocol

[Case study](../cases/python-mentor.md) · [Local checks](checks.md)

**Research question.** Can a beginner explain a bug and apply the correction to a new task after one hint? This is a qualitative study plan. Recruitment has not started.

## Preparation

Recruit 5–10 adult students familiar with variables and conditions who have not taken the lesson. Invite volunteers through a study group with no impact on grades. Record prior AI experience separately. Obtain consent and allow withdrawal. Use random IDs, test accounts and supplied files only. Obtain separate consent for screen recording. Delete recordings, accounts and uploads within a week after review.

Before recruitment, restrict external access, rotate the signing key and clear the test database. Check [examples M01–M08](examples.csv). First test usability with one fixed expert hint, “What happens when only one condition is true?” Evaluate the live model separately with an approved provider and participant permission. Keep modes separate.

## 25-minute session

1. **0–4 min.** “Tell me about your last Python bug. How did you spot it? Who helped?”
2. **4–9 min.** Give the participant a test account and the goal “Find the first task and get feedback.” The supplied solution.py uses age >= 18 or knows_python. Both conditions must hold. Avoid pointing out buttons.
3. **9–16 min.** Ask the participant to read the review aloud and edit the file. Note the first attempt, pauses and moderator support. Check (17, False), (17, True), (18, False), (18, True) manually. Only the last pair should pass.
4. **16–20 min.** Without hints, write a condition for awarding a certificate with a score of at least 60 and a submitted project. Test 59 and 60 with both flag values.
5. **20–25 min.** “What did you change and why? Where were you unsure? How did you verify the suggestion? What would you have done without the tool? What might keep you from using it again?”

Offer an independent exercise the next day and check for return after a week. Record reminders separately. Do not count dropouts as successes.

## Observation log

Start manually. Record participant_id, time, task_id, attempt, mode, assistance, outcome and error category. Exclude file contents and dialogue.

| Event | Trigger |
| --- | --- |
| session_started | Participant receives the task |
| lesson_opened | Task instructions visible |
| upload_attempted / upload_failed | File selection / categorized error |
| review_viewed | Participant sees feedback, flag fallback |
| retry_submitted | Corrected file uploaded |
| solution_verified | Moderator checks four cases |
| transfer_verified | New condition checked |
| returned | Learning activity on D1 or D7 |

## Decision rules set before testing

Proposed thresholds among all starters for moving to the next iteration are at least 80% viewing feedback unassisted, 70% correcting the bug independently within seven minutes of feedback and 60% solving the transfer task. Round required counts up. Report failures separately and median time among successful participants. Stop a session for data exposure. Disable AI mode for a critically wrong suggestion and add the case to regression tests.

If learners cannot find upload, revise the interface. If they fix the code without understanding it, revise the hint. Report counts and denominators. This small group cannot establish statistically significant lift.
