# Assignment 10 — Capstone Design Dossier

## Goal

Design a production-conscious GenAI feature for one approved domain without implementing it.

## Approved domains

- employee-policy assistant;
- passport guidance assistant;
- banking FAQ navigator;
- campus placement coach;
- airline support assistant.

## Mandatory dossier

1. Problem statement, personas, success metrics, and non-goals.
2. AI suitability analysis and deterministic alternatives.
3. Requirements and risk classification.
4. Context, prompt, and output contracts.
5. Core Java port/interface fragments.
6. Architecture and sequence diagrams.
7. RAG design, or written justification for no RAG.
8. Tool design, or written justification for no tools.
9. Security, privacy, safety, and human-oversight plan.
10. 25-case evaluation dataset outline and release thresholds.
11. Failure, fallback, observability, cost, and performance plan.
12. Architecture decision record.
13. Rollout and incident-response plan.
14. Five-minute presentation and ten-minute defence.

## Hard constraints

- no runnable code or framework;
- no real personal data;
- no autonomous high-impact action;
- no claim that prompt instructions alone enforce security;
- evidence and abstention required for factual policy advice;
- current provider facts must link to official sources.

## Rubric

| Area | Marks |
| --- | ---: |
| Problem and AI suitability | 10 |
| Java boundary and architecture | 15 |
| Prompt, context, output contracts | 10 |
| RAG/tools decisions | 10 |
| Security, privacy, responsible AI | 15 |
| Evaluation and test design | 15 |
| Reliability, telemetry, cost | 10 |
| Diagrams and clarity | 5 |
| Presentation and defence | 10 |

## Viva prompts

- What will your system do when evidence is absent?
- Which component owns authorization?
- How would you detect a retrieval regression?
- Which change can be rolled back fastest?
- What is the highest-risk failure?
- Which part remains probabilistic?
- Why is your design simpler than an agent?
- What production data will you refuse to log?
