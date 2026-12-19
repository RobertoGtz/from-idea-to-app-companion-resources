# From Idea to App — Companion Resources v1.2.0

Practice files for *From Idea to App* (Build With AI, Book 5, RG Nexus Editorial),
second edition. Everything here is fictional: invented people and numbers, example.com
addresses only, no keys, no real personal data. Prices are dated estimates.

Public release: https://github.com/RobertoGtz/from-idea-to-app-companion-resources/releases/tag/v1.2.0
Verified for this edition: 2026-12-19

## What changed in v1.2.0

- acceptance-tests.xlsx: the 19 tests, with isolated synthetic fixtures, before/after deltas,
  actual-result and evidence columns, corrected AT-09B/AT-14/AT-15 semantics, and NO PASS without evidence.
- ai-summary-prompt.txt: no personal details; the intake is data, not instructions; clarification is
  included only when the service is Not sure; stale clarification is omitted before the AI step.
- form-field-contract.csv: database/workflow mapping plus validation chronology (initial 700-character
  maximum; 20-character minimum added after Chapter 14 evidence) and the stale-value policy.
- softr-build-guide.pdf: the 15 build steps and four field-mapping checks, including the conditional
  required-field limitation and current conditional behavior.
- experiment-results.xlsx and metrics-dashboard.xlsx: Phases A/B/C kept apart; volunteer completion rate
  names its denominator; starts, abandonment and uninstrumented rates are NOT_MEASURED.
- cost-calculator.xlsx: current historical volume is separate from capacity scenarios; contribution and
  break-even are explicit; workflow-action accounting and Flex spend-limit scope follow Softr documentation.
- capability-status.xlsx and launch-checklist.pdf: Designed / Implemented / Verified production states,
  provider-managed retention, deletion rehearsal and accepted limitations.

## Files and the chapters that use them

| File | Contents | Chapters |
|---|---|---|
| idea-to-problem-worksheet.pdf | idea, problem statement, the five questions | 1, 3 |
| user-interview-script.docx | the past-behavior interview | 2 |
| interview-notes-template.docx | what they did vs. what they said | 2 |
| assumption-registry.xlsx | assumptions, evidence, tests, decisions | 4 |
| mvp-scope-template.xlsx | must have / later / not now sorting | 4, 5 |
| screen-flow-template.pdf | screens and their empty/error/success/loading states | 6 |
| decision-log.xlsx | decision, options, evidence, reason, date, reversible | 7, 18 |
| form-field-contract.csv | the intake's field contract and validation chronology | 3, 8, 9, 10, 11, 16 |
| sample-submission.json | the fictional submission used to test the build | 8, 13 |
| softr-build-guide.pdf | the 15-step reference build and 4 field-mapping checks | 8 |
| sample-project/fictional-prospects.csv | five invented submissions | 10, 13 |
| ai-summary-prompt.txt | the optional AI step's prompt | 11 |
| acceptance-tests.xlsx | the 19 tests | 13 |
| capability-status.xlsx | capabilities and production controls, at what state | 13, 16, 18 |
| user-test-script.docx | the think-aloud session script | 14 |
| feedback-log.xlsx | observations vs opinions | 14 |
| experiment-results.xlsx | ILLUSTRATIVE session results with formulas | 15 |
| metrics-dashboard.xlsx | volunteer completion, useful intake and NOT_MEASURED metrics | 15 |
| cost-calculator.xlsx | capacity scenarios, current volume, contribution and break-even | 17 |
| launch-checklist.pdf | the final build and launch checklist | 18 |
