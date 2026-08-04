# Module 06 — Structured Outputs and Validation

## Learning objectives

- distinguish free text, JSON mode, and schema-constrained structured output;
- design Java records that represent output contracts;
- validate syntax, schema, business rules, evidence, and policy;
- handle refusals, truncation, and invalid output explicitly.

## Why structure matters

Free text is appropriate when a person will read a draft. Machines need a stable contract. Structured output can reduce parsing ambiguity, but the application must still validate meaning.

The official OpenAI guide distinguishes JSON mode, which guarantees valid JSON, from Structured Outputs, which targets schema adherence. Feature and model support can change; confirm current documentation.

## Validation ladder

~~~mermaid
flowchart TD
    O["Model output"] --> J{"Valid JSON?"}
    J -- "No" --> R["Reject or bounded repair"]
    J -- "Yes" --> S{"Schema valid?"}
    S -- "No" --> R
    S -- "Yes" --> B{"Business rules valid?"}
    B -- "No" --> R
    B -- "Yes" --> E{"Evidence and policy valid?"}
    E -- "No" --> H["Human review or reject"]
    E -- "Yes" --> A["Accept"]
~~~

## Output contract

~~~java
enum Urgency { LOW, MEDIUM, HIGH }

record TicketClassification(
        String category,
        Urgency urgency,
        String rationale,
        List<String> evidenceIds) {
}

interface TicketClassificationValidator {
    ValidationResult validate(
            TicketClassification candidate,
            Set<String> allowedCategories,
            Set<String> retrievedEvidenceIds);
}
~~~

Even a perfectly parsed record can fail if category is not approved, evidenceIds contain invented identifiers, or a rationale includes disallowed personal information.

## Validation layers

| Layer | Example check |
| --- | --- |
| Transport | Response completed rather than failed/incomplete |
| Syntax | JSON parses |
| Schema | Required fields and types match |
| Domain | Date order and allowed category are valid |
| Referential | Every cited evidence ID was actually supplied |
| Policy | Output is safe for the use case |
| Quality | Rationale is relevant and sufficiently supported |

## Repair policy

A repair request can be appropriate for harmless formatting defects. It should be:

- bounded to one or a small fixed number of attempts;
- supplied with validation errors but not secrets;
- prohibited from inventing missing evidence;
- counted in latency and cost;
- followed by the same full validation.

Do not ask the model to “repair” a business-rule violation into a value that merely passes validation.

## Refusal and incomplete output

Model responses may include refusal or incomplete states. Map these to domain outcomes rather than pretending they are ordinary answers.

~~~java
sealed interface ClassificationOutcome
        permits AcceptedClassification, NeedsReview, RejectedClassification {
}

record AcceptedClassification(TicketClassification value)
        implements ClassificationOutcome {}

record NeedsReview(String reason) implements ClassificationOutcome {}
record RejectedClassification(String reason) implements ClassificationOutcome {}
~~~

## Knowledge check

1. Does valid JSON imply a valid business result?
2. What extra guarantee does schema-constrained output target compared with JSON mode?
3. Why must evidence identifiers be checked?
4. When is bounded repair reasonable?
5. Why should refusal be a domain outcome?

## Practice

Complete [Assignment 04](../../assignments/04-structured-output-contract.md).

## Official reference

[OpenAI structured outputs guide](https://developers.openai.com/api/docs/guides/structured-outputs)
