# Core Java for AI Systems — Cheat Sheet

| Need | Java construct | Reminder |
| --- | --- | --- |
| Provider abstraction | Interface | Domain owns the interface |
| Typed request/output | Record or POJO | Validate model-created values |
| Controlled value | Enum | Reject unknown values |
| Outcome alternatives | Sealed interface | Force callers to handle refusal/review |
| Failure categories | Exception hierarchy | Separate retryable and permanent |
| Pluggable prompt/model choice | Strategy | Select through policy and evals |
| Logging/caching/retry wrapper | Decorator | Avoid hiding business outcomes |
| Evidence retrieval | Repository/port | Require access scope |
| Async task | CompletableFuture/executor | Propagate deadline and cancellation |
| Streaming | Publisher/callback abstraction | Handle backpressure and partial safety |
| Configuration | Environment/secret provider | Never hard-code secrets |
| JSON mapping | Mapper plus schema validator | Mapping is not business validation |

## Boundary checklist

- No SDK types in domain method signatures.
- No raw model string accepted without validation.
- No user/model claim used as authorization.
- No unbounded retry, tool loop, or context.
- No sensitive prompt/output in ordinary logs.
- No side effect without explicit policy and idempotency.
- No release without representative evaluation.
