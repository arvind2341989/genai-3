# Module 05 — Java API Integration Boundaries

## Scope

This chapter teaches integration design, not a runnable client. The official OpenAI Java SDK documentation currently identifies the Responses API as the primary API for model interaction and documents environment-based configuration. Confirm current SDK versions and supported models before implementation.

## Learning objectives

- design provider-neutral Java contracts;
- recognise request, response, usage, and error concerns;
- protect credentials and sensitive data;
- plan timeouts, retries, idempotency, rate limits, and cancellation;
- distinguish a successful API call from a successful business outcome.

## Layered design

~~~mermaid
flowchart TD
    S["Domain service"] --> G["Model gateway interface"]
    G --> A["Provider adapter"]
    A --> H["HTTPS API or SDK"]
    H --> A
    A --> V["Response mapper and validator"]
    V --> S
~~~

## Provider-neutral contract

~~~java
record AiRequest(
        String operationId,
        String promptVersion,
        List<Message> messages,
        OutputContract outputContract,
        Duration timeout) {
}

record AiResponse(
        String providerRequestId,
        String text,
        Usage usage,
        CompletionState state) {
}

interface AiClient {
    AiResponse send(AiRequest request);
}
~~~

Avoid returning a provider SDK type from domain code. Map it at the adapter boundary.

## OpenAI-oriented fragment

The following shape is based on the official Java SDK documentation, but remains deliberately incomplete and uses a placeholder model ID.

~~~java
// Illustrative only: verify SDK version, model access, and API shape.
OpenAIClient client = OpenAIOkHttpClient.fromEnv();

ResponseCreateParams params = ResponseCreateParams.builder()
        .model(MODEL_ID)
        .input("Summarise the supplied policy excerpt.")
        .build();

Response response = client.responses().create(params);
~~~

Never hard-code an API key. Environment variables are better than source code, but production systems normally use an approved secret manager, scoped credentials, rotation, and access auditing.

## Error decisions

~~~mermaid
flowchart TD
    E["Failure"] --> T{"Transient?"}
    T -- "Yes" --> B["Bounded backoff with jitter"]
    T -- "No" --> C{"Contract or policy?"}
    C -- "Contract" --> R["Reject or one bounded repair"]
    C -- "Policy" --> P["Refuse or human review"]
    B --> L{"Retry budget left?"}
    L -- "Yes" --> X["Retry"]
    L -- "No" --> F["Fallback or fail clearly"]
~~~

Do not retry authentication errors, invalid input, or policy rejection. Retrying unsafe content does not make it safe. Retries can duplicate side effects, so model calls and tool executions need separate idempotency thinking.

## Timeout layers

- connection timeout;
- response/read timeout;
- end-to-end user-request deadline;
- tool execution timeout;
- queue deadline;
- cancellation when the user abandons the request.

## Observability fields

Record where policy permits:

- correlation ID and provider request ID;
- use-case and prompt version;
- model identifier;
- latency and retry count;
- input/output token usage;
- validation status;
- retrieval result IDs;
- safety outcome;
- fallback used;
- user feedback.

Avoid raw prompts, secrets, personal data, or full model outputs in general-purpose logs.

## Business success

An HTTP success can still contain:

- irrelevant text;
- an unsupported claim;
- a refusal;
- truncated output;
- structurally valid but semantically invalid JSON;
- an answer with no usable evidence.

Therefore adapters should map transport success separately from content acceptance.

## Knowledge check

1. Why should provider SDK types stop at the adapter?
2. Which failures should not be retried?
3. Why is an API key in a Java constant unsafe?
4. What is the difference between transport success and business success?
5. Name four telemetry fields that do not require logging full prompt content.

## Official references

- [OpenAI Java API library](https://developers.openai.com/api/reference/java/)
- [Responses API Java reference](https://developers.openai.com/api/reference/java/resources/responses/)
- [OpenAI data controls](https://developers.openai.com/api/docs/guides/your-data)
