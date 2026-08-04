# Module 12 — Production Architecture Patterns

## Learning objectives

- design a layered Java AI feature;
- select sync, async, streaming, caching, and fallback patterns;
- place retrieval, policy, validation, and observability correctly;
- defend architecture decisions using quality, risk, cost, and operations.

## Reference architecture

~~~mermaid
flowchart TD
    API["API or UI"] --> AUTH["Authentication and request policy"]
    AUTH --> ORCH["Use-case orchestrator"]
    ORCH --> RET["Retriever"]
    ORCH --> GW["Model gateway"]
    ORCH --> TOOL["Approved tool gateway"]
    RET --> IDX["Search/index"]
    GW --> PROVIDER["Model provider"]
    TOOL --> SYSTEM["Business systems"]
    ORCH --> VAL["Output validation"]
    VAL --> API
    ORCH -.-> OBS["Metrics, traces, safe audit"]
~~~

## Architectural rules

1. Domain policy does not live only in a prompt.
2. Provider SDK objects do not cross into business services.
3. Retrieval applies authorization before returning content.
4. Tool execution is distinct from model generation.
5. Every external call has a timeout and budget.
6. All output passes use-case validation.
7. Telemetry supports diagnosis without leaking sensitive content.

## Interaction patterns

| Pattern | Use when | Design concern |
| --- | --- | --- |
| Synchronous | Short user-facing task | Deadline and graceful timeout |
| Streaming | Early tokens improve experience | Partial output may be unsafe or later corrected |
| Async job | Long document or batch task | Status, cancellation, idempotency |
| Queue | Need load smoothing and retry isolation | Stale tasks and ordering |
| Cache | Same safe result can be reused | User scope, freshness, prompt/model version |
| Fallback | Degraded service is acceptable | Do not conceal lower quality |

## Java ports

~~~java
interface ModelPort {
    Candidate generate(GenerationRequest request);
}

interface RetrievalPort {
    List<Evidence> retrieve(Query query, AccessScope accessScope);
}

interface SafetyPort {
    SafetyDecision assess(SafetyInput input);
}

interface TelemetryPort {
    void record(AiOperationEvent event);
}
~~~

## Caching

Cache keys may need:

- normalized task input;
- authenticated scope or tenant;
- prompt version;
- model/configuration version;
- source/index version;
- policy version;
- locale;
- output-contract version.

Never share personalized results across users. Define expiry and invalidation, not only storage.

## Streaming caution

If tokens are displayed before full validation, the application may expose unsafe, unsupported, or malformed content. Options include buffered moderation, sentence-level checks, restricted use cases, or a visible draft state.

## Resilience

- bulkheads isolate expensive AI traffic;
- circuit breakers stop repeated calls to an unhealthy dependency;
- bounded retry handles transient failures;
- rate limiting protects provider quota and budget;
- graceful degradation offers search results, templates, or human escalation;
- load shedding rejects low-priority work under pressure.

## Knowledge check

1. Why should model gateway and tool gateway be separate?
2. What belongs in a cache key?
3. What new risk does streaming introduce?
4. What does graceful degradation mean for a RAG assistant?
5. Why should authorization happen before retrieval?
