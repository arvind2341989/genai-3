# Assignment 06 — Retrieval Evaluation

Create a 15-query retrieval benchmark for the HR assistant.

## Required query types

- direct terminology;
- paraphrases;
- exact policy IDs;
- multi-condition questions;
- ambiguous questions;
- no-answer questions;
- outdated-policy traps;
- unauthorized-scope questions.

For each query define relevant chunk IDs. Given a hypothetical top-5 result list, calculate or explain:

- Recall@5;
- Precision@5;
- reciprocal rank;
- permission correctness;
- freshness correctness.

Recommend whether keyword, vector, or hybrid retrieval best fits each query family.

## Rubric

Dataset 8, relevance labels 6, metric reasoning 8, search recommendation 5, failure analysis 3.
