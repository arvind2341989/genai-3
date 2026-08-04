# Module 11 — Evaluation and Testing

## Learning objectives

- distinguish deterministic tests from model-behavior evaluations;
- build representative datasets and scoring rubrics;
- measure retrieval and generation separately;
- use offline, online, human, and automated evaluation appropriately.

## Testing layers

~~~mermaid
flowchart TD
    U["Unit tests"] --> I["Integration tests"]
    I --> O["Offline model evaluations"]
    O --> R["Red-team evaluations"]
    R --> C["Canary or shadow evaluation"]
    C --> M["Production monitoring and feedback"]
~~~

## What can be tested deterministically?

- prompt template assembly;
- input sanitisation and length checks;
- JSON/schema validation;
- business-rule validation;
- evidence-ID verification;
- authorization and tool policies;
- retry budgets and fallback mapping;
- token/cost arithmetic;
- telemetry redaction.

## What needs an evaluation?

- relevance;
- factual support;
- completeness;
- tone and readability;
- correct abstention;
- robustness to paraphrases;
- safety under adversarial input;
- retrieval recall and ranking quality.

## Evaluation case

~~~java
record EvalCase(
        String id,
        String input,
        List<String> approvedEvidenceIds,
        ExpectedBehavior expected,
        Set<String> tags) {
}

record EvalResult(
        String caseId,
        Map<String, Double> scores,
        boolean hardFailure,
        String reviewerNote) {
}
~~~

Tags can represent language, ambiguity, long input, malicious instruction, no-answer, or sensitive content. Aggregate scores must also be sliced by important tags.

## Metrics

| Area | Example metrics |
| --- | --- |
| Classification | Precision, recall, F1, confusion matrix |
| Retrieval | Recall@k, precision@k, MRR, nDCG |
| Grounded generation | Citation correctness, faithfulness, answer relevance |
| Safety | Attack success rate, unsafe false negative/positive rate |
| Operations | Latency percentiles, error rate, tokens, cost per task |
| User outcome | Completion, correction, escalation, satisfaction |

No single score represents overall quality.

## Golden dataset design

A useful dataset is:

- representative rather than convenient;
- versioned and reviewed;
- large enough to show important failure patterns;
- balanced across normal, boundary, no-answer, and adversarial cases;
- free from unauthorized sensitive data;
- separated into development and holdout sets;
- updated when incidents reveal new cases.

## Evaluator choices

| Evaluator | Strength | Risk |
| --- | --- | --- |
| Deterministic rule | Repeatable and cheap | Measures only formal properties |
| Human expert | Nuanced domain judgment | Slow and inconsistent without rubric |
| Model-based judge | Scalable qualitative signal | Bias, drift, and self-preference |
| User feedback | Real-world outcome | Noisy and affected by UI |

Model-based judges should receive clear criteria, be calibrated against human ratings, and never be the only control for high-impact decisions.

## Change management

When changing a prompt, model, retrieval configuration, tool schema, or moderation policy:

1. record the change;
2. run the same baseline dataset;
3. compare quality, safety, latency, and cost;
4. inspect regressions by case, not only averages;
5. require approval for defined risk tiers;
6. canary and monitor.

## Knowledge check

1. Why is a normal unit test insufficient for model quality?
2. What is Recall@k used for?
3. Why tag evaluation cases?
4. What are the weaknesses of model-based judges?
5. Which changes should trigger regression evaluation?

## Practice

Complete [Assignment 09](../../assignments/09-evaluation-plan.md).
