# Intermediate Interview Questions

## 1. How do you choose between keyword and vector search?

Keyword search is strong for exact identifiers and rare terms; vector search finds semantic paraphrases. Hybrid retrieval is often appropriate, but the choice should be evaluated by query family.

## 2. What is chunking in RAG?

Chunking divides source content into retrievable units. Good chunks preserve semantic meaning, metadata, and citations while fitting the context budget.

## 3. Why is top-k retrieval alone dangerous?

It always returns the nearest candidates even if none are relevant. Use measured thresholds, no-result behavior, reranking, and evaluation.

## 4. What is Recall@k?

The proportion of relevant items retrieved within the first k results. It evaluates retrieval coverage, not final-answer quality.

## 5. How do you diagnose a wrong RAG answer?

First check whether relevant evidence was retrieved. If not, inspect indexing/query/retrieval. If yes but output is unsupported, inspect prompt/generation/validation.

## 6. How do you prevent fabricated citations?

Give evidence stable IDs, constrain the output to those IDs, and deterministically verify that every cited ID was supplied and accessible.

## 7. How do you handle no-answer cases?

Set a relevance/evidence rule, explicitly allow abstention, return a typed insufficient-evidence outcome, and offer clarification or escalation.

## 8. What is prompt injection?

Untrusted content attempts to alter higher-priority instructions or influence tools/data access. Defend with architectural controls, not only prompt wording.

## 9. What is indirect prompt injection?

The malicious instruction is embedded in retrieved documents, web pages, emails, or tool results rather than typed directly by the user.

## 10. Why are system prompts insufficient for security?

Prompts are interpreted by a probabilistic model and do not establish authenticated identity, permissions, network boundaries, or transaction controls.

## 11. What is least privilege for an AI tool?

Give the narrowest data, actions, duration, call count, and permissions needed. Prefer read-only and require approval for consequential writes.

## 12. Why do tool calls need idempotency?

Timeouts and retries can repeat side effects. An idempotency key lets the target recognise the same intended operation.

## 13. Workflow versus agent?

Use a workflow when steps are known and deterministic orchestration suffices. Use a bounded agent only when variable planning adds measured value.

## 14. What is excessive agency?

The system has more capability, autonomy, data access, or duration than the task requires, increasing accidental or malicious impact.

## 15. What is schema validation unable to prove?

Factuality, relevance, authorization, evidence support, freshness, fairness, and correct business meaning.

## 16. How would you evaluate groundedness?

Score whether claims are supported by supplied evidence, validate citations, use human-calibrated rubrics, and include unsupported and conflicting-source cases.

## 17. What is a golden dataset?

A reviewed, versioned set of representative evaluation cases and expected behaviors used as a regression baseline.

## 18. What are the risks of model-based judges?

Bias, nondeterminism, preference for similar models/styles, poor domain knowledge, and drift. Calibrate against humans and combine with deterministic checks.

## 19. How should model changes be released?

Run offline regression, compare quality/safety/latency/cost, inspect case-level regressions, obtain risk-based approval, canary, monitor, and retain rollback.

## 20. How do you control denial of wallet?

Authentication, per-user/tenant quotas, input/output limits, tool/call budgets, rate limiting, caching where safe, alerts, and load shedding.

## 21. What should be logged for an AI request?

Safe identifiers, use case, prompt/model/index/policy versions, latency, token usage, retry, validation, safety, evidence IDs, fallback, and feedback—without secrets or unnecessary raw content.

## 22. What is semantic caching?

Reusing an answer for semantically similar requests. It can save cost but risks wrong scope, stale answers, privacy leakage, and false similarity.

## 23. What risks does streaming introduce?

Partial content may be displayed before full validation or moderation, and later output may contradict earlier tokens. Use buffering or restricted use cases.

## 24. How do you evaluate RAG security?

Test permission filtering, tenant isolation, malicious documents, source deletion, invented citations, data exfiltration attempts, and unsafe tool influence.

## 25. Fine-tuning or RAG?

RAG is usually for current, traceable external knowledge; fine-tuning is for adapting behaviour or patterns where supported. They address different problems and can coexist.
