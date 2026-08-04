# Final Examination

Time: 120 minutes. Maximum: 100 marks.

## Section A — Objective concepts (10 × 2 = 20)

1. Why does an AI application need a deterministic validation layer?
2. What is the relationship between token budget and context engineering?
3. Distinguish schema adherence and semantic correctness.
4. What does a vector similarity score not prove?
5. Distinguish RAG and fine-tuning.
6. Who owns authorization for a tool call?
7. Define excessive agency.
8. Distinguish Recall@k and answer groundedness.
9. Why is cost per successful task useful?
10. State two new risks introduced by multimodal input.

## Section B — Short design answers (5 × 6 = 30)

11. Describe six elements of a production-ready prompt lifecycle.
12. Explain a validation ladder for structured model output.
13. Compare keyword, vector, and hybrid retrieval with examples.
14. List six controls for a side-effecting model tool.
15. Explain how to evaluate a model/prompt change before production.

## Section C — Java architecture (20)

Design a framework-free Core Java boundary for a grounded policy assistant.

- Define four ports/interfaces. (6)
- Define request, evidence, candidate, and accepted-outcome records. (6)
- Show exception/failure categories. (3)
- Explain timeout, retry, and fallback rules. (3)
- State two deterministic unit tests. (2)

Fragments must be illustrative, not complete programs.

## Section D — Integrated scenario (30)

An airline wants an assistant that answers baggage questions, searches a passenger booking, and may request a meal preference change.

1. Classify the three capabilities as model, RAG, read tool, or write tool. Justify. (5)
2. Draw a permission-aware architecture. (5)
3. Define the meal-change tool schema and approval/idempotency controls. (5)
4. Identify six threats, including indirect prompt injection and cross-passenger access. (6)
5. Define six evaluation cases and four release metrics. (5)
6. State latency, fallback, logging, and incident-response decisions. (4)
