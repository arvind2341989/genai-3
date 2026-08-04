# Java Integration Interview Questions

## 1. How would you integrate an LLM into a Core Java application?

Define a domain-facing gateway interface, implement a provider adapter, externalise secrets/configuration, add timeouts and bounded retries, map provider responses, validate output, enforce safety, and record safe telemetry.

## 2. Why use an interface around an AI SDK?

It prevents provider types from entering domain code, supports fakes and contract tests, and makes model/provider replacement a bounded adapter change.

## 3. Which Java types are useful for AI contracts?

Records/POJOs for requests and outputs, enums for controlled states, sealed interfaces for outcomes, collections for evidence, and domain exceptions for failure classes.

## 4. Why use sealed outcomes?

They force callers to handle accepted, refused, invalid, needs-review, or insufficient-evidence states rather than treating every string as success.

## 5. How would you model model-output validation?

Use staged validators: parse, schema, domain rules, evidence/reference checks, policy, and quality. Return structured errors and never bypass later stages after repair.

## 6. Checked or unchecked exceptions for provider failures?

Either can work with a consistent architecture. The important design is a typed taxonomy separating retryable transport/capacity failures from permanent input, policy, and contract failures.

## 7. How do you test a service without calling a live model?

Inject a fake gateway returning controlled candidates. Test prompt assembly, authorization, mapping, validation, retry decisions, and domain outcomes deterministically.

## 8. What belongs in a provider adapter?

SDK request construction, authentication/config mapping, response extraction, provider error translation, usage/request IDs, and feature compatibility—not business policy.

## 9. How should API keys be handled?

Never hard-code or commit them. Use scoped credentials from approved secret management, rotate them, restrict access, and prevent them from reaching logs or prompts.

## 10. How do you implement retries safely?

Classify failures, limit attempts and elapsed time, use exponential backoff with jitter, honor provider guidance, do not retry permanent failures, and keep tool side effects separately idempotent.

## 11. What timeouts are needed?

Connection, read/response, individual tool, and overall request deadline. Cancellation should propagate when the caller disconnects or the deadline expires.

## 12. How do you handle rate limits?

Backoff when appropriate, cap concurrency, queue/defer lower priority work, respect budgets, monitor quota, and provide a graceful fallback.

## 13. How would you represent token usage?

A value object with input, output, cached/reasoning categories if available, and total. Keep provider-specific details in an adapter mapping.

## 14. How do you prevent SDK version coupling?

Pin and review dependencies in the eventual implementation, wrap the SDK, use contract tests, avoid SDK types in the domain, and confirm migrations against official docs.

## 15. How would you parse structured output?

Use an established JSON mapper into a DTO/record, reject unknown or missing fields according to policy, then perform domain and evidence validation.

## 16. Why not concatenate user input directly into a prompt?

It blurs instruction/data boundaries and can create injection or formatting problems. Use a controlled assembler, delimit/escape content, minimise data, and still validate behavior.

## 17. How would you design a RAG retriever interface?

Accept a query plus authenticated access scope and return evidence chunks with stable IDs, source/version metadata, scores, and possibly reasons. Authorization must not be optional.

## 18. Where should authorization for a tool call happen?

In deterministic application code using the authenticated principal and tool policy. Never trust user/model claims inside the prompt.

## 19. How would you avoid duplicate tool writes?

Validate state, require confirmation as appropriate, generate an idempotency key tied to the intended operation, and reconcile ambiguous timeout results.

## 20. How do you implement model routing?

Place selection behind policy/strategy based on use case, risk, modality, latency, cost, and measured quality. Do not let untrusted input choose unrestricted models.

## 21. How would caching work?

Key by normalized input plus security scope and configuration/source/policy versions; define TTL and invalidation; never share personalized responses across principals.

## 22. How would you expose streaming from Java?

Use a reactive/publisher or callback abstraction in an implementation, but define buffering, cancellation, backpressure, moderation, and partial-output policy before exposing tokens.

## 23. What makes an AI event safe to log?

It contains diagnostic metadata and sanitized identifiers but no credentials or unnecessary personal/raw prompt content. Apply classification, redaction, access, and retention rules.

## 24. How would you represent prompt versions?

Use immutable identifiers/version metadata tied to template, output schema, policy, and deployment. Record the version on each operation and eval report.

## 25. Which design pattern is most important?

No single pattern wins, but ports/adapters plus explicit outcome types are foundational: they isolate unstable providers and force the application to acknowledge uncertainty and failure.
