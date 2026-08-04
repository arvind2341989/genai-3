# Module 13 — Observability, Cost, and Performance

## Learning objectives

- define useful AI telemetry and service-level indicators;
- reason about token, retrieval, tool, and infrastructure costs;
- optimise only after measuring quality;
- design alerts and feedback loops.

## Observable operation

~~~mermaid
flowchart LR
    R["Request"] --> T["Trace"]
    T --> RET["Retrieval span"]
    T --> MOD["Model span"]
    T --> TOOL["Tool spans"]
    T --> VAL["Validation span"]
    RET --> M["Metrics"]
    MOD --> M
    TOOL --> M
    VAL --> M
~~~

## Telemetry dimensions

| Dimension | Examples |
| --- | --- |
| Identity | Use case, operation ID, tenant-safe identifier |
| Configuration | Prompt, model, index, schema, and policy version |
| Quality | Validation result, groundedness score, feedback |
| Safety | Moderation decision, review/refusal outcome |
| Performance | End-to-end and dependency latency percentiles |
| Reliability | Error type, retry, fallback, cancellation |
| Usage | Input/output tokens, tool calls, retrieved chunks |
| Cost | Estimated provider and infrastructure cost |

## Latency budget

~~~text
End-to-end deadline
  = authentication and policy
  + query rewriting
  + retrieval and reranking
  + model generation
  + tool execution, if any
  + validation and rendering
  + network overhead
~~~

Optimising only model latency can miss a slow index, sequential tool calls, or repeated repair attempts.

## Cost model

~~~java
record Usage(long inputTokens, long outputTokens, int toolCalls) {}
record UnitPrice(BigDecimal inputPerMillion, BigDecimal outputPerMillion) {}

BigDecimal estimate(Usage usage, UnitPrice price) {
    // Illustrative arithmetic; currency and provider rules are omitted.
    return tokenCost(usage.inputTokens(), price.inputPerMillion())
            .add(tokenCost(usage.outputTokens(), price.outputPerMillion()));
}
~~~

Costs can also include embeddings, vector storage, reranking, network transfer, logging, human review, and failed retries.

## Optimisation order

1. Define the quality and safety threshold.
2. Establish a baseline.
3. Remove unnecessary context.
4. improve retrieval precision.
5. reduce repeated or sequential calls.
6. route simple tasks to an appropriate model.
7. cache only safe, reusable results.
8. batch offline work when supported.
9. compare quality again.

Cheap wrong answers are not an optimisation.

## Alerts

Alert on changes that require action:

- sudden error or timeout increase;
- cost per successful task above budget;
- validation/refusal spike;
- retrieval no-result spike;
- safety control failure;
- latency objective breach;
- unusual tool-call frequency;
- feedback/regression threshold breach.

## Knowledge check

1. Why record prompt and index versions?
2. What costs exist beyond tokens?
3. Why compare cost per successful task rather than per request?
4. Which signals reveal retrieval problems?
5. What is the correct order of quality and cost optimisation?
