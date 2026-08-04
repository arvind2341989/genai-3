# Module 02 — Java-to-AI Mental Models

## Learning objectives

- map Java interfaces, records, exceptions, and testing concepts to AI boundaries;
- separate deterministic application responsibilities from model responsibilities;
- use dependency inversion to avoid provider coupling;
- model uncertainty and review status explicitly.

## The hybrid application

~~~mermaid
flowchart LR
    UI["Request"] --> JAVA["Deterministic Java boundary"]
    JAVA --> MODEL["Probabilistic model"]
    MODEL --> VALIDATE["Validation and policy"]
    VALIDATE --> RESULT["Accepted, repaired, reviewed, or rejected"]
~~~

The Java layer owns invariants. The model can suggest values; it must not silently redefine business rules.

## Familiar Java ideas that still matter

| Java idea | AI-system use |
| --- | --- |
| Interface | Abstract provider or model interaction |
| Record/POJO | Define request, result, and validated output |
| Validator | Enforce schema and business constraints |
| Exception hierarchy | Separate transient, permanent, policy, and parsing failures |
| Strategy pattern | Select models or prompt policies by use case |
| Decorator | Add logging, retry, caching, or moderation |
| Repository | Retrieve approved documents, not “store knowledge in the prompt” |
| Unit test | Verify deterministic prompt assembly and validation |
| Golden dataset | Evaluate model behavior over representative cases |

## Boundary-first design

~~~java
// Illustrative fragment; no SDK or networking implementation is supplied.
interface LanguageModelGateway {
    ModelReply generate(ModelRequest request) throws ModelGatewayException;
}

record ModelRequest(
        String task,
        String userInput,
        Map<String, String> trustedContext,
        OutputContract outputContract) {
}

sealed class ModelGatewayException extends RuntimeException
        permits RateLimited, ProviderUnavailable, InvalidModelOutput, PolicyRejected {
}
~~~

The domain code should depend on LanguageModelGateway, not an SDK class. This allows the provider adapter, fake test implementation, or future local model to change without rewriting business logic.

## Do not overextend Java analogies

| Analogy | Helpful part | Where it breaks |
| --- | --- | --- |
| Prompt is a method call | Has input and desired outcome | Natural-language contracts are less strict |
| Context window is memory | Capacity is limited | It is token-based and model-dependent |
| Temperature is randomness | Affects variation | It is not a correctness dial |
| RAG is a repository lookup | Retrieves information | Retrieval is similarity-based and fallible |
| Agent is a service object | Coordinates actions | It may choose a variable path at runtime |

## Deterministic shell, probabilistic core

~~~java
record ReviewDecision(boolean accepted, List<String> reasons) {}

final class AnswerService {
    private final LanguageModelGateway gateway;
    private final OutputValidator validator;

    ReviewDecision review(Question question) {
        ModelRequest request = PromptPolicy.forQuestion(question);
        ModelReply candidate = gateway.generate(request);
        return validator.check(candidate, question.allowedEvidence());
    }
}
~~~

Even in this incomplete fragment, PromptPolicy and OutputValidator remain ordinary deterministic components. Their tests should not require a live model.

## Failure taxonomy

| Failure | Example | Typical response |
| --- | --- | --- |
| Transport | Timeout or connection reset | Bounded retry |
| Capacity | Rate limit | Backoff, queue, or graceful fallback |
| Contract | Invalid JSON or missing field | Reject or bounded repair |
| Content policy | Unsafe request/output | Refuse, route, or review |
| Grounding | No suitable evidence | Say “insufficient evidence” |
| Business validation | Invalid passport date | Reject; never “best guess” |
| Quality | Irrelevant but valid answer | Evaluate and improve prompt/retrieval |

## Knowledge check

1. Why should domain services depend on an interface rather than an SDK client?
2. Which AI failures are not HTTP failures?
3. Where should business validation run?
4. What is the danger of treating RAG as an exact repository lookup?
5. Give one deterministic unit test for an AI feature.

## Interview drill

“How would you integrate an LLM into an existing Core Java application?” Answer using boundaries, contracts, security, failure handling, evaluation, and observability—not only SDK syntax.
