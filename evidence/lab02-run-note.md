# Lab 02 - Plugin and Learn Evidence

- Date: 2026-10-01. No execution timestamp was recorded.
- Objective: Review `GetReviewStatus` against the Customer Follow-up contract and date boundary cases; record the skill and Microsoft Learn MCP use.
- Work mode: Static review only. No AL source, tests, or project configuration were changed.

## Plugin and skill provenance

| Item | Observed evidence | Result and limit |
| --- | --- | --- |
| Package | [plugin.json](../../review-dates-lab/plugin.json) declares `name: review-dates-lab` and `version: 0.2.0`. | This identifies the package source; the manifest alone does not prove its registration state in VS Code. |
| Component used | Skill `review-date-rules`, read from [SKILL.md](../../review-dates-lab/skills/review-date-rules/SKILL.md). Its guidance requires checking blank, earlier, same and later dates, the explicit reference date, calendar-day rules, and repeat behavior. | The skill was available in this session and was explicitly read and applied. Plugin registration/enabled state was not independently inspected during this review. |
| Boundary examples | [boundary-cases.md](../../review-dates-lab/skills/review-date-rules/boundary-cases.md); the matching workshop template is [boundary-cases.md](../templates/plugin/skills/review-date-rules/boundary-cases.md). | Read as acceptance examples, not as executed results. |

## Review result

Compared [CustomerFollowUpMgt.Codeunit.al](../App/src/CustomerFollowUpMgt.Codeunit.al) with [contract.es.md](../contract.es.md), [cases.csv](../cases.csv), and the boundary examples. No discrepancy was found in `GetReviewStatus`:

- It rejects a blank `AsOfDate` and closing dates through the supplied validation helpers.
- It returns `Unscheduled` for `0D`, `Overdue` for a date earlier than `AsOfDate`, `DueToday` for equality, and `Scheduled` for a later date.
- It receives `AsOfDate` explicitly and does not read `Today`/`WorkDate` or modify a record.

These are static code observations, not test outcomes. `cases.csv` marks C02-C04 as expected starter failures; those labels are baseline expectations, not results from this review. C11-C12 concern `MarkReviewed`, which currently raises `Workshop action pending implementation.` and is outside the reviewed function.

## Microsoft Learn MCP

1. Called Microsoft Learn MCP documentation search with the query `site:learn.microsoft.com/dynamics365/business-central/dev-itpro/developer/methods-auto/system/system-workdate-method WorkDate AL returns working date current session`.
2. Fetched the returned official page, [System.WorkDate([Date]) Method](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/developer/methods-auto/system/system-workdate-method), using Microsoft Learn MCP.

The search and page fetch both returned successfully. Learn states that `WorkDate` gets or sets the work date for the current session; its optional `NewDate` parameter and return value are `Date`. It also notes that setting `NewDate` to `Today` or `0D` makes the work date follow the calendar day. This describes the interface's source of the reference date. The page passes `WorkDate()` as the explicit `AsOfDate`; `GetReviewStatus` itself does not call the API. Tests can therefore use fixed dates independently of the session setting.

## Files and pending checks

- Files changed for this record: [lab02-run-note.md](lab02-run-note.md) only. No application or test source files were edited.
- Not executed in this review: AL compilation, C01-C06, or the full C01-C12 suite. Do not interpret the static comparison as test execution.
- Existing evidence in [lab01-run-note.md](lab01-run-note.md) records a prior compilation with 0 errors and 5 AA0215 warnings. It also records an AL Test Runner attempt ending with exit code 1 because the runner could not access Docker/resolvable server-container context; no complete test report was produced. Those are prior observations, not checks run for this note.
- Pending: obtain a working test-runner/sandbox setup and save an actual test report. To certify the full increment, first implement and validate `MarkReviewed`; C11-C12 are not expected to pass while its pending error remains.
