# Assignment 04 — Structured Output Contract

## Scenario

Design the output contract for extracting a passport-application checklist from a user question and approved policy excerpts.

## Deliverables

1. JSON-like schema containing applicant category, required documents, warnings, evidence IDs, and sufficientEvidence.
2. Corresponding Java record/enums as a non-runnable fragment.
3. Validation table covering syntax, schema, domain, referential, policy, and quality checks.
4. Outcomes for accepted, needs-review, refused, and invalid.
5. Five invalid output examples and expected handling.

## Constraints

- the model may not invent a document requirement;
- evidence IDs must come from supplied excerpts;
- no final legal or government eligibility decision;
- missing evidence must produce an explicit insufficient state.

## Rubric

| Criterion | Marks |
| --- | ---: |
| Schema completeness | 8 |
| Java mapping | 5 |
| Layered validation | 8 |
| Failure outcomes | 5 |
| Risk awareness | 4 |
