# SBI PO 2027 Preparation Tracker

A central repository for planning, tracking, and reviewing preparation for the SBI Probationary Officer (PO) 2027 examination.

## Purpose

This repository is the preparation record and source of truth for:

- Syllabus coverage and topic completion
- Daily and weekly study plans
- Practice and mock-test scores
- Accuracy, speed, and weak-area analysis
- Revision history and pending actions
- Resource references and official exam updates

Detailed teaching and subject practice remain in their dedicated ChatGPT project chats. This repository stores structured progress records and planning documents.

## Preparation baseline

| Item | Current baseline |
|---|---|
| Target examination | SBI PO 2027 |
| Attempt | First attempt |
| Current level | Beginner overall |
| Quantitative aptitude | Average; basic calculations known |
| English | Basic |
| Preferred teaching language | English |
| Available study time | 5–6 hours per day |

These are the initial planning inputs and should be revised when the preparation assessment changes.

## Subject-wise study areas

### Prelims

1. Quantitative Aptitude
2. Reasoning Ability
3. English Language

### Mains

1. Reasoning & Computer Aptitude
2. Data Analysis & Interpretation
3. General / Economy / Banking Awareness
4. English Language
5. Descriptive Writing

### Phase III

1. Psychometric Test
2. Group Exercise
3. Personal Interview

The official SBI PO 2027 notification will be treated as authoritative for the final pattern, eligibility, dates, and syllabus. Until it is released, exam-pattern details are provisional and must be re-verified.

## Repository structure (planned)

```text
bpo-prep/
├── README.md
├── syllabus/
│   ├── master-syllabus.md
│   └── topic-status.csv
├── plans/
│   ├── preparation-roadmap.md
│   └── weekly-plan.csv
├── progress/
│   ├── daily-log.csv
│   ├── practice-tests.csv
│   ├── mock-tests.csv
│   └── revision-log.csv
└── resources/
    └── resource-register.md
```

Files will be added incrementally after their columns, status definitions, and update workflow are agreed. Avoid maintaining duplicate or conflicting progress records.

## Initial progress snapshot

| Work item | Status | Notes |
|---|---|---|
| Master preparation roadmap | Started | Maintained in the project planning chat |
| Quantitative Aptitude – Number System | Lesson delivered | Homework assessment pending |
| Quantitative Aptitude – Simplification & Approximation | Not started | Next planned topic |
| Reasoning Ability | Not started | Separate subject chat |
| English Language | Not started | Separate subject chat |
| General / Banking Awareness | Not started | Separate subject chat |
| Data Analysis & Interpretation | Not started | Separate subject chat |
| Mock-test baseline | Not started | Record after first diagnostic mock |

A topic should be marked **Completed** only after learning, practice, and an assessment. Lesson delivery alone does not count as completion.

## Study workflow

1. Learn concepts from fundamentals.
2. Solve worked examples.
3. Complete independent practice.
4. Take a timed topic test.
5. Record score, accuracy, time, and mistakes.
6. Review weak concepts and schedule revision.
7. Update the central progress files.

## Progress status definitions

- **Not started** — No study completed.
- **In progress** — Learning or practice is underway.
- **Needs revision** — Initial learning is done, but retention or accuracy needs work.
- **Assessment pending** — Practice is done; a test or review remains.
- **Completed** — Topic passed the agreed assessment threshold.
- **On hold** — Temporarily paused with a reason recorded.

## Data quality rules

- Record actual dates, scores, question counts, and time spent; do not estimate missing values.
- Keep attempted, correct, incorrect, and unattempted counts distinct.
- Calculate accuracy using correct answers divided by attempted questions.
- Record negative marking separately where applicable.
- Preserve historical test records; add a new row instead of overwriting an old attempt.
- Label unofficial or expected exam information clearly.
- Verify exam-specific facts against the official SBI Careers notification.

## Official reference

- [SBI Careers – Current recruitment advertisements](https://sbi.co.in/web/careers/current-openings)

## Update convention

Use clear commit messages, for example:

- `docs: add master SBI PO syllabus`
- `data: record weekly study progress`
- `data: add topic test result`
- `docs: update preparation roadmap`

This repository is intended to provide a factual, auditable record of preparation—not to replace actual study, practice, or performance analysis.
