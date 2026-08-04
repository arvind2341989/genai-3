# Snippet 06 — Bounded Resilience

~~~java
record RetryPolicy(
        int maximumAttempts,
        Duration initialBackoff,
        Set<FailureKind> retryableFailures) {
}

AiOutcome invokeWithPolicy(AiRequest request, RetryPolicy policy) {
    for (int attempt = 1; attempt <= policy.maximumAttempts(); attempt++) {
        try {
            return validate(client.send(request));
        } catch (AiFailure failure) {
            if (!policy.retryableFailures().contains(failure.kind())
                    || attempt == policy.maximumAttempts()) {
                return fallbackOrFailure(failure);
            }
            backoffWithJitter(attempt, policy.initialBackoff());
        }
    }
    throw new IllegalStateException("unreachable");
}
~~~

## Review prompts

- Which FailureKind values must never be retried?
- Why must validation happen on every attempt?
- How does an end-to-end deadline constrain this loop?
- Why is retrying a model call different from retrying a side-effecting tool?
